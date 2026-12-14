---
title: "fence를 넣었는데 왜 카운터가 틀릴까: atomic RMW·순서·scope의 세 계약"
date: 2026-12-14
slug: "opencl-atomic-rmw-is-not-memory-fence"
draft: false
type: "wrong-note"
series: "opencl-driver-internals"
tags: ["opencl", "atomics", "memory-model", "synchronization", "spirv", "driver-dev"]
difficulty: "advanced"
animation: true
---

공유 장부의 숫자를 두 사람이 동시에 읽고, 각자 1을 더해 다시 적는다. 두 사람 모두 기록을 마친 뒤 도장을 찍어도 **읽기부터 다시 쓰기까지 남이 끼어들 수 있었다는 문제**는 사라지지 않는다.

장부 한 칸은 global counter, 사람은 work-item, 도장은 증가 뒤의 fence에 대응한다. atomic read-modify-write(RMW)는 “읽고 바꾸고 쓰는 한 번의 갱신”을 다른 참여자의 atomic 갱신과 나뉘지 않게 다루는 계약이다. 단, 실제 GPU가 장부 전체를 잠그거나 모든 work-item을 줄 세운다는 뜻은 아니다.

이번 주 복습에서 흔들린 것은 공유 카운터의 `++` 뒤에 `mem_fence`를 넣는 선택이었다. 이어 work-group 크기를 1로 줄이는 방법과의 차이도 설명할 필요가 있었다. 여기서는 그 두 수정을 **갱신의 불가분성, 다른 접근의 순서, 참여 범위**로 나눠 본다. 선택의 이유나 설명 뒤 이해 회복까지 확인됐다고 가정하지 않는다.

## 먼저 확정된 코드 사실

이 글의 확정 근거는 실제 기기 실행 로그가 아니라 Khronos 사양 원문이다. 아래 소스는 OpenCL-Docs commit `18f77806fd0d67e7d78f46483a69522c1a6c8d39`에 고정했다.

