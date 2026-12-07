---
title: "같은 GPU에서 kernel만 바꿨는데, 왜 local size 256이 거절될까"
date: 2026-12-07
slug: "opencl-kernel-work-group-limit-is-not-flush"
draft: false
type: "wrong-note"
series: "opencl-driver-internals"
tags: ["opencl", "angle", "vulkan", "work-group", "validation", "driver-dev"]
difficulty: "advanced"
animation: true
---

트럭이 출발하지 않을 때는 출발 지시가 필요하다. 하지만 **실을 수 없는 짐을 올렸다면 출발 지시를 반복해도 해결되지 않는다.** GPU에서도 이 두 종류의 문제가 섞이기 쉽다.

이번 주 복습의 출발점은 이 상황이었다.

- 같은 OpenCL device의 최대 work-group 크기는 1024다.
- kernel A는 global size 4096, local size 256으로 성공했다.
- kernel B로 바꾸자 같은 크기로 enqueue할 때 work-group 크기 오류가 났다.
- 고정 required work-group shape는 없고, 차원별 device 한도도 만족한다.

이때 먼저 볼 것은 `clFlush`가 아니라 **그 device에서 B의 `CL_KERNEL_WORK_GROUP_SIZE`**다. 이 글은 잘못 고른 해결책을 “왜 그럴 수 있지?”라는 조사 순서로 바꾸는 오답노트다. 선택만으로 당시 생각 전체를 단정하지는 않는다.

## 먼저 확정된 코드 사실

2026-12-07에 확인한 공개 원문이다. 움직이는 `main` 대신 revision을 고정한다.

