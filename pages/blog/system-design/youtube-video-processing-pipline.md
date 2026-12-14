---
title: 'Learning about youtube video processing pipeline'
summary: 'Notes from Arpit class on youtube video processing pipeline'
authors:
  - 'Adewole Caleb'
date: '2026-11-05'
topics:
  - 'Caching'
  - 'Engineering'
  - 'Servers'
  - 'Disk'
type: 'Blog'
image: '![image](../../../blobs/cover63.webp)'
---

Key focus areas of the youtube video processing pipeline include:

- Video uploading using presigned url 
- Processing of video using ffmpeg during transcoding (converting video to different formats and resolutions (codecs)) for better streaming experience on various devices
- Distribution of video to different servers and caching for faster access

Everybod uses FFmpeg for video processing. It is a free and open-source software project that produces libraries and programs for handling multimedia data. It can decode, encode, transcode, mux, demux, stream, filter, and play almost anything that humans and machines have created. It supports the most obscure ancient formats up to the cutting edge.

What other types of processing we do on videos before it can be published ? 
Brainstorming >

```mermaid
stateDiagram-v2
    direction LR
    Draft: Draft (Video Draft)
    ReadyToPublish: Ready To Publish (Video Published)
    Live: Live (Video Live)

    Draft --> ReadyToPublish: Automated Processing
    ReadyToPublish --> Live: Manual Processing
```

After the user uploads a potential video via S3 presigned url, the video get a url which is then pulled by the processing server for transcoding into different resolutions initially into [360p, 480p, 720p, 1080p, 4k] but once the 480 is ready, the ready to publish state is reached.

What other things can be done to the video before the ready to publish state is reached?

- Close captioning and subtitles generation
- Thumbnail generation
- Video quality analysis and optimization
- Profanity and content moderation checks
- Metadata extraction (e.g., title, description, tags)
- Copyright and licensing checks
- Region-specific content restrictions and compliance checks
- AI checks for inappropriate content (e.g., violence, adult content)

Some of these processes can be done in parallel to speed up the processing time. For example, while the video is being transcoded, thumbnail generation and metadata extraction can occur simultaneously.

Are ADS and monetization checks part of the processing pipeline? No, ADS and monetization checks are typically handled after the video is published and live. These checks involve analyzing the content for suitability for advertisements, determining ad placement, and ensuring compliance with monetization policies. They are separate from the initial processing pipeline that prepares the video for publication.

> Usually, the video content include ad directly in the video itself, and the monetization checks are performed after the video is live to ensure that it meets the platform's advertising guidelines. Overlayed Ads and pre-roll ads are also managed separately from the video processing pipeline, as they involve different systems and considerations.

```mermaid
flowchart TD
    U["User uploads video<br/>via S3 presigned URL"] --> S3["Video stored in S3<br/>(URL returned)"]
    S3 --> P["Processing server<br/>pulls video from URL"]
    S3 -.-> D(["State: Draft"])

    subgraph PRE["Pre-publish processing (parallel)"]
        direction TB
        subgraph TC["Transcoding"]
            direction LR
            R360["360p"]
            R480["480p"]
            R720["720p"]
            R1080["1080p"]
            R4K["4k"]
        end
        subgraph MOD["Moderation and compliance"]
            direction TB
            M1["Profanity and content moderation"]
            M2["AI checks: violence, adult content"]
            M3["Copyright and licensing"]
            M4["Region-specific restrictions"]
        end
        subgraph ENR["Enrichment"]
            direction TB
            E1["Thumbnail generation"]
            E2["Metadata extraction<br/>(title, description, tags)"]
            E3["Captions and subtitles"]
            E4["Quality analysis and optimization"]
        end
    end

    P --> TC
    P --> MOD
    P --> ENR

    R480 ==>|"480p ready"| RTP(["State: Ready To Publish"])
    MOD -.->|"required checks pass"| RTP
    R720 -.->|"continue in background"| BG["Remaining renditions<br/>finish after publish gate"]
    R1080 -.-> BG
    R4K -.-> BG
    R360 -.-> BG

    RTP -->|"Manual Processing"| LIVE(["State: Live"])

    subgraph POST["Post-live, separate systems"]
        direction TB
        A1["Ads and monetization checks"]
        A2["Overlay and pre-roll ad management"]
    end
    LIVE --> POST
```
How do we deal with the different processes possible to trigger a ready to publish state?

