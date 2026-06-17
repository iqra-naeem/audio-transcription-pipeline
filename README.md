# Audio Transcription Pipeline with Faster-Whisper

Automated audio transcription pipeline using Faster-Whisper for SRT subtitle generation, with AWS S3 integration for scalable processing.

## 🎯 Features

- **Batch Processing**: Process multiple audio files in parallel
- **AWS S3 Integration**: Pull audio files and upload generated SRT subtitles
- **Multi-Threaded**: Transcribe up to 3 files simultaneously
- **Resume Capable**: Skips already processed files
- **Memory Optimized**: Uses smaller Whisper model (small) with INT8 quantization
- **VAD Filter**: Voice Activity Detection for better accuracy

## 🚀 Quick Start

### Prerequisites

```bash
pip install edge-tts boto3 faster-whisper
