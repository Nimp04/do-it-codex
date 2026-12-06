# 6. 타 팀 기여

| 구분 | 이슈 | 풀 리퀘스트 | 병합 |
|---|---|---|---|
| 우리 팀 → 4팀 | [4팀 #41](https://github.com/opensourcesoftware-4team/Exercise_Posture/issues/41) 커뮤니티 이용 시나리오·실행 화면 문서화 | [4팀 PR #61](https://github.com/opensourcesoftware-4team/Exercise_Posture/pull/61) | ✅ 11/25 병합 |
| 2팀 → 우리 팀 | [#20](https://github.com/Nimp04/do-it-codex/issues/20) 발판 종류 추가 (스프링 발판) | [PR #66](https://github.com/Nimp04/do-it-codex/pull/66) | ✅ 11/25 리뷰·병합 |

**4팀 기여:** 4팀 저장소를 README대로 실행해 본 뒤, Fork에서 커뮤니티 사용자 가이드(`docs/community-guide.md`)와 실행 화면 캡처 7장을 작성했습니다. 4명이 역할을 나눠 커밋했고, 4팀의 커밋·PR 규칙을 따라 제출해 병합되었습니다. 이후 4팀은 이 가이드를 바탕으로 새 기능 설명을 추가했습니다([4팀 PR #70](https://github.com/opensourcesoftware-4team/Exercise_Posture/pull/70)).

**2팀 기여 처리:** 2팀은 고정 발판의 30%를 스프링 발판(점프 2배)으로 만드는 기능과 통합 테스트를 제출했습니다. 우리 팀도 같은 파일을 수정 중이라 충돌이 예상됐지만, 먼저 병합한 뒤 코드를 아는 담당자가 각자 파일에서 충돌을 해결했습니다. 2팀이 첨부한 테스트 결과에서 우리 코드의 기존 버그도 발견해 같은 날 수정했습니다([PR #68](https://github.com/Nimp04/do-it-codex/pull/68)).

**배운 점**
- 외부 기여를 받는 기간에도 main은 계속 바뀌므로, 수정 중인 파일을 미리 공유해야 충돌을 줄일 수 있다.
- good first issue는 완료 조건을 수치까지 구체적으로 적어야 한다. #20에 수치를 적지 않아 2팀이 따로 문의해야 했다.
- 외부 기여자의 테스트는 우리가 놓친 버그를 찾아 주는 리뷰 역할도 한다.

---

# 부록

**A. 회의록 (10회)**

| 회차 | 날짜 | 회차 | 날짜 |
|---|---|---|---|
| [#1](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-09-30.md) | 09/30 | [#6](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-11-11.md) | 11/11 |
| [#2](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-10-07.md) | 10/07 | [#7](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-11-18.md) | 11/18 |
| [#3](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-10-14.md) | 10/14 | [#8](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-11-25.md) | 11/25 |
| [#4](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-10-28.md) | 10/28 | [#9](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-12-02.md) | 12/02 |
| [#5](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-11-04.md) | 11/04 | [#10](https://github.com/Nimp04/do-it-codex/blob/main/docs/meetings/2026-12-09.md) | 12/09 |

**B. 부록 A 점검표 최종본**

| 주차 | 주요 항목 | 결과 |
|---|---|---|
| 3~6주 | Git 설정·주제 확정 / 제안서 / 기본 파일 / 이슈 등록 / 클론·첫 Push / 회의록 #1~#3 | ☑ 전체 |
| 7~8주 | feature 브랜치·첫 코드 커밋 / 중간고사(면제) / 회의록 #4 | ☑ 전체 |
| 9~10주 | 첫 PR·리뷰·병합 / 충돌 실습 / 브랜치 보호 / 중간발표·MVP / good first issue / 회의록 #5·#6 | ☑ 전체 |
| 11~13주 | 타 팀 이슈 배정·Fork / 타 팀 PR 제출·병합 확인 / 받은 PR 리뷰·병합 / 기능 동결 / 문서 정비 / 회의록 #7~#9 | ☑ 전체 |
| 14주 | 완성 기준 5개 점검 / v1.0.0 태그·릴리스 / 회의록 #10 | ☐☐☐ |
| 보강·15주 | 새 폴더 클론 확인 / 최종보고서·발표자료·시연 녹화 / 최종발표 | ☐☐☐ |

주차별 상세 체크는 각 회의록의 '이번 주 점검표'에 기록되어 있습니다.

**C. 팀 약속:** [docs/team-agreement.md](https://github.com/Nimp04/do-it-codex/blob/main/docs/team-agreement.md)
