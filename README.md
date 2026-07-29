# Video to Text Pipeline

A distributed, asynchronous video and audio transcription pipeline written in Go, powered by FFmpeg media processing, S3-compatible object storage, Redis queuing, and `whisper.cpp` local speech-to-text inference.

---

# Table of Contents

* [Overview](https://www.google.com/search?q=%23overview)
* [Features](https://www.google.com/search?q=%23features)
* [Architecture](https://www.google.com/search?q=%23architecture)
* [Project Structure](https://www.google.com/search?q=%23project-structure)
* [Technologies Used](https://www.google.com/search?q=%23technologies-used)
* [Installation](https://www.google.com/search?q=%23installation)
* [Usage](https://www.google.com/search?q=%23usage)
* [Configuration](https://www.google.com/search?q=%23configuration)
* [API Documentation](https://www.google.com/search?q=%23api-documentation)
* [CLI Usage](https://www.google.com/search?q=%23cli-usage)
* [Development](https://www.google.com/search?q=%23development)
* [Testing](https://www.google.com/search?q=%23testing)
* [Build & Deployment](https://www.google.com/search?q=%23build--deployment)
* [Performance](https://www.google.com/search?q=%23performance)
* [Security](https://www.google.com/search?q=%23security)
* [Roadmap](https://www.google.com/search?q=%23roadmap)
* [Acknowledgements](https://www.google.com/search?q=%23acknowledgements)

---

# Overview

The **Video to Text Pipeline** is an open-source, decoupled system designed to ingest high-volume or long-duration video/audio files, split them into smaller chunks, perform local speech-to-text transcription via `whisper.cpp`, and aggregate the resulting transcripts into a unified structured output.

Processing large media files through deep-learning speech recognition models can be resource-intensive and prone to timeout failures when handled synchronously. This system solves that problem by breaking processing down into distinct pipeline stages:

1. **API Gateway**: Handles file uploads, job management, and system state queries.
2. **Splitter Worker**: Leverages FFmpeg to extract audio and chunk large files into manageable segments.
3. **Transcriber Worker**: Runs `whisper.cpp` locally over individual segments in parallel or queued series.
4. **Aggregator Service**: Merges individual segment transcripts back into a complete transcript.

This repository is designed for developers, systems engineers, and open-source practitioners needing an on-premise or cloud-native speech recognition pipeline without relying on external SaaS APIs.

---

# Features

### Media Processing & Splitting

* **FFmpeg Integration**: Extracts audio and segments media into uniform chunks for parallelized transcription.
* **Disk Space Inspection**: Validates local storage capacity prior to processing media tasks.

### Offline & Local AI Inference

* **`whisper.cpp` Support**: Native local transcription using C/C++ Whisper models, eliminating external API dependencies and costs.
* **Pluggable Transcriber Interface**: Decoupled transcriber abstraction allowing CLI-based inference, mock transcribers for testing, or custom engine backends via factory patterns.

### Distributed Workflow & State Management

* **Redis State Store & Queue**: Orchestrates asynchronous job queues, task dispatches, and state updates.
* **S3 / MinIO Storage**: Persists raw uploads, audio chunks, and segment transcripts across object storage.
* **Automatic Aggregation**: Detects when all segment jobs for a payload complete and compiles the final result.

### Operational Tools & Deployment

* **Supervisor Orchestration**: Runs gateway, splitter, and transcriber services under a unified `supervisord` configuration.
* **Verification Utilities**: Built-in CLI commands to verify S3 connectivity, Redis connectivity, and local system readiness.
* **Containerized Build**: Includes a production-ready `Dockerfile` bundling Go binaries, FFmpeg, and `whisper.cpp`.

---

# Architecture

The system consists of three main decoupled execution components interacting over Redis queues/stores and S3 object storage:

1. **HTTP API Gateway (`cmd/gateway`)**: Receives upload requests, verifies system storage capacity, stores input media in S3, creates a tracking job in Redis, and dispatches split work.
2. **Splitter Service (`cmd/splitter`)**: Consumes split tasks, downloads media from S3, invokes `ffmpeg` to extract and divide audio into chunks, uploads chunks to S3, and emits chunk transcription tasks into Redis.
3. **Transcriber Service (`cmd/transcriber`)**: Pulls chunk transcription tasks, downloads audio chunks, invokes `whisper.cpp` to execute local speech recognition, uploads chunk JSON transcripts to S3, and reports progress to Redis.
4. **Aggregator Engine (`internal/aggregator`)**: Evaluates chunk completion status upon segment finalization, merges chunk transcripts sequentially, and updates the overall job status to `completed`.

```mermaid
graph TD
    Client[Client / External API User] -->|1. Submit Media / Query Job| Gateway[API Gateway / cmd/gateway]
    
    subgraph Infrastructure Layer
        Redis[(Redis Key-Value & Queue)]
        S3[(S3 / MinIO Storage)]
    end

    subgraph Processing Workers
        Splitter[Splitter Worker / cmd/splitter]
        Transcriber[Transcriber Worker / cmd/transcriber]
        Aggregator[Aggregator Engine / internal/aggregator]
    end

    subgraph Native Execution Engines
        FFmpeg[FFmpeg Binary]
        WhisperCPP[whisper.cpp Binary]
    end

    Gateway -->|Store Job Metadata| Redis
    Gateway -->|Upload Media File| S3

    Splitter -->|2. Pull Split Task| Redis
    Splitter -->|Download Media File| S3
    Splitter -->|Slice Audio| FFmpeg
    Splitter -->|Upload Audio Segments| S3
    Splitter -->|Push Transcribe Tasks| Redis

    Transcriber -->|3. Pull Segment Task| Redis
    Transcriber -->|Download Audio Segment| S3
    Transcriber -->|Run Speech-to-Text| WhisperCPP
    Transcriber -->|Upload Segment JSON| S3
    Transcriber -->|Update Segment Status| Redis

    Aggregator -->|4. Monitor & Assemble Segments| Redis
    Aggregator -->|Upload Final Transcript| S3
    Aggregator -->|Mark Job Completed| Redis

```

---

# Project Structure

```text
.
├── cmd/
│   ├── gateway/         # Entry point for the HTTP API Gateway server
│   ├── hello/           # Lightweight utility/sanity entry point
│   ├── splitter/        # Entry point for the FFmpeg media splitter worker
│   ├── transcriber/     # Entry point for the whisper.cpp transcription worker
│   ├── verify/          # Command-line utility for local setup verification
│   └── verify_s3/       # Command-line utility for verifying S3 bucket connectivity
├── internal/
│   ├── aggregator/      # Logic for merging segment transcripts into final results
│   ├── config/          # Environment variable and application configuration loading
│   ├── disk/            # Cross-platform disk space checking (Unix/Windows)
│   ├── ffmpeg/          # FFmpeg CLI execution wrapper for audio splitting
│   ├── gateway/         # HTTP handlers, router setup, and middleware
│   ├── logger/          # Structured logging package
│   ├── storage/         # AWS S3 / MinIO client wrapper and operations
│   ├── store/           # Redis connection management and job store models
│   ├── transcribe/      # Transcriber interface, CLI engine, factory, and mocks
│   └── worker/          # Worker processing loops for splitting and transcription
├── pkg/
│   └── whisper.cpp/     # Native whisper.cpp repository module / sub-components
├── Dockerfile           # Multi-stage Docker build file
├── supervisord.conf     # Process manager configuration for container execution
├── go.mod               # Go module definition
├── go.sum               # Go dependency checksums
└── test_api.ps1         # PowerShell script for testing Gateway API endpoints

```

---

# Technologies Used

* **Language**: Go 1.22+
* **Storage & Caching**: Redis, AWS S3 / MinIO (Object Storage)
* **Media & ML Engines**: FFmpeg, `whisper.cpp`
* **Process Management**: Supervisor (`supervisord`)
* **Containerization**: Docker

---

# Installation

### Prerequisites

Ensure the following tools are installed on your host system:

* **Go**: 1.22 or higher
* **FFmpeg**: Must be available in system `PATH`
* **Redis**: Running instance (local or remote)
* **S3 / MinIO**: Accessible S3-compatible object storage service
* **C/C++ Compiler & CMake** *(optional, required if building `whisper.cpp` manually)*

### Clone Repository

```bash
git clone https://github.com/your-org/video-to-text.git
cd video-to-text

```

### Build Binaries

Compile all executable binaries into your local Go bin directory or local workspace:

```bash
# Build API Gateway
go build -o bin/gateway ./cmd/gateway

# Build Splitter Worker
go build -o bin/splitter ./cmd/splitter

# Build Transcriber Worker
go build -o bin/transcriber ./cmd/transcriber

# Build Verification Tool
go build -o bin/verify_s3 ./cmd/verify_s3

```

---

# Usage

### Running via Docker (Recommended)

Build and run the unified multi-service container:

```bash
docker build -t video-to-text .
docker run -d \
  --name video-to-text-app \
  -p 8080:8080 \
  -e REDIS_ADDR="host.docker.internal:6379" \
  -e S3_ENDPOINT="http://host.docker.internal:9000" \
  -e S3_ACCESS_KEY="minioadmin" \
  -e S3_SECRET_KEY="minioadmin" \
  -e S3_BUCKET="transcriptions" \
  video-to-text

```

### Running Services Locally

#### 1. Setup Environment

Create an `.env` file or export your system environment variables (see [Configuration](https://www.google.com/search?q=%23configuration)).

#### 2. Verify Storage & Dependencies

```bash
go run ./cmd/verify_s3
go run ./cmd/verify

```

#### 3. Start Components

In separate terminal sessions (or using `supervisord`):

```bash
# Terminal 1: API Gateway
./bin/gateway

# Terminal 2: Splitter Worker
./bin/splitter

# Terminal 3: Transcriber Worker
./bin/transcriber

```

---

# Configuration

The application loads configuration parameters via environment variables managed in `internal/config/config.go`.

| Environment Variable | Description | Default Value | Required |
| --- | --- | --- | --- |
| `PORT` | HTTP Port for API Gateway | `8080` | No |
| `REDIS_ADDR` | Redis host and port (`host:port`) | `localhost:6379` | Yes |
| `REDIS_PASSWORD` | Password for Redis authentication | `""` | No |
| `REDIS_DB` | Redis database index | `0` | No |
| `S3_ENDPOINT` | S3 / MinIO endpoint URL | `localhost:9000` | Yes |
| `S3_REGION` | AWS region / MinIO region | `us-east-1` | No |
| `S3_ACCESS_KEY` | Access Key ID for S3 storage | Mandatory | Yes |
| `S3_SECRET_KEY` | Secret Key for S3 storage | Mandatory | Yes |
| `S3_BUCKET` | Destination S3 bucket name | `videos` | Yes |
| `S3_USE_SSL` | Enable HTTPS for S3 communication | `false` | No |
| `WHISPER_BIN` | Path to compiled `whisper.cpp` binary | `./main` | Yes |
| `WHISPER_MODEL` | Path to Whisper GGML model file | `./models/ggml-base.en.bin` | Yes |
| `FFMPEG_BIN` | Path to FFmpeg executable | `ffmpeg` | No |
| `CHUNK_DURATION` | Split segment length in seconds | `300` | No |

---

# API Documentation

The Gateway exposes REST API endpoints for submitting jobs and tracking progress.

### 1. Upload Media for Transcription

* **URL**: `/jobs` (or `/api/v1/jobs`)
* **Method**: `POST`
* **Content-Type**: `multipart/form-data`
* **Parameters**:
* `file`: (Binary) The media file (`.mp4`, `.mkv`, `.mp3`, `.wav`).



#### Example Request (cURL)

```bash
curl -X POST http://localhost:8080/jobs \
  -F "file=@/path/to/lecture.mp4"

```

#### Successful Response (`202 Accepted` / `201 Created`)

```json
{
  "job_id": "c9a2f14e-7b18-490b-8d62-123456789abc",
  "status": "pending",
  "created_at": "2026-03-30T10:00:00Z"
}

```

---

### 2. Get Job Status

* **URL**: `/jobs/{id}`
* **Method**: `GET`

#### Example Request (cURL)

```bash
curl -X GET http://localhost:8080/jobs/c9a2f14e-7b18-490b-8d62-123456789abc

```

#### Response (`200 OK`)

```json
{
  "job_id": "c9a2f14e-7b18-490b-8d62-123456789abc",
  "status": "processing",
  "total_chunks": 4,
  "completed_chunks": 2,
  "progress": 50.0
}

```

---

### 3. Fetch Completed Transcript

* **URL**: `/jobs/{id}/result`
* **Method**: `GET`

#### Response (`200 OK`)

```json
{
  "job_id": "c9a2f14e-7b18-490b-8d62-123456789abc",
  "status": "completed",
  "transcript": "Hello and welcome to this video recording...",
  "segments": [
    {
      "id": 0,
      "start_time": "00:00:00.000",
      "end_time": "00:05:00.000",
      "text": "Hello and welcome to this video recording."
    }
  ]
}

```

---

# CLI Usage

The repository includes helper commands under `cmd/` for maintenance and operational verification.

### S3 Verification CLI (`cmd/verify_s3`)

Tests connection, bucket existence, and read/write capabilities against the target S3/MinIO bucket.

```bash
go run ./cmd/verify_s3

```

*Output:*

```text
Connecting to S3 endpoint: localhost:9000...
Bucket 'videos' accessible.
Write check: SUCCESS
Read check: SUCCESS
Cleanup: SUCCESS
S3 connectivity verified successfully.

```

### System Environment Verification (`cmd/verify`)

Checks local runtime requirements including disk space, binary dependencies, and environmental variables.

```bash
go run ./cmd/verify

```

---

# Development

### Local Setup

1. Spin up a local Redis instance and MinIO container:

```bash
docker run -d --name redis -p 6379:6379 redis:alpine
docker run -d --name minio -p 9000:9000 -p 9001:9001 \
  -e "MINIO_ROOT_USER=minioadmin" \
  -e "MINIO_ROOT_PASSWORD=minioadmin" \
  minio/minio server /data --console-address ":9001"

```

2. Verify dependencies:

```bash
go mod tidy

```

### Code Formatting & Linting

Ensure code conforms to standard Go formatting:

```bash
go fmt ./...
go vet ./...

```

---

# Testing

Unit and integration tests are organized alongside their respective internal packages.

### Running Unit Tests

Execute all repository tests with coverage:

```bash
go test -v -race -cover ./...

```

### Running Specific Package Tests

```bash
# Test API Gateway HTTP handlers
go test -v ./internal/gateway

# Test FFmpeg splitter logic
go test -v ./internal/worker

# Test Aggregator completion logic
go test -v ./internal/aggregator

```

### PowerShell End-to-End API Test Script

On Windows or environments with PowerShell Core installed, run the provided integration test script:

```powershell
.\test_api.ps1

```

---

# Build & Deployment

### Production Container Build

The included `Dockerfile` performs multi-stage builds to yield a minimal runtime environment containing Go binaries, native dependencies, and supervisor configuration:

```bash
docker build -t video-to-text:latest .

```

### Process Supervision (`supervisord.conf`)

When executing inside Docker, `supervisord` acts as PID 1 to monitor and keep services alive:

```ini
[supervisord]
nodaemon=true

[program:gateway]
command=/app/gateway
autorestart=true

[program:splitter]
command=/app/splitter
autorestart=true

[program:transcriber]
command=/app/transcriber
autorestart=true

```

---

# Performance

* **Segment Slicing**: Large video files are split into shorter audio segments (e.g., 5-minute chunks), allowing concurrent transcriber workers to process chunks in parallel across available CPU threads or compute nodes.
* **Low Memory Footprint**: Audio extraction converts heavy video formats (`.mp4`, `.mkv`) into lightweight `.wav` format before performing speech-to-text, minimizing storage usage and memory allocation during ML model execution.
* **Disk Space Checks**: Disk usage is inspected before accepting or processing jobs to prevent out-of-space crashes during media extraction.

---

# Security

* **Credential Management**: S3 secrets, Redis passwords, and system endpoints must be provided via environment variables rather than hardcoded in source files.
* **Storage Isolation**: Temporary media files created during processing are isolated within working directories and cleaned up post-chunking/transcription.
* **Sanitization**: External parameters passed to `ffmpeg` and local CLI binaries are sanitized within Go wrappers (`internal/ffmpeg` and `internal/transcribe`) to prevent command injection vulnerabilities.

---

# Roadmap

### Implemented Features

* [x] Multi-component architecture (Gateway, Splitter, Transcriber).
* [x] FFmpeg audio extraction and chunking.
* [x] `whisper.cpp` CLI engine integration.
* [x] S3-compatible object storage integration.
* [x] Redis-backed state management and work queueing.
* [x] Dynamic transcript chunk aggregation.
* [x] System and storage verification CLI tools.

### Future Improvements

* [ ] Add native CGO bindings for `whisper.cpp` to avoid subprocess invocation overhead.
* [ ] Implement WebSockets or Server-Sent Events (SSE) in the Gateway for real-time progress updates.
* [ ] Support dynamic GPU acceleration flags (e.g., CUDA / Metal) in worker configuration.
* [ ] Introduce dead-letter queues (DLQ) and automatic retry policies for failed chunks.

---

# Acknowledgements

* [whisper.cpp](https://www.google.com/search?q=https://github.com/ggerganov/whisper.cpp) for C/C++ port of OpenAI's Whisper model.
* [FFmpeg](https://www.google.com/search?q=https://ffmpeg.org/) for multimedia manipulation capabilities.
* [Go](https://www.google.com/search?q=https://go.dev/) for language runtime and standard libraries.
* [Redis](https://www.google.com/search?q=https://redis.io/) for in-memory data queuing and persistence.