1. **kernel별 상한은 device 상한과 같은 질문이 아니다.** OpenCL 사양의 `api/opencl_runtime_layer.asciidoc`는 `CL_KERNEL_WORK_GROUP_SIZE`를 특정 kernel·device 조합에서 사용할 수 있는 최대 work-group 크기로 정의한다. 구현은 register 사용 등 kernel의 자원 요구를 이용하며, 값은 kernel마다 달라질 수 있고 device 최대치 이하다. [사양 L11501–11516](https://github.com/KhronosGroup/OpenCL-Docs/blob/d2a301eb723d209bb25e5a0edf2842cb512a9ef4/api/opencl_runtime_layer.asciidoc#L11501-L11516)
2. **명시적 local size의 곱과 각 축은 별도 검사 대상이다.** 전체 work-item 수는 kernel 상한 이하, 각 축은 해당 device의 축별 한도 이하여야 한다. kernel 상한 초과는 `CL_INVALID_WORK_GROUP_SIZE` 조건 중 하나다. required shape 불일치도 같은 오류의 다른 조건이다. [사양 L12041–12053](https://github.com/KhronosGroup/OpenCL-Docs/blob/d2a301eb723d209bb25e5a0edf2842cb512a9ef4/api/opencl_runtime_layer.asciidoc#L12041-L12053), [L12160–12169](https://github.com/KhronosGroup/OpenCL-Docs/blob/d2a301eb723d209bb25e5a0edf2842cb512a9ef4/api/opencl_runtime_layer.asciidoc#L12160-L12169)
3. **`clFlush`는 완료 대기가 아니라 제출 진행의 계약이다.** 사양은 queued command가 결국 해당 device에 제출되는 것을 보장하지만, 반환 시 완료를 보장하지 않는다. [사양 L14608–14612](https://github.com/KhronosGroup/OpenCL-Docs/blob/d2a301eb723d209bb25e5a0edf2842cb512a9ef4/api/opencl_runtime_layer.asciidoc#L14608-L14612)
4. **ANGLE의 크기 검증은 kernel 정보 필드를 읽는다.** `src/libANGLE/validationCL.cpp`는 명시적 local size의 축별 한도를 검사하고 곱을 구한 뒤, `krnl.getInfo().workGroups[queue.getDeviceIndex()].workGroupSize`보다 크면 `CL_INVALID_WORK_GROUP_SIZE`를 반환한다. [ANGLE L2687–2712](https://github.com/google/angle/blob/de0b72d981ec96f64e5c0d44107a407cb220e18a/src/libANGLE/validationCL.cpp#L2687-L2712)
5. **하지만 그 정보의 생성까지 읽어야 한다.** 같은 revision의 Vulkan backend `CLKernelVk::createInfo`는 TODO 아래에서 `workGroup.workGroupSize = deviceVk->getCaps().maxWorkGroupSize`로 채운다. required shape는 별도로 reflection의 `kernelCompileWorkgroupSize`에서 가져온다. 이 코드 구간에서 kernel별 register 요구를 계산해 상한을 줄이는 로직은 확인되지 않는다. [ANGLE `CLKernelVk.cpp` L335–377](https://github.com/google/angle/blob/de0b72d981ec96f64e5c0d44107a407cb220e18a/src/libANGLE/renderer/vulkan/CLKernelVk.cpp#L335-L377)

여기까지가 코드/스펙에서 직접 확인한 부분이다. 아래부터는 해석이다.

## 처음 모델 → 충돌한 사실 → 수정된 모델

- **검토할 처음 모델:** “device 한도 안이고 A도 성공했으니, B의 크기도 유효하다. 남은 문제는 앞 작업의 제출일 것이다.” 이것은 잘못된 선택을 설명할 수 있는 모델이지, 답변자의 실제 이유를 확인한 인용이 아니다.
- **충돌한 사실:** kernel별 최대치는 다를 수 있다. 제출을 진행시키는 동작은 이 크기 계약을 바꾸지 않는다.
- **수정된 모델:** “B의 실행 크기가 적격한지 먼저 확인한다. 적격한 명령이 진행하지 않는 문제는 별도로 조사한다.”

트럭 비유에서 **적재 규칙은 launch 크기 계약**, **출발 지시는 제출 진행**에 대응한다. 다만 GPU에는 고정된 물리적 트럭 정원 하나만 있는 것이 아니다. kernel의 자원 요구와 구현이 보고한 한도가 개입한다. 비유는 두 질문을 나누는 데까지만 쓴다.

## 세 숫자: device 최대, kernel 최대, preferred multiple

사양의 짧은 문장이 핵심이다.

> “this value may vary from one kernel to another”
>
> 이 값은 kernel마다 달라질 수 있다.

이것은 “B는 반드시 A보다 작다”는 말이 아니다. **A의 성공으로 B의 상한을 증명할 수 없다는 말**이다.

| 조회값 | 단위와 질문 | 말해 주지 않는 것 |
|---|---|---|
| `CL_DEVICE_MAX_WORK_GROUP_SIZE` | work-group당 work-item 수의 device 한도 | 모든 kernel이 그 크기를 쓸 수 있다는 보장 |
| `CL_KERNEL_WORK_GROUP_SIZE` | 특정 kernel·device의 최대 work-item 수 | 가장 빠른 크기, 정확한 자원 병목 |
| `CL_KERNEL_COMPILE_WORK_GROUP_SIZE` | source/IL이 요구한 크기 `(x,y,z)`; 없으면 `(0,0,0)` | 곱만 같으면 다른 모양도 된다는 허가 |
| `CL_KERNEL_PREFERRED_WORK_GROUP_SIZE_MULTIPLE` | launch 크기에 대한 성능 힌트인 배수 | 위의 적격성 조건을 대신하는 합격증 |

마지막 두 행의 정의도 [같은 사양 L11517–11549](https://github.com/KhronosGroup/OpenCL-Docs/blob/d2a301eb723d209bb25e5a0edf2842cb512a9ef4/api/opencl_runtime_layer.asciidoc#L11517-L11549)에서 확인할 수 있다. preferred multiple을 지켰다는 이유로 kernel 최대치·축별 한도·required shape 검사를 생략하면 안 된다.

예를 들어 다음은 **설명용 가정**이다. 실제 기기의 측정값이 아니다.

```text
device max = 1024
kernel A max = 512
kernel B max = 128
requested local size = 256
```

A는 kernel 상한 검사를 통과하지만 B는 통과하지 못한다. global size를 4096에서 8192로 늘려도 한 work-group의 256은 그대로다. `clFlush`를 추가해도 B의 128이라는 상한을 256으로 바꾸지 않는다.

반대로 B의 조회값이 512라면? **그 한 가지 검사로는 원인이 설명되지 않는다.** required shape, 각 축, uniform 조건 등 실제 오류 조건과 구현 경로를 더 읽어야 한다. “조회하면 항상 원인이 바로 나온다”도 잘못된 일반화다.

## 그림: 팀 크기와 팀 수는 다른 축이다

아래는 기존 GWS/LWS 애니메이션이다. 이 그림은 **허용되는 크기를 이미 골랐다는 전제**에서, 정확히 나누어떨어지는 uniform 예시를 보여 준다. kernel별 상한 계산기는 아니다.

{{< gws_lws_dispatch_anim >}}

움직임 없이 읽으면: GWS `(64,64)`를 LWS `(8,8)`로 나누면 work-group은 `(8,8)`, 총 64개다. 한 그룹은 work-item 64개이고 전체는 4096개다. downstream에서는 shader의 local size와 dispatch의 group count를 구분한다. 그림의 PM4 부분은 개념도이며 target별 command trace를 대신하지 않는다.

**GWS 증가가 바꾸는 것은 주로 그룹 수이고, 지금 오류가 묻는 것은 그룹 하나의 크기다.** 더 많은 작은 팀과 너무 큰 팀 하나는 같은 문제가 아니다. non-uniform tail이나 required shape가 있는 경우까지 이 나눗셈 예시로 일반화하지 않는다.

## 먼저 조회하고, 반환 코드를 버리지 않는다

다음 코드는 크기 조회 부분만 뗀 조각이다. `kernelB`와 `device`는 유효하고, queue가 바로 그 device를 대상으로 한다고 가정한다.

```c
size_t kernelMax = 0;
cl_int err = clGetKernelWorkGroupInfo(
    kernelB, device, CL_KERNEL_WORK_GROUP_SIZE,
    sizeof(kernelMax), &kernelMax, NULL);
if (err != CL_SUCCESS) {
    return err;
}
```

로그에는 최소한 **kernel 식별자, program/build 식별자, queue의 device, GWS, 명시한 LWS, kernelMax, enqueue의 정확한 반환 코드**를 같은 요청으로 묶는다. `kernelMax`만 단독 출력하면 오래된 A의 값인지 B의 값인지 다시 헷갈린다.

진단 순서는 다음처럼 잡는다.

1. enqueue의 오류가 정말 `CL_INVALID_WORK_GROUP_SIZE`인지 확인한다. 일반적인 “launch 실패” 문자열만으로 분류하지 않는다.
2. B와 queue의 device 조합으로 상한을 조회하고, 명시적 LWS의 곱과 비교한다.
3. required shape와 축별 한도, 해당 빌드의 uniform/non-uniform 조건도 확인한다. 상한 이하는 필요조건이지 전체 성공 보장이 아니다.
4. 적격한 명령을 enqueue한 뒤 진행이 안 되는 문제라면 그때 제출·wait-list·완료 대기를 조사한다.

명령이 크기 검증에서 거절됐다면 그 실패한 enqueue를 `clFlush`로 나중에 실행시키는 것은 아니다. 다른 유효한 queued command가 진행되는 일과 구분해야 한다. 한편 자원 확보 실패 같은 다른 오류라면 별도 진단이 필요하다. 이 글은 `clFlush`가 모든 launch 실패와 무관하다고 확대하지 않는다.

## ANGLE에서 더 깊게: 검증기의 입력도 증거다

이번 소스 읽기에서 가장 중요한 함정은 여기다.

```text
검증기: requested count > kernel info.workGroupSize ?
정보 생성: Vulkan backend가 device caps 최대치를 대입 (TODO)
```

검증기 변수명이 kernel별이라고 해서 **그 값이 kernel별 backend 자원 분석으로 계산됐다는 뜻은 아니다.** 위의 고정 revision에서는 Vulkan backend의 대입을 직접 확인했다. 이 둘을 함께 읽어야 “검증 코드는 있는데 왜 kernel A/B 값이 같지?”라는 질문을 다룰 수 있다.

다만 값이 같다는 것만으로 bug는 아니다. 사양도 kernel별 값이 반드시 달라야 한다고 요구하지 않는다. 여기서 내릴 수 있는 결론은 제한적이다.

- **확인:** 이 revision의 해당 정보 생성 구간은 device 최대치를 대입한다.
- **미확인:** 재희님의 Android 빌드가 이 revision인지, 별도 패치가 있는지, 실제 A/B의 조회값과 실패 위치가 어디인지.
- **따라서 금지할 결론:** “B 실패는 VGPR 부족이다”, “ANGLE은 항상 kernel별 상한을 정확히 계산한다”, “이 TODO 때문에 지금 오류가 났다.”

OpenCL → ANGLE → clspv/SPIR-V → Vulkan → AMDGPU/PM4 경로를 조사할 때도 순서는 유지된다. 먼저 **어느 층에서 거절됐는가**를 고정한다. frontend 검증에서 반환됐다면, 그 요청의 PM4 dispatch를 먼저 찾는 것은 출발점을 건너뛴 것이다. backend까지 도달했다면 그 빌드의 reflection·pipeline·driver 기록을 이어서 확보한다. 이 글에서는 실제 clspv 산출물, Vulkan pipeline 실패, AMDGPU command trace를 수집하지 않았으므로 특정 packet이나 자원 수치를 원인으로 제시하지 않는다.

## 상한과 occupancy도 섞지 않는다

사양은 register 사용 등을 kernel 최대치 산정의 재료로 언급한다. 하지만 공개 조회값 하나가 “VGPR 때문에 제한됐다”는 진단까지 제공하는 것은 아니다.

또한 아래 질문은 다르다.

- **적격성:** 이 kernel에 local size 256을 요청할 수 있는가?
- **residency/occupancy:** 허용된 그룹이 실행할 때 몇 그룹·몇 wave가 동시에 상주할 수 있는가?
- **성능:** 그 구성이 이 workload에서 빠른가?

최대치에 가깝게 키운다고 가장 빠른 것도 아니고, 권장 배수로 맞춘다고 모든 자원 문제가 사라지는 것도 아니다. 정확한 VGPR·LDS 병목은 target과 backend 결과를 더 확인해야 한다.

오늘 고칠 모델은 한 문장이다.

> **kernel을 바꿨다면 launch 크기의 적격성을 다시 확인한다. `clFlush`는 제출 진행의 도구이지, 크기 계약을 고치는 도구가 아니다.**

---

## 관련 글

- [8×8과 16×4는 둘 다 64인데, 드라이버는 왜 거절할까]({{< relref "2026-11-02-wrong-note-opencl-required-work-group-shape.md" >}})
- [LDS를 줄였는데 왜 occupancy가 그대로일까]({{< relref "2026-10-02-opencl-occupancy-minimum-resource-limits.md" >}})

## 관련 용어

- [[work-group]], [[work-item]], [[NDRange]], [[occupancy]], [[clspv]], [[command-queue]]
