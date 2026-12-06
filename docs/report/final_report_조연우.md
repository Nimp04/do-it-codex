# 1. 프로젝트 개요

**Jump OverFlow**는 좌우로 움직여 발판에 착지하고, 자동 점프로 더 높은 점수에 도전하는 세로 스크롤 게임입니다. Python과 pygame-ce로 개발했습니다. [GitHub 저장소](https://github.com/Nimp04/do-it-codex) · [플레이 화면](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/images/play-screen.png)

2학년 1학기 객체지향 프로그래밍에서 배운 모듈화를 실제 프로젝트에 적용하고, 각자 만든 기능을 GitHub에서 합치고 리뷰하는 과정을 경험하고자 했습니다. 팀원 모두에게 친숙한 게임을 공통 관심사로 삼았고, 네 가지 후보 중 핵심 조작이 단순하면서 렌더링·플레이어·레벨·HUD와 아이템으로 작업을 나눌 수 있는 Doodle Jump 방식의 게임을 선택했습니다. [주제 선정 회의록](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-09-30.md#L14-L34)

중간발표에서는 이동·자동 점프·발판 생성·카메라 스크롤이 동작하는 MVP를 시연했습니다. 이후 움직이는 발판과 스프링 발판, 장애물, 아이템, 일시정지로 플레이를 확장했습니다. 12월 6일 기준 최종 소스는 `main`에 있고, 공개 Windows 설치 파일은 MVP `v0.1.1`입니다. 최종 배포 목표 버전은 `v1.0.0`입니다. [최종 소스](https://github.com/Nimp04/do-it-codex/tree/1abf214) · [MVP 시연 기록](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-11-11.md#L7-L15) · [공개 릴리스](https://github.com/Nimp04/do-it-codex/releases/tag/v0.1.1)

# 5. 개인별 기여

| 팀원 | 담당 역할로서의 기여 | 맡은 파트로서의 기여 |
|---|---|---|
| 조연우 | **팀장.** 주제를 제안하고 초기 일정과 협업 계획을 잡았습니다. MVP를 통합하고 Windows 설치 파일을 공개했습니다. | **렌더링.** 카메라·배경 스크롤, 발판·아이템과 효과 표시, 일시정지 화면과 버튼 동작을 구현했습니다. |
| 정해원 | **개발 리드.** 모듈별 책임과 호출 방식을 설계하고 공통 메인 루프의 원형을 만들었습니다. | **메인·플레이어.** 이동·자동 점프·충돌·추락을 구현하고, ESC 일시정지와 스프링 점프 후 충돌 유예를 연결했습니다. |
| 장여민 | **문서 담당.** 정기 회의록 9건과 최종 README·기여 가이드를 정리했습니다. 2팀의 PR을 리뷰·병합하고 4팀에 가이드 PR을 제출했습니다. | **레벨.** 발판 무한 생성, 이동 발판과 장애물 배치를 구현하고, 높이별 난이도와 장애물 회피 경로를 조정했습니다. |
| 김진우 | **리뷰·품질 담당.** HUD의 점수 기준과 테스트를 보완하고 팀원의 변경을 리뷰했습니다. 4팀 기여에 필요한 실행 화면을 확인하고 캡처했습니다. | **HUD·아이템.** 현재·최고 점수, 상태별 메뉴, 아이템 3종과 2칸 슬롯을 구현했습니다. 아이템 사용 시 뒤 칸이 앞으로 당겨지는 동작을 보완했습니다. |

**대표 PR과 리뷰**

- **조연우** — 대표 PR [아이템·발판 렌더링 #57](https://github.com/Nimp04/do-it-codex/pull/57), [일시정지 메뉴 연동 #83](https://github.com/Nimp04/do-it-codex/pull/83). [2팀 스프링 발판의 렌더링 리뷰](https://github.com/Nimp04/do-it-codex/pull/66#pullrequestreview-6032589593)
- **정해원** — 대표 PR [ESC 일시정지 #74](https://github.com/Nimp04/do-it-codex/pull/74), [스프링 점프 충돌 유예 #84](https://github.com/Nimp04/do-it-codex/pull/84). [장애물·난이도 조정 승인](https://github.com/Nimp04/do-it-codex/pull/79#pullrequestreview-6096562159)
- **장여민** — 대표 PR [레벨 난이도 조정 #79](https://github.com/Nimp04/do-it-codex/pull/79), [최종 문서 정비 #86](https://github.com/Nimp04/do-it-codex/pull/86). [2팀 스프링 발판의 레벨 로직 검토 및 승인](https://github.com/Nimp04/do-it-codex/pull/66#pullrequestreview-6051261073)
- **김진우** — 대표 PR [아이템·HUD 구현 #50](https://github.com/Nimp04/do-it-codex/pull/50), [아이템 슬롯 이동 #81](https://github.com/Nimp04/do-it-codex/pull/81). [일시정지 메뉴 연동 승인](https://github.com/Nimp04/do-it-codex/pull/83#pullrequestreview-6097873360)

# 8. 회고와 향후 계획

**잘한 점 — 범위와 일정.** 핵심 동작의 범위를 작게 잡아 각자 맡은 기능을 구현하고, 서로의 작업을 통합하고 리뷰하는 데 시간을 쓸 수 있었습니다. 11월 6일 MVP 시연에서 11월 27일 기능 동결로 이어지는 큰 일정에 맞춰 개발했고, 그 사이 아이템과 새 발판, 일시정지까지 붙여 중간발표 때보다 플레이의 폭을 넓혔습니다. [MVP 시연 기록](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-11-11.md#L7-L15) · [기능 동결 기록](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-12-02.md#L7-L16)

**잘한 점 — 심리적 안전감.** 수업에서 배운 심리적 안전감을 협업에 적용했습니다. 실수가 생기면 편하게 공유하고, 원인과 해결책을 함께 찾았습니다. 스프링 발판을 기존 코드에 합치는 과정에서 충돌이 생기자 각자 관련 파일을 맡아 두 기능을 함께 살렸습니다. 네 명 모두가 그런 분위기를 만든 덕분에 문제가 생겨도 협업을 이어가며 프로젝트를 마무리할 수 있었습니다. 함께한 팀원들에게 고맙습니다. [스프링 발판 통합 회의록](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-11-25.md#L26-L42)

**아쉬운 점과 다음에 시도할 일.** 역할을 나눈 뒤 수업 안내서의 공통 기준까지 팀 전체가 함께 확인할 시간을 마련하지 못했습니다. 초반에 기능을 미리보기 브랜치로 합치면서 GitHub에 개인별 PR과 리뷰 과정이 충분히 드러나지 않았고, 중간발표 피드백을 받은 뒤 각자가 기능 PR을 열고 돌아가며 리뷰하도록 바꿨습니다. 팀장으로서 처음부터 매주 안내서를 함께 확인했다면 더 일찍 발견할 수 있었던 부분입니다. 다음에는 주간 회의 시작 5분에 완료 조건을 함께 확인하고, 작업을 끝낼 때는 담당자와 다른 팀원 한 명이 PR·리뷰·제출 기록을 같이 살펴보려고 합니다. [중간발표 피드백과 대응](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-11-11.md#L25-L43)

**릴리스 이후.** `v1.0.0` 공개 후 새 환경에서 README대로 실행하고 핵심 기능을 확인한 결과를 남길 계획입니다. 방학 중 팀원들 시간이 맞으면 학기 중 맡았던 영역을 넘어, 각자가 추가하고 싶은 기능이나 게임 에셋을 작은 PR로 올리며 프로젝트를 이어가고 싶습니다. [최종 릴리스·새 환경 확인 계획](https://github.com/Nimp04/do-it-codex/blob/1abf214/docs/meetings/2026-12-02.md#L25-L36)
