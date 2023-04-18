Pytorch (inc. CUDA)

https://runebook.dev/ko/docs/pytorch/ (good)

https://lightning.ai/docs/pytorch/stable/notebooks/course_UvA-DL/01-introduction-to-pytorch.html (good)

https://greeksharifa.github.io/pytorch/2018/11/10/pytorch-usage-03-How-to-Use-PyTorch/ [간단 설명]

https://pytorch.org/tutorials/

https://076923.github.io/posts/Python-pytorch-1/

https://wikidocs.net/52846 (Pytorch로 시작하는 딥러닝 입문)

https://gaussian37.github.io/dl-pytorch-snippets/ (pytorch 기본 문법 및 코드, 팁 snippet)

https://wikidocs.net/52846

https://wikidocs.net/book/2788

https://sensibilityit.tistory.com/511 (Pytorch 코드 작성 팁)

https://sensibilityit.tistory.com/512?category=731657 (Pytorch에서 Tensorboad 활용 팁)

https://guru.tistory.com/70 (conv2d 설명)

https://gaussian37.github.io/dl-pytorch-conv2d/ (conv2d 설명)

https://wegonnamakeit.tistory.com/48 (conv2d 설명)

input shape (N,C,H,W) = (Batch_size, channel, height, width)

conv2d(in_ch, out_ch, kernel size, stride, padding) 

https://076923.github.io/posts/Python-pytorch-10/

https://justkode.kr/deep-learning/pytorch-save (저장/불러오기)



Torchscript Jit https://happy-jihye.github.io/dl/torch-2/

Module

https://velog.io/@leaps/Pytorch-1.-Config-module-%EB%A7%8C%EB%93%A4%EA%B8%B0

[Training]

[Normalization] BatchNorm

https://wegonnamakeit.tistory.com/47

https://deep-learning-study.tistory.com/647

https://arxiv.org/pdf/2105.07576.pdf

CBN (GN, BN 비교) https://deep-learning-study.tistory.com/635

https://arxiv.org/pdf/2002.05712.pdf

BN은 ICS 문제를 해결한 것이 아니고 Optimization Landscape를 smooth 하게 만들기 때문에 좋은 성능을 냄 https://arxiv.org/abs/1805.11604

[TorchVision]

https://github.com/pytorch/vision

https://github.com/pytorch/vision/blob/main/torchvision

[Pytorch Hub]

https://pytorch.kr/hub/

https://pytorch.org/docs/stable/hub.html

[Pytorch - Pretrained 보기]

https://deep-learning-study.tistory.com/476

Pytorch Visualization

https://bo-10000.tistory.com/114

https://gaussian37.github.io/dl-pytorch-observe/

https://underflow101.tistory.com/38?category=826164

[Parallel processing] 

https://tutorials.pytorch.kr/intermediate/dist_tuto.html

https://hongl.tistory.com/291

[ONNX]

https://tutorials.pytorch.kr/advanced/super_resolution_with_onnxruntime.html

https://pytorch.org/docs/stable/onnx.html#avoiding-pitfalls

onnx-simplifier ONNX simplifier https://github.com/daquexian/onnx-simplifier

onnx-simplifier https://velog.io/@eric9687/Onnx-simplifier-feat.-Netron

clip onnx https://github.com/Lednik7/CLIP-ONNX

torch.fx https://pytorch.org/docs/stable/fx.html

Onnx2pytorch https://velog.io/@eric9687/onnx2torch%EC%99%80-onnx-modifier

Onnx2pytorch https://github.com/ENOT-AutoDL/onnx2torch

onnxmodifier https://github.com/ZhangGe6/onnx-modifier

[ONNX] - Quantization

https://velog.io/@jooh95/%EB%94%A5%EB%9F%AC%EB%8B%9D-Quantization%EC%96%91%EC%9E%90%ED%99%94-%EC%A0%95%EB%A6%AC (good)

https://fs-eire.github.io/onnxruntime/docs/performance/quantization.html

Practical Quantization in PyTorch https://pytorch.org/blog/quantization-in-practice/

https://velog.io/@woojinn8/LightWeight-Deep-Learning-2.-Quantization

https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html#quantization-overview

https://github.com/microsoft/onnxruntime-inference-examples/tree/main/quantization

https://medium.com/@sanjanasrinivas73/post-training-static-quantization-pytorch-37dd187ba105

Quantization Algorithms https://intellabs.github.io/distiller/algo_quantization.html

[Training] 

[Tips] 

torchvision.models.__dict__[OO] 예시 <= Deeplabv3+ 코드 modeling에서 활용됨 

https://www.programcreek.com/python/example/108012/torchvision.models.__dict__

함수에서 __dict__

https://kukuta.tistory.com/321

파라미터 언패킹 (cf. dict는 **를 앞에 붙여 keyword argument 형태로 전달)

https://kukuta.tistory.com/317

nn.sequence vs ModuleList https://michigusa-nlp.tistory.com/26

torch.nn.Module.parameters() https://easy-going-programming.tistory.com/11

partial https://tempdev.tistory.com/36

이미지 처리 비교 cv https://csm-kr.tistory.com/m/36

[모델 수정] 

model 에 접근하기, 특정 layer 변경 (namedchildren) https://mvje.tistory.com/41

[Misc.]



[Training]

https://losskatsu.github.io/machine-learning/epoch-batch/#

IOU, GIOU LOSS https://silhyeonha-git.tistory.com/3
================================================

NVIDIA

PyTorch Release 22.08

https://docs.nvidia.com/deeplearning/frameworks/pytorch-release-notes/rel_22-08.html#rel_22-08

NVIDIA Docker

https://catalog.ngc.nvidia.com/orgs/nvidia/containers/pytorch

GEMM

https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html

Multi-GPU  Distributed package

https://csm-kr.tistory.com/m/47

https://huggingface.co/docs/transformers/perf_train_gpu_many

================================================

docker 
docker-pytorch 설치 
https://better-tomorrow.tistory.com/entry/Docker%EC%97%90%EC%84%9C-Pytorch-%EC%84%A4%EC%B9%98?category=459863


<Reference Tutorial>
https://github.com/sgrvinod/a-PyTorch-Tutorial-to-Object-Detection