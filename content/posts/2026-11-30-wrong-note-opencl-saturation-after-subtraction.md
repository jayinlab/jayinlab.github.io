---
title: "같은 uchar 출력인데 왜 200이 155가 될까: 포화는 계산 순서를 바꾼다"
date: 2026-11-30
slug: "opencl-saturate-after-subtraction-not-before"
draft: false
type: "wrong-note"
series: "opencl-driver-internals"
tags: ["opencl", "clspv", "spirv", "compiler", "integer-conversion", "saturation"]
difficulty: "intermediate"
layer: "CL"
---

255까지만 표시되는 저울 두 개로 물건의 무게 차를 재면 어떨까. 실제 무게가 300과 100인데, 저울 표시부터 빼면 `255 - 100 = 155`다. 실제 차 `200`과 다르다. 저울이 고장 난 게 아니라 **차를 구하기 전에 정보가 잘렸다.**

OpenCL C에서도 같은 일이 생긴다. `convert_uchar_sat`는 안전한 변환이지만, 그 변환을 넣은 위치까지 안전하게 만들어 주지는 않는다.

이 글에서 고칠 모델은 다음과 같다.

> 잘못된 모델: 출력이 uchar니까 입력도 먼저 uchar 범위로 맞춰 두면 된다.
>
> 충돌하는 사실: 300과 100을 먼저 포화하면 차가 155지만, 원래 차는 200이다.
>
> 수정할 모델: 출력 범위의 제약과 중간 계산 범위를 분리한다. 원래 입력의 차를 보존한 뒤 최종 출력에서 포화한다.

범위를 고정하자. 입력 `a`, `b`는 각각 **0~1000인 scalar int**, 출력은 `uchar`다. 원하는 함수는 `clamp(a - b, 0, 255)`다. 차의 범위는 -1000~1000이므로 int subtraction 자체는 overflow하지 않는다. 이미지 처리의 밝기 차를 예로 들지만, 코드는 image object가 아니라 buffer를 사용한다. image format 변환 규칙은 여기 섞지 않는다.

## 먼저 확정된 코드 사실

다음은 2026-11-30에 읽은 공개 스펙과 소스다. 링크는 움직이는 main 대신 확인한 revision에 고정했다.

