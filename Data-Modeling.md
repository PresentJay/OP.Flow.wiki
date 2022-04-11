** 작성자: 정현재 (PresentJay, presentj94@gmail.com) **

** 최종 작성시간: 2022/04/10 00h 23m **

** 각 테이블별 하위 프로퍼티 형식
  - NAME : TYPE : DESCRIPTION
  - TYPE에서 ?가 붙은 경우 추가 조사 필요

---

* [Meetings] : 회의 데이터
  - title : [text] : 회의명
  - state : [choice] : 회의 상태 (Object Lifecycle에서 자세히)
  - participants : [many objects ?] : Users list (FK)
  - creator : [user] : 객체 생성 유저 (auto add)
  - lastupdater [user] : 객체 최종 수정 유저 (auto add)
  - createdtime : [datetime ?] : 객체 생성시간 (auto add)
  - lastupdatedtime : [datetime ?] : 객체 최종 수정시간 (auto add)

[IDEA]
1. `log 참조가 가능하게 할 것인가? (basic properties 관련(creator, lastupdater, createdtime, lastupdatedtime) 로그로 빼버리는 방법`
2. `meeting 관련 고도화 고민 필요? - usecase 기반으로 생각해보자`

---

* [ArchivedMeetings] : 버전관리를 위해 저장된 회의 데이터
  - meeting : [one object : Meetings] : 아카이빙 대상 미팅 1개 (FK)
  - state : [choice] : 아카이브 상태 (Object Lifecycle에서 자세히)
  - versionOrder : [auto ?] : 버전 정보 (자동 관리가 되어야 함.)
  - creator : [user] : 객체 생성 유저 (auto add)
  - lastupdater [user] : 객체 최종 수정 유저 (auto add)
  - createdtime : [datetime ?] : 객체 생성시간 (auto add)
  - lastupdatedtime : [datetime ?] : 객체 최종 수정시간 (auto add)

---

* [MeetingParticipants] : 회의 참석자
  - user : [one object : Users] : 참석자 1명 (FK)
  - state : [choice] : 참석 상태 (Object Lifecycle에서 자세히)
  - meeting : [one object : Meetings] : 참석 미팅 1개 (FK)
  - approval : [Boolean] : 동의 상태
  - 

---

* [MeetingBreaks]
  - meeting
  - breakstarts
  - breakends
  - 

---

* [Users]
  - name
  - contacts
  - roles
  - state
  - createdtime
  - updatedtime

---

* [enrolls]
  - user
  - organization
  - role
  - state
  - createdtime
  - updatedtime
  - effectstimelimitStart
  - effectstimelimitEnd

---

* [Organizations]
  - name
  - state
  - createdtime
  - updatedtime

---

* [Topics]
  - title
  - context
  - state
  - createdtime
  - updatedtime
  - creator

---

* [Tasks]
  - title
  - context
  - state
  - assignees
  - reviewers
  - createdtime
  - updatedtime
  - creator

---

* [Milestones]

---

* [TaskReviews]

---

* [MeetingPlans]

---

* [MeetingReports]

---

[ISSUE]
FeatureProposal
Question
BugReport

[Topic]
GrandPurpose
Urgent


