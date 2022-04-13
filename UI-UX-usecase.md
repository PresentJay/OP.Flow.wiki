## `UI/UX 절대 원칙`

### `무조건 쉬울 것`

> 핵심 시나리오는 설명서 없이도 동작할 수 있도록

### `당장 효율적일 것`

> 당장 그 순간보다 더 효율적인 시나리오가 가능하도록 UX 구성

---

## `PREREQUISITE` : 각 `CASE`에 대한 전제조건
1. `Administrator` Role을 가진 `User`(이하 `Admin`)를 생성한다.
2. `Admin`은 `Guest`의 가입요청 및 각종 변경 요청을 승인/거절하며, 정보를 변경할 수 있다.

---

## `CASE 1` : 회원가입 및 유저정보 관리

1. `Guest`가 회원가입을 신청하면, `Admin`에게 요청이 발생하며, 동의 시 `User`가 된다.
2. `User`는 id/password 입력으로 login을 진행할 수 있으며, login에 성공 시 인증상태가 되고, 관련 리소스에 대해 인가받을 수 있다.
3. `User`의 기본 정보는 스스로 변경할 수 있으나, 시스템에 있어 중요한 정보(추후 정의)는 `Admin`의 동의를 받아 수정한다.
4. `User`의 password는 분실에 따른 초기화에는 `Admin`의 승인이 필요하고, password를 알고 있는 경우 스스로 변경이 가능하다.
5. `User`는 `Team`을 창설할 수 있으며 `Admin`의 승인이 필요하다.
  * 창설한 `User`는 해당 `Team`에 대해 기본적으로 `TeamManager`로써 `TakeTeamRole`이 부여된다.
  * 모든 `Team`은 `TeamManager`와 `Member`의 `TeamRole`을 가지고 있다. (현행: 고정)
  * `TakeTeamRole`은 `Team`에서 `User`가 어떤 `TeamRole`을 가지는지에 대한 정보를 나타낸다.
  * [`Idea`] `Team`별로 Custom RoleTitle을 운영할 수 있도록 하는 구조 (회사/팀에 따라 다른 명칭 수용..?)
  * [`Idea`] `Team` 간의 관계를 설정할 수 있도록 할 건가? (기능적인 차이가 발생할 여지가 있는지 검토 필요)
6. `User`는 `Team`에 대해 `JoinTeam` 할 수 있으며, 

---

## `CASE 2` : `User`가 쉽게 획득할 수 있는 정보

1. `User`는 자신이 연관된 task에 대해 과거/현재/미래의 task 정보를 timeline형식 등으로 확인할 수 있다.
2. `User`는 예정된, 진행중인 `Meeting` 정보를 확인할 수 있다.

---

## `CASE 3` : `User`가 `Meeting`을 생성하고자 하는 경우

1. `User`는 `MeetingPlan`을 생성할 수 있다.
  * `MeetingPlan`은 `Meeting`을 발생시키는 객체이다.
  * 

---

1. order대로 planned topic 등장
2. topic별 working task 등장/검토