Since all the processes can be done in parallel, there is a neeed for a coordination mechanism that decides based on the attributes on the video document when the ready to publish state can be reached. A service that does the check dependencies  of each process and triggers the ready to publish state when all required processes are completed successfully. This service can also handle retries for failed processes and log any issues for further investigation. Most of the transcoding are done by:

1. Workflow Management - Airflow, Luigi, Step functions
2. Event-driven architecture - Kafka, RabbitMQ, SQS

The idea is to have a central orchestrator eg Airflow master that has several workers that update a central state store (eg DynamoDB, Postgres) with the status of each process. The orchestrator can then check the status of all processes and determine the next state for processing 

```mermaid
flowchart LR
    subgraph DB["Database (source of truth)"]
        EV[(events table<br/>status: pending / claimed / done / failed)]
        META[(Airflow metadata DB)]
    end

    subgraph MASTER["Master (Airflow instance)"]
        MDAG["Dispatcher DAG<br/>runs every N seconds"]
    end

    Q[["Queue<br/>(Redis / RabbitMQ)"]]

    subgraph WORKERS["Workers (Airflow instances)"]
        W1["Worker 1<br/>consumer DAG"]
        W2["Worker 2<br/>consumer DAG"]
        W3["Worker N<br/>consumer DAG"]
    end

    MDAG -- "1. select next pending event" --> EV
    MDAG -- "2. mark queued" --> EV
    MDAG -- "3. push event" --> Q

    Q -- "4. pull / claim" --> W1
    Q -- "4. pull / claim" --> W2
    Q -- "4. pull / claim" --> W3

    W1 -- "5. process + write result" --> EV
    W2 -- "5. process + write result" --> EV
    W3 -- "5. process + write result" --> EV

    W1 -. "6. ack" .-> Q
    W2 -. "6. ack" .-> Q
    W3 -. "6. ack" .-> Q

    MDAG -. "scheduler state" .-> META
    W1 -. "scheduler state" .-> META
    W2 -. "scheduler state" .-> META
    W3 -. "scheduler state" .-> META
```

How it flows:

1. The master's dispatcher DAG selects the next pending event from the database and marks it as queued, ideally in one transaction.
2. It pushes the event onto the queue.
3. Any worker's consumer DAG (a sensor or a short-interval DAG) pulls from the queue and claims the event.
4. The worker processes it, writes the result and status back to the database, then acks the message.

Workers are stateless and can be scaled horizontally. The master can also be scaled horizontally, but it is not necessary since it is only responsible for dispatching events to the queue. The database is the source of truth for the status of each event, and the queue is used for communication between the master and workers.

The video service writes the raw video information from the UI to the database, which is then picked up by the master workflow server for processing after the service informs it so that it is immediately available for processing. Once that conditions for publising are met the content service can be informed to update the video state to ready to publish. The user can then manually publish the video, which will trigger the content service to update the state to live. The post-live processes are handled by separate systems that are not part of the initial processing pipeline.

## Live Streaming 

HLS (Http live streaming) is most popular one out there. Developed by  Apple. Video is segmented into small chunks called segments and delivered to the client via HTTP requests. The client can then play the video back as it downloads the chunks. This is why it is called live streaming. Metadata of the video stream is served through a separate manifest file called  master m3u8 file.

Example of a master m3u8 file:

```m3u8
#EXTM3U # header
#EXT-X-VERSION:3 
#EXT-X-INDEPENDENT-SEGMENTS
 

<bandwidth> <average-bandwidth> <resolution> <frame-rate> <codecs> <path> # This is the format of the stream inf line
#EXT-X-STREAM-INF:BANDWIDTH=896000,AVERAGE-BANDWIDTH=800000,RESOLUTION=640x360,FRAME-RATE=30.000,CODECS="avc1.4d401e,mp4a.40.2"
360p/index.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=1540000,AVERAGE-BANDWIDTH=1400000,RESOLUTION=854x480,FRAME-RATE=30.000,CODECS="avc1.4d401f,mp4a.40.2"
480p/index.m3u8

```
Master m3u8 file does not change playlist m3u8 can change, but only new lines can be appended so media players can periodically reload. 

## Adaptive bitrate streaming

Clients know its resolution and network strength so, depending on this information, it fetches the corresponding segments from CDN (using m3u8 file)
The resolution mentioned say 720p, so it will fetch the 720p segments from CDN using file url `<video-id>/<resolution>/segment-<number>.seg`

