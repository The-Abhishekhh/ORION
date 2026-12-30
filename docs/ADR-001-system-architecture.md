# ADR-001: Hybrid AI Inference Architecture

- Status: Accepted
- Date: 2026-12-29

## 1. Context

ORION is a multimodal personal visual intelligence
system that analyses real-world images captured
through an Android smartphone.

The development environment has the following
hardware constraints:

- NVIDIA GTX 1650 Max-Q GPU
- 4 GB dedicated VRAM
- 8 GB system RAM
- Intel Core i5-10500H CPU

These constraints make running large multimodal
models entirely on the local machine impractical.

At the same time, relying exclusively on cloud
inference introduces latency, network dependency,
cost and privacy considerations.

## 2. Decision

ORION will adopt a hybrid and modular inference
architecture.

Lightweight computer vision operations will
prefer local inference.

Advanced visual reasoning may use an optional
remote inference provider.

The application will communicate with inference
providers through a common abstraction layer.

## 3. Proposed Components

### Android Client
- Kotlin
- Jetpack Compose
- CameraX
- Voice interaction

### Application Backend
- Java
- Spring Boot
- REST APIs
- Session and conversation management

### AI Inference Service
- Python
- FastAPI
- PyTorch
- OpenCV
- Computer vision models

### Persistence
- MySQL
- Vector indexing
- Explicitly saved visual observations

## 4. Alternatives Considered

### Fully Local Inference
Advantages:
- Better control over personal data.
- No mandatory internet dependency.
- No per-request cloud inference cost.

Disadvantages:
- Hardware limitations.
- Restricted model selection.
- Potentially slower inference.

### Fully Cloud-Based Inference
Advantages:
- Access to larger models.
- Less local hardware pressure.

Disadvantages:
- Network dependency.
- Recurring inference costs.
- Privacy considerations.

## 5. Consequences

- The inference layer must remain modular.
- Local models should be lightweight.
- Remote inference must be optional.
- Performance must be measured.
- Images must not be uploaded without
  appropriate user consent.
- The architecture must support future
  model replacement without major rewrites.

## 6. Future Considerations

- Model quantisation.
- GPU memory optimisation.
- Semantic visual memory.
- Real-time video processing.
- Offline inference capabilities.
