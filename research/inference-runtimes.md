# Inference runtimes and languages for single-board computers

Research for [issue #7](https://github.com/burksbuilds/dicetower-core/issues/7), informing [issue #14](https://github.com/burksbuilds/dicetower-core/issues/14). Sources checked December 30, 2026.

The [constitution](../CONSTITUTION.md) requires Linux ARM64, Linux x86, and Windows support, a device package free of training libraries, and a fast path kept in one process. Most published benchmarks here come from Ultralytics and measure YOLO detectors. They are used as evidence about runtimes; the vision approach is still open.

## Findings

### Runtimes

Five general-purpose runtimes publish Python packages for all three platforms: [ONNX Runtime][p-ort], [NCNN][p-ncnn], [LiteRT][p-lite], [OpenVINO][p-ov], and [ExecuTorch][p-et]. Accelerator runtimes each cover one vendor's hardware and produce a compiled artifact tied to it.

| Runtime | Hardware | Model format and conversion | Official bindings |
| --- | --- | --- | --- |
| [ONNX Runtime][ort] | CPU everywhere; NVIDIA, Intel, Qualcomm, AMD, and others through [execution providers][ep], falling back to CPU | ONNX, exported directly from [PyTorch][torch-onnx]. [Windows ML][winml] ships the same API | C, C++, Python, C#, Java, JavaScript |
| [NCNN][ncnn] | ARM and x86 CPU; Vulkan GPU | Own format via pnnx from PyTorch or ONNX; [pnnx][p-pnnx] builds exist for all three platforms | C++, C, Python |
| [LiteRT][lite] (formerly TensorFlow Lite) | CPU (XNNPACK); GPU; NPUs from Qualcomm, MediaTek, Intel, and others | `.tflite`; the PyTorch converter [litert-torch][ltorch] lists Linux as its host OS | C++, Python, Kotlin, Swift, JavaScript |
| [OpenVINO][ov] | x86 and ARM CPU; Intel GPU and NPU ([requirements][ovreq]) | Reads ONNX and other formats, or its own IR | C++, [C, Python, Node.js][ovb] |
| [ExecuTorch][et] | CPU (XNNPACK); several GPU and NPU backends | `.pte` from PyTorch, specific to a backend; [minimum guarantee][etc] covers one following release | C++, Python, Java/Kotlin, Swift, JavaScript |
| [TensorRT][trt] | NVIDIA GPUs on [x86 Linux, Windows, Jetson][trtsm] | Engine built from ONNX, by default tied to one GPU type and TensorRT version ([compatibility][trte]) | C++, Python |
| [HailoRT][hailo] | Hailo-8/8L/10H, used on Raspberry Pi AI HATs; Linux and Windows hosts | INT8 HEF per chip; compiler runs only on x86-64 Linux with Python 3.10–3.12 ([details][u-hailo]) | C, C++, Python, GStreamer |
| [RKNN][rknn] | Rockchip NPUs such as RK3588 | `.rknn` per chip, FP16 or INT8; [toolkit][p-rknn] for Linux, Python up to 3.12 | C/C++, Python |

Other notes:

- The `executorch` 1.7.0 Python package [requires `torch`][p-et]. Using ExecuTorch in Python on the device therefore conflicts with the rule against training libraries unless that dependency is avoided. The README presents the Python runtime mainly for testing and the [C++ API][et] for deployment.
- ONNX Runtime's [DirectML provider][dml] is in maintenance; new Windows work goes to Windows ML.
- Google Coral's [PyCoral][coral] and [libedgetpu][edgetpu] repositories are archived. At 640 px, 264 of YOLO26n's 397 operations [fall back to the CPU][u-coral].
- DEEPX, Axelera, D-Robotics RDK, and others follow the same pattern of vendor compilers and [mostly INT8-only export][u-export].

### Published benchmarks

YOLO26n at 640 px on a Raspberry Pi 5 CPU, inference only; the reproduction steps use the small COCO128 set ([Ultralytics 8.4.239][u-pi]):

| Runtime and precision | ms per image | mAP50-95 |
| --- | --- | --- |
| PyTorch FP32 | 358 | 0.481 |
| NCNN FP32 | 143 | 0.481 |
| ExecuTorch FP32 | 126 | 0.481 |
| ONNX Runtime FP32 | 123 | 0.481 |
| LiteRT FP32 | 117 | 0.481 |
| OpenVINO FP32 | 93 | 0.481 |
| NCNN FP16 (default on Pi 5) | 65 | 0.479 |
| ExecuTorch FP16 | 65 | 0.480 |
| LiteRT INT8 | 56 | 0.462 |

Among these runtimes, the precision setting moves latency more than the choice of runtime at FP32. The same page cites Arm's model-specific runtime at 37 ms. A 2023 study found [OpenVINO fastest on Intel CPUs and TFLite fastest on a Raspberry Pi 4][q2023].

Accelerators, YOLO26n, inference only:

| Device | Runtime | Result | Source |
| --- | --- | --- | --- |
| Jetson Orin Nano Super | ONNX Runtime CUDA / TensorRT FP16 | 12.6 ms / 3.8 ms, same mAP | [Ultralytics][u-jetson] |
| Raspberry Pi 5 + Hailo-8 | HailoRT INT8 | 21.7 ms, mAP 0.477 → 0.455 | [Ultralytics][u-hailo] |
| Hailo-8L in an x86 host | HailoRT INT8 | 111 FPS, mAP 40.0 → 38.4 | [Hailo Model Zoo][hzoo] |
| RK3588 (Rock 5B) | RKNN FP16 / INT8 | 58.5 ms / 41.2 ms | [Ultralytics][u-rknn] |
| RK3588, one NPU core | RKNN INT8 | 55 FPS | [RKNN Model Zoo][rzoo] |

Vendor and third-party figures for the same chip differ widely. Building one TensorRT engine on the Jetson took 4–12 minutes.

Small classifiers are much cheaper. NCNN reports MobileNetV2 at [10.5 ms on a Pi 5 and 62 ms on a Pi 4][ncnnb] (four threads). The RK3588 NPU reports [459 FPS][rzoo].

INT8 costs accuracy unevenly. In Hailo's emulator, YOLO26n kept 91.7% of its mAP and YOLOv8n 98.1%. On a Hailo-8L, YOLO26 scores [dropped about 0.05][u-hailo], so thresholds tuned in PyTorch behaved differently. [ONNX Runtime][ortq] points to quantization-aware training when post-training quantization misses the target.

### Languages

**Latency.** The model runs in native code whichever language calls it. One study of a text model ran the same ONNX Runtime session from Python and C++ and measured [349 ms against 336 ms][lang], within noise; its C++ preprocessing step was 3.8 times faster but negligible overall. In a Rust YOLO pipeline on an NVIDIA DGX Spark, preprocessing was [0.53 of 30.4 ms on CPU and 0.56 of 1.73 ms with TensorRT FP16][dgx]. Language overhead matters most when inference is very fast or when much custom image processing surrounds it. ONNX Runtime [releases Python's global interpreter lock][ortgil] during inference, while pure Python code runs on [one thread at a time][gil].

| Language | Runtime access | Reliability | Packaging | Camera access | Shared preprocessing |
| --- | --- | --- | --- | --- | --- |
| Python | Every runtime above | Memory managed; optional [static typing][mypy] | Prebuilt wheels; [uv][uv] can install interpreters; [PyInstaller][pyi] bundles per OS | [Picamera2][picam], OpenCV, GStreamer | Same code as Python training |
| C++ | Every runtime above | Manual memory management; about [70% of Chromium's serious security bugs][mem] are memory-safety bugs | Native binary; per-platform toolchains such as [GCC and MSVC][ovreq] | [libcamera][lcam] directly, [rpicam-apps][rpicam] stages, OpenCV, GStreamer | Reimplement, or call from Python via [pybind11][pyb] |
| Rust | Community [`ort`][ortrs] (2.0 release candidate), Intel's [`openvino-rs`][ovrs], pure-Rust [tract][tract]; no official Hailo or RKNN binding | Compiler rejects many [low-level and concurrency bugs][rust]; calls into C are [`unsafe`][unsafe] | Native binary; `ort` [supplies ONNX Runtime builds][ortlink] | Experimental [libcamera-rs][lcrs], [opencv-rust][ocvrs] (needs system OpenCV), GStreamer | Reimplement, call via [PyO3][pyo3], or train in Rust with [Burn][burn] |
| C# | ONNX Runtime | [Strongly typed, garbage collected][cs] | [Native AOT][aot] gives a self-contained binary, with limits on dynamic loading | [OpenCvSharp][ocvcs]; GStreamer .NET bindings [in development][gstb] | Reimplement |
| Go | Community [`onnxruntime_go`][goort] | [Statically typed, garbage collected][go] | Native binary; [cgo][cgo] is off by default when cross-compiling | [GoCV][gocv], GStreamer | Reimplement |

**Camera access.** [OpenCV][vio] covers V4L2 on Linux and DirectShow and Media Foundation on Windows. [GStreamer][gst] runs on both and has a [libcamera plugin][lcgs]. Raspberry Pi camera modules use libcamera, which targets Linux-based systems. Picamera2 is supported only on Raspberry Pi OS and its maintainers recommend installing it with `apt` to match the system libcamera.

**Shared preprocessing.** Resize and JPEG implementations differ across libraries enough to [change network features][resize]. Even torchvision's two backends give only ["very close"][tv] results. Options for keeping one implementation:

1. One language for training and inference.
2. A native core called from Python training through pybind11 or PyO3, packaged as wheels with [maturin][maturin].
3. Fixed steps inside the model: ONNX [`Resize`][onnxresize], OpenVINO's [preprocessing API][ovpre], or [normalization compiled into a HEF][u-hailo]. Conditional steps such as cropping detected dice stay in application code.

### Mixed-language designs

- **Python with native libraries.** The default shape of Python inference. One codebase; custom loops in pure Python stay interpreted and bound by the global interpreter lock.
- **Native core, Python training.** The same core serves both. Adds a second toolchain and per-platform wheel builds.
- **Python training, separate native inference.** [Ultralytics' Rust library][uinf] reimplements its Python pipeline this way and needs no Python at runtime. Parity has to be tested.
- **Separate processes per language.** Isolates faults, but conflicts with the one-process fast path if the boundary crosses it.

## Implications for the decisions

- **Platform scope ([#9][i9]).** If Windows must run the full pipeline, a general-purpose runtime is needed somewhere. If training happens on Windows, the Hailo, RKNN, and litert-torch converters still expect a Linux host.
- **Vision approach ([#13][i13]).** A few small classifiers per die may fit on a Pi CPU in any runtime. A full-frame detector at 640 px costs 55–140 ms there, which makes runtime choice or an accelerator more significant. Heavy classical processing, like the [prototype's][dev] segmentation of a 2592×1944 frame, increases the weight of language choice.
- **Accelerators.** Supporting one implies a second backend and per-chip artifacts. ONNX feeds [TensorRT][trtov], [Hailo][u-hailo], [RKNN][rzoo], [OpenVINO][ov], and [NCNN][ncnn], so it can serve as the interchange format even when another runtime executes the model.
- **Evaluation.** Because INT8 shifts scores, accuracy and confidence thresholds measured on the float model may not transfer. Evaluating each compiled artifact addresses this, and for Hailo that means using the device or the compiler's emulator.
- **Model bundles.** Compiled artifacts carry compatibility constraints (chip, runtime version, input size). ExecuTorch's short minimum compatibility guarantee couples model and software updates.
- **Fault isolation.** A native crash, or a [sticky CUDA error][trt] that only a process restart clears, takes down a single-process design in any language.
- **Training language.** Every converter surveyed starts from Python. Training in Rust avoids a second language but leaves that ecosystem.

## Remaining unknowns

- End-to-end latency of the chosen dice pipeline on candidate boards, including capture and preprocessing.
- Whether INT8 or FP16 preserves the aspired 99.9% accuracy and 0.01% error limits on dice.
- How runtimes rank on the chosen architecture; the benchmarks are dominated by one detector family.
- No controlled Python-versus-native benchmark of a full vision pipeline on a Raspberry Pi was found.
- Whether the `executorch` Python runtime works without installing `torch`.
- Maturity of any community Rust, C#, and Go bindings for Hailo and RKNN.

[p-ort]: https://pypi.org/project/onnxruntime/1.32.0/#files
[p-ncnn]: https://pypi.org/project/ncnn/1.0.20261020/#files
[p-lite]: https://pypi.org/project/ai-edge-litert/2.5.0/#files
[p-ov]: https://pypi.org/project/openvino/2026.5.1/#files
[p-et]: https://pypi.org/project/executorch/1.7.0/
[p-pnnx]: https://pypi.org/project/pnnx/20261020/#files
[p-rknn]: https://pypi.org/project/rknn-toolkit2/2.5.0/#files
[ort]: https://onnxruntime.ai/docs/
[ep]: https://onnxruntime.ai/docs/execution-providers/
[torch-onnx]: https://docs.pytorch.org/docs/stable/onnx.html
[winml]: https://learn.microsoft.com/en-us/windows/ai/new-windows-ml/overview
[dml]: https://onnxruntime.ai/docs/execution-providers/DirectML-ExecutionProvider.html
[ortq]: https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html
[ortgil]: https://github.com/microsoft/onnxruntime/blob/main/onnxruntime/python/onnxruntime_pybind_state.cc
[ncnn]: https://github.com/Tencent/ncnn
[ncnnb]: https://github.com/Tencent/ncnn/blob/master/benchmark/README.md
[lite]: https://ai.google.dev/edge/litert/overview
[ltorch]: https://github.com/google-ai-edge/litert-torch
[ov]: https://github.com/openvinotoolkit/openvino
[ovreq]: https://docs.openvino.ai/2026/about-openvino/release-notes-openvino/system-requirements.html
[ovb]: https://github.com/openvinotoolkit/openvino/tree/master/src/bindings
[ovpre]: https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing.html
[et]: https://github.com/pytorch/executorch
[etc]: https://github.com/pytorch/executorch/blob/main/runtime/COMPATIBILITY.md
[trt]: https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/how-trt-works.html
[trtov]: https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/architecture-overview.html
[trtsm]: https://docs.nvidia.com/deeplearning/tensorrt/latest/getting-started/support-matrix.html
[trte]: https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html
[hailo]: https://github.com/hailo-ai/hailort
[hzoo]: https://github.com/hailo-ai/hailo_model_zoo/blob/master/docs/public_models/HAILO8L/HAILO8L_object_detection.rst
[rknn]: https://github.com/airockchip/rknn-toolkit2
[rzoo]: https://github.com/airockchip/rknn_model_zoo
[coral]: https://github.com/google-coral/pycoral
[edgetpu]: https://github.com/google-coral/libedgetpu
[u-pi]: https://docs.ultralytics.com/guides/raspberry-pi/
[u-jetson]: https://docs.ultralytics.com/guides/nvidia-jetson/
[u-hailo]: https://docs.ultralytics.com/integrations/hailo/
[u-rknn]: https://docs.ultralytics.com/integrations/rockchip-rknn/
[u-coral]: https://docs.ultralytics.com/integrations/edge-tpu/
[u-export]: https://docs.ultralytics.com/modes/export/
[q2023]: https://arxiv.org/abs/2303.05016
[lang]: https://arxiv.org/abs/2607.19712
[dgx]: https://github.com/ultralytics/inference/blob/main/docs/DGX.md
[uinf]: https://github.com/ultralytics/inference
[gil]: https://docs.python.org/3/glossary.html#term-global-interpreter-lock
[mypy]: https://mypy.readthedocs.io/en/stable/
[uv]: https://docs.astral.sh/uv/concepts/python-versions/
[pyi]: https://pyinstaller.org/en/stable/
[picam]: https://github.com/raspberrypi/picamera2
[mem]: https://www.chromium.org/Home/chromium-security/memory-safety/
[lcam]: https://github.com/libcamera-org/libcamera/tree/master/src
[lcgs]: https://libcamera.org/getting-started.html
[rpicam]: https://github.com/raspberrypi/rpicam-apps/tree/main/post_processing_stages
[pyb]: https://github.com/pybind/pybind11
[ortrs]: https://github.com/pykeio/ort
[ortlink]: https://ort.pyke.io/setup/linking
[ovrs]: https://github.com/intel/openvino-rs
[tract]: https://github.com/sonos/tract
[rust]: https://doc.rust-lang.org/book/ch00-00-introduction.html
[unsafe]: https://doc.rust-lang.org/nomicon/what-unsafe-does.html
[lcrs]: https://github.com/lit-robotics/libcamera-rs
[ocvrs]: https://github.com/twistedfall/opencv-rust
[pyo3]: https://github.com/PyO3/pyo3
[maturin]: https://github.com/PyO3/maturin
[burn]: https://github.com/tracel-ai/burn
[cs]: https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/overview
[aot]: https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/
[ocvcs]: https://github.com/shimat/opencvsharp
[gstb]: https://gstreamer.freedesktop.org/bindings/
[gst]: https://gstreamer.freedesktop.org/features/
[goort]: https://github.com/yalue/onnxruntime_go
[go]: https://go.dev/doc/faq
[cgo]: https://pkg.go.dev/cmd/cgo
[gocv]: https://github.com/hybridgroup/gocv
[vio]: https://github.com/opencv/opencv/blob/4.x/modules/videoio/include/opencv2/videoio.hpp
[resize]: https://arxiv.org/abs/2104.11222
[tv]: https://docs.pytorch.org/vision/stable/transforms.html
[onnxresize]: https://onnx.ai/onnx/operators/onnx__Resize.html
[dev]: https://github.com/burksbuilds/dicetower-dev/blob/main/dice_vision_ml/docs/architecture.md
[i9]: https://github.com/burksbuilds/dicetower-core/issues/9
[i13]: https://github.com/burksbuilds/dicetower-core/issues/13
