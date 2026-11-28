---
title: 'Processing Published Change Stream As Notification Event'
summary: 'Flow process for moving incoming change stream data as notification event.'
authors:
  - 'Adewole Caleb'
date: '2026-11-25'
topics:
  - 'Cudium'
  - 'Engineering'
  - 'Queues'
  - 'MongoDb'
  - 'Dashboard'
  - 'Sails Js'
  - 'Email'
  - 'Socket.io'
  - 'Slack'
  - 'Web Push Notifications'
image: '![image](../../../blobs/cover62.webp)'
---
## An Event Came In, The Factory Must Process

The last article, [Notification via Change Stream for Dashboard Updates](/blog/cudium/notification-via-change-stream-for-dashboard-updates), covered watching database changes through a change stream and turning them into enqueued events. In this article, we will walk down the processing line those events travel through.

Before we start, here is a quick visualization of the flow:

<video src="../../../blobs/change-stream-to-notification-event.mp4" controls></video>

Breaking the flow into stages makes the moving parts easy to see: **ingest → evaluate → fan out → deliver → sweep**. Each stage hands off to the next through a queue, so any stage can fail, retry, or scale on its own.

### Ingesting data into the system

Ingestion is the entry point of the pipeline, and everything downstream depends on it being reliable. It can be supported in two ways:

1. **Webhook**: External services send a POST request to the system's webhook endpoint when an event occurs. The endpoint guarantees idempotency, so a retried delivery from the sender never produces a duplicate event.

2. **Change Stream**: The system watches the database for changes and captures them as events. This approach was explained in the [previous article](/blog/cudium/notification-via-change-stream-for-dashboard-updates).

Either way, the result is the same: a normalized event with a name, a source, an actor, and a payload, sitting in the queue. We will come back to webhooks after covering the rest of the pipeline.

### Evaluating incoming data against rules

Once an event is ingested, it is evaluated against the rules to decide whether it should become a notification, and which rule it belongs to.

Two things are worth noting here. First, if you cache rules when loading them, invalidate the cache whenever a rule is updated from the dashboard, otherwise admins will edit a rule and wonder why nothing changed. Second, the matching engine walks a rule's conditions against the payload, recursively or iteratively. Keep that walk bounded so a malformed rule can never loop forever.

```javascript
const rules = await sails.helpers.notifications.loadRules.with({ event: body.name });
if (!rules) { return null; }

for (const rule of rules) {
  const matches = sails.helpers.notifications.matchConditions.with({
    conditions: rule.conditions,
    payload: body.payload || {}
  });
  if (!matches) { continue; }

  const queued = await sails.helpers.notifications.enqueue.with({
    jobName: jobs.FANOUT,
    data: { eventId: body.eventId, ruleId: rule.id, source: body.source, actorId: body.actorId, payload: body.payload || {} }
  });
  if (!queued) { return null; }
}
```

When a rule matches, the event is immediately enqueued as a `FANOUT` job, because the next question is where the notification should go. When nothing matches, the event is simply marked as processed and no notification is sent.

### Using a fanout job to decide who gets what, and where

A matched rule still leaves two questions open: who needs this notification, and how should it look?

The first is answered by loading the rule and resolving its audience:

```javascript
const rule = await loadRule(body.ruleId);
if (rule === false) { return { success: true, skipped: true }; }
if (!rule) { return null; }

const recipients = await sails.helpers.notifications.resolveAudience.with({
  rule,
  actorId: body.actorId || ''
});
if (!recipients) { return null; }
```

The second is answered by the template engine, which renders the rule's template with the event payload:

```javascript
const template = await sails.helpers.notifications.renderTemplate.with({
  template: rule.template,
  payload: body.payload
});
```

With recipients and a rendered template in hand, the fanout job creates one delivery per channel: email through the email service, and the same idea for Slack, web push, and in-app. Each delivery becomes its own job, which means a failing Slack webhook never blocks an email.

Since the system runs on more than one server, we also need to make sure those delivery jobs don't step on each other.

### Delivering messages across servers in a synchronized manner

Queues spread delivery jobs across servers, but two workers can still pick up the same notification, for example after a retry or a redelivered job. To avoid duplicate notifications, each worker takes a distributed lock on the notification before sending.

