# WASL: Arabic Sign Language (ArSL) Real-Time Engine

WASL is a low-latency system that translates Arabic Sign Language (ArSL) into Arabic text and speech in real-time, bridging the communication gap for the Deaf and Hard-of-Hearing community.

## System Architecture & Execution Plan

The project follows a strict **"Mini-First, Sequence-First"** engineering philosophy.

![ArSL Architecture](architecture.png)

##  Current Status
** Phase 0: Foundation** (Environment Setup & Data Collection)

## Tech Stack
- **Machine Learning**: Python, Scikit-Learn (Baseline), PyTorch (LSTM), ONNX
- **Backend**: FastAPI, WebSockets, Async I/O
- **Frontend / Edge**: MediaPipe JS, Streamlit
- **DevOps & Deployment**: Docker, GitHub Actions (CI/CD), Prometheus, k6 (Load Testing), Redis

## Contributing

This project is open-source. Our primary mission is to bridge the communication gap for the Deaf and Hard-of-Hearing community through real-time engineering.

We welcome contributions from developers who share this vision. If you would like to build this project alongside me, feel free to Fork the repository and submit a Pull Request. 

**Note:** This project follows strict engineering guardrails (e.g., profiling before optimization, sequence-first API) to ensure stability. Please review the Architecture Plan in the image above before contributing.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
