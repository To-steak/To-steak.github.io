---
title: Project 02 포트폴리오
description: Unity 6와 Netcode for GameObjects로 만든 4인 협동 PvE TPS, Project 02 포트폴리오
outline: [2, 3]
---

# Project 02 포트폴리오

![Project 02 썸네일](/images/project-02/thumbnail.jpg)

::: tip 프로젝트 정보
4인 협동 PvE TPS를 목표로 혼자 설계하고 Claude와 구현한 멀티플레이 게임입니다.

- **GitHub 저장소**: <https://github.com/To-steak/project_02>
- **인원**: 1인
- **개발 기간**: 2026. 08. 15 ~ 2026. 10. 22 (현재 개발 중단)
- **목적**: Unity 멀티플레이 게임을 만들며 필요한 구조를 배우고 개발
- **기술**: Unity 6, Netcode for GameObjects
:::

## 개요

::: info 핵심 2가지
| | 문제 | 결과 |
| --- | --- | --- |
| [**1. ECS 철학으로 구조 설계**](#_1-ecs-철학을-이용한-프로젝트-구조-설계) | 값을 누가 바꾸는지, 어떤 순서로 도는지 알 수 없음 | 피해→보상 5개 클래스·이벤트 2개 → **서버 루프 함수 하나** |
| [**2. 클라이언트 예측과 재조정**](#_2-입력-지연을-해결하기-위한-클라이언트-예측과-재조정) | 입력 지연이 왕복 지연(RTT)을 그대로 따라감 | 예측 OFF 입력 지연은 가장 나쁜 조건에서 중앙값 **472ms**(측정) → 예측 ON은 네트워크와 무관하게 **다음 틱 대기만 남음**(계산상 상한 20ms) |

전부 읽는 데 **약 5분**이 소요될 수 있습니다.
:::

### 시연 영상

<iframe style="width: 100%; aspect-ratio: 16 / 9;" src="https://www.youtube-nocookie.com/embed/sxfijKmCGuE" title="Project 02 시연 영상" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## 1. ECS 철학을 이용한 프로젝트 구조 설계

> **한 줄 요약**: 판정과 연출이 뒤섞인 구조를 Component와 System으로 나누고, 실행 순서를 서버 루프 한 곳에 모았습니다.

### 문제: 값을 누가 바꾸는지 알 수 없었다

- 판정과 연출 코드가 한 클래스에 섞여, 기능을 추가할 때마다 복잡도가 커졌습니다.
- 소유자·원격 클래스로 나눠 `IsOwner` 분기는 걷어 냈지만, 나뉜 클래스들이 서로 참조해 값을 누가 바꾸는지 알려면 여러 클래스를 읽어야 했습니다.
- 플레이어·적·투사체의 5개 클래스가 각자 매 틱 실행되어 처리 순서를 보장할 수 없었습니다.

![전환 전: 총알 한 발이 이벤트 연쇄로 퍼짐](/images/project-02/before_summary.svg)

> 전환 전: 총알 한 발이 이벤트 연쇄로 여러 클래스에 퍼집니다.

### 해결: 패키지 없이 ECS 철학만 도입

- **참고 사례**: 오버워치 GDC 2017 강연에서 ECS로 게임플레이와 넷코드를 정리한 사례를 참고했습니다.
- **패키지 검토**: Netcode for Entities도 검토했지만, 적이 수백 마리를 넘지 않는 규모이고 목적이 성능이 아닌 구조였기에 패키지 없이 철학만 도입했습니다.
- **역할 분리**: 아래 그림처럼 네 가지 역할로 나눴습니다.

![역할을 네 가지로 나누기](/images/project-02/ecs_roles.svg)

- **AI 코드 통제**: 코드 위치를 정하는 9단계 판단 순서를 규칙 문서([`ECS_RULES.md`](https://github.com/To-steak/project_02/blob/main/ECS_RULES.md))로 정리해 Claude가 구현할 때 따르게 했습니다. 생성된 코드는 직접 검토하고 실행해 기존 동작을 확인했습니다.

### 결과: 서버 루프 함수 하나로 읽히는 순서

- 판정에 관여하던 이벤트 구독: **모두 제거**
- 피해에서 보상까지 거치던 5개 클래스와 이벤트 2개 → **서버 루프 함수 하나의 순서**
- 시스템 안에는 역할 분기(`IsOwner`, `IsServer`)가 없고, 역할 판단은 등록 시점에만 합니다.

![전환 후: 서버 루프 한 곳에 순서대로](/images/project-02/after_summary.svg)

> 전환 후: 서버 루프 한 곳에서 순서대로 처리합니다.

::: details 자세히 보기 - 코드
```csharp
// ServerLoop.cs: 피해에서 보상까지가 한 곳에서 순서대로 읽힘
EquipSystem.Process(world);
ServerPlayerSystem.Tick(world, deltaTime);
ProjectileSystem.Tick(world, projectileHitLayer, deltaTime);
DamageSystem.Process(world.Hits);
EnemySystem.Tick(world, deltaTime);
DeathSystem.Process(world);
SessionSystem.Process(world, SessionService.Instance);
StatSystem.Process(world);
RewindSystem.Record(world);
SnapshotSystem.Send(world, network);
NetSendSystem.Flush(world);
DespawnSystem.Process(world);
```
:::

## 2. 입력 지연을 해결하기 위한 클라이언트 예측과 재조정

> **한 줄 요약**: 서버 판정 구조는 그대로 두고, 내 캐릭터는 입력 즉시 움직인 뒤 서버와 어긋나면 되돌려 다시 계산합니다.

### 문제: 입력 지연이 왕복 지연을 그대로 따라갔다

서버가 판정하는 구조라, 입력을 보낸 뒤 서버 결과가 돌아올 때까지 캐릭터가 반응하지 않았습니다. 입력 지연이 왕복 지연(RTT)을 그대로 따라갔습니다.

### 해결: 예측하고, 어긋나면 되돌려 다시 계산

![클라이언트 예측과 재조정](/images/project-02/prediction_flow.svg)

- **예측**: 매 틱 입력을 확정하고, 서버와 같은 시뮬레이션 함수(`PlayerStepUtil.Step`)로 먼저 움직인 뒤 입력과 결과를 틱 번호와 함께 저장합니다(`InputHistory`, `StateHistory`, 1024틱).
- **재조정**: 서버 상태가 도착하면 같은 틱의 예측과 비교합니다. 위치, 기력, 무기 상태(다음 발사 틱, 탄 퍼짐) 중 하나라도 임계값을 넘으면 서버 상태로 되돌리고, 저장된 입력으로 현재 틱까지 다시 시뮬레이션합니다.
- **NGO에 없는 재조정을 직접 다시 작성**: NGO는 재조정을 제공하지 않아 Claude와 먼저 구현한 뒤, 새 프로젝트에서 직접 다시 작성해 검증했습니다. `NetworkManager.LocalTime.Tick`은 50Hz 시뮬레이션과 위상이 어긋나 틱 번호에 공백이 생겨서, 클라이언트 자체 틱 시계를 관리했습니다.
- **되돌릴 수 있는 이동 물리**: `CharacterController`는 재조정 때 접지 상태를 되돌릴 수 없어, 경사·턱·벽 처리를 포함한 이동 물리를 Claude와 구현했습니다.

::: details 자세히 보기 - 예측 코드
```csharp
// PredictSystem.cs: 입력 확정 → 예측 → 기록
owner.InputHistory.SetValue(tick, input);
owner.SendTimes.SetValue(tick, now);   // RTT 측정용 전송 시각
PlayerStepUtil.Step(sim, input, owner.OwnerClientId, deltaTime, out ShotInfo shot);
owner.StateHistory.SetValue(tick, sim.State);

// InputSendSystem.cs: 서버가 확인(ack)한 다음 틱부터 최대 16틱을 프레임당 한 번 묶어 전송
int last = world.Clock.Tick - 1;
int first = System.Math.Max(world.AckTick + 1, last - InputBundle.CAPACITY + 1);

InputBundle bundle = default;
for (int t = first; t <= last; t++)
{
    if (!owner.InputHistory.TryGetValue(t, out InputPayload input)) continue;
    bundle.Add(input);
}
owner.Network.InputRPC(bundle);
```
:::

::: details 자세히 보기 - 재조정 코드
```csharp
// ReconcileSystem.cs: 같은 틱의 예측과 서버 상태를 비교해, 어긋났으면 서버 상태에서 다시 시뮬레이션
if (!owner.StateHistory.TryGetValue(server.Tick, out PlayerSimulationState predicted)) return;
if (!IsMispredicted(predicted, server)) return;

PlayerStepUtil.Restore(sim, server);
for (int tick = server.Tick + 1; tick < clock.Tick; tick++)
{
    if (!owner.InputHistory.TryGetValue(tick, out InputPayload input)) break;
    PlayerStepUtil.Step(sim, input, owner.OwnerClientId, SimulationClock.DeltaTime, out _);
    owner.StateHistory.SetValue(tick, sim.State);
}

// 현재 기준: 위치 1mm, 기력·탄 퍼짐 0.001 이상 차이나거나 무기·다음 발사 틱이 다르면 오예측
// (아래 표는 위치 1m·기력 0.5·탄 퍼짐 0.1 기준에서 측정)
private const float POSITION_THRESHOLD = 0.001f;

private static bool IsMispredicted(in PlayerSimulationState predicted, in PlayerSimulationState server)
{
    bool position = Vector3.Distance(predicted.Movement.Position, server.Movement.Position) >= POSITION_THRESHOLD;
    bool energy = Mathf.Abs(predicted.Stamina.Energy - server.Stamina.Energy) >= ENERGY_THRESHOLD
                  || predicted.Stamina.IsExhausted != server.Stamina.IsExhausted;
    bool weapon = predicted.Weapon.EquippedId != server.Weapon.EquippedId
                  || predicted.Weapon.NextFireTick != server.Weapon.NextFireTick
                  || Mathf.Abs(predicted.Weapon.Bloom - server.Weapon.Bloom) >= BLOOM_THRESHOLD;
    return position || energy || weapon;
}
```
:::

### 결과: 입력 지연이 네트워크와 무관해짐

![예측 OFF 입력 지연과 예측 ON 상한 비교](/images/project-02/input_latency.svg)

- **예측 ON**: 입력이 그 틱에 바로 반영되므로, 남는 지연은 다음 틱·프레임을 기다리는 시간뿐입니다(**계산상 상한 1틱, 20ms**이며 직접 잰 값은 아닙니다). 재조정은 측정 당시 기준(위치 1m)으로 0회였고, 기준을 1mm로 낮춘 뒤에는 아직 다시 재지 않았습니다.
- **예측 OFF**: 입력 지연이 RTT + 약 65~72ms를 따라갑니다. 그중 60ms는 지터를 흡수하려고 일부러 둔 서버 입력 버퍼 3틱이고, 나머지는 다음 틱과 프레임을 기다리는 시간입니다.

::: details 자세히 보기 - 측정 표와 방법
| 네트워크 조건 | 측정 RTT | 예측 OFF 입력 지연(중앙값) | 예측 ON 재조정(위치 1m 기준) |
| --- | --- | --- | --- |
| 지연 0 | 약 21ms* | 89.7ms | 0회 |
| 지연 100ms | 약 227ms | 291.5ms | 0회 |
| 지연 200ms, 지터 50ms | 약 400ms | 464.8ms | 0회 |
| 지연 200ms, 지터 50ms, 손실 10% | 약 400ms | 472.0ms | 0회 |

\*지연 0은 호스트 모드입니다. 서버 결과를 다음 프레임에 처리하는 시간(144fps 기준 약 7ms)과 정수 틱으로 잘린 버퍼 대기(0~20ms)가 RTT에 포함됩니다.

- 예측을 켠 상태에서 이동하며 재조정 횟수를 세고, 비교용으로 예측을 끈 상태의 입력 지연을 측정했습니다.
- 재조정 기준은 측정 당시 값(위치 1m, 기력 0.5, 탄 퍼짐 0.1)이며, 이후 1mm·0.001로 낮췄으나 아직 다시 측정하지 않았습니다.
- 입력 지연은 이동 키를 누른 프레임부터 캐릭터 위치가 1cm 이상 움직인 프레임까지의 시간입니다.
- 앞선 움직임이 섞이지 않도록 1초 이상 정지한 상태에서만 시작했습니다.
- 클라이언트 144fps(약 7ms 간격), 50Hz 틱, 조건마다 25회 이동했습니다(조건당 약 1분, 3,000틱).
:::

## 3. 클라이언트 화면과 서버 상태의 어긋남을 해결하는 지연 보상

> **한 줄 요약**: 서버가 판정하되, 쏜 사람이 실제로 보던 시점으로 적을 되감아 명중을 판단합니다.

이 기능은 Claude와 구현했으며, 2절의 예측·재조정과 달리 직접 다시 작성하지는 않았습니다.

### 문제: 정확히 겨눠도 서버에서는 빗나갔다

원격 캐릭터와 적은 스냅샷을 5틱(100ms) 뒤에서 보간해 그리므로, 화면 속 적은 서버의 현재 위치보다 과거입니다. 적을 정확히 겨누고 쏴도 서버에서는 빗나갔습니다.

### 해결: 쏜 사람이 보던 시점으로 적을 되감기

![쏜 사람이 보던 시점으로 적을 되감아 판정](/images/project-02/lag_compensation.svg)

- 클라이언트는 입력에 자신이 보던 시점(`ViewTick` = 보간 중인 렌더 틱)을 실어 보냅니다.
- 서버는 적의 발밑 위치를 매 틱 `RewindTarget.History`에 기록합니다(64틱, 1.28초).
- 발사 시 `serverTick - ViewTick`만큼 되감은 위치로 판정하고, 되감기는 최대 25틱(500ms)으로 제한합니다. `ViewTick`이 소수라서 두 틱 사이 위치를 보간해 씁니다.
- PvE라 되감는 대상은 적(AI)뿐이라서, 대전 게임의 "엄폐했는데 맞는" 억울함이 생기지 않습니다.

::: details 자세히 보기 - 코드
```csharp
// ServerPlayerSystem.cs: 쏜 사람이 보던 시점까지의 거리(틱)
float lag = input.ViewTick < 0.0f ? 1.0f : Mathf.Clamp(serverTick - input.ViewTick, 1.0f, MAX_LAG_TICKS);

// RewindUtil.cs: 두 틱 사이 위치를 보간
position = Vector3.Lerp(a, b, tick - from);
```
:::

### 결과: 화면에 보인 위치로 명중 판정

<div class="image-row">
<div>

![지연 보상 01](/images/project-02/lag_compensator_01.jpg)

</div>
<div>

![지연 보상 02](/images/project-02/lag_compensator_02.jpg)

</div>
</div>

> 플레이어를 향해 다가가는 적에게 3회 사격해 피해를 입히는 모습입니다. 노란색 선이 녹색 십자선 범위 안에 있으면 맞았다고 판단합니다.
>
> - 녹색 십자선: 쏜 사람의 화면에 보이던 적의 위치(판정에 쓴 위치)
> - 적색 십자선: 같은 순간 서버에서의 적의 위치
> - 노란색 선: 명중한 틱에 탄이 날아간 구간
> - 흰색 선: 되감은 거리(두 십자선을 이은 선)