1. **uchar는 unsigned 8-bit integer다.** 따라서 표현 범위는 0~255다. OpenCL C는 C99 기반 언어이며 수정·제한 사항을 별도로 정의한다.
   Source: Khronos OpenCL-Docs `OpenCL_C.txt` [L68–L82](https://github.com/KhronosGroup/OpenCL-Docs/blob/d920d07d948f92e39a2e757a7fc37acf5b19e23b/OpenCL_C.txt#L68-L82), [L757–L767](https://github.com/KhronosGroup/OpenCL-Docs/blob/d920d07d948f92e39a2e757a7fc37acf5b19e23b/OpenCL_C.txt#L757-L767).
2. **정수의 일반 변환과 포화 변환은 별도 계약이다.** Integer conversion은 C99의 변환 규칙을 따르되, out-of-range와 saturated conversion은 해당 절의 규칙을 따른다. `_sat`를 붙인 integer conversion은 범위 밖 값을 목적 타입의 가장 가까운 표현 가능 값으로 고정한다.
   Source: 같은 파일 [L1750–L1760](https://github.com/KhronosGroup/OpenCL-Docs/blob/d920d07d948f92e39a2e757a7fc37acf5b19e23b/OpenCL_C.txt#L1750-L1760), [L1793–L1812](https://github.com/KhronosGroup/OpenCL-Docs/blob/d920d07d948f92e39a2e757a7fc37acf5b19e23b/OpenCL_C.txt#L1793-L1812).
3. **clspv의 일반 convert_uchar(int) 테스트는 포화가 아닌 narrowing을 확인한다.** `test/ConvertBuiltins/char/convert_uchar_int.cl`은 `-int8`로 컴파일하고 `spirv-val --target-env vulkan1.0`을 호출하도록 작성돼 있다. FileCheck 기대값은 `OpTypeInt 8 0`과 `OpUConvert`다. 이것은 그 옵션의 테스트 기대값이지, 모든 설정의 최종 명령열을 보장하는 문장이 아니다.
   Source: clspv `test/ConvertBuiltins/char/convert_uchar_int.cl` [L1–L15](https://github.com/google/clspv/blob/386295400d012b8cc4697d4e83190e67ab87d168/test/ConvertBuiltins/char/convert_uchar_int.cl#L1-L15).
4. **clspv에는 saturation·rounding 보존을 검사하는 별도 테스트가 있다.** `convert_sat_round.cl`은 `convert_uchar8_sat_rte(float8)`와 `convert_char4_sat(int4)`를 사용하며, native builtin 관련 옵션에서도 rounding과 clamp 관련 연산이 남는지를 검사한다. 여기의 float→uchar8 및 int4→char4 사례를 scalar int→uchar의 정확한 lowering으로 바꿔 읽으면 안 된다.
   Source: clspv `test/NativeBuiltins/ConvertBuiltins/convert_sat_round.cl` [L1–L26](https://github.com/google/clspv/blob/386295400d012b8cc4697d4e83190e67ab87d168/test/NativeBuiltins/ConvertBuiltins/convert_sat_round.cl#L1-L26).

5. **sub_sat는 인자와 결과의 정수 타입 범위를 기준으로 한다.** integer functions 절은 `gentype sub_sat(gentype x, gentype y)`를 정의하며 결과를 saturate한다고 규정한다. int 입력을 받는 호출이 곧 uchar 출력 범위의 포화인 것은 아니다.
   Source: Khronos `OpenCL_C.txt` [L6236–L6237](https://github.com/KhronosGroup/OpenCL-Docs/blob/d920d07d948f92e39a2e757a7fc37acf5b19e23b/OpenCL_C.txt#L6236-L6237).

스펙의 핵심 문장은 이렇다.

> “values that are outside the representable range are clamped to the nearest representable value in the destination format”

한국어로는 “표현 범위를 벗어난 값은 **목적 형식에서 표현 가능한 가장 가까운 값**으로 고정된다”는 뜻이다. `convert_uchar_sat`는 **넘겨받은 피연산자**를 0~255에 맞춘다. 앞에서 사라진 원래 값을 복원하거나, 함수 바깥 subtraction의 의미를 바꾸는 기능은 아니다.

여기까지가 코드/스펙에서 직접 확인한 부분이다. 아래부터는 해석이다.

이 글에서는 위 clspv 테스트를 직접 실행하지 않았고, 이 kernel을 특정 Android ANGLE 빌드로 컴파일한 SPIR-V나 AMD ISA도 확보하지 않았다. 아래 수치 예제는 명시한 정수 계약의 계산이며, 명령 흐름은 비교를 위한 의미 모델이다.

## 1. 같은 출력 타입이 같은 함수를 뜻하지 않는다

`S(x) = min(max(x, 0), 255)`라고 두자. 비교할 함수는 세 개다.

```text
목표:        S(a - b)
입력별 포화: S(S(a) - S(b))
먼저 좁히기: S(U(a - b))     // U는 일반 uchar 변환
```

두 번째와 세 번째도 최종 저장 타입은 uchar다. 하지만 **출력 타입은 같아도 계산 함수는 다르다.**

| a | b | 목표 S(a-b) | 입력별 포화 후 차 | 일반 uchar 변환 뒤 포화 |
|---:|---:|---:|---:|---:|
| 300 | 100 | 200 | 155 | 200 |
| 300 | 280 | 20 | 0 | 20 |
| 1000 | 0 | 255 | 255 | 232 |
| 0 | 1 | 0 | 0 | 255 |
| 255 | 0 | 255 | 255 | 255 |

마지막 열은 **정수에서 unsigned 8-bit로 변환하는 이 조건**에서 256을 법으로 한 값이다. 예를 들어 1000은 232, -1은 255가 된다. 이것을 float→integer의 범위 밖 변환에 일반화하면 안 된다. 그 경우는 스펙상 implementation-defined인 경계가 따로 있다.

255·0처럼 모든 경로가 일치하는 입력만 보면 오류가 숨는다. 반대로 `300, 280`은 둘 다 상한 밖이지만 차는 작아서, 조기 포화가 유효한 차까지 지운다는 것을 잘 보여 준다.

## 2. 그림으로 보는 정보가 사라지는 위치

두 경로의 차이는 최종 저장 형식이 아니라 **어디에서 처음 값을 잘랐는가**다.

```mermaid
flowchart TB
    I["원본 int: a=300, b=100"]
    I --> D["int subtraction: 300-100=200"]
    D --> S["최종 convert_uchar_sat: 200"]
    I --> E["입력별 convert_uchar_sat: 255, 100"]
    E --> W["scalar integer promotion 후 subtraction: 155"]
    W --> F["최종 convert_uchar_sat: 155"]
    E -.-> L["a가 300이었다는 정보 소실"]
    classDef good fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef bad fill:#fee2e2,stroke:#b91c1c,color:#450a0a
    class D,S good
    class E,W,F,L bad
```

포화는 many-to-one 변환이다. 255, 300, 1000이 모두 255가 된다. 한 번 이 상태만 남으면 원래 입력을 구분할 수 없다.

더 강하게, `(300, 280)`과 `(1000, 280)`은 입력별 포화 뒤에 모두 `(255, 255)`가 된다. 그런데 원하는 출력은 각각 20과 255다. **같은 중간 상태에서 서로 다른 정답을 복구해야 하므로, 이후 어떤 함수만 붙여서도 두 경우를 모두 해결할 수 없다.** 원본을 따로 보존해야 한다.

저울 비유는 여기까지다. 실제 GPU에서는 값이 register나 IR value로 흐르고 optimizer가 연산을 합치거나 제거할 수 있다. 물리적으로 “저울 두 개”가 생긴다는 뜻은 아니다. 보존해야 하는 것은 장치 배치가 아니라 함수의 관측 가능한 결과다.

## 3. scalar integer promotion은 잃은 정보를 되돌리지 않는다

아래는 입력별 포화 경로다.

```c
uchar ca = convert_uchar_sat(a);
uchar cb = convert_uchar_sat(b);
uchar out = convert_uchar_sat(ca - cb);
```

이 scalar 식에서 `ca`와 `cb`는 subtraction 전에 int로 promotion된다. 따라서 오류를 “uchar subtraction이라 무조건 8-bit에서 wrap한다”라고 설명하면 틀린다. `255 - 100`은 int에서 정확히 155다. **산술은 정확해도 피연산자가 이미 달라져 있다.**

반대 순서도 실패한다.

```c
int d = a - b;
uchar narrowed = convert_uchar(d);
uchar out = convert_uchar_sat(narrowed);
```

`narrowed`는 이미 0~255다. 마지막 `_sat`는 할 일이 없다. `d=-1`이 255로 바뀌었다면 그 255가 원래 -1에서 왔는지, 원래 255였는지를 더는 구별하지 못한다.

즉, **promotion은 표현 공간을 넓힐 뿐 과거 정보를 복원하지 않는다.** 이 절의 promotion 설명은 scalar 코드에 한정한다. OpenCL vector 연산에 scalar C promotion을 그대로 대입하지 않는다.

## 4. 구현은 짧지만, 증명해야 할 전제가 있다

이 글의 입력 범위에서는 다음 kernel로 충분하다.

```c
__kernel void difference_u8(__global const int *a,
                            __global const int *b,
                            __global uchar *out)
{
    size_t i = get_global_id(0);
    int d = a[i] - b[i];
    out[i] = convert_uchar_sat(d);
}
```

dispatch하는 모든 `i`에 세 buffer가 유효하고, 입력 범위가 0~1000이라는 전제다. “마지막에 `_sat`를 붙였으니 int 입력 전체에 안전하다”는 결론은 아니다.

입력 범위를 int 전체로 넓히면 `a-b` 자체가 signed overflow할 수 있다. **최종 포화는 이미 발생한 signed overflow를 고치지 못한다.** 입력 범위 증명, 지원되는 더 넓은 중간 타입, 또는 별도로 검증한 overflow-safe 알고리즘이 먼저 필요하다. `long` 지원도 확인 없이 가정하지 않는다.

`sub_sat(a,b)`도 이름만 보고 대체하면 안 된다. int 인자를 쓰면 int 범위에 대한 saturating subtraction이지, 자동으로 uchar의 0~255 출력 계약이 되는 것이 아니다. 목적 타입의 범위와 중간 산술의 범위를 각각 확인해야 한다.

## 5. clspv/SPIR-V에서는 opcode 하나보다 값의 계보를 보자

OpenCL → ANGLE → clspv/SPIR-V → Vulkan 경로를 디버깅한다면, 다음은 **추적 제안**이다. 특정 ANGLE revision의 내부 호출 순서나 실제 기기 산출물을 확인했다는 주장이 아니다.

```text
의도한 값 흐름
  load int a, b
  -> signed 의미의 차를 보존
  -> 결과를 0..255로 제한
  -> uchar 저장 표현으로 변환

조기 손실 경로
  load int a, b
  -> 각 입력을 0..255로 제한하거나 좁힘
  -> 변경된 피연산자로 차 계산
  -> uchar 저장
```

검사 순서는 다음이 좋다.

1. **source와 build option**: 실행한 kernel이 어느 식인지, 컴파일러 revision과 integer 관련 옵션이 무엇인지 고정한다.
2. **IR의 value dependency**: subtraction이 원본 int 값에 의존하는지, 포화·narrowing 이후 값에 의존하는지 확인한다. 타입 이름만으로 판정하지 않는다.
3. **SPIR-V의 실효 의미**: clamp나 compare/select가 어느 값에 적용되는지 본다. 일반 conversion 테스트의 `OpUConvert`만 보고 `_sat`까지 구현됐다고 판단하지 않는다. 반대로 clamp opcode가 한 개 없다고 즉시 오류로 단정하지도 않는다. 동등한 비교·선택이나 최적화가 가능하다.
4. **device 결과**: `300,100`, `300,280`, `1000,0`, `0,1` 같은 경계 입력으로 출력 byte를 비교한다. host에서 읽기까지 필요한 동기화는 별도로 충족시킨다.

`spirv-val` 성공은 이 수학적 계약의 증명이 아니다. 유효한 SPIR-V도 잘못된 알고리즘을 충실하게 표현할 수 있다. Vulkan validation이나 submit 완료 역시 “원래 의도한 차 계산인가”를 대신 판정하지 않는다.

AMDGPU/PM4까지 내려가는 것은 그다음이다. 먼저 SPIR-V의 값 흐름과 결과가 맞는지 확인하고, 그 이후에 backend 변환·실행을 의심하는 편이 원인 영역을 좁히기 좋다. 이 글은 특정 AMD 세대에서 어떤 ISA 한 개로 구현되는지, PM4 packet이 어떤 포화 동작을 한다고 주장하지 않는다.

## 6. 최적화의 경계: 최종 저장이 좁다고 중간값도 좁혀도 되는가

중간 표현을 줄이면 register나 memory 비용을 줄일 수 있다는 기대가 생긴다. 하지만 먼저 물을 것은 비용이 아니라 동치다.

`S(a-b)`를 `S(S(a)-S(b))`로 바꾸는 변환은 위 반례 때문에 일반적으로 유효하지 않다. 반면 입력이 둘 다 0~255라고 **증명**되면 입력별 S는 항등함수라 제거해도 결과가 같다. 같은 변환도 range analysis가 보장하는 전제에 따라 허용 여부가 달라진다.

이 글에서는 명시한 scalar 범위 0~1000의 모든 입력쌍 **1,002,001개**에 대해 Python 정수 reference로 위 세 식을 비교했다. 이는 수학적 순서 차이의 확인이지 OpenCL runtime·compiler·GPU 실행 시험은 아니다. 실제 성능 향상이나 register 감소 역시 측정하지 않았으므로 결론내리지 않는다.

핵심은 “포화는 항상 마지막”이라는 새 암기 규칙도 아니다. 알고리즘이 **입력 자체를 clipping한 뒤 차를 구하라**고 정의한다면 입력별 포화가 맞다. 이번 계약이 원본 차의 최종 포화이기 때문에 순서가 정해진 것이다.

> 최종 출력 형식은 저장 경계다. 그 형식의 범위 제약을 중간 계산에 앞당기려면, 결과가 같다는 별도의 증명이 필요하다.

---

## 관련 글

- [float3는 세 성분인데 왜 배열 간격은 16바이트일까]({{< relref "2026-10-26-wrong-note-float3-array-stride-vload3.md" >}})
- [ANGLE descriptor row 추적: schema는 맞는데 value가 틀릴 때]({{< relref "2026-06-08-opencl-note-angle-descriptor-row-live-value.md" >}})

## 관련 용어

- [[clspv]], [[SPIR-V]], [[ANGLE]], [[driver-backend]]
