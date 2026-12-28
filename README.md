# chariot-learning

Training and data pipelines: datasets, teacher, student, export, evaluation.

| | |
|---|---|
| Boundary | Learning (training host) |
| Governing docs | [CH-DES-002-camera-and-perception](https://github.com/chariot-ai-dev/chariot-docs/blob/main/design/CH-DES-002-camera-and-perception.md), [CH-VV-001-verification-strategy](https://github.com/chariot-ai-dev/chariot-docs/blob/main/verification/CH-VV-001-verification-strategy.md) |
| Layout decision | [ADR-005](https://github.com/chariot-ai-dev/chariot-docs/blob/main/adr/ADR-005-repository-layout-and-locks.md), [CH-ARC-002](https://github.com/chariot-ai-dev/chariot-docs/blob/main/architecture/CH-ARC-002-platform-and-repositories.md) |
| Prototype provenance | percept (training parts) |
| Status | Skeleton. No code migrated yet; each move is its own PR with a [migration record](https://github.com/chariot-ai-dev/chariot-docs/blob/main/migration/README.md). |

## Layout

| Path | Purpose |
|---|---|
| `datasets/` | dataset registry: logical id, source, licence, content manifest and hash, storage resolver; no data in Git |
| `import/` | offline import, curation and splits of recordings |
| `teacher/` | DINOv3 teacher heads and caches |
| `student/` | METEOR distillation, QAT/PTQ |
| `export/` | ONNX to TIDL compile, parity and board timing |
| `eval/` | evaluation per town and per real set |
| `models/` | models.lock.json: released models with id, sha256, run, model-contract version |

## Rules

- Depends only on `chariot-contracts`, the pinned platform (Theia/Artheia), and libraries approved in `chariot/manifests/dependencies.yaml`. No production dependency on chariot-workbench, chariot-testing or chariot-learning.
- System compositions live in the `chariot` master, not here.
- No binaries, model weights, datasets or key material in Git: artefacts are referenced by id and hash.