```javascript
case jobs.DELIVER_IN_APP:
case jobs.DELIVER_EMAIL:
case jobs.DELIVER_SLACK:
case jobs.DELIVER_WEB_PUSH: {
  const notification = await Notification.findOne({ id: body.notificationId }).catch((err) => err);
  if (notification instanceof Error || !notification) {
    return notification instanceof Error ? null : { success: true };
  }
  if (notification.status !== statuses.PENDING) { return { success: true }; }

  const redis = await sails.helpers.notifications.redisClient();
  const lockKey = 'delivering:' + notification.id;
  let lockToken = null;

  if (redis) {
    lockToken = crypto.randomBytes(16).toString('hex');
    const locked = await sails.helpers.notifications.redisLock.with({ key: lockKey, token: lockToken, ttlSeconds: 120 });
    if (locked === null) { return null; }          // Redis failed: retry later
    if (!locked) { return { success: true }; }     // another worker has it
  }

  const outcome = await sendDelivery({ notification, jobName, jobs, statuses });

  if (outcome === null && lockToken) {             // failed: free the lock for the retry
    await sails.helpers.notifications.redisLock
      .with({ key: lockKey, token: lockToken, release: true })
      .catch(() => null);
  }
  return outcome;
}
```

Three small details make this safe:

- The `PENDING` status check makes the job idempotent, so a redelivered job for an already-sent notification does nothing.
- The lock carries a random token, so a worker can only release a lock it owns.
- The lock has a TTL, so a crashed worker can never hold a notification hostage forever.

### Missing notifications can be fixed by sweeping the database

Even with queues, locks, and idempotent jobs, things get lost. A server can crash right after saving an event but before enqueueing it, Redis can drop a job, or a lock can expire halfway through a slow delivery. The queue is fast, but the database is the source of truth, so we add a safety net: a periodic sweep that finds work that has been `PENDING` for too long and puts it back on the line.

The sweep has two passes. The first re-ingests events that never got processed. The second re-enqueues notifications that were created but never delivered.

```javascript
const cutoff = new Date(Date.now() - sweepTimeout).toISOString();
const stale = { status: statuses.PENDING, updatedAt: { '<': cutoff } };

const events = await NotificationEvent.find(stale).limit(batchSize).catch(() => null);
if (!events) { return null; }

for (const event of events) {
  await sails.helpers.notifications.enqueue.with({
    jobName: jobs.INGEST,
    data: { eventId: event.eventId, name: event.name, source: event.source, actorId: event.actorId, payload: event.payload }
  });
}

const pending = await Notification.find(stale).limit(batchSize).catch(() => null);
if (!pending) { return null; }

for (const row of pending) {
  await sails.helpers.notifications.enqueue.with({
    jobName: 'deliver:' + row.channel,
    data: { notificationId: row.id }
  });
}

return { success: true };
```

A few choices here are deliberate:

- **Re-enqueueing is safe.** Ingestion is idempotent by `eventId`, and delivery checks the `PENDING` status and takes a lock. A sweep that re-sends something already in flight costs a no-op, not a duplicate notification.
- **The cutoff is the safety margin.** `sweepTimeout` must be comfortably longer than a normal job takes, otherwise the sweep competes with healthy work. A few multiples of the lock TTL is a good starting point.
- **Batches are bounded.** After an outage there can be thousands of stale rows. Limiting each run keeps the sweep from flooding the queue; the next run picks up the rest.
- **One failed enqueue doesn't abort the run.** Returning early on the first failure would abandon every row after it. Skipping the failure and moving on is better, because anything still `PENDING` is found again by the next sweep.

### Conclusion

An event's journey through the factory is simple when each station does one job: ingestion normalizes it, rule evaluation decides if it matters, fanout decides who gets it and in what shape, delivery sends it exactly once across servers, and the sweep catches whatever slipped through.

The same ideas hold the whole line together: queues between stages so each can fail and scale independently, idempotency so retries are harmless, locks so servers don't collide, and a database sweep so nothing is lost silently. Get those four right and the individual stages stay small and boring, which is exactly what you want from a notification system.

In the next article, we will come back to webhooks and look at how the endpoint guarantees idempotency for incoming events.