- `OpenCL_C.adoc`의 `mem_fence` 설명은 “**Orders loads and stores of a work-item executing a kernel.**”이다. 즉 실행 중인 work-item의 load/store 순서를 제약한다. 앞선 접근과 뒤따르는 접근의 관계를 설명하며, 앞선 `++`를 하나의 atomic RMW로 바꾸는 함수라고 정의하지 않는다. [소스 L7464–7477](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L7464-L7477)
- 같은 파일의 legacy `atomic_inc`에는 `volatile __global uint *`에 해당하는 overload가 있고, 기존 32-bit 값 `old`를 읽어 `old + 1`을 저장하고 **`old`를 반환**한다고 명시돼 있다. 반환값은 증가 후 값이 아니다. 원래 OpenCL 1.2의 §6.12.11, 표 6.19(pp. 281–282)에서도 이 동작을 확인할 수 있다. [소스 L9109–9122](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L9109-L9122) · [OpenCL 1.2 원문 PDF](https://github.com/KhronosGroup/OpenCL-Registry/blob/main/specs/opencl-1.2.pdf)
- `api/opencl_architecture.adoc`는 atomic operation을 “**Atomic operations are indivisible.**”이라고 정의한다. 한국어로는 다른 관련 atomic 접근에 대해 연산이 쪼개져 관찰되지 않는다는 뜻이다. relaxed여도 같은 atomic object에 대한 atomic 접근 사이의 불가분성은 유지된다. [정의 L1303–1316](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/api/opencl_architecture.adoc#L1303-L1316) · [relaxed의 경계 L1615–1619](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/api/opencl_architecture.adoc#L1615-L1619)
- `memory_scope_work_group`은 한 work-group, `memory_scope_device`는 한 device에서 실행되는 work-item을 대상으로 한다. `__global`이라는 **주소 공간**과 `device`라는 **참여 범위**는 다른 분류다. [소스 L1236–1249](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/api/opencl_architecture.adoc#L1236-L1249)
- 현재 통합 OpenCL C 사양의 legacy 절은 1.x 계열 함수를 relaxed/work-group scope에 대응시키며 더 넓은 구현을 허용한다. 그러므로 **함수 이름이 `atomic_inc`이고 주소가 global이라는 사실만으로 현재 모든 언어 버전·backend의 device scope를 추정하면 안 된다.** OpenCL C 2.0의 device scope와 OpenCL C 3.0의 선택 feature 조건도 별도로 명시돼 있다. [legacy 절 L9037–9056](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L9037-L9056) · [device scope 조건 L9458–9460](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L9458-L9460)
- 명시적 `atomic_fetch_add_explicit`의 `add`는 덧셈이고, 이 함수군은 기존 값을 새 계산 결과로 atomic하게 교체하는 RMW이며 변경 전 값을 반환한다. order·scope를 인자로 받는 signature도 원문에 있다. [소스 L8767–8775](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L8767-L8775) · [signature와 RMW L8819–8849](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L8819-L8849)
- `barrier`를 만난 work-group의 work-item은 모두 그 barrier를 만나야 다음으로 진행한다. 이것은 다른 work-group까지 합류시키는 실행 barrier라는 뜻이 아니다. [소스 L7337–7360](https://github.com/KhronosGroup/OpenCL-Docs/blob/18f77806fd0d67e7d78f46483a69522c1a6c8d39/OpenCL_C.adoc#L7337-L7360)

**여기까지가 코드/스펙에서 직접 확인한 부분이다. 아래부터는 해석이다.**

## 1. `++` 뒤의 fence는 무엇을 고치지 못하나

먼저 문제 조건을 고정하자. 한 device에서 여러 work-group의 work-item 총 1,024개가 정렬된 global `uint` 한 칸을 각각 한 번 증가시킨다. 초기값 0의 준비가 끝난 뒤 kernel이 시작하고, 그 외 동시 접근은 없다. host는 kernel 완료와 적법한 readback 뒤에만 값을 확인한다. 1,024는 `uint` 범위를 넘지 않는다.

다음은 **잘못된 kernel의 일부**다.

```c
__kernel void tally(volatile __global uint *count)
{
    count[0]++;
    mem_fence(CLK_GLOBAL_MEM_FENCE);
}
```

`++`를 설명용으로 `read → add → write`로 나누면, 두 work-item이 같은 예전 값을 읽은 뒤 각자 같은 새 값을 저장할 수 있다는 위험이 보인다.

```mermaid
sequenceDiagram
    participant A as Work-item A
    participant C as Shared counter
    participant B as Work-item B
    A->>C: read old = 0
    B->>C: read old = 0
    A->>C: write 1
    Note over A: fence after update
    B->>C: write 1
    Note over B: fence after update
    Note over A,B: No atomic RMW boundary
```

**이 그림은 atomic 경계가 없는 이유를 설명하는 개념 분해이지, 잘못된 OpenCL 프로그램의 실제 instruction trace나 결과값 예측이 아니다.** 경쟁이 있는 non-atomic 프로그램의 결과를 “반드시 1” 또는 “항상 1,024보다 작음”이라고 보장하지 않는다. 컴파일 결과가 꼭 load/add/store 세 명령이라는 주장도 아니다.

증가 뒤 fence를 넣어도 두 참여자가 같은 이전 값을 읽는 것을 막는 atomic 경계는 생기지 않는다. fence 위치를 앞으로 옮기거나 앞뒤 모두에 넣는 것 역시 일반적인 공유 `++`를 자동으로 atomic하게 만들지 않는다.

`volatile`도 같은 이유로 해결책이 아니다. source에서 접근을 어떤 방식으로 취급하게 하느냐와, **다른 work-item의 갱신과 불가분하게 결합하느냐**는 별도 계약이다.

## 2. 올바른 수정은 RMW와 참여 scope를 함께 고른다

원래 복습은 **OpenCL C 1.2**의 legacy global `atomic_inc(count)`를 고르는 문제였다. 이때 함수는 이전 값을 반환하며 한 번 증가시키는 atomic 연산을 제공한다. 하지만 이 답을 최신 통합 사양의 모든 언어 모드로 그대로 확대해서 “global pointer면 언제나 device scope”라고 외우면 안 된다. 위에서 확인한 legacy 절과 대상 구현의 지원 범위를 함께 읽어야 한다.

여러 work-group을 포괄하는 계약을 코드에서 명시해 보는 예제는 다음처럼 별도로 잡을 수 있다. 아래는 **OpenCL C 2.0, 또는 `__opencl_c_atomic_scope_device` feature를 지원하는 OpenCL C 3.0**용이다. 1.2 kernel의 단순 문법 치환이 아니다.

```c
__kernel void tally(__global atomic_uint *count)
{
    atomic_fetch_add_explicit(count, 1u,
                              memory_order_relaxed,
                              memory_scope_device);
}
```

조건은 다음과 같다.

- 적절히 정렬된 atomic object를 kernel 실행 전에 0으로 초기화한다. 실행 중 non-atomic 접근을 섞지 않는다.
- device scope가 같은 device의 모든 참여 work-item을 포괄한다. host와 다른 device의 동시 atomic 참여까지 주장하지 않는다.
- 1,024개의 work-item이 성공한 실행에서 정확히 한 번씩 증가하며 overflow는 없다.
- host 결과 확인에는 여전히 적법한 완료 의존성과 readback이 필요하다. `relaxed`가 host readback 절차를 대신하지 않는다.

이 조건에서 카운터 갱신은 같은 object에 대한 atomic RMW의 연속으로 생각할 수 있다. 따라서 최종 증가 횟수는 1,024다. 모든 kernel 동작이 직렬 실행되는 것은 아니다. **같은 카운터의 갱신을 설명하는 순서**와 **device 전체 실행 순서**를 구별해야 한다.

왜 `relaxed`로도 되는가? 여기서 필요한 것은 다른 payload의 공개 순서가 아니라 카운터 자체의 정확한 누적이다. relaxed는 “대충 더한다”가 아니라 **다른 메모리 접근에 대한 순서 보장을 약하게 둔다**는 뜻이다. 불가분성까지 버리는 옵션이 아니다.

## 3. local size 1은 ‘한 명씩 실행’이 아니다

global size 1,024, local size 1의 1D dispatch에는 work-group이 1,024개다. 각 그룹에 한 명만 있을 뿐, device가 그 그룹을 하나씩 순차 실행한다는 계약은 없다. 물리적으로 동시에 resident인지도 이 숫자만으로 결정되지 않는다.

장부 비유로 돌아가면, **팀마다 한 명씩 배정해도 모든 팀이 같은 장부를 쓰는 상황**이다. 팀 구성과 장부의 공유 여부는 다르다.

| 바꾼 것 | 바뀌는 대상 | 해결하지 못하는 것 |
|---|---|---|
| local size를 1로 | 그룹 구성과 개수 | 그룹 간 공유 `++`의 원자성 |
| `mem_fence` 추가 | work-item의 메모리 접근 순서 제약 | RMW 불가분성 |
| work-group barrier 추가 | 한 그룹의 합류와 관련 메모리 규칙 | 모든 그룹의 상호 배제 |
| 올바른 scope의 atomic RMW | 해당 object의 갱신 계약 | 임의의 payload 공개·전역 실행 합류 |
| 완료 뒤 host 대기 반복 | host가 진행하는 시점 | kernel 안에서 이미 잘못된 갱신 |

아래 기존 그림은 **barrier의 그룹 경계와 kernel 사이 의존성**을 보는 보조 자료다. atomic RMW 자체를 모델링하지 않는다. 그림의 `clWaitForEvents / queue wait`는 host 대기 또는 올바르게 연결한 명령 의존성을 뜻한다. kernel을 나누기만 하거나 관련 없는 큐에 순서대로 제출하기만 해서는 충분하지 않다.

{{< opencl_barrier_scope_anim >}}

텍스트로 다시 읽으면: **그룹 내부의 합류 ≠ 그룹 사이 실행 의존성 ≠ 한 주소의 atomic 갱신**이다. 그림이 움직이지 않아도 이 구분은 같다.

## 4. counter가 맞아도 payload 공개는 아직 별개다

다음 단계에서 자주 생기는 확대 해석은 “카운터가 1,024가 됐으니 각 work-item이 쓴 다른 배열도 소비자가 바로 읽어도 된다”다.

여기서는 두 질문을 나눠야 한다.

1. **같은 counter에 대한 1,024회의 갱신을 잃지 않았는가?** — RMW와 inclusive scope의 문제다.
2. **producer의 다른 메모리 쓰기가 consumer의 읽기보다 앞서 보장되는가?** — 별도의 publication protocol과 순서·scope·의존성 문제다.

relaxed counter 증가만으로 두 번째 질문까지 해결됐다고 할 수 없다. 그렇다고 아무 곳에 fence 하나를 넣으면 되는 것도 아니다. 무엇을 공개하고, 어떤 atomic 동작이 상대편과 연결되며, 상대가 어떤 값을 관측하고, scope가 양쪽을 포함하는지까지 설계해야 한다.

특히 kernel 안에서 “마지막 그룹이 끝날 때까지 다른 그룹이 spin”하는 코드를 전역 barrier처럼 쓰지 않는다. 아직 실행되지 않은 그룹의 진행까지 보장하는 수단이 아니다. 전체 생산이 끝난 결과를 다음 kernel이 소비하는 용도라면, kernel을 나누고 올바른 OpenCL event/queue 의존성을 세우는 설계가 더 분명하다. 구체적인 알고리즘 없이 release/acquire 한 쌍을 만능 정답처럼 제시하지는 않겠다.

## 5. ANGLE → clspv/SPIR-V → Vulkan → AMDGPU에서 무엇을 확인할까

이 절은 **조사 순서 제안**이다. 이번 글에서 해당 kernel을 실제 Android/AMDGPU 장치에 올려 compile·dispatch하거나 ANGLE/clspv의 변환 코드를 검증하지 않았다. 특정 Vulkan atomic feature, SPIR-V operand 또는 AMD ISA가 이미 만들어졌다는 결론은 없다.

- **OpenCL 입력:** 실제 language version, 사용한 atomic 함수, 대상 주소 공간·정렬·자료형, 모든 참여자의 접근 방식을 고정한다. API version 문자열과 kernel language mode도 섞지 않는다.
- **ANGLE 경계:** 선택한 device/backend가 요구 기능을 수용하는지, build option과 오류 로그가 무엇인지 확인한다. backend가 모든 OpenCL atomic 구성을 지원한다고 가정하지 않는다.
- **clspv/SPIR-V 산출물:** 최적화 후 실제로 남은 갱신이 atomic 연산인지, 대상 storage와 scope·memory semantics가 입력 계약을 충족하는지 확인한다. memory barrier가 보인다는 사실만으로 RMW가 보존됐다고 판정하지 않는다.
- **Vulkan 실행 계약:** shader의 요구 사항과 device feature·memory model 설정이 맞는지, dispatch 간 생산자/소비자 의존성이 따로 필요한지 확인한다. command buffer의 barrier가 shader 내부의 경쟁하는 non-atomic `++`를 atomic으로 바꿔 주지는 않는다.
- **AMDGPU backend:** 실제 생성 ISA와 관련 메타데이터를 그 장치·세대 기준으로 확인한다. 카운터의 atomic 갱신과 주변 접근의 ordering 구현을 별개로 추적한다. 어떤 cache나 hardware unit이 처리한다고 지금 단정하지 않는다.
- **PM4/완료 관측:** dispatch가 제출되고 끝났다는 증거는 유효하다. 하지만 PM4 dispatch나 fence 완료만으로 shader 안의 RMW semantics가 올바르다는 증명은 끝나지 않는다.

host 완료 대기를 늘려도 결과가 안정되지 않을 때, 먼저 물어볼 것은 “기다림이 부족했나?” 하나가 아니다. **애초에 갱신 자체에 올바른 atomic 계약을 줬나?**를 compile chain에서 확인하고, submit chain의 완료 증거와 연결해야 한다.

## 정리: 세 질문을 따로 적는다

- **불가분성:** 같은 object의 read-modify-write를 atomic 연산으로 표현했는가?
- **순서:** counter 이외의 데이터를 누가 언제 읽는가? 그 공개를 연결하는 의존성이 있는가?
- **scope:** 그 보장이 필요한 모든 참여자를 포함하는가? 주소가 global인 것과 혼동하지 않았는가?

이번 오답에서 고칠 모델은 “fence를 더 세게 걸면 증가도 안전해진다”가 아니라 **“갱신의 단위·접근 순서·참여 범위를 각각 증명한다”**다. 이는 제안한 수정 모델이며, 설명 전달만으로 학습자의 이해 회복을 판정하지 않는다.

---

## 관련 글

- [OpenCL barrier는 왜 work-group 내부에서만 동작할까]({{< relref "2026-04-27-opencl-note-barrier-scope.md" >}})
- [SPIR-V 최소 읽기법 — compile chain vs submit chain]({{< relref "2026-04-13-opencl-note-spirv-reading.md" >}})

## 관련 용어

- [[work-item]], [[work-group]], [[barrier]], [[clspv]], [[SPIR-V]], [[event]]
