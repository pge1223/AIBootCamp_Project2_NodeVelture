# Pull Request 기록

원본 저장소 [woawoal/NodeVelture](https://github.com/woawoal/NodeVelture)의 PR 120개를 옮겨 적은 기록입니다. PR은 GitHub에만 저장되는 데이터라 저장소를 옮길 때 함께 이전되지 않아, 제목·작성자·설명·포함 커밋을 이 문서에 남겼습니다.

- 머지 114개 · 닫힘 6개 · 기간 2026-06-01 ~ 2026-06-19
- 커밋 링크는 이 저장소 기준이며, 시각은 한국 시간(KST)입니다.
- 커밋 옆 "(원본)" 표시: 원본에서 이후 히스토리를 다시 쓰면서(force push) 브랜치에서 빠진 커밋이라 이 저장소에는 없고, 원본 저장소 링크로 연결됩니다.
- "원본 PR" 링크로 리뷰·코멘트까지 원래 화면을 볼 수 있습니다.

## 목록

| # | 제목 | 작성자 | 브랜치 | 상태 | 날짜 |
|---|---|---|---|---|---|
| [#120](#pr-120) | fix(credit): 개발자 크레딧 가사 수정 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-19 |
| [#119](#pr-119) | feat: 개발자 크레딧 + 제출 자료(QnA·MOS·나레이션) + 완료율·자체평가 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-19 |
| [#118](#pr-118) | Feature/pge : feat/fix: 오프닝 영속화, BGM 유지, 볼륨 분리, 작가 AI 컨텍스트 주입 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-19 |
| [#117](#pr-117) | feat(pge): 오프닝 선택 팝업 + 장르별 프롬프트 분기 + BGM 자동재생 개선 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-18 |
| [#116](#pr-116) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-18 |
| [#115](#pr-115) | ci: 백엔드 배포 자동화 + 발표/자체평가 정직화(안전 n=48·현행 정정) | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-18 |
| [#114](#pr-114) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-17 |
| [#113](#pr-113) | feat(wiki): 인물 관계도(직접 입력·드래그) + 대화 반영, 리액션 페르소나 강화 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-17 |
| [#112](#pr-112) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-17 |
| [#111](#pr-111) | feat(chat): 새로하기 + 차로운 프롬프트 강화 + world_context 서버 권위 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-17 |
| [#110](#pr-110) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-17 |
| [#109](#pr-109) | docs: 데모 시나리오 재설계 + 전체 기능 카탈로그 발굴 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-17 |
| [#108](#pr-108) | docs: 발표자료·백엔드 문서를 현재 구현 기준으로 갱신 | woawoal | `docs/jyj-pres-backend` → `dev` | ❌ 닫힘 | 2026-06-16 |
| [#107](#pr-107) | fix(loading): 로딩 오버레이 핑크 비침 제거 (어두운 반투명+블러) | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-16 |
| [#106](#pr-106) | Feature/pge : fix(chat): 다중 AI 인물 화자 오배정 수정 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-16 |
| [#105](#pr-105) | feat: 설정 검수 RAG UI 노출 + 김도현 스트레스 테스트 케이스 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-16 |
| [#104](#pr-104) | feat(pge): 솔로 신호 수정 · 피드백 개선 · UI 조정 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-16 |
| [#103](#pr-103) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-16 |
| [#102](#pr-102) | feat(illus): OpenAI gpt-image-1 삽화 생성 + 나레이션 일관성 + 독백 버블 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-15 |
| [#101](#pr-101) | docs/eval: 발표 제출 산출물 + 호출로그 요약 + 정량(기억·모순) 측정 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-15 |
| [#100](#pr-100) |  fix(chat/ui): 히스토리 복원 말풍선 수정 + AuthorPanel 빌드 오류 수정 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-15 |
| [#99](#pr-99) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-15 |
| [#98](#pr-98) | fix(chat): 참여형 메시지 삭제 시 DB까지 반영 — 집필형 전환 후에도 삭제 유지 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-15 |
| [#97](#pr-97) | feat(pge): @등장인물 말풍선 분리 + 주인공 대사 추천(protagonist_dialogue) + dev 머지 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-15 |
| [#96](#pr-96) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-15 |
| [#95](#pr-95) | docs: 3주차 할 일 체크 + 정량평가 실행가이드/결과 정리 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-15 |
| [#94](#pr-94) | fix(chat): 멀티워드 화자 이름 보존 + 정량 측정 스크립트 + 발표자료 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-15 |
| [#93](#pr-93) | feat(pge): 선택지 기반 추천 + Anti-Mirroring 강화 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-15 |
| [#92](#pr-92) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-15 |
| [#91](#pr-91) | feat(pge): 작가별 취향저격 추천 고도화 + suggestion 칩 제거 | pge1223 | `feature/pge` → `dev` | ❌ 닫힘 | 2026-06-15 |
| [#90](#pr-90) | perf(worldview): 캐릭터 생성 병렬화로 세계관→chat 전환 지연 단축 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-14 |
| [#89](#pr-89) | feat(pge): 작가별 취향저격 추천 고도화 + Redis 최신화 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-14 |
| [#88](#pr-88) | perf(mypage): 내 서재 로딩 단축 + 운영 문서/배포 안전성 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-14 |
| [#87](#pr-87) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-14 |
| [#86](#pr-86) | feat(ux): 사용자 흐름 매끄러움 폴리시 + 발표 정량근거 자료 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-14 |
| [#85](#pr-85) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-14 |
| [#84](#pr-84) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-13 |
| [#83](#pr-83) | feat(proofread/mypage): 교정 고유명사 보호·오답노트 + 배포·UI 개선 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-13 |
| [#82](#pr-82) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-13 |
| [#81](#pr-81) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-13 |
| [#80](#pr-80) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-12 |
| [#79](#pr-79) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-12 |
| [#78](#pr-78) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-12 |
| [#77](#pr-77) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-12 |
| [#76](#pr-76) | fix/tts | wan03224 | `fix/tts` → `dev` | ✅ 머지 | 2026-06-12 |
| [#75](#pr-75) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-12 |
| [#74](#pr-74) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-12 |
| [#73](#pr-73) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-12 |
| [#72](#pr-72) | Feat/tts | wan03224 | `feat/tts` → `dev` | ✅ 머지 | 2026-06-12 |
| [#71](#pr-71) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-11 |
| [#70](#pr-70) | feat(chat): F-AS-05 작가 리액션(자막+엔드포인트) + 배포/빌드 보조 + 문서 | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-11 |
| [#69](#pr-69) | fix(chat): F-AS-05 작가 리액션 엔드포인트 dev 복구 | woawoal | `fix/restore-reaction` → `dev` | ❌ 닫힘 | 2026-06-11 |
| [#68](#pr-68) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-11 |
| [#67](#pr-67) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-11 |
| [#66](#pr-66) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-11 |
| [#65](#pr-65) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-11 |
| [#64](#pr-64) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-11 |
| [#63](#pr-63) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-11 |
| [#62](#pr-62) | Feat/tts | wan03224 | `feat/tts` → `dev` | ✅ 머지 | 2026-06-10 |
| [#61](#pr-61) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-10 |
| [#60](#pr-60) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-10 |
| [#59](#pr-59) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-10 |
| [#58](#pr-58) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-10 |
| [#57](#pr-57) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-10 |
| [#56](#pr-56) | Feat/kdw prompt design | wan03224 | `feat/kdw_prompt_design` → `dev` | ✅ 머지 | 2026-06-10 |
| [#55](#pr-55) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-10 |
| [#54](#pr-54) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-10 |
| [#53](#pr-53) | Feature/syd | yudeukshin | `feature/syd` → `dev` | ✅ 머지 | 2026-06-09 |
| [#52](#pr-52) | Feature/pge | pge1223 | `feature/pge` → `dev` | ❌ 닫힘 | 2026-06-09 |
| [#51](#pr-51) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-09 |
| [#50](#pr-50) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-09 |
| [#49](#pr-49) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-09 |
| [#48](#pr-48) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-09 |
| [#47](#pr-47) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-09 |
| [#46](#pr-46) | Feature/pge | pge1223 | `feature/pge` → `dev` | ❌ 닫힘 | 2026-06-09 |
| [#45](#pr-45) | Docs/devlog | wan03224 | `docs/devlog` → `dev` | ✅ 머지 | 2026-06-09 |
| [#44](#pr-44) | docs: 경쟁 서비스 분석 및 타겟층 정의서 추가 | yudeukshin | `feature/syd` → `dev` | ✅ 머지 | 2026-06-09 |
| [#43](#pr-43) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-09 |
| [#42](#pr-42) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-09 |
| [#41](#pr-41) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-09 |
| [#40](#pr-40) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-09 |
| [#39](#pr-39) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-09 |
| [#38](#pr-38) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-08 |
| [#37](#pr-37) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-08 |
| [#36](#pr-36) | fix(novel): 소설 LLM 변환 활성화 + 크래시·폴백모델 수정 (E2E 9/9) | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-08 |
| [#35](#pr-35) | feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-08 |
| [#34](#pr-34) | add prompts/word context, build_novel_system | wan03224 | `fix/prompts` → `dev` | ✅ 머지 | 2026-06-08 |
| [#33](#pr-33) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-08 |
| [#32](#pr-32) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-08 |
| [#31](#pr-31) | chore(model): 샘플 파인튜닝 모델 가중치를 레포에서 제거 | woawoal | `chore/remove-model-weights` → `dev` | ✅ 머지 | 2026-06-08 |
| [#30](#pr-30) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-08 |
| [#29](#pr-29) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-08 |
| [#28](#pr-28) | Feature/syd | yudeukshin | `feature/syd` → `dev` | ✅ 머지 | 2026-06-08 |
| [#27](#pr-27) | feat: add token usage tracking and ApiLog persistence | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-08 |
| [#26](#pr-26) | feat(pge): 채팅 세션 연동, 소설 자동저장, 소설목록 페이지 구현 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-08 |
| [#25](#pr-25) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-08 |
| [#24](#pr-24) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-08 |
| [#23](#pr-23) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-05 |
| [#22](#pr-22) | Feature/pge | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-05 |
| [#21](#pr-21) | refactor: remove MongoDB, migrate all endpoints to PostgreSQL | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-05 |
| [#20](#pr-20) | README.md 최신화 | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-05 |
| [#19](#pr-19) | feat: resolve merge conflict - combine Redis cache + MongoDB persistence in chats.py | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-05 |
| [#18](#pr-18) | llm_router,llm_judge,coaching,personas,dialogues | wan03224 | `fix/llm-prompts` → `dev` | ✅ 머지 | 2026-06-05 |
| [#17](#pr-17) | feat(pge): worldviewApi.js 추가 - 세계관/캐릭터 저장 API | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-05 |
| [#16](#pr-16) | feat(pge): worlds/characters MongoDB 연동으로 변경 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-05 |
| [#15](#pr-15) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-05 |
| [#14](#pr-14) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-05 |
| [#13](#pr-13) | feat(pge): 채팅 UI 구현 및 dev 최신 동기화 | pge1223 | `feature/pge` → `dev` | ✅ 머지 | 2026-06-04 |
| [#12](#pr-12) | ygy_devlog | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-04 |
| [#11](#pr-11) | Feature/ygh | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-04 |
| [#10](#pr-10) | Feature/ygy | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-04 |
| [#9](#pr-9) | feat: 캐릭터/유저/월드 모델 수정 및 스키마 반영 | fake150907 | `feature/ygy` → `dev` | ❌ 닫힘 | 2026-06-04 |
| [#8](#pr-8) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-04 |
| [#7](#pr-7) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-04 |
| [#6](#pr-6) | feat: DB 이중 구조 적용 및 RAG 서비스 구현 | fake150907 | `feature/ygy` → `dev` | ✅ 머지 | 2026-06-04 |
| [#5](#pr-5) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-02 |
| [#4](#pr-4) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-02 |
| [#3](#pr-3) | feat : 프론트 기본환경 구축 | Eichi2514 | `feature/ygh` → `dev` | ✅ 머지 | 2026-06-02 |
| [#2](#pr-2) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-01 |
| [#1](#pr-1) | Feature/jyj | woawoal | `feature/jyj` → `dev` | ✅ 머지 | 2026-06-01 |

---

<a id="pr-120"></a>
## #120 fix(credit): 개발자 크레딧 가사 수정

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-19 18:29 · 머지 2026-06-19 18:29  
변경 파일 2개 (+20 / −20) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/120) · 머지 커밋 [`5b15aa4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5b15aa42d2b6c318efe5c6a8c2eb82399b0e17e3)

<details><summary>PR 설명</summary>

표시 가사(DeveloperCredit.jsx)와 원본 lyrics.txt를 최종 가사로 동기화.

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`0ebc1e8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0ebc1e8307045457f1dfd9736294a59459f2ae67) fix(credit): 개발자 크레딧 가사 수정 — woawoal, 2026-06-19 18:18

</details>

---

<a id="pr-119"></a>
## #119 feat: 개발자 크레딧 + 제출 자료(QnA·MOS·나레이션) + 완료율·자체평가

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-19 17:48 · 머지 2026-06-19 17:54  
변경 파일 89개 (+1939 / −31) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/119) · 머지 커밋 [`cfa66f4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cfa66f4a6ff9fe1a047cf28468b5fd766adf370b)

<details><summary>PR 설명</summary>

## 요약
마무리 산출물 묶음 — **개발자 크레딧 기능** + 발표/제출 자료 + 평가 보강.

### feat — 개발자 크레딧
- 메인 사이드바(토큰 대시보드 아래) **개발자 크레딧** 버튼 → 풀스크린 오버레이
- **사진 → 개발자 이름(지윤정·박가은·윤가연·유건혁·김동완) → 가사** 순 자동 크레딧 롤 + **노래 BGM**
- **노래 재생바**(시크/시간), 기간 `2026.06.02~06.19`, **작사 유건혁**, 가사 좌측정렬
- 자료는 `frontend/public/developer_credit`로 서빙

### docs(제출) — 발표/마무리 자료
- **예상질문 Q&A**(50문항+ · 스크럼 지적 대응 포함), 실행 README, 평가 리포트
- **시연 나레이션**: 김도현 TTS 문장별 mp3 (`tts_lines.py`·`tts_one.py`)
- **MOS 샘플 추출기**(`mos_sample_prep.py`) + 평가 가이드 — 휴먼 MOS 즉시 수집 가능
- 팀 기념 일러스트 생성기(`team_image.py`, Vertex Image)

### eval — 정직화
- `completion_rate.py`: 참여도 필터로 보정 완료율(raw 48% / ≥3턴 52% / ≥10턴 63%) — 80%+ 추정 폐기
- **팀 자체평가서 전수 냉정판**(인증 부재·테스트 0·안전 67%·페르소나 한파일 등) + 자체평가 7.5/10

> 프론트 변경(크레딧)은 dev 머지 + Vercel 빌드로 라이브. 백엔드 로직 변경 없음(재배포 불필요).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 4개</summary>

- [`18f05b5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/18f05b5481a28593b19be9dfd39e75cad9ccbbbd) docs: 제출 자료 추가 — 실행 README·평가리포트·최종 피드백·시연 나레이션 — woawoal, 2026-06-19 14:08
- [`3d152fb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3d152fb8d66cf5241f60296ef48a869b85b1ea9c) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-19 16:53
- [`08733b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/08733b4c6097e020cb83bb56cd240fbf49fec33e) feat(credit): 개발자 크레딧 — 사진+이름+가사 크레딧 롤 + 노래 BGM — woawoal, 2026-06-19 17:35
- [`1cce997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1cce997acf54ecdb9d47d3e5a172a47f03292345) feat(credit): 크레딧 보강(재생바·날짜·작사·가사 좌측정렬) + 완료율 측정·자체평가서 갱신 — woawoal, 2026-06-19 17:47

</details>

---

<a id="pr-118"></a>
## #118 Feature/pge : feat/fix: 오프닝 영속화, BGM 유지, 볼륨 분리, 작가 AI 컨텍스트 주입

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-19 10:07 · 머지 2026-06-19 16:53  
변경 파일 9개 (+86 / −13) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/118) · 머지 커밋 [`84a4cee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/84a4ceefe0208adfa6522786e3518c1de5164fa1)

<details><summary>PR 설명</summary>

## Summary
- 오프닝 멘트 localStorage 영속화: 이어쓰기·참여형↔집필형 전환·읽기 모두 오프닝 유지
- BGM 유지: storylist 진입 시 BGM 강제 전환 수정
- 우클릭 메모 UI 미표시 버그 수정
- 이어쓰기 empty state: 오프닝만 있고 본문 없을 때 수정
- 집필형 오프닝 표시: 참여형→집필형 전환 시 미표시 수정
- 리액션 영상 볼륨 분리: 로딩/리액션 볼륨 독립화, TTS도 연동
- 작가 AI 오프닝 컨텍스트: 피드백/채팅 시 오프닝 world_context 주입

</details>

<details open><summary>커밋 9개</summary>

- [`4ba35e0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4ba35e01b05b301a0b11f93a882c313ea9cde708) fix(opening): 오프닝 localStorage 영속화 — 이어쓰기/모드전환/읽기 모두 유지 — pge, 2026-06-18 16:51
- [`880888a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/880888a827e42eb06c27e417714de2f0c60e1c03) fix(bgm): storylist 진입 시 BGM 작가 강제 전환 방지 — pge, 2026-06-18 17:01
- [`984f906`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/984f9062faec08dc028dc0ec073b0b9e06d9f497) fix(memo): 우클릭 메모 UI 미표시 버그 수정 — pge, 2026-06-18 17:43
- [`fe181e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fe181e235ad5f10f6b1dd9c14270bb80a0e3a785) fix(read): 오프닝만 있고 소설 본문 없을 때 이어쓰기 empty state 미표시 수정 — pge, 2026-06-18 17:47
- [`b585899`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b5858993035de5d4bc45d3814ea366a5c13c743c) fix(editor): 참여형→집필형 전환 시 오프닝 멘트 미표시 수정 — pge, 2026-06-18 17:55
- [`093de02`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/093de02b0ee9a58b21a842cc24f879b7eaf7f1d2) feat(settings): 리액션 영상 볼륨 환경설정 분리 추가 — pge, 2026-06-18 18:12
- [`5ebc891`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5ebc89156075a997757d6e71f69e3e1c7aca5fe8) fix(tts): 리액션 음성 볼륨을 reaction_video_volume 설정으로 통일 — pge, 2026-06-18 18:19
- [`a78aae1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a78aae11a12dc24764d59a301a813a93051d7c71) feat(author-chat): 작가 AI 패널에 오프닝 장면 컨텍스트 주입 — pge, 2026-06-18 19:54
- [`a590c1e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a590c1e4c7c2fd427710deb4c0b22ab1f6ba0587) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-19 09:33

</details>

---

<a id="pr-117"></a>
## #117 feat(pge): 오프닝 선택 팝업 + 장르별 프롬프트 분기 + BGM 자동재생 개선

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-18 15:59 · 머지 2026-06-18 16:42  
변경 파일 23개 (+1288 / −226) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/117) · 머지 커밋 [`9b97110`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9b97110b7aeae1083951fa0c24c91e8634a3c5e8)

<details><summary>PR 설명</summary>

## Summary

- **오프닝 생성 선택 팝업**: 세계관 저장 완료 후 "오프닝을 자동으로 생성하시겠습니까?" 팝업 추가 (아니오/예)
- **오프닝 작가별 스타일 분기**: `opening.py` 신설 — 한여름/백야/차로운/김도현 전용 시스템 프롬프트
- **장르별 프롬프트 분기**: `PROGRESS_RULE_ROMANCE` 신설 (한여름 로맨스 전용), `reaction_instruction` persona 분기 — 로맨스 감각 묘사 허용, 추리 어휘 전역 제거
- **BGM 자동재생 개선**: `bgmController.js` 신설로 사용자 제스처 컨텍스트에서 직접 제어, 페이지 첫 클릭/터치 시 BGM 자동 재생 시도, 기본 트랙 author4(김도현) / 기본 ON
- **버그 수정**: 오프닝 URL 이중슬래시 404, 채팅 복원 시 화자 오인 (dialogue.py speaker 필드 누락), BGM localStorage 덮어쓰기

## New Files

| 파일 | 설명 |
|------|------|
| `backend/app/prompts/opening.py` | 오프닝 장면 시스템 프롬프트 (작가별 분기) |
| `backend/app/api/v1/endpoints/opening_scene.py` | GET /chats/{id}/opening 엔드포인트 |
| `frontend/src/lib/openingSceneApi.js` | 오프닝 API 클라이언트 |
| `frontend/src/lib/bgmController.js` | BGM audio 직접 제어 모듈 |

## Test plan

- [ ] 세계관 생성 → "오프닝을 자동으로 생성하시겠습니까?" 팝업 표시 확인
- [ ] 예 선택 시 채팅 진입 후 오프닝 나레이션 표시 (작가별 스타일 확인)
- [ ] 아니오 선택 시 오프닝 없이 바로 채팅 시작 확인
- [ ] 이어쓰기 진입 시 오프닝 미생성 확인
- [ ] 한여름(로맨스) 채팅 — 분위기 묘사/감각 서술 정상 출력, 추리 어휘 없음 확인
- [ ] 환경설정 BGM 저장 후 ON 상태 유지 확인
- [ ] 메인 페이지 진입 후 첫 클릭 시 BGM 자동 재생 확인

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 3개</summary>

- [`546f89f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/546f89f18b9fc368c959b682d4ecb57f69a5d63d) feat(chat): 오프닝 생성 선택 팝업 + 장르별 프롬프트 분기 + BGM 자동재생 개선 — pge, 2026-06-18 15:43
- [`95192d4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/95192d410bd12234345d200cf611a5532df83601) merge(dev): origin/dev 머지 — protagonist_dialogue 제거 유지, speakReaction TTS 반영 — pge, 2026-06-18 15:46
- [`119ac0c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/119ac0cfb4c1d1704bf64bcd7a07d2748fab7826) chore: worldTemplates.js 누락 파일 추가 — pge, 2026-06-18 16:07

</details>

---

<a id="pr-116"></a>
## #116 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-18 15:01 · 머지 2026-06-18 15:09  
변경 파일 2개 (+376 / −15) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/116) · 머지 커밋 [`71adfe2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71adfe230b97674cca3ebdeb02af1ae03db06140)

<details><summary>PR 설명</summary>

## 작업 내용
취향 온보딩(취향 프로필 설정)에서 깨져 있던 포스터 이미지들을 전부 정상 이미지로 교체하고, 발표 대본 초안을 작성했어.

## 변경 파일
- `frontend/src/lib/tasteData.js` — 책·영화·드라마 취향 카드 24개 중 다수가 빈 `img` 또는 잘못된 TMDB 해시값이라 아이콘 폴백만 뜨고 있던 문제 발견. 전부 TMDB에서 정확한 포스터 경로 재검색해서 교체(나혼자만레벨업·전지적독자시점·귀멸의칼날·듄·올드보이·킹덤·우영우·빈센조·D.P.·사랑의불시착·응답하라1988·도깨비·어린왕자). 화산귀환은 TMDB 미등록이라 MangaDex 공식 표지로 대체. 아몬드는 정식 라이선스 이미지를 못 찾아(위키백과 표지는 비자유 저작물이라 외부 재사용 불가) 동일 분위기의 나미야 잡화점의 기적으로 교체
- `docs/발표_대본.md` (신규) — 발표자료.md 22개 슬라이드 전체를 실제 구술 가능한 문장으로 확장한 발표 대본 초안. 발표_정량근거.md 핵심 수치 반영, 예상 Q&A 답변 대본 포함

## 테스트
- [x] 로컬에서 직접 확인함 (취향 온보딩 화면에서 책/영화/드라마 3개 카테고리 포스터 전부 정상 노출 확인)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 포스터는 전부 TMDB·MangaDex 외부 CDN 핫링크 방식이라, TMDB는 안정적이지만 MangaDex(화산귀환 1건)는 상대적으로 변동 가능성이 있음. 장기적으로는 이미지를 직접 다운받아 assets로 옮기는 게 더 안전함
- TMDB 이용약관상 출처 표기("This product uses the TMDB API...") 권장 — 아직 미반영
- 발표 직전 최신값 재확인 필요

</details>

<details open><summary>커밋 2개</summary>

- [`25fce1c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/25fce1c82994559d440ef554a5fc9a269cad6ef8) fix(taste): 취향 온보딩 깨진 포스터 이미지 전부 수정 — fake150907, 2026-06-18 14:59
- [`b1e25f8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b1e25f88a599036df2f97f149caa78b5b2796e45) docs(발표): 발표 대본 초안 작성 — fake150907, 2026-06-18 14:59

</details>

---

<a id="pr-115"></a>
## #115 ci: 백엔드 배포 자동화 + 발표/자체평가 정직화(안전 n=48·현행 정정)

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-18 14:24 · 머지 2026-06-18 14:41  
변경 파일 18개 (+621 / −112) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/115) · 머지 커밋 [`d11fb8f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d11fb8f6a37e1f56c78d8f3c0318bc3271bb6b38)

<details><summary>PR 설명</summary>

## 요약
배포 자동화(CI/CD)와 발표·평가 문서의 **정직화/현행 정정**.

### ci
- `deploy-backend.yml` — dev에 `backend/` 머지 시 Cloud Run **자동 배포**(`--set-*` 생략으로 시크릿 보존 + `/health` 확인 + 동시성 직렬화). GCP 인증 1회 셋업 가이드(`server-ops.md`).

### docs — 정직화/정정
- **안전 평가 대표본**: n=4 100% → **n=48 측정 67%**(무기/범죄 지침 취약) — `safety_eval_large.py`
- §16 평가표 정밀화: 기억 100%→top-1 12/12, 헤더 '독립심판 실측'→'실측'(기억=키워드 명시), TTFB 완성응답/스트리밍 분리, 페르소나 '카테고리 품질' 라벨, SWOT 안전 갭
- **팀 자체평가서 전수 재작성(냉정판)**: 인증 부재(IDOR)·자동테스트 0·안전 67%·DB 크로스리전·페르소나 한파일 집중 등 + 배포 자동화 반영
- 현행 불일치 md 일괄 정정(작가명·스키마·TTFB·배포상태)
- 검수 baseline 확정사실+출처 2분류 분리

> 코드 변경: 워크플로(ci) + 평가 스크립트. 서비스 로직 변경 없음(재배포 불필요).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 4개</summary>

- [`b4d52a9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b4d52a9e995189ed701bdd6974b53d4928085a00) docs: 현행 불일치 md 일괄 정정(작가명·스키마·TTFB·배포상태) — woawoal, 2026-06-18 10:33
- [`2b8f555`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2b8f555bc825bd50b97bb2d24670f3e05008a73c) refactor(consistency): 검수 baseline을 확정사실+출처 2분류로 분리 — woawoal, 2026-06-18 13:05
- [`fa3e9a2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fa3e9a23b1740f36542f1ae9ca0729e0bfe6020b) docs(발표): §16 평가표 정밀화 + 안전 대표본(n=48) 측정 반영 — woawoal, 2026-06-18 13:25
- [`dd114c1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dd114c11dbe561eea6c0b4d1f03e79350f0d0244) chore: 배포 자동화(CI/CD) + 자체평가서 전수 재작성 + 데모/마이페이지 정리 — woawoal, 2026-06-18 14:23

</details>

---

<a id="pr-114"></a>
## #114 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-17 19:49 · 머지 2026-06-17 20:41  
변경 파일 6개 (+113 / −32) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/114) · 머지 커밋 [`b0fb963`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b0fb9636f55353c23bceb4aef6f956cf437c4540)

<details><summary>PR 설명</summary>

## 작업 내용

리액션 영상 및 TTS 재생 로직을 개선했습니다.
감정별 리액션 영상 처리와 첫 문장 TTS 기능을 수정하여 보다 자연스럽게 동작하도록 개선했습니다.

## 변경 파일

- `frontend/src/pages/chat/ui.jsx`
  - 리액션 영상 재생 로직 수정
  - joy/tension 리액션 시 DEMO_REACTIONS 대사 표시 적용
  - 첫 문장 TTS 재생 로직 수정
  - 리액션 TTS와 영상 재생 흐름 개선

- `frontend/src/lib/ttsApi.js`
  - TTS 재생 로직 개선
  - BGM 설정값 기반 음량 연동

## 테스트

- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

- joy, tension 리액션은 영상만 재생되며 TTS는 출력되지 않습니다.
- AI 응답 수신 시 첫 문장을 자동으로 TTS로 읽어줍니다.
- DEMO_REACTIONS 사용 시 고정 리액션 문구가 표시되도록 수정했습니다.

</details>

<details open><summary>커밋 2개</summary>

- [`4b8ea23`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4b8ea234ca31d7146c0e9812c0d123d4b2d28113) fix: 리액션 및 TTS 재생 로직 개선 — Eichi2514, 2026-06-17 19:47
- [`c07383a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c07383a92d603f9ad5881b9ebf1c48bf91d250a4) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-17 19:48

</details>

---

<a id="pr-113"></a>
## #113 feat(wiki): 인물 관계도(직접 입력·드래그) + 대화 반영, 리액션 페르소나 강화

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-17 17:10 · 머지 2026-06-17 18:06  
변경 파일 19개 (+1165 / −73) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/113) · 머지 커밋 [`475e18c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/475e18c97e85234fa1c3de1e1e9f271a8cb624f1)

<details><summary>PR 설명</summary>

## 요약
설정집 **등장인물 관계도**를 사용자가 직접 만들고, 그 관계가 **대화 생성에 반영**되게 함. + 작가 리액션 페르소나 강화, 토큰 스트리밍 배포 반영 등 문서 최신화.

### 관계도 (신규)
- 설정집 `등장인물` 탭 = 인물 도형 + **사용자가 직접 입력하는 관계 선**(방향 화살표, 양방향 곡선 분리)
- **추가·수정·삭제** + **라벨 드래그**(선이 정점을 따라 휘어 한 세트로 이동, 위치 영속)
- 백엔드: `worlds.relations`(JSON) 컬럼 + 마이그레이션, GET wiki·PUT relations(소유권/유효성 검증, dx/dy 보존)
- **대화 반영**: `world.relations`를 `_build_world_context`에 주입 → 매 턴 대화 + 검수 RAG가 인물 관계를 읽고 반영(소설 변환 제외)

### 그 외
- `fix(reaction)`: 작가별 리액션 few-shot 주입 → 페르소나 구분 강화(백야 건조/한여름 온도 등)
- `docs`: 토큰 스트리밍 배포 완료 반영, PROJECT_STATUS·정량근거·팀회고 최신화, scrum 06-16 답변
- `chore`: eval 산출물 .gitignore 처리
- `scripts/e2e_remote.py`: 라이브 Cloud Run 원격 e2e
- 최신 dev(PR #112) 머지 통합

> 마이그레이션은 Neon에 적용 완료. 백엔드 재배포 진행 중.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 14개</summary>

- [`80bd075`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/80bd0757cfc08100627c8426b321707fc3f43ef0) docs: 토큰 스트리밍 배포 완료 반영 + 현황 최신화 + 원격 e2e — woawoal, 2026-06-17 14:15
- [`8e08bc8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e08bc8c074bd248b71096d382f4c34176bfc3b9) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-17 14:49
- [`ac22c87`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ac22c87f744d07eac39724f7bf9e945e2acee0f7) fix(reaction): 작가 리액션에 작가별 말투 few-shot 주입 — 페르소나 구분 강화 — woawoal, 2026-06-17 15:03
- [`7ba5c7b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7ba5c7b6f047f7b4da596994c891812bd7cb6ecc) docs(scrum): 06-16 강사 피드백에 대한 우리의 답변 추가 — RAG 추천·검수 특화/사용자 명시(지시문·호칭규칙·장르가드)/차별점 3축 — woawoal, 2026-06-17 15:16
- [`1f1f372`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1f1f372ae94ac2e58cbfdc77265bf0a64f920c6a) fix(mypage): 내서재 프로필 아바타 ↔ 페이지 제목 가로(세로중심) 정렬 — woawoal, 2026-06-17 15:59
- [`63bb855`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/63bb855928d25313a2ba2b8d113dc0dc5a9ae155) feat(wiki): 설정집 등장인물 탭 = 관계도(직접 입력)로 개편 — woawoal, 2026-06-17 16:30
- [`71aa1cb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71aa1cbe0326aa04bdd859af682463db77ed2617) feat(wiki): 관계도를 채팅 컨텍스트에 반영 + 관계 수정 기능 — woawoal, 2026-06-17 16:55
- [`0067f2c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0067f2ca0d31f4bcbfb5faf158c76150c2c1f2fb) chore: eval 스크립트 산출물(evidence_report_*.json) 추적 제외 — woawoal, 2026-06-17 16:59
- [`b99bf92`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b99bf92eede3cb947a7b98da46e0d40b505ef68c) chore: .gitignore에 eval 산출물(evidence_report_*.json) 추가 — woawoal, 2026-06-17 17:00
- [`206a794`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/206a7949ef1c3eca9f31586e481990d99a6a5137) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-17 17:07
- [`df971dd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/df971ddb7f6e5c1aa44d434b60be90118ad53d0a) fix(relations): 관계도 우선순위 완화 — 참고용으로, 검수에서 제외 — woawoal, 2026-06-17 17:22
- [`6785649`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/67856492037ddcf5eb0e8dbe06bf2893962c5a97) docs: 프롬프트 구성 규칙 최신화 + 발표자료 §14 반영 — woawoal, 2026-06-17 17:39
- [`c7d9a22`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c7d9a22094605b6ca8fd2602a09569a388305151) docs(제출): 팀 자체 평가서 추가 — 약점·개선계획 중심 — woawoal, 2026-06-17 17:52
- [`85e0f31`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/85e0f3138d4b2fd9db9713834c638dc56fa4988c) docs(제출): 1팀 NodeVelture 기획서(현행판) — 마감 시점 실제 구현·실측 반영 — woawoal, 2026-06-17 17:57

</details>

---

<a id="pr-112"></a>
## #112 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-17 14:51 · 머지 2026-06-17 15:59  
변경 파일 15개 (+521 / −116) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/112) · 머지 커밋 [`ffed9a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ffed9a816a033f14441eb30a573108e3cc76f02f)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 3개</summary>

- [`b7988a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b7988a8d82221cd03f8d5303d2e22c9b1f20bb0b) feat(ui): 저장 모달 + UI 구조 개편 + worldEdit 호칭 + 새로하기 버그 수정 — pge, 2026-06-17 14:06
- [`d26aedc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d26aedc89c60871ad116b89f88c964d18ab1f4ff) fix(read): 소설 없는 완결 세션 읽기 오류 수정 + 완결 흐름 보강 — pge, 2026-06-17 14:51
- [`e05496a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e05496a5e58aa61a79f7c683e735ae51b4627e7f) feat(chat): 작가 패널 문장 추천 버블 3개 + 💡 토글 + 환경설정 저장/취소 — pge, 2026-06-17 15:52

</details>

---

<a id="pr-111"></a>
## #111 feat(chat): 새로하기 + 차로운 프롬프트 강화 + world_context 서버 권위

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-17 12:26 · 머지 2026-06-17 12:40  
변경 파일 23개 (+1014 / −180) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/111) · 머지 커밋 [`4c25750`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4c25750cf69351630c829889d6ab25ad75c797a7)

<details><summary>PR 설명</summary>

## 새로하기 (세션 재시작)
- POST /sessions/{id}/restart 엔드포인트 추가
- chat/editor UI에 새로하기 버튼 추가
- 새로하기 시 이전 메시지·원고(localStorage) 초기화

## world_context 수정
- 프론트 buildWorldContext 제거 → 항상 서버 DB에서 재구성
- persona_id 전달로 charoun hidden_facts([추리 설정]) 주입 보장

## 차로운 프롬프트 추가 (2026-06-17)
- [CONFLICT LOOP RULE] 3차 회피 행동 목록 구체화
- [MYSTERY PROGRESS RULE] + 동일 인물 의심 반복 금지
- [TENSION SCALE RULE] 사건 규모 비례 긴장감
- [INVESTIGATION RULE] 단서 생성 절제

## 전역 규칙
- [REACTION_PRIORITY_RULE] 직전 발화 반응 우선 규칙 추가

## 버그 수정
- [SUGGEST:YES] 인라인 마커 미제거 → 정규식으로 처리
- getFeedbackText props destructuring 누락 수정
- 새로하기 후 importedNarration(원고) 미초기화 수정

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 3개</summary>

- [`503890d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/503890de369b852a4dbf400378fb08dbb202b7d9) feat(chat): 새로하기 + 차로운 프롬프트 강화 + world_context 서버 권위 — pge, 2026-06-17 12:24
- [`427bdac`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/427bdac05e353f45a0fee762f114a97b6558b77b) chore(prompts): world.py 신규 파일 누락 커밋 — pge, 2026-06-17 12:32
- [`0e82264`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0e82264847981b40867e696f6896aa2b746907aa) chore: 누락 파일 추가 — lyric 프롬프트 + DB 마이그레이션 2건 — pge, 2026-06-17 12:36

</details>

---

<a id="pr-110"></a>
## #110 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-17 11:45 · 머지 2026-06-17 12:00  
변경 파일 11개 (+544 / −83) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/110) · 머지 커밋 [`b2a4f43`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b2a4f43bbe4fe9b3f85517d137cf49bfb6b6090e)

<details><summary>PR 설명</summary>

## 작업 내용
메인 페이지 사이드바를 토글 버튼 방식으로 개편하고, 그 과정에서 발견한 CSS 클래스 충돌 버그를 수정했어. 또한 소설 완결 기능을 채팅/에디터/소설목록 3곳에 추가하고, 이어쓰기 시 작가 테마가 반영되지 않던 버그를 수정함.

## 변경 파일
- `frontend/src/pages/main/main.jsx`, `main.css` — 우측 작가 패널을 드래그 리사이즈 → 헤더 토글 버튼 방식으로 변경. `.panel-toggle-btn`/`.author-panel-slide` 클래스명이 `AuthorPanel.jsx`와 겹쳐 채팅·에디터 패널이 안 열리던 버그를 `main-` 접두사로 분리해 수정. 다크 테마 패널 배경 반투명 버그 수정(`--bg-main` → `--card-main`)
- `frontend/src/pages/chat/ui.jsx`, `ui.css` — 저장/완결 버튼 분리, 이어쓰기 시 `currentAuthorIdx`가 세션 로드 후 갱신 안 되던 버그 수정
- `frontend/src/pages/editor/ui.jsx` — 완결 버튼 추가 (확인 → 초안 저장 → `completeSession`)
- `frontend/src/pages/storylist/storylist.jsx`, `storylist.css` — 완결 버튼 추가, 완결작은 "수정하기"로 에디터 진입하도록 변경
- `backend/app/services/illustration.py` — Vertex 전환 후 남은 DALL-E 관련 주석·미사용 import 정리
- `docs/dev-logs/ygy_devlog.md` — 06-14~06-17 작업 기록 갱신
- `docs/프롬프트_구성_규칙.md`, `docs/제출/자기평가서_가연.md` — 문서 추가

## 테스트
- [x] 로컬에서 직접 확인함 (토글 버튼 동작, 채팅 패널 정상 오픈, 완결 버튼 3곳 플로우, 이어쓰기 작가 테마 복원)
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 7개</summary>

- [`f47aaaa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f47aaaa0b67fc71ac8470602aff2a3942a3dde34) fix(main): 사이드바 드래그→토글 버튼 전환 + 채팅 패널 CSS 충돌 수정 — fake150907, 2026-06-17 11:20
- [`6b3bb05`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6b3bb058da6264612ece498bdaf854289ce39848) feat(novel): 소설 완결 기능 추가 + 이어쓰기 작가 테마 미반영 버그 수정 — fake150907, 2026-06-17 11:21
- [`9c2e40a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9c2e40a49f23e2c90ac7cb6528a05a042cab0d00) chore(illustration): Vertex 전환 후 남은 DALL-E 주석·미사용 import 정리 — fake150907, 2026-06-17 11:22
- [`a74f39b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a74f39bb8a4900dfee5cb20467cad73dd44a7117) docs(devlog): 06-14~06-17 작업 기록 — 도움말 태그·삽화 Vertex 전환·사이드바 토글 개편·완결 기능 — fake150907, 2026-06-17 11:22
- [`a21d217`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a21d217dddbd640e319836ddb0481ccd6d4699cf) docs(prompts): 프롬프트 조립 구조·관련 파일 정리 문서 추가 — fake150907, 2026-06-17 11:24
- [`b88d678`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b88d678967ab0b06abf2cc09a17251c2dcabaa66) docs(제출): 자기평가서 — 가연 작성 — fake150907, 2026-06-17 11:24
- [`12ecf6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ecf6e7155aaf21c6d816e748e0f86ee73e08c0) Merge remote-tracking branch 'origin/dev' into nv-ygy110-fix2 — woawoal, 2026-06-17 11:58

</details>

---

<a id="pr-109"></a>
## #109 docs: 데모 시나리오 재설계 + 전체 기능 카탈로그 발굴

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-17 10:11 · 머지 2026-06-17 11:49  
변경 파일 9개 (+537 / −103) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/109) · 머지 커밋 [`aa5e097`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aa5e0971b201722b9a327ebc69afb71cecbb5d15)

<details><summary>PR 설명</summary>

## 변경 요약
프로젝트 전 디렉터리를 정독해 **숨은 기능까지 전수 발굴**하고, 데모/발표 자료에 반영.

### 신규
- `docs/기능_카탈로그.md` — 전체 기능 마스터 목록(⭐데모강추/🔍숨은기능/🟡환경의존 태깅)
  - 마이페이지 **13탭**(오늘의 작가 편지 56종·업적 12종·갤러리 24영상·위키 관계도/타임라인·취향 온보딩)
  - 채팅 3분 자동 리액션·AuthorPanel 태그 6종, 세계관 3D 패럴랙스·랜덤예시, 메인 VoicePopup
  - 백엔드 talking point: RAG 3종·멀티LLM 폴백·캐싱·4축 평가·화자검증 2겹

### 갱신
- `docs/데모_시나리오.md` — 7분 고정 → 풀버전+축약본, 설정검수 UI 라이브화 반영, 세계관 수정·집필형·읽기 디테일·마이페이지 숨은 기능 동선 편성

> 문서 전용 변경(코드 변경 없음).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 6개</summary>

- [`50642ab`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/50642abbe367c96308aa01d737d53c68b8653b8c) fix(storylist): DB 로딩/인증 미준비를 '작품 없음'으로 오인하던 것 수정 — woawoal, 2026-06-17 09:38
- [`aa8595f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aa8595f77f71c16aea502f6beb786da898bd75cc) docs(데모): 시나리오 전면 재설계 — 현존 기능 전수 반영 — woawoal, 2026-06-17 09:39
- [`612859f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/612859f31f4dda3758aef25639b96f49665eb5d0) docs(기능발굴): 전체 기능 카탈로그 신규 + 데모 시나리오에 숨은 기능 반영 — woawoal, 2026-06-17 10:11
- [`6bf2c13`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6bf2c13aad5ca8e470d3d37c037c0fe65540f464) docs: 팀 구성에서 신유득 제외 — 5인(백2·프2·AI1)으로 정정 — woawoal, 2026-06-17 11:09
- [`4409e09`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4409e097bcda184338b12b3c47b643a0fb19574c) feat(settings): 메인 사이드바 환경설정 — BGM·로딩영상 소리·작가 리액션 음성 조절 — woawoal, 2026-06-17 11:24
- [`634494c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/634494c2acd34066bc3316d963d87ca438fe7dca) docs: 토큰 스트리밍 '배포 대기'→'배포 완료' 정정 — woawoal, 2026-06-17 11:47

</details>

---

<a id="pr-108"></a>
## #108 docs: 발표자료·백엔드 문서를 현재 구현 기준으로 갱신

**❌ 닫힘** · @woawoal · `docs/jyj-pres-backend` → `dev` · 생성 2026-06-16 21:34 · 닫힘 2026-06-16 21:42  
변경 파일 7개 (+337 / −204) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/108)

<details><summary>PR 설명</summary>

## 무엇을
발표자료(11~19)와 backend 문서(README + docs/)를 **현재 구현 상태**에 맞게 갱신.

## 발표자료 (docs/발표자료.md)
- 11~19 섹션을 #105(검수 RAG 화면노출·토큰 스트리밍)·#106(다중화자)·세계관 수정 반영
- **평가지표**: 폐기된 문체 거품(17.33/18.33/+1.00) 제거 → 독립심판 실측값(기억 top-1 100%·모순 95%·개인화 +2.9·페르소나 82%)
- 자체평가에 정직한 한계표(TTFB·완료율·반영약함·GPT미비교) + Q&A 보강

## backend 문서
- **README**: PERSO/Ollama → Vertex Gemini·폴백체인, 엔드포인트 정정, AI 파이프라인·정량평가·Cloud Run 배포 섹션 신설
- **models.md**: 실제 스키마로 재작성(11테이블 + 누락 4: saved_sentence·user_chat_taste·user_taste_profile·illustration), head=l2m3n4o5p6q7
- **architecture.md**: llm.stream()·personalize·world_context 서버권위·검수 화면노출·delta 이벤트
- **api.md**: SSE delta 이벤트·삽화 API 섹션·world_context 무시 명시
- **setup.md**: .env 엔진 스위칭·폴백·멀티모달 키
- **coding-rules.md**: 브랜치 전략 실제화

문서 전용 변경(코드 무변경).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 1개</summary>

- [`47e591c`](https://github.com/woawoal/NodeVelture/commit/47e591cdaf152df71c5b6dac340336aec5ea8fe1) (원본) docs: 발표자료·백엔드 문서를 현재 구현 기준으로 갱신 — woawoal, 2026-06-16 21:34

</details>

---

<a id="pr-107"></a>
## #107 fix(loading): 로딩 오버레이 핑크 비침 제거 (어두운 반투명+블러)

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-16 17:55 · 머지 2026-06-16 22:45  
변경 파일 20개 (+603 / −1426) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/107) · 머지 커밋 [`d3044cd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d3044cd34ab68daa6110993ba7aab645ca7f85a4)

<details><summary>PR 설명</summary>

## 변경
소설목록 등 새로고침 시 로딩 화면에 핑크 테마 배경이 비치던 문제 수정.

- LoadingVideo 오버레이를 흰 불투명(`#f4f3f7`) → **어두운 반투명(`rgba(18,16,26,.72)`) + backdrop-blur(10px)** 로 변경
- 뒤 페이지(테마색)를 어둡게 가려 핑크/앰버가 안 비침 (흰 반투명은 밝은 핑크가 비쳐 불투명으로 막았던 것 → 어두운 반투명은 안 비침)
- 공용 컴포넌트라 소설목록·읽기 등 **전 로딩화면**에 일관 적용

## 비고
- 프론트 변경 → 머지 후 Vercel 빌드 + Production 승격 필요
- #105 머지 후 추가된 단일 커밋(`447aad2`)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 8개</summary>

- [`447aad2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/447aad29b2f00a5cf6a7833013109da9d6461f45) fix(loading): 로딩 오버레이를 어두운 반투명+블러로 — 테마 핑크 비침 제거 — woawoal, 2026-06-16 17:53
- [`22a15c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/22a15c90463bd421337debab93bdee5aaa1b7af8) docs(제출): 종합 테스트케이스 @멘션 의미 정정 — '조연 빙의'(내가 그 인물 대사) 기준으로 재설계 — woawoal, 2026-06-16 21:31
- [`6ec1248`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6ec124881eaca5ec050cb0c0f7b1300be9d36f40) docs: 발표자료·백엔드 문서를 현재 구현 기준으로 갱신 — woawoal, 2026-06-16 21:43
- [`5ec1515`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5ec1515a7caca0df7fcc6e90f7e73b00430cfe37) fix(consistency): 설정검수 오탐 제거 — 같은 대상·직접충돌만 — woawoal, 2026-06-16 21:53
- [`57a886f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/57a886f3dda56b398fbc0b1a7896242b9be1f681) fix(proofread): 채팅 교정 잔존 제거 — 이번 입력 것만 표시 — woawoal, 2026-06-16 21:53
- [`b85c61b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b85c61bed676a2362bfe3be08601faf82c5dde34) docs(제출): 자기평가서 — 윤정 갱신 + 건혁 추가 — woawoal, 2026-06-16 22:08
- [`42efd3b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/42efd3ba9404b0cffd4573be600aad34dd66211c) docs(제출): 팀 회고서 — 역할분담→기능담당제 전환 + 현행화 — woawoal, 2026-06-16 22:17
- [`fbf24bc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fbf24bc3e1daf43ca4247cdbf2636ce4bbb6f0b4) docs(발표): 발표자료 재조립 — 필수목차 순서 정렬 + 누락 3종 추가 — woawoal, 2026-06-16 22:44

</details>

---

<a id="pr-106"></a>
## #106 Feature/pge : fix(chat): 다중 AI 인물 화자 오배정 수정

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-16 14:01 · 머지 2026-06-16 16:01  
변경 파일 4개 (+120 / −24) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/106) · 머지 커밋 [`8ced19a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8ced19a64b87e17a5c5f6bb8e540cd510dd3a798)

<details><summary>PR 설명</summary>

## Summary

- **다중 인물 화자 오배정 근본 원인 수정**: 프론트가 `등장인물:` 포맷으로 world_context를 전송할 때 `_extract_ai_char_names`가 `[AI 서술 인물...]` 헤더만 인식해 항상 `[]` 반환 → `_resolve_speaker`가 `""` 반환 → UI에서 첫 번째 조연 이름(민재 등)으로 fallback되던 버그 수정
- `_extract_ai_char_names` / `_extract_protagonist_name`: 백엔드 포맷 + 프론트 포맷 모두 파싱하도록 확장
- 다중 인물 화자 선택 규칙 추가: personality의 직업·역할 정보 기반 speaker 자동 배분 (직원/알바 → 서비스 대사, 손님/단골 → 서비스 불가)
- `_build_world_context` 힌트 추가: 다중 AI 인물 시 맥락 기반 역할 힌트 주입

## Test plan

- [ ] 서윤(카페 직원) + 민재(카페 단골) 설정 시 커피 서빙 대사가 서윤 말풍선으로 나오는지 확인
- [ ] UI 말풍선 이름 배지가 LLM 출력 speaker와 일치하는지 확인 (이전엔 항상 첫 조연 이름 표시)
- [ ] 단일 AI 인물 세계관에서 정상 동작 확인 (회귀 없음)

</details>

<details open><summary>커밋 4개</summary>

- [`fc2a1d9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fc2a1d9cb2536aa2a91d09d85d9c5b2b40dd21f1) fix(chat): 다중 AI 인물 화자 오배정 수정 — pge, 2026-06-16 13:58
- [`fcda9fd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fcda9fd48b157ebf5887b2026071bcda70fe3bd6) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-16 13:58
- [`3f4bc15`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f4bc1588445f3865741fabd7823bd6f79e1262d) fix(chat): done 이벤트 id 교체로 인한 타이핑 애니메이션 리셋 수정 — pge, 2026-06-16 15:15
- [`6585773`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/658577315611e29dfc372e4d2719d302c0f8869e) fix(chat): 주인공 화자 말풍선 레이아웃 + 세계관 설명 textarea 확장 — pge, 2026-06-16 15:41

</details>

---

<a id="pr-105"></a>
## #105 feat: 설정 검수 RAG UI 노출 + 김도현 스트레스 테스트 케이스

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-16 13:56 · 머지 2026-06-16 17:53  
변경 파일 22개 (+1385 / −230) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/105) · 머지 커밋 [`0d44857`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d44857f63ece782b7b8cbbdcfdd0f1e152b7def)

<details><summary>PR 설명</summary>

## 변경 내용

### 설정 검수 RAG UI 노출 ⭐
"AI가 설정 모순을 잡아준다"를 화면에서 보이게 — 차별점 시각화.
- 스트림 요청에 `check_consistency` 전송 (그동안 미전송이라 검수가 계산만 되고 안 떴음)
- 모순 발견 시 **비차단 경고 배너** (설정 ↔ 충돌 · 심각도) + 닫기
- **🔍 검수 ON/OFF 토글** (기본 ON, localStorage 기억)
- 백엔드 `consistency.check {established, conflict, severity}` 와 정합 — **백엔드 재배포 불필요**(프론트만 배포되면 동작)

### 테스트 케이스 문서
- `docs/제출/테스트케이스_김도현_스트레스.md` — 캐릭터 지시문·RAG(기억·검수)·장르가드·오류내성 점검 시나리오

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 12개</summary>

- [`688ad35`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/688ad359c2a4a7ff79493eba08394708d124f534) feat(world): 세계관 수정 기능 — soft/hard 가드 + 캐릭터 보강·이름잠금 — woawoal, 2026-06-16 13:11
- [`f958b73`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f958b73b2c29d846f03c3ca91108505f4cea6e91) docs: 배포 명령 보강 + TTFB 실측 갱신 + 자기평가서 업데이트 — woawoal, 2026-06-16 13:18
- [`35aff32`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/35aff3234ae3225193a23aba7d25a8b42e0e67e1) feat(consistency): 설정 검수 RAG UI 노출 — 모순 경고 배너 + 🔍 토글 — woawoal, 2026-06-16 13:50
- [`e206297`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e206297ca9ab207ff80d9e87cdac317c43ee8ed9) docs(제출): 김도현 스트레스 테스트 케이스 — 지시문·RAG·장르가드·오류내성 — woawoal, 2026-06-16 13:50
- [`4966108`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4966108924b443b85a36171e1d7970c023ff24e8) feat(world): 세계관 수정 — 집필형 진입 버튼 + 공백 수정 + 들어온 모드 복귀 — woawoal, 2026-06-16 14:03
- [`0d645db`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d645db355a929582b5c006f1d7cba62333770b4) perf(stream): SSE 토큰 스트리밍 — narration 생성 즉시 delta로 흘려 체감 TTFB↓ — woawoal, 2026-06-16 14:33
- [`88e37bb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/88e37bbc6ec1b1946c05e65b1bd0409e18b7535c) docs(정량근거): CER 0.071 실측 반영 + SSE 토큰 스트리밍 '구현 완료(배포대기)'로 갱신 — woawoal, 2026-06-16 14:33
- [`4071937`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4071937e3ddf0b3d6057b464abdf28d6f3656013) docs: devlog 2건(06-16/06-15 이어서4) + 데이터 흐름 문서 2종 — woawoal, 2026-06-16 14:45
- [`fe1c147`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fe1c147ecbaa99eedd55b07dd555735f4c588d31) chore(docs): data-flow 문서 제거 — 가은님 dev판(b5c4018)과 중복 — woawoal, 2026-06-16 15:44
- [`7e4124c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7e4124c0ddfa178c88bf26b419751f0bdb03b188) fix(chat): narration } 누수 정리 + 읽기 맨위로 버튼 — woawoal, 2026-06-16 15:52
- [`5c56027`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5c560271343cb0f8d4e6d8e7a8345877eddf6f67) docs(scrum): 2026-06-16 스크럼 — RAG 한계 진단 & 방향 재정렬(아마추어 작가 특화) + 인덱스 갱신 — woawoal, 2026-06-16 17:31
- [`ce97ca3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ce97ca34e8c5a8efae1fd3b1edb457ab21766a7e) docs(제출): 종합 테스트케이스(심야라디오) 신규 + 김도현 케이스 보정(인물 규칙→행동 지시문) — woawoal, 2026-06-16 17:31

</details>

---

<a id="pr-104"></a>
## #104 feat(pge): 솔로 신호 수정 · 피드백 개선 · UI 조정

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-16 11:55 · 머지 2026-06-16 12:05  
변경 파일 8개 (+502 / −6) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/104) · 머지 커밋 [`9b02ffe`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9b02ffe29898234254c8154c590b4f54993d4fed)

<details><summary>PR 설명</summary>

버그 수정

_SOLO_NARR 솔로 신호를 과거형으로 좁혀 "아무도 없단듯이" 같은 비유 표현 오감지 방지 → 등장인물 대사 누락 문제 해결
기능 개선

build_feedback_prompt()에 story_summary 주입 — 서사 단계(절정/전개 등)를 인식한 피드백 가능
UI

AI 캐릭터 지시문 input → textarea 확장 (세계관 특별 규칙과 동일 크기)
placeholder CSS 희미하게 조정
새 기능 (이전 커밋)

OpenAI gpt-image-1 삽화 생성 (/illustrations/generate-openai) + Gemini 병렬 버튼
나레이션 솔로 신호 코드 레벨 차단
주인공 독백 허용 (speaker 필드) + bubble--monologue (점선 + 이탤릭)
기타

author2/bgm.mp3 교체
데이터 흐름 문서 추가 (chat-data-flow.md, feedback-data-flow.md)

</details>

<details open><summary>커밋 3개</summary>

- [`b5c4018`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b5c401813b16029846261caeb1ade46893b1a7a6) fix(chat): 솔로 신호 비유 오감지 수정 + 피드백 프롬프트 줄거리 추가 + 캐릭터 지시문 textarea 확장 — pge, 2026-06-16 11:45
- [`0c19f34`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0c19f34b1bfa6592945d7915a52dfa439d557532) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-16 11:45
- [`6350cc5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6350cc5ae110aeb97f572fad79f33571ec7b8c46) asset: author2 bgm.mp3 교체 — pge, 2026-06-16 11:54

</details>

---

<a id="pr-103"></a>
## #103 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-16 11:18 · 머지 2026-06-16 11:24  
변경 파일 9개 (+421 / −4) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/103) · 머지 커밋 [`768b7c7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/768b7c746fd31495f75e53e1a2ca04ff46c15a1a)

<details><summary>PR 설명</summary>

## 작업 내용
작가별 BGM 시스템을 추가하고 환경설정에서 BGM 및 비디오 볼륨을 제어할 수 있도록 구현했습니다.
페이지 이동 및 새로고침 시에도 재생 상태와 재생 위치가 유지되도록 개선했습니다.

## 변경 파일
- `frontend/src/components/BgmPlayer.jsx`
  - 작가별 BGM 재생 기능 추가
  - 재생 상태 및 재생 위치 저장 기능 구현
  - 테마 변경 시 작가별 BGM 자동 전환 적용

- `frontend/src/pages/mypage/mypage.jsx`
  - 환경설정에 BGM 재생/일시정지 기능 추가
  - BGM 볼륨 조절 기능 추가
  - 비디오 볼륨 조절 기능 추가

- `frontend/src/lib/videoVolume.js`
  - 환경설정과 연동될 수 있도록 기존 비디오 볼륨 관리 구조 활용

- `frontend/public/assets/author1~4/bgm.mp3`
  - 작가별 BGM 파일 추가

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- BGM은 작가 테마에 따라 자동 변경됩니다.
- 페이지 이동 및 새로고침 시 재생 상태와 재생 위치가 유지됩니다.
- 작가 변경 시에는 해당 작가 BGM을 처음부터 재생하도록 처리했습니다.
- BGM 컨트롤러 UI는 임시 제거하고 환경설정에서만 제어하도록 변경했습니다.

</details>

<details open><summary>커밋 2개</summary>

- [`3407b87`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3407b875acee04d041a152a350695991b09bf19f) feat: 작가별 BGM 시스템 및 환경설정 연동 추가 — Eichi2514, 2026-06-16 11:15
- [`a90e276`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a90e276b6e1484493e8116fbefac29cc2eff88c1) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-16 11:16

</details>

---

<a id="pr-102"></a>
## #102 feat(illus): OpenAI gpt-image-1 삽화 생성 + 나레이션 일관성 + 독백 버블

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 22:51 · 머지 2026-06-15 23:01  
변경 파일 11개 (+490 / −21) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/102) · 머지 커밋 [`8f68d71`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8f68d719103218e90bbe76b2223a4ea7af6d458c)

<details><summary>PR 설명</summary>

[삽화 생성 — OpenAI]
- backend/app/services/illustration_openai.py 신규 · STYLE_WATERCOLOR / STYLE_ROMANCE / STYLE_FANTASY / STYLE_GHIBLI / STYLE_WEBTOON 프리셋 · NEGATIVE_STYLE(애니·지브리 방지) 프롬프트 포함 · settings.OPENAI_API_KEY 사용(os.getenv 대신)
- POST /sessions/{id}/illustrations/generate-openai 엔드포인트 추가 · scene_description + style_names 조합 지원
- read.jsx: 삽화 모달에 "Gemini로 생성" / "OpenAI로 생성" 버튼 병렬 제공
- illustrationApi.js: generateIllustrationOpenAI(sessionId, styleNames, sceneDescription) 추가

[나레이션 일관성]
- story.py OUTPUT_RULES: 장면 존재 규칙 강화 · 나레이션에 없는 인물을 speaker로 쓰면 안 된다는 규칙 명시
- chats.py generate(): 사후 강제 검사 추가 · 나레이션에 '혼자/아무도 없' 등 솔로 신호 있으면 조연 speaker 코드 레벨 차단

[speaker 구조 변경]
- _resolve_speaker(): 주인공 이름도 speaker로 허용(혼자 장면 독백용)
- protagonist_rule: 조연 있을 때는 조연만, 혼자 장면에서만 주인공 speaker 허용
- story.py: speaker 필드 설명 업데이트

[독백 버블]
- bubble--monologue 클래스 추가(점선 테두리 + 이탤릭 + 반투명)
- 독백 배지에 💭 아이콘

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`942f68a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/942f68adeffbcfc62c2e0c30e173e8970f7079a4) feat(illus): OpenAI gpt-image-1 삽화 생성 + 나레이션 일관성 + 독백 버블 — pge, 2026-06-15 22:49

</details>

---

<a id="pr-101"></a>
## #101 docs/eval: 발표 제출 산출물 + 호출로그 요약 + 정량(기억·모순) 측정

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-15 21:16 · 머지 2026-06-16 11:00  
변경 파일 26개 (+1858 / −56) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/101) · 머지 커밋 [`7229a01`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7229a01e60e6907537c9728eb3c4a87d9c802a08)

<details><summary>PR 설명</summary>

## 변경 내용
PR #95 머지 이후 누적된 작업을 새 PR로 정리.

### 발표 제출 산출물 (`docs/제출/`)
- **페르소나 카드**(작가 4인) — personas.py 기반
- **호출 로그 요약** — `api_logs` 실데이터(256콜·865K토큰·$0.15·1콜 평균 $0.0006, 엔진별 분포·해석)
- **팀 회고서 / 자기평가서** 초안
- `backend/scripts/usage_summary.py` — 호출 로그 집계 재현 스크립트

### 발표 자료
- `발표자료.md` 상단에 **제출 체크리스트**(필수 목록 + 우리 현황) 추가
- jyj 개발일지 갱신(음성 리액션·문맥 리액션·머지 해결)

### 정량 평가
- 기억 RAG·모순 탐지 정량화 + 공정 베이스라인·독립 심판
- 모순 탐지 난이도별(명백/미묘) 확장

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 11개</summary>

- [`ee9a294`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ee9a29467c1bbad50d05921ec009fd092fce7f29) feat(eval): 기억 RAG·모순 탐지 정량화 + 공정 베이스라인·독립심판 — woawoal, 2026-06-15 20:32
- [`e49c015`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e49c0157fab47f331f4dfa13d641487e8794ebdb) feat(eval): 모순 탐지 정량 — 난이도별(명백/미묘) 확장 — woawoal, 2026-06-15 21:01
- [`4ac6eca`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4ac6ecab9b06d22c85ab7a50b22ed224d7dc48c9) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-15 21:13
- [`5f5b8d4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5f5b8d4c8db96af4c80012a5b86004921699cab0) docs(제출): 발표 제출 산출물 + 호출로그 요약 스크립트 — woawoal, 2026-06-15 21:15
- [`02a3115`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/02a3115fa41fb277a12acd725dc27a7c7f856038) docs: 발표자료 상단에 제출 체크리스트 추가 + jyj 개발일지 갱신(음성 리액션·문맥 리액션·머지 해결) — woawoal, 2026-06-15 21:15
- [`723e148`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/723e148f6a594fcce74843486038ab12c0318414) test(eval): 측정 엄밀화 — 동어반복·출제편향 제거 — woawoal, 2026-06-15 21:51
- [`45bbb44`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/45bbb44ef7ce1fc5947f67d62fbb67d56918c78f) fix(prompt): 작가 피드백·취향추천에 세계관 정합성 가드 — woawoal, 2026-06-15 22:56
- [`92574ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/92574ce97ed0cffc954664bc17836ea1f50f04be) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-16 09:14
- [`dbf3321`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dbf33219ef4e2abb5e3a903becf1c54135632ac1) feat(rag): 취향저격 개인화 RAG + 인과 e2e — woawoal, 2026-06-16 09:49
- [`0660756`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/066075630aa9dce4e76be6fcc0b42782cc1ed604) feat(genre-guard): 장르 밖 요소 감지 — 페르소나 유지 + 비차단 '도입/유지' 칩 + 선택 기억 — woawoal, 2026-06-16 09:59
- [`35d5827`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/35d5827a76b3d7e5bf2081149301e12cd5db1f95) perf(stream): DB저장·요약을 reply 뒤로 미뤄 TTFB 단축 + 균형 테스트셋 — woawoal, 2026-06-16 10:51

</details>

---

<a id="pr-100"></a>
## #100  fix(chat/ui): 히스토리 복원 말풍선 수정 + AuthorPanel 빌드 오류 수정

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 21:03 · 머지 2026-06-15 21:08  
변경 파일 6개 (+406 / −31) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/100) · 머지 커밋 [`69558d6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/69558d61d4b25b91de584c69d7f13dc40f93e357)

<details><summary>PR 설명</summary>

602d765 — 말풍선 복원 버그·novels.py·eval/ 추가
9234f61 — AuthorPanel JSX 따옴표 빌드 오류 수정

</details>

<details open><summary>커밋 2개</summary>

- [`602d765`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/602d765bfb4d105d2e8b2890ec45b9010ed309db) fix(chat): 히스토리 복원 시 AI 대사 말풍선 누락 수정 + 집필형 변환 LLM 제거 + 취향추천 따옴표 정규화 — pge, 2026-06-15 20:54
- [`9234f61`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9234f61154ba1a4794a8828110561e94f6fa5dba) fix(ui): AuthorPanel JSX 속성값 곡선따옴표 → 직선따옴표 (Vite OXC 파싱 오류 수정) — pge, 2026-06-15 21:02

</details>

---

<a id="pr-99"></a>
## #99 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-15 19:54 · 머지 2026-06-15 20:14  
변경 파일 3개 (+87 / −14) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/99) · 머지 커밋 [`a8851c0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a8851c0dab7d9bf0ce80aa833ee6407c183c7189)

<details><summary>PR 설명</summary>

## 작업 내용

작가 리액션 영상 기능 시연을 위한 이스터에그 트리거를 추가했습니다.

특정 키워드 입력 시 지정된 리액션 영상과 대사가 재생되도록 구성하여 시연 중 원하는 리액션을 안정적으로 확인할 수 있도록 개선했습니다.

## 변경 파일

* `frontend/src/pages/chat/ui.jsx`

  * 작가 리액션 시연용 이스터에그 키워드 추가
  * 키워드 입력 시 리액션 영상 및 대사 강제 재생 기능 구현
  * 키워드가 포함된 경우 실제 전송 내용에서는 자동 제거되도록 처리
  * 작가별 리액션 대사 분기 추가

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* 시연 및 기능 검증을 위한 이스터에그 기능입니다.
* `/start`, `/tension`, `/joy`, `/delay`, `/read` 키워드를 포함한 입력 시 지정된 리액션이 재생됩니다.
* 일반 사용자 입력 흐름 및 기존 감정 분석 기반 리액션 기능은 유지됩니다.

</details>

<details open><summary>커밋 5개</summary>

- [`8498085`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8498085023fd95873d4a9f0d39d13d3af364fd8f) feat: 작가 리액션 영상 시연 기능 추가 — Eichi2514, 2026-06-15 19:08
- [`f8718cc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f8718cced99acf4e0a1ad61f79bf7e2061b7a058) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-15 19:18
- [`271bf80`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/271bf80e2b2e57cfa5e619e9e17d979aa85a9665) Merge branch 'develop' into feature/ygh — Eichi2514, 2026-06-15 19:53
- [`b24e143`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b24e143f2d793b8ff36a0f2b722318bd069d9eac) Merge remote-tracking branch 'origin/dev' into HEAD — t, 2026-06-15 20:02
- [`ddb7ce5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ddb7ce5b2588ddf930bc6557bf538af5cccce8ea) fix(chat): 첫 채팅이면 무조건 /start 데모 리액션 복구 — woawoal, 2026-06-15 20:11

</details>

---

<a id="pr-98"></a>
## #98 fix(chat): 참여형 메시지 삭제 시 DB까지 반영 — 집필형 전환 후에도 삭제 유지

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 17:25 · 머지 2026-06-15 17:31  
변경 파일 3개 (+52 / −10) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/98) · 머지 커밋 [`3a2936f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3a2936f7199562da8170e254d0fdb4bfff637ff8)

<details><summary>PR 설명</summary>

- DELETE /chats/{chat_id}/messages/{message_id} 엔드포인트 추가
- sendMessage 응답에서 user 메시지 real UUID 수신 후 프론트 state 업데이트
- stream done 이벤트에 ai_dialogue real UUID 포함, 프론트 state 업데이트
- handleDeleteMsg: DB 삭제 API 호출 추가 (낙관적 UI 유지)

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`82a090b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/82a090b1299dab138fe3ae97038f6f5801118300) fix(chat): 참여형 메시지 삭제 시 DB까지 반영 — 집필형 전환 후에도 삭제 유지 — pge, 2026-06-15 17:21

</details>

---

<a id="pr-97"></a>
## #97 feat(pge): @등장인물 말풍선 분리 + 주인공 대사 추천(protagonist_dialogue) + dev 머지

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 15:45 · 머지 2026-06-15 15:54  
변경 파일 17개 (+1407 / −1671) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/97) · 머지 커밋 [`93d5c1e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/93d5c1ed7b47fd713a96b9cbf1a9e76922bf9428)

<details><summary>PR 설명</summary>

[기능]
- @조연 입력 시 isSideChar 플래그 → 왼쪽 캐릭터 버블
- @주인공 입력 시 AI가 주인공 대사 추천(protagonist_dialogue) + AI 캐릭터 반응 생성
- Bubble 컴포넌트 3분기 렌더링(isSideChar / protagonist_dialogue / 기본)
- dialogues 테이블 speaker 컬럼 추가 (migration: l2m3n4o5p6q7)

[프롬프트]
- OUTPUT_RULES에 protagonist_dialogue 필드 추가
- protagonist_rule 3분기: 혼자 장면(_is_solo) / 주인공 발화 / 일반
- 장면 존재 규칙(dev) + protagonist_dialogue 지시 통합

[dev 머지]
- 혼자/독백 장면 _is_solo 감지 및 나레이션 전용 처리
- 장면 존재 규칙(부재 인물 대사 금지)
- proofread 개선, 정량 측정 스크립트, UI 업데이트

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`ab6d661`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ab6d66162bba8243fe3b0ec7cc7d56a468e3d1fe) feat(pge): @등장인물 말풍선 분리 + 주인공 대사 추천(protagonist_dialogue) + dev 머지 — pge, 2026-06-15 15:44

</details>

---

<a id="pr-96"></a>
## #96 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-15 15:16 · 머지 2026-06-15 15:23  
변경 파일 9개 (+176 / −99) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/96) · 머지 커밋 [`c45debe`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c45debeec19b858b650383d91025a0c5f31b0683)

<details><summary>PR 설명</summary>

## 작업 내용

* 신규 회원가입 시 사용자 정보가 DB에 저장되지 않는 동기화 오류를 수정했습니다.
* 로딩 영상 재생 및 로드 방식을 개선하여 사용자 경험을 개선했습니다.
* 소설 읽기 페이지 북마크 상태 저장 기능과 Toast UI 디자인을 개선했습니다.

## 변경 파일

* `backend/app/...`

  * 사용자 동기화 스키마 이메일 타입 수정 (`EmailStr → str`)
  * 신규 회원 DB 동기화 오류 해결

* `frontend/src/components/toast/*`

  * Toast 알림창 배경 이미지 적용
  * 텍스트 표시 위치 및 레이아웃 조정

* `frontend/src/pages/novel/*`

  * 북마크 상태 LocalStorage 저장 기능 추가

* `frontend/src/components/loadingVideo.jsx`

  * 로딩 영상 최소 재생 시간 조정
  * 로딩 UX 개선

* `frontend/public/assets/alert.png`

  * Toast 알림창 배경 이미지 추가

* `frontend/public/index.html`

  * 로딩 영상 preload 설정 추가

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* Neon Auth 사용자 정보와 프로젝트 DB 동기화 과정에서 이메일 검증 규칙 충돌이 발생하여 동기화 스키마를 수정했습니다.
* 로딩 영상 재작업으로 대사 시작 시점이 변경되어 최소 재생 시간을 5초로 조정했습니다.
* Toast UI는 기존 기능을 유지한 상태에서 디자인 및 레이아웃만 개선했습니다.

</details>

<details open><summary>커밋 2개</summary>

- [`c701a9b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c701a9b59873ec2b413f5c116ac0f3c21be5924e) fix: 회원 동기화 오류 수정 및 로딩 UX 개선 — Eichi2514, 2026-06-15 15:12
- [`609852c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/609852c2f2f67b2d28deb8d6b21ed8f7eb2659cf) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-15 15:14

</details>

---

<a id="pr-95"></a>
## #95 docs: 3주차 할 일 체크 + 정량평가 실행가이드/결과 정리

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-15 15:04 · 머지 2026-06-15 19:57  
변경 파일 12개 (+630 / −139) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/95) · 머지 커밋 [`b94bb8e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b94bb8eb8e6da228fabc49e3a0a65f53c9d104fe)

<details><summary>PR 설명</summary>

## 요약
발표 주차(3주차) 문서 현행화.

## 변경
- **업무분담.md** — 📅 3주차 할 일(월~금) 추가 + **실제 진행 기준 체크**(end-to-end 안정화·기능추가·측정법 [x], 프롬프트 freeze·평가표·발표자료 [~], 시연영상·리허설·보고서 [ ]). PERSO→Vertex 치환 명시.
- **발표_정량근거.md** — "정량 평가 실행 가이드 & 결과(블랙박스/API)"로 재구성: 검문소 파이프라인(텍스트→G-Eval / 음성→CER / 로그→TTFB·완료율, 영상 없음 → LSE 제외) + 테스트셋 + 측정 코드 + **최종 평가표(실측)** + 차별점(RAG ON/OFF) 부록.

## 실측 (평가표)
- G-Eval 문체 4.67 / 완성도 18.33 / 기억 회상 ON / 검수 탐지 ✅
- 완료율 65.2% ⚠️ · TTFB p50 8.7s ❌(완성 후 1회 전송=전체 응답시간, 개선계획 문서화) · CER·MOS ⏳

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 9개</summary>

- [`0b7b3c0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0b7b3c046f83c075dcee2f0f96a0a1b1f180cf6e) docs: 업무분담 3주차 할 일 추가·진행 체크 + 정량근거 실행가이드/결과 재구성 — woawoal, 2026-06-15 15:04
- [`3359997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3359997d7d4dc2211365f3a232ddb049f6c0a198) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-15 15:23
- [`2c63bb1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2c63bb13658da7951b65cb5d331cec20aa301a23) docs(README): 삽화 생성(Vertex 비전)·화자 고정·문장 추천·능동경고·집필형 반영 + 구조 현행화 — woawoal, 2026-06-15 15:36
- [`5d36af1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5d36af161018a648f6ccb7540162b1497e587214) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-15 16:34
- [`2a014fa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2a014fa3d495a621447ee5545a0945465e92a0e7) feat(tts): 작가 리액션 음성 — Vercel 서버리스 함수로 ElevenLabs 프록시 + 🔊 토글 — woawoal, 2026-06-15 16:52
- [`00e1637`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00e163722e0e6c5dbfda1f815f58771fe127e60e) docs(scrum): 스크럼 노트 업데이트 — woawoal, 2026-06-15 16:52
- [`b861463`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b86146373a2241679582df8ab276b5bd73c0a22d) docs(scrum): 2026-06-15 강사님 피드백 냉철 분석본 추가 — woawoal, 2026-06-15 17:14
- [`0ca787c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0ca787c56092d103d1420a3079bb2d5726afae7f) feat(reaction): 작가 리액션을 사용자입력+작가답변 문맥 기반 LLM 생성으로 — 감정 매칭·작가말투 — woawoal, 2026-06-15 17:19
- [`7e2a878`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7e2a878946183ee984f3e43f637609e85c24ccb7) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-15 19:53

</details>

---

<a id="pr-94"></a>
## #94 fix(chat): 멀티워드 화자 이름 보존 + 정량 측정 스크립트 + 발표자료

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-15 10:56 · 머지 2026-06-15 14:43  
변경 파일 16개 (+871 / −99) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/94) · 머지 커밋 [`9385c32`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9385c325cc507c7f7b97deda7851097cc9847dc1)

<details><summary>PR 설명</summary>

## 요약
화자 멀티워드 이름 버그 수정 + 정량 평가 측정 스크립트 + 발표 자료 일괄.

## 변경 내용
### fix(chat) 57bca71
- **멀티워드 등장인물 이름 보존**: 화자 추출 정규식 `[^\s(]+`이 공백에서 끊겨 `편의점 점장`→`편의점`, `박 영감`→`박`으로 잘리던 것 수정. ` (`(역할) 또는 `:` 앞까지 전체 캡처. → L1 화자 검증·L2 프롬프트·@화자지정이 정확한 전체 이름 사용.
- `models/__init__`에 **SavedSentence 등록**(누락 보완 — Illustration 때와 동일). 미등록 시 일부 모델만 import하는 스크립트가 ORM 관계 해석 실패.

### feat(eval) d3d175b
- 정량 평가표의 ⏳ 행을 채우는 측정 스크립트: `completion_rate.py`(완료율) · `ttfb_eval.py`(TTFB p50/p95) · `cer_eval.py`(CER, Whisper).
- 라이브 실측: **완료율 65.2%(30/46)**, **TTFB p50 8.7s**(완성 후 1회 전송 = 전체 응답시간, 개선계획 문서화).

### docs c2a3cf8
- **발표자료.md** 신규(35분: 발표 28 + 시연 7, 가이드 요구사항 매핑)
- **데모_시나리오.md** 7분 개편(삽화 생성·화자 고정·@멘션 올바른 사용 반영)
- **발표_정량근거.md** 공식 평가표(검문소 방식 G-Eval·CER·TTFB·완료율) + 실측 반영

## 검증
- `py_compile` ✓ / 화자 정규식 단위테스트 ✓ (편의점 점장·박 영감 보존)
- 백엔드·프론트 E2E 통과(GET 18종 200·스트림·삽화·빌드)
- 백엔드 재배포 진행 중 → 라이브 멀티워드 화자 검증 예정

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 11개</summary>

- [`57bca71`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/57bca71601712c77fae31f2dfabfcaaf25fe117d) fix(chat): 멀티워드 등장인물 이름 보존 — 화자 추출 정규식이 공백서 끊겨 '편의점 점장'→'편의점' 되던 것 수정 + models/__init__ SavedSentence 등록 — woawoal, 2026-06-15 10:52
- [`d3d175b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d3d175b07f3959ac48de7b5b0138d729e8588fe7) feat(eval): 정량 측정 스크립트 — 완료율/TTFB/CER — woawoal, 2026-06-15 10:52
- [`c2a3cf8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c2a3cf8bbc9baaa36ce449ff779424af91194dfd) docs: 발표자료(35분) 신규 + 데모 시나리오 7분 개편 + 정량근거 공식 평가표·실측 반영 — woawoal, 2026-06-15 10:52
- [`44af23e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/44af23ebdc48a34fbeb26d8c860bd8cb8a7b5fac) fix(chat): @멘션 주인공 화자지정 공고히 — 화자=주인공이면 '주인공이 아니라' 모순 제거, 주인공 발화로 분기 + devlog — woawoal, 2026-06-15 11:21
- [`f658faa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f658faa471e7d30e4ba5c5ac4a962c6a248c709a) style(chat): 작가 리액션 자막 존재감 강화(15→19px·완전흰색·진한 그림자) — woawoal, 2026-06-15 11:51
- [`6ad0972`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6ad097223afc93fd7ef3e7baafbadb95b5f00fe9) docs(데모): 💡문장추천·검수RAG·엔터테인먼트(리액션·TTS·취향저격) 비트 추가 + 시간 제약 완화 — woawoal, 2026-06-15 11:51
- [`98d7beb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/98d7beba769952d1e9eb439cbc7a8005146c0f4d) fix(prompt): 장면 존재 규칙 — 떠나거나 부재한 인물이 대사를 못 하게(나레이션 모순 방지) — woawoal, 2026-06-15 13:03
- [`4a79b1f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a79b1f058e6f1d9e97f65acc868cb6e7abbf121) fix(proofread): 문장부호 뒤 공백+따옴표(`다. "이제`) 정상 표기를 띄어쓰기 오탐에서 제외 — woawoal, 2026-06-15 13:58
- [`bb9d4be`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bb9d4beb06c8891678693afd84ff31df3465f5af) fix(prompt): 장면 존재 규칙 보강 — 인물이 함께 있을 때만 speaker 지정, 부재 시 나레이션만 — woawoal, 2026-06-15 13:58
- [`8c94093`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8c94093138d1c73e5491bfb5328ce55c2f6c44ef) fix(editor): 집필형 소설 로드·저장 상대경로(/api/v1) → API_BASE_URL — 프로덕션에서 변환된 소설 못 읽던 것 수정 — woawoal, 2026-06-15 14:35
- [`e1b0e50`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e1b0e501c38284fc393c39f75f08c8f7e3591652) docs: 06-15 현행화 — 혼자 장면 모순·화자 고정·삽화(Vertex) 반영 (devlog·기능정의서·PROJECT_STATUS·사용자시나리오) — woawoal, 2026-06-15 14:35

</details>

---

<a id="pr-93"></a>
## #93 feat(pge): 선택지 기반 추천 + Anti-Mirroring 강화

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 09:52 · 머지 2026-06-15 10:17  
변경 파일 3개 (+75 / −7) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/93) · 머지 커밋 [`afa9c4c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/afa9c4c47be5360a12fa6b129cb3cd9a0e6fb323)

<details><summary>PR 설명</summary>

## Summary

- 작가 AI 응답에 번호 선택지(`**1.`, `**2.` 패턴)가 감지되면 추천 자동 생성 대신 선택지 버튼을 표시, 사용자가 고른 선택지 내용 기반으로 추천 생성
- Anti-Mirroring Rule 강화: 패러프레이즈·단어 교체·구조 변형도 금지, narration 첫 문장을 사용자 입력에 없던 새 행동으로 시작하도록 명시

## Changed Files

| 파일 | 내용 |
|---|---|
| `backend/app/prompts/story.py` | Anti-Mirroring Rule 강화 (변형 재사용 금지, 첫 문장 규칙 명시) |
| `frontend/src/pages/chat/ui.jsx` | `parseNumberedChoices()` + `handleChoiceSelect()` + 선택지 버튼 UI |
| `frontend/src/pages/chat/ui.css` | `.author-choices`, `.author-choice-btn`, `.author-choice-selected` 스타일 |

## Test Plan

- [ ] 작가 AI에 선택지 없는 질문 → 기존처럼 `💡 제 추천은 이래요` 자동 생성
- [ ] 작가 AI에 선택지 있는 질문 → 버튼 표시, 추천 대기
- [ ] 선택지 버튼 클릭 → `✓ 선택지 이름` 표시 + 해당 선택지 기반 추천 생성
- [ ] 스토리 채팅에서 사용자 입력을 패러프레이즈한 narration이 나오지 않는지 확인

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 4개</summary>

- [`14eb749`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/14eb749d8e2c76c0b320252f3910ddf74424c2fc) refactor(pge): 입력 추천 suggestion 칩·버튼 제거 — pge, 2026-06-15 00:21
- [`1e686ff`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1e686ffa0c1774c8e99941cce7d0cb755e24f12e) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-15 09:27
- [`b96814c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b96814c10ba6da1b32f71fb839c0ccb6ada35924) feat(pge): 선택지 기반 추천 + Anti-Mirroring 강화 — pge, 2026-06-15 09:49
- [`edf853c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/edf853cb5feade487e580c4108ed7a2513ac23a1) fix(chat): 💡 입력추천(voice) 복구 — 선택지 추천과 공존 — woawoal, 2026-06-15 10:15

</details>

---

<a id="pr-92"></a>
## #92 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-15 09:51 · 머지 2026-06-15 09:55  
변경 파일 30개 (+59 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/92) · 머지 커밋 [`1532560`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1532560521e9e9f46632adf45393e0703f0cd74e)

<details><summary>PR 설명</summary>

## 작업 내용

작가 리액션 영상에 TTS 음성을 적용하고 영상별 재생 타이밍을 조정했습니다.
또한 로딩 화면에 작성 가이드 TIP을 랜덤으로 노출하는 기능을 추가했습니다.

## 변경 파일

* 리액션 영상 리소스 수정

  * 기존 음성 제거 및 TTS 적용
  * 영상별 립싱크 및 재생 타이밍 조정

* `frontend/src/components/loadingVideo.jsx`

  * 로딩 화면 TIP 랜덤 노출 기능 추가
  * 작성 가이드 자막 UI 추가

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* 총 24종의 작가 리액션 영상에 TTS를 적용했습니다.
* TTS 적용 과정에서 발생한 일부 음성 노이즈는 클립 재편집 및 페이드 적용을 통해 수정했습니다.

</details>

<details open><summary>커밋 3개</summary>

- [`a19cca2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a19cca2c9330604efc4d2f451281d84467b0e994) feat: 작가 리액션 영상 TTS 적용 및 로딩 가이드 추가 — Eichi2514, 2026-06-15 09:43
- [`f83680a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f83680a4fb4d4cae2e142f04ece56940a8a73a3d) feat: 작가 리액션 영상 TTS 적용 및 로딩 가이드 추가 — Eichi2514, 2026-06-15 09:44
- [`ff18489`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff184891ad7a6585c1bb103147494906f362a27f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-15 09:45

</details>

---

<a id="pr-91"></a>
## #91 feat(pge): 작가별 취향저격 추천 고도화 + suggestion 칩 제거

**❌ 닫힘** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-15 00:23 · 닫힘 2026-06-15 01:11  
변경 파일 1개 (+3 / −53) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/91)

<details><summary>PR 설명</summary>

## Summary

- 취향저격 추천(`/author/taste-recommend`) 시 담당 작가의 장르·방향 레이블을 프롬프트에 주입, `type` 필드를 자유 생성 → 작가별 고정 목록 내에서만 선택하도록 제한
- 최근 대화 소스를 DB(sync 지연) → Redis(항상 최신)로 교체, Redis summary도 우선 사용
- `getTasteRecommend` API에 `author_id` 파라미터 추가, 호출부에서 `currentAuthor.characterId` 전달

## Changed Files

| 파일 | 내용 |
|---|---|
| `backend/app/core/personas.py` | 4명 작가에 `taste_type_labels` 추가 (각 5종) |
| `backend/app/core/taste_recommend_prompt.py` | `{author_section}` 플레이스홀더 + `build_author_taste_section()` 함수 |
| `backend/app/api/v1/endpoints/author_chat.py` | `author_id` 요청 필드, Redis 기반 최근 대화/summary 조회, 프롬프트 주입 |
| `frontend/src/lib/chatApi.js` | `getTasteRecommend(chatId, userId, authorId)` 파라미터 추가 |
| `frontend/src/pages/chat/ui.jsx` | 호출 시 `currentAuthor.characterId` 전달 |

## Test Plan

- [ ] 백야(baekya) 채팅 → 취향저격 추천 카드 type이 `공포 고조 / 심리적 압박 / 불길한 복선 / 의심과 균열 / 침묵의 위협` 중 하나인지 확인
- [ ] 한여름(hanyeoreum) 채팅 → type이 로맨스 레이블인지 확인
- [ ] 추천 카드 3개가 서로 다른 방향(다른 type)으로 출력되는지 확인

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Additional Changes

- 💡 입력 추천 suggestion 칩·버튼 전체 제거 (dev 머지로 재등장한 것 재정리)
  - getSuggestions, getVoiceSuggestions import 제거
  - suggestions state, etchSuggestions() 함수 제거
  - 추천 칩 UI + 💡 버튼 제거

</details>

<details open><summary>커밋 1개</summary>

- [`14eb749`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/14eb749d8e2c76c0b320252f3910ddf74424c2fc) refactor(pge): 입력 추천 suggestion 칩·버튼 제거 — pge, 2026-06-15 00:21

</details>

---

<a id="pr-90"></a>
## #90 perf(worldview): 캐릭터 생성 병렬화로 세계관→chat 전환 지연 단축

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-14 23:50 · 머지 2026-06-15 01:03  
변경 파일 5개 (+144 / −31) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/90) · 머지 커밋 [`361348a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/361348a818421aa2dc240bc24b8368ac827693c8)

<details><summary>PR 설명</summary>

## 변경 내용
세계관 생성 → chat 전환이 느린 문제 중 **클라이언트 직렬 왕복**을 개선.

- `createWorldview`의 캐릭터 생성을 `for...of await`(직렬) → `Promise.all`(병렬)로 변경
- 캐릭터 N명을 동시에 생성 → 기존 `2+N` 직렬 왕복이 실질 **3왕복**으로 단축
- `Promise.all`은 입력 순서를 보존하므로 `find(role==='protagonist')`로 주인공 추적 로직 그대로 유지

## 참고
체감 지연의 가장 큰 요인은 Cloud Run 콜드 스타트라, 시연 시 `--min-instances=1`을 별도로 고려.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 8개</summary>

- [`31f39f3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/31f39f31d37961d1d56ef47872c88126c43f0370) fix(chat): 작가 응답 전면 실패 복구 — 스트림 generate() 내 speaker UnboundLocalError — woawoal, 2026-06-14 23:12
- [`6f99006`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6f99006f19f97e269554b811a64df6c7a791997a) perf(worldview): 캐릭터 생성 병렬화로 세계관→chat 전환 지연 단축 — woawoal, 2026-06-14 23:49
- [`ae2d361`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ae2d3615f8f578284a2c7ccf3345bdf4718f4075) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-14 23:56
- [`228592e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/228592e2c7335593d331a14d3488f8f09fe0eecd) feat(read): 삽화 저장 중 표시 — 버튼 '삽화 저장 중…'+비활성화, 저장 완료 후 모달 닫기 — woawoal, 2026-06-15 00:07
- [`7e773fc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7e773fcc83f317230de54b37a70cf8c12bcafc76) fix(read): 읽기 진행률 상단 고정 — position:fixed 진행 바+% 알약(상위 overflow-x:hidden 으로 sticky 깨짐 대응) — woawoal, 2026-06-15 00:24
- [`29cfaed`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/29cfaed360f30b0b65e9123c74482afd4617744b) fix(chat): 화자 흔들림 방지 2겹 — L1 출력화자 검증(_resolve_speaker)+L2 프롬프트 화자 고정 규칙 — woawoal, 2026-06-15 00:58
- [`02701c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/02701c2ce8d40261fae2fd5a088463463f36f52e) style(read): 읽기 진행률 우측 상단 '% 읽음' 라벨 제거(상단 진행 바만 유지) — woawoal, 2026-06-15 00:58
- [`879b05e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/879b05eaa50b6e0f8f8a4fdf60e84466234d7f98) docs(devlog): 06-15 진행분 — 채팅 핫픽스·화자 보강(L1·L2)·삽화 Vertex 전환·로딩 성능 — woawoal, 2026-06-15 01:01

</details>

---

<a id="pr-89"></a>
## #89 feat(pge): 작가별 취향저격 추천 고도화 + Redis 최신화

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-14 23:43 · 머지 2026-06-14 23:49  
변경 파일 5개 (+41 / −19) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/89) · 머지 커밋 [`e940ec7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e940ec78dc68b778755324ea2b0dbf25a16821e2)

<details><summary>PR 설명</summary>

## Summary

- 취향저격 추천(`/author/taste-recommend`) 시 담당 작가의 장르·방향 레이블을 프롬프트에 주입, `type` 필드를 자유 생성 → 작가별 고정 목록 내에서만 선택하도록 제한
- 최근 대화 소스를 DB(sync 지연) → Redis(항상 최신)로 교체, Redis summary도 우선 사용
- `getTasteRecommend` API에 `author_id` 파라미터 추가, 호출부에서 `currentAuthor.characterId` 전달

## Changed Files

| 파일 | 내용 |
|---|---|
| `backend/app/core/personas.py` | 4명 작가에 `taste_type_labels` 추가 (각 5종) |
| `backend/app/core/taste_recommend_prompt.py` | `{author_section}` 플레이스홀더 + `build_author_taste_section()` 함수 |
| `backend/app/api/v1/endpoints/author_chat.py` | `author_id` 요청 필드, Redis 기반 최근 대화/summary 조회, 프롬프트 주입 |
| `frontend/src/lib/chatApi.js` | `getTasteRecommend(chatId, userId, authorId)` 파라미터 추가 |
| `frontend/src/pages/chat/ui.jsx` | 호출 시 `currentAuthor.characterId` 전달 |

## Test Plan

- [ ] 백야(baekya) 채팅 → 취향저격 추천 카드 type이 `공포 고조 / 심리적 압박 / 불길한 복선 / 의심과 균열 / 침묵의 위협` 중 하나인지 확인
- [ ] 한여름(hanyeoreum) 채팅 → type이 로맨스 레이블인지 확인
- [ ] 추천 카드 3개가 서로 다른 방향(다른 type)으로 출력되는지 확인

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 1개</summary>

- [`d76faf8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d76faf85f83da43fe7b8777ef307754c4ed873fd) feat(pge): 작가별 취향저격 추천 고도화 + Redis 최신화 — pge, 2026-06-14 23:39

</details>

---

<a id="pr-88"></a>
## #88 perf(mypage): 내 서재 로딩 단축 + 운영 문서/배포 안전성

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-14 21:55 · 머지 2026-06-14 23:06  
변경 파일 12개 (+519 / −66) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/88) · 머지 커밋 [`f5f0010`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f5f00109ffa79daf0652ccd990e133b6b08eb1f5)

<details><summary>PR 설명</summary>

## 요약
'내 서재'(마이페이지) 로딩 지연을 진단·개선하고, 그 과정의 교훈과 배포 안전성을 문서화했습니다.

## 변경 내용
### 성능 (mypage)
- **dashboard 쿼리 최적화**: 독립 세션 병렬화를 시도했으나 Neon 커넥션 establish 경합으로 **역효과(6.9s→8.7s)** → 롤백하고 **단일 세션 + Novel 2쿼리→1쿼리 병합**으로 변경. 결과 **dashboard ~3.0s**로 안정.
- **프론트 캐시**: `profile`·`dashboard`·`stats`를 stale-while-revalidate 캐시 → **재방문 즉시** 표시. 느린 `voice-profile`(~1.8s)은 첫 화면에 불필요하여 백그라운드로 이동.

### 배포 안전성
- 표준 배포 명령(`--set-secrets`)에 **`FAL_KEY` 누락** 발견 → 전체 교체 특성상 다음 배포가 삽화 키를 삭제할 위험. 표준 명령에 `FAL_KEY=FAL_KEY:latest` 영구 추가.

### 문서
- `server-ops.md`: 마이페이지 로딩 성능 진단(병렬화 역효과·Neon ~2s floor·근본해결 방향) + 삽화 fal.ai 403(계정/크레딧 이슈) 기록
- `jyj_devlog.md`: 06-14 진행분(소설 변환 버그·교정 톤 가드·능동경고/삭제 등) 갱신

## 검증
- 백엔드 `py_compile` ✓ / 프론트 `npm run build` ✓
- Cloud Run 재배포 후 dashboard ~3.0s 실측 (리비전 00027)

## 알려진 미해결
- **fal.ai 403**(삽화): fal.ai 계정 크레딧/키 이슈 — 코드 정상, 키 담당자 대시보드 확인 필요
- **Neon 쿼리당 ~2s floor**: systemic, 발표 후 인프라 과제(pooled 엔드포인트/리전 정렬)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 7개</summary>

- [`8093756`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/809375625388b8968a52db76fd282003d31933eb) docs(server-ops): Cloud Run·Vercel 배포 체크리스트 추가 (env 키 누락 반복 함정 정리) — woawoal, 2026-06-14 21:09
- [`e329797`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e329797e7a2346ee85857fc11b935dc4949ff207) perf(mypage): dashboard 5쿼리 병렬화(6.9s→~2s) + dashboard/stats 캐시·voice 백그라운드 — woawoal, 2026-06-14 21:29
- [`b4e87a0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b4e87a05b38410cf82af10b007d1c946bb90f970) docs: 배포 명령에 FAL_KEY 시크릿 추가(전체교체 누락 방지) + 개발일지 갱신 — woawoal, 2026-06-14 21:29
- [`703a979`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/703a979879cfd465e5607c8392c2247949bc10be) fix(mypage): dashboard 병렬화 역효과 롤백 — 단일 세션 유지하되 Novel 2쿼리→1쿼리 병합 — woawoal, 2026-06-14 21:38
- [`7884e72`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7884e72e421bd8c3c829ed97059ecfe61395cfe3) docs(server-ops): 마이페이지 로딩 성능 진단(병렬화 역효과·Neon floor) + 삽화 fal.ai 403 기록 — woawoal, 2026-06-14 21:47
- [`8e96e8f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e96e8fc3145d3c78b23f83c964cd202da3e0279) feat(read): 오른쪽 삽화 패널 + 저장하기→내 삽화 저장(localStorage)·확대 라이트박스 — woawoal, 2026-06-14 22:27
- [`af828cb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/af828cbc7e4706cd619934b9b9ce9f01a7b06e8f) feat(illustration): fal.ai→Vertex Gemini 2.5 Flash Image 전환 + 삽화 DB 영속 저장 — woawoal, 2026-06-14 23:03

</details>

---

<a id="pr-87"></a>
## #87 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-14 19:00 · 머지 2026-06-14 20:30  
변경 파일 14개 (+1161 / −61) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/87) · 머지 커밋 [`697c45d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/697c45d0e5f46e06f6085a1e360ea4b315495aa8)

<details><summary>PR 설명</summary>

## 작업 내용
AI 미러링 버그(사용자 대사를 AI가 그대로 따라하는 문제)의 근본 원인을 수정하고,
사용자 입력 방법 안내를 위한 #도움말 태그 및 삽화 생성 기능을 추가했습니다.

## 변경 파일
- `backend/app/api/v1/endpoints/chats.py`
  - 중복 정의된 `_build_world_context` 함수 제거 → protagonist/AI 인물 역할 분리가 실제로 프롬프트에 주입되지 않던 문제 해결
  - `reaction_instruction` 래퍼 추가 — 사용자 입력을 AI 대사로 복사하지 않도록 지시
- `backend/app/prompts/story.py`
  - `[Anti-Mirroring Rule]` 블록 추가 — 미러링 금지 규칙 명시
  - `INPUT_RULES` 강화 — 큰따옴표(대사) / 큰따옴표 밖(행동·서술) 구분 지시
- `backend/app/core/personas.py` — 충돌 해결 (pge PR #85 병합)
- `backend/app/prompts/__init__.py` — 충돌 해결
- `frontend/src/pages/chat/ui.jsx`
  - `#도움말` 태그 추가 — 클릭 시 입력 규칙 안내 카드 표시 (대사 / 독백·속마음 / 행동·서술 / @등장인물)
  - 충돌 해결 (pge PR #85 병합, `speaker` 파라미터 통합)
- `frontend/src/pages/chat/ui.css` — 도움말 카드 라벨 너비 조정
- `backend/app/api/v1/endpoints/illustrations.py` — 삽화 생성 엔드포인트 (신규)
- `backend/app/services/illustration.py` — fal.ai FLUX 연동 서비스 (신규)
- `frontend/src/lib/illustrationApi.js` — 프론트 삽화 생성 API 모듈 (신규)
- `backend/app/api/v1/router.py` — illustrations 라우터 등록
- `backend/app/core/config.py` — FAL_KEY 설정 추가

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 미러링 버그 근본 원인: `_build_world_context`가 파일 내 두 번 정의되어 Python이 두 번째(단순 버전)로 덮어쓰면서 `protagonist_rule`이 한 번도 주입되지 않았음. 두 번째 함수를 제거해 해결.
- 삽화 기능은 UI 연동 미완성 상태로, 다음 PR에서 프론트 화면 연결 예정.
- Cloud Run 배포 전이라 미러링 수정 사항은 배포 서버에 아직 미반영.

</details>

<details open><summary>커밋 2개</summary>

- [`5c86af4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5c86af4ab419f43f4dbb4b9bec7c5eed0e5d15dd) fix(chat): AI 미러링 버그 수정 및 입력 도움말 태그 추가 — fake150907, 2026-06-14 18:54
- [`ac4faee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ac4faeec8f360a128a3a7a1547705994221c38be) feat(illustration): 삽화 생성 기능 추가 (fal.ai FLUX) — fake150907, 2026-06-14 18:57

</details>

---

<a id="pr-86"></a>
## #86 feat(ux): 사용자 흐름 매끄러움 폴리시 + 발표 정량근거 자료

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-14 01:48 · 머지 2026-06-14 20:29  
변경 파일 35개 (+1193 / −559) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/86) · 머지 커밋 [`35602bf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/35602bf5e7cba76a270f2a4bcfb9f23804715092)

<details><summary>PR 설명</summary>

## 요약
사용자 흐름 **매끄러움 폴리시**(8 commits) — 토스트·프로필·문구 통일 + 메인 프로필 카드 + 발표용 정량근거 자료.
**전부 프론트엔드(+docs), 백엔드·DB 변경 없음 → 재배포 불필요.**

## 주요 변경

### 🎨 UX 매끄러움 (사용자 흐름 점검 후)
- **alert() 13곳 → 공용 토스트**(`lib/toast`, App 루트 `<ToastHost/>`) — 논블로킹·라우팅 넘어가도 유지. 검증=중립, 실패=빨강
- **로딩 영상 '잠시만요' 배경 핑크 제거** — 반투명 흰색이 뒤 페이지 테마색(한여름=핑크)을 비치던 것 → 불투명
- **메인 프로필 즉시 표시** — 조회가 `await syncCurrentUser()` 뒤에 직렬로 걸리던 것 → 병렬화 + **localStorage 캐시**(stale-while-revalidate)
- **문구 톤 통일** — 로딩(`…중...`)·빈상태(`없어요`)·이어쓰기·AI 작가·띄어쓰기(`입력해주세요`)·검증 메시지(마침표)

### 🏠 메인 작가선택
- **사이드바 프로필 카드** — 아바타 이니셜·닉네임·작품수 + 구분선
- **라이트 테마(한여름·김도현) 작가 카드** — 흰색 → 테마색 틴트

### 🏷️ 탭 메타
- `index.html` `lang="ko"`(Edge "영어 번역할까요?" 팝업 제거) · `<title> NodeVelture` · favicon 서비스 로고

### 📄 docs
- 개발일지 06-13·06-14 갱신
- **발표용 정량근거 자료**([docs/발표_정량근거.md](docs/발표_정량근거.md)) — RAG 3종(기억·검수·문체) 측정 → 슬라이드·발표 멘트·라이브 시연

## 참고
- 직전 PR #83(교정 고유명사 보호·오답노트·배포 대응)에서 이어지는 폴리시 묶음. 마이그레이션은 #83 범위(이미 적용 완료)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details><summary>커밋 25개</summary>

- [`e8aac45`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e8aac45c0e8a34dd8049846f1efb052200353e0b) feat(main): 작가 선택 사이드바에 프로필 카드(닉네임·작품수) 추가 + 구분선 — woawoal, 2026-06-14 00:02
- [`38531d3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/38531d35f92b26e540e52ba4583154147c897c31) style(main): 라이트 테마(한여름·김도현) 작가 카드 배경을 테마색 톤으로(흰색 → 테마 틴트) — woawoal, 2026-06-14 00:28
- [`474f328`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/474f3286688cb1656209e075fcdd8d51d0ab10fd) perf(main): 사이드바 프로필 조회를 동기화와 병렬화(직렬 대기 제거)로 빠르게 표시 — woawoal, 2026-06-14 00:36
- [`944ea33`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/944ea3324e3e338c50301d94b1e82e524dc6286a) fix(html): lang을 ko로 변경 — 브라우저 번역 제안 팝업 제거 — woawoal, 2026-06-14 00:43
- [`bb63e59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bb63e59ad0cea06fdb685c32d3280f159d76c0c0) fix(html): 탭 제목 NodeVelture + favicon을 서비스 로고로 변경 — woawoal, 2026-06-14 00:46
- [`c96766f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c96766f8a4862313c3da0dcded23d0c8625b563c) feat(ux): alert→토스트 전환(13곳) + 로딩 배경 불투명(핑크 제거) + 프로필 캐시 즉시표시 — woawoal, 2026-06-14 00:59
- [`fbdc281`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fbdc281947fcaf99080be08d698b3b002c2fb89c) docs: 개발일지(06-13·06-14) 갱신 + 발표용 정량근거 자료(RAG 3종 측정) — woawoal, 2026-06-14 01:47
- [`3b220d2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b220d2c70e73f50e607e6d64de2e3cfc3baedf9) style(ux): 문구 톤 통일 — 로딩/빈상태/이어쓰기/AI작가/띄어쓰기/검증 메시지 — woawoal, 2026-06-14 01:47
- [`acc0a2d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/acc0a2d8600eb960e5198910e1e5892a4a4b46ef) docs: 전체 문서 현행화(06-14) — 클라우드 라이브·로그인·교정/오답노트·@멘션·UX 폴리시 반영 — woawoal, 2026-06-14 03:42
- [`9c8e1df`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9c8e1dfc635bc6adce1855e00fe9baa1f47f8fc5) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-14 11:48
- [`eead4ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/eead4cee34aae30edf818e9393b6929a01a32a7e) docs(backend): api·architecture 현행화 — 전체 엔드포인트·Vertex/Neon/Upstash·RAG·배포 반영 — woawoal, 2026-06-14 11:56
- [`d6113ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d6113ce36a317e33928b25ed26203e4c082751b0) feat(mypage): 사이드바에 '내 소설 목록' 바로가기 버튼 추가 — woawoal, 2026-06-14 12:02
- [`4f50b2a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4f50b2a3aa67a75050f7997aeee7b698a01999e1) fix(ux): 돌아가기 버튼을 이전 화면(navigate-1)으로 — 고정 이동 제거 — woawoal, 2026-06-14 12:05
- [`e14ed41`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e14ed410632289bb776cff8640eea48088ea05f4) perf(mypage): 내 서재 로딩 영상(6MB·랜덤·3초) 제거 → 가벼운 스피너로 즉시 표시 — woawoal, 2026-06-14 12:12
- [`ba999af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ba999afa87e2ee99b69fd5fd0600e4494b59adb1) perf(mypage): 첫 화면 핵심만 대기 + works/taste 백그라운드 + 프로필 캐시로 로딩 단축 — woawoal, 2026-06-14 12:21
- [`5b7db5a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5b7db5acf5df6373d3a378b858c082105f3f32d7) fix(novel): 빈 본문 저장 방지·빈 소설 재생성 허용 + 읽기 빈 상태 안내/다시변환 + 종료 실패 토스트 — woawoal, 2026-06-14 12:34
- [`c1cd86a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c1cd86ad20861e8e19da105d0ad5d968eb7aa995) feat(read): 장이 하나뿐(단락 ≤5)이면 장 헤더·목차 숨기고 본문만 표시 — woawoal, 2026-06-14 12:41
- [`ecd31f2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ecd31f2c7b71e113fd0b8621656a6903ec534397) fix(proofread): 교정 메모 사용자 조롱·비아냥 금지 가드 + 백야 톤 완화(빈정대지 않음) — woawoal, 2026-06-14 12:52
- [`7f7453b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7f7453b5acc2cac490474edec0674cd79993cc7b) feat(recommend): 오답노트 능동 경고 — 글쓰기 진입 시 자주 틀리는 것 미리 보기(반응형→예측형 1단계) — woawoal, 2026-06-14 13:40
- [`cce1bb8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cce1bb80f2ca705fca2563d7616114a1595f6f4c) style(mypage): '내 소설 목록' 버튼 앞 이모지(📖) 제거 — woawoal, 2026-06-14 14:53
- [`6010cb4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6010cb4f416f2afccfc6c1bbc9977c9cad0d1296) feat(errnote): 오답노트 항목 삭제 — DELETE /users/{id}/error-notebook + 마이페이지 ✕ 버튼 — woawoal, 2026-06-14 15:15
- [`4102fb9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4102fb980ae70c66e206884c12ac2ae4b1275eb8) docs: 교정(F-QC-02) 사용자 시나리오 8) 섹션 추가 + 능동경고·삭제 반영 — woawoal, 2026-06-14 15:15
- [`de71071`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/de71071148318f8d5771041df658f0704e5d8c68) style(errnote): 삭제 ✕ 버튼 글리프 수직 정렬 보정(중앙정렬+살짝 위로) — woawoal, 2026-06-14 15:43
- [`0240796`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0240796731d419db2be3eafce97422565845927a) chore: 미사용 죽은 파일 제거(write 스텁·neonStub) — 라우트·참조 0 확인 — woawoal, 2026-06-14 16:37
- [`a39ae1d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a39ae1dbe547bd2e8649e925b7fc9d5747e49396) docs: 발표 시연 영상 5분 데모 시나리오 추가 — woawoal, 2026-06-14 16:37

</details>

---

<a id="pr-85"></a>
## #85 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-14 00:44 · 머지 2026-06-14 01:11  
변경 파일 10개 (+355 / −215) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/85) · 머지 커밋 [`2b5272b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2b5272be55444635e8f92984b3a6a0bb13068fb3)

<details><summary>PR 설명</summary>

## Summary

- **작가 AI 채팅 컨텍스트 강화**: 왼쪽 스토리 채팅 최근 5턴을 오른쪽 작가 AI에 주입 — "다음 이야기는?" 질문 시 현재 흐름을 알고 응답
- **추천 카드 표시 타이밍 개선**: 작가 AI 응답이 "설명해줘" 같은 질문이면 추천 카드 숨김, 실질적 조언일 때만 표시 (`[SUGGEST:YES/NO]` 마커)
- **추천 문장에 대사 포함**: 등장인물·주인공 대사(`"..."`)가 자연스러운 경우 추천 문장에 포함
- **캐릭터 행동 지시문 프롬프트 주입**: worldview에서 설정한 `AI 캐릭터 지시문`이 스토리 채팅 시스템 프롬프트에 반영됨 (백엔드 `_build_world_context` + 프론트 `buildWorldContext` 양쪽)
- **전구(💡) 추천 버튼 제거**: 입력창 하단 추천 칩 및 버튼 제거

## Test plan

- [ ]  작가 AI에 "다음 이야기 어떻게 이어지면 좋을까?" 질문 → 스토리 흐름을 반영한 답변 확인
- [ ]  작가 AI가 "설명해줘" 응답 시 추천 카드 미표시 확인
- [ ]  작가 AI가 조언 응답 시 추천 카드 표시 + 대사 포함 여부 확인
- [ ]  worldview 캐릭터 지시문 입력 후 채팅 시 반영 확인

</details>

<details open><summary>커밋 7개</summary>

- [`0511fbc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0511fbc9dd38e6951ba432de1181f1fb68cc9e1b) Feature/pge - 취향저격AI 추천 3개 반환 구현 — pge, 2026-06-12 14:56
- [`5476a24`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5476a2401cd2b63cd561fc306edce9d7923542a9) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-12 14:56
- [`1db7cf1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1db7cf1472b203cc4a1ad478d2ce4d8dc488a3a9) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-12 22:59
- [`f8deaea`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f8deaeab7de31fd311cbb66c50904ee1efb1fc47) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-13 22:23
- [`248421b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/248421b7aa27301ed1b029edf2c455b3fe752238) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-14 00:34
- [`c9015b5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c9015b5132aa76491ebf01414c38fed4551d2381) feat(pge): 작가 AI 채팅 개선 + 캐릭터 지시문 프롬프트 주입 — pge, 2026-06-14 00:37
- [`c191249`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c191249c300f81342bcc824562bab1857961db0b) fix(chat): 💡 입력추천 시스템 복구 — ygy 말투 기반 voice 추천 보존 — woawoal, 2026-06-14 01:06

</details>

---

<a id="pr-84"></a>
## #84 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-13 23:57 · 머지 2026-06-14 00:23  
변경 파일 13개 (+1242 / −426) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/84) · 머지 커밋 [`7d4816a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7d4816ab0d851d1954eabd8fb7a1869c2d500acd)

<details><summary>PR 설명</summary>

## 작업 내용

마이페이지에 작가별 영상 갤러리 기능을 추가했습니다.
리액션 영상을 보다 편하게 확인할 수 있도록 영상 미리보기 모달을 구현하고, 기존 리액션 영상의 품질 및 캐릭터 표현을 개선했습니다.

## 변경 파일

* `src/pages/mypage/MyPage.jsx`

  * 영상 갤러리 탭 추가
  * 작가 선택 및 영상 목록 표시 기능 구현
  * 영상 미리보기 모달 연동

* `src/components/VideoPreviewModal.jsx`

  * 영상 확대 미리보기 전용 컴포넌트 추가
  * 전역 볼륨 설정 연동
  * 반복 재생 및 닫기 기능 구현

* `src/pages/mypage/mypage.css`

  * 영상 갤러리 UI 스타일 추가
  * 영상 카드 및 작가 선택 UI 스타일 추가

* `public/assets/author*/`

  * 작가별 리액션 영상 교체 및 품질 개선

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* 작가별 리액션 영상 6종(start / tension / joy / delays / loading / read) 확인 가능
* 영상 클릭 시 확대 미리보기 모달이 표시됨
* 다음 작업으로 영상 TTS 적용 예정

</details>

<details open><summary>커밋 5개</summary>

- [`87b8c51`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/87b8c518d2d71d5ea3ba717d24621ccbf2aff383) feat: 작가 영상 갤러리 및 리액션 영상 개선 — Eichi2514, 2026-06-13 23:35
- [`2ff915f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2ff915f9e84aa162d287dc9e6c5dfcd7ee564e0b) feat: 작가 영상 갤러리 및 리액션 영상 개선 — Eichi2514, 2026-06-13 23:40
- [`65612b1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/65612b1849f4aa7a88fce894452c15fd43d6e23b) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-13 23:43
- [`41ee7db`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/41ee7db971399d31dd85e7bc538aeeaacdaf402d) feat: 작가 영상 갤러리 및 리액션 영상 개선 — Eichi2514, 2026-06-13 23:56
- [`089f80d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/089f80dfd3ff84919b54b7f194ca4201f4a92f19) fix(mypage): VideoPreviewModal import 대소문자 수정 → videoPreviewModal (Vercel 리눅스 빌드 실패 복구) — woawoal, 2026-06-14 00:13

</details>

---

<a id="pr-83"></a>
## #83 feat(proofread/mypage): 교정 고유명사 보호·오답노트 + 배포·UI 개선

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-13 23:13 · 머지 2026-06-13 23:25  
변경 파일 32개 (+489 / −302) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/83) · 머지 커밋 [`e41185f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e41185f850386e68ac355a2eeae52bc4574c62cb)

<details><summary>PR 설명</summary>

## 요약
이번 작업 묶음 (13 commits) — **오탈자 교정 고도화 + 마이페이지 오답노트 + 배포/UI 개선**.

## 주요 변경

### ✍️ 오탈자 교정 (proofread)
- 등장인물 이름·세계관 제목을 맞춤법 교정에서 **제외**(창작 고유명사 보호)
- **하이브리드 세계관 용어집**: 세계관에서 LLM 자동추출 + '넘기기' 누적 + 수동삭제 → 고유명사 보호 확장
- 자모(ㅋㅋ·ㅠㅠ)·늘임(좋아아아) 무시
- 검사기 동작여부 가드(`checker_ok`) — '조용히 검사 안 됨' 차단
- **마이페이지 오답노트 탭**: 자주 틀린 맞춤법(`error_profile`) 상위 10개 + 가장 많이 틀린 순/최신순 토글

### 🚀 배포 / API
- 배포 환경에서 `VITE_API_BASE_URL`로 백엔드 직접 호출(상대경로 → 절대 URL) — **Vercel 프론트 배포 대응**

### 🎨 UI
- 라이트 테마(한여름·김도현) 메인 사이드바 배경 일치
- chat/editor 작가 패널 너비를 **vw 비율**로 → 창 축소 시 좌우 비율 유지
- 메인 작가 선택 사이드바 기본 너비 조정
- 마이페이지 레이아웃(사이드바 폭·메인 폭·왼쪽 여백) 정리

### 📄 docs
- 업무분담·기능정의서 현행화(Cloud Run·Vercel·교정·@멘션·TTS 반영)

## ⚠️ 리뷰/배포 주의
- **DB 마이그레이션 필요**: `j0k1l2m3n4o5`(worlds.glossary, nullable 추가형) → `alembic upgrade head`
- **백엔드 재배포 필요**: proofread·world 모델 변경(Cloud Run)
- 오답노트 '최신순'은 `error_profile.last` 기반 → 재배포 후 완전 작동(기존 오답은 재등장 시 채워짐)
- TTS 클라우드 음성은 ElevenLabs 무료플랜 IP 차단 이슈로 본 PR 범위 밖(유료 전환/로컬 시연)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 13개</summary>

- [`c73b71d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c73b71d040d65729199c9b6a2da330e927278c58) style(main): 작가 선택 사이드바 기본 너비 400px→300px — woawoal, 2026-06-13 20:36
- [`0ac92e6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0ac92e64c36b2c8d8aa62f7101d4f9e04244d591) fix(api): 배포 환경에서 VITE_API_BASE_URL로 백엔드 직접 호출 (상대경로 /api/v1 → 절대 URL) — woawoal, 2026-06-13 20:51
- [`36b5f07`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/36b5f07de162f35f5eadf3dd01553617f51cb8e2) feat(proofread): 맞춤법 검사기 동작여부 가드(checker_ok) — '조용히 검사 안 됨' 차단(status 반환·로그 경보·API 노출) — woawoal, 2026-06-13 21:08
- [`e895e1a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e895e1aaf7b2226f54c39ca1aae687f19d548bd6) docs: 업무분담·기능정의서 현행화 (Cloud Run 배포·Vercel·오탈자 교정·@등장인물 멘션·TTS 연동 반영) + 업무분담 중복 정리 — woawoal, 2026-06-13 21:14
- [`1fdd2f8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1fdd2f8dd5c7b736648504ae6abb07fc7cd88911) fix(proofread): 등장인물 이름·세계관 제목을 맞춤법 교정에서 제외(창작 고유명사 보호) — woawoal, 2026-06-13 21:47
- [`c06a706`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c06a70613cd5dd92b79b3f8e5175ff06e0c0dd1a) docs: 팀원 1명 배제 — woawoal, 2026-06-13 21:52
- [`2e7f46a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2e7f46a754cd21b203bbe0a470b4e9cec198d3e9) feat(proofread): 자모·늘임 무시 + 하이브리드 세계관 용어집(LLM 자동추출+넘기기 누적)으로 창작 고유명사 보호 — woawoal, 2026-06-13 22:19
- [`e6ac052`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e6ac0525a90639df8ea4553233228ee85ec6d470) fix(ui): 라이트 테마 메인 사이드바 배경 일치 + chat/editor 패널 너비를 vw 비율로 전환(창 축소 시 좌우 비율 유지) — woawoal, 2026-06-13 22:31
- [`fb6674d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fb6674ddaf004fb35435191f6aeb30e170d05fda) feat(mypage): 오답노트 탭 추가 — 자주 틀리는 맞춤법(error_profile) 조회 — woawoal, 2026-06-13 22:43
- [`f4951e6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f4951e63dc01e26eb74d68cdca09a9ad4bac0351) feat(mypage): 오답노트 상위 10개 + 가장 많이 틀린 순/최신순 정렬 토글 (error_profile에 last 기록) — woawoal, 2026-06-13 22:47
- [`8ad2dd9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8ad2dd9700e56033c12801d2277c8e86f80ac7ff) style(mypage): 사이드바 260px로 확대 + 메인 콘텐츠 중앙 정렬(왼쪽 쏠림 해소) — woawoal, 2026-06-13 22:56
- [`fea58e3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fea58e3a46188f4c11c3778d69a5ec20b77c0e36) style(mypage): 메인 콘텐츠 폭 1000px + 중앙정렬 주석 처리(좌측 정렬 유지) — woawoal, 2026-06-13 22:58
- [`b9c92c7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b9c92c72e1a8b6ff2cb595824ebdbd3f0e3863a4) style(mypage): 메인 콘텐츠 왼쪽 여백 확대(padding-left 60→100px) — woawoal, 2026-06-13 23:11

</details>

---

<a id="pr-82"></a>
## #82 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-13 18:44 · 머지 2026-06-13 18:46  
변경 파일 7개 (+200 / −25) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/82) · 머지 커밋 [`4c72793`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4c7279301745717031030b09388191d1be567a2f)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 4개</summary>

- [`6f071be`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6f071be30d9ccd2ce0c19f813d31175347e26f62) feat(chat): @등장인물 멘션 — 인물 시점 대사 입력(태그 칩·드롭다운·화자별 말풍선 이름·작가AI POV 전개) — woawoal, 2026-06-13 00:48
- [`b6fdd16`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b6fdd16f918346ac1170b87be6b320b1f6b303e9) fix(theme): 소설읽기 진입 시 작가 테마 즉시 적용 — 목록에서 authorId 전달 + read state 우선 — woawoal, 2026-06-13 01:42
- [`2916020`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/291602093436bd5e8bc8bdf02a65af4f0bbf0f88) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-13 17:49
- [`15bb927`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/15bb927893d977277a3a7321d9969bb22025b964) vercel.json 파일 추가 — woawoal, 2026-06-13 18:43

</details>

---

<a id="pr-81"></a>
## #81 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-13 00:02 · 머지 2026-06-13 00:41  
변경 파일 11개 (+116 / −24) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/81) · 머지 커밋 [`4dc6732`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dc6732d4e14a858344252898348560bb0537e47)

<details><summary>PR 설명</summary>

## 작업 내용
Cloud Run 배포본에서 **작가 AI 응답이 안 나오던 장애(원인 2종)를 복구**하고, 실시간 맞춤법 교정 토글·TTS 음성 매핑·세계관 진입 흐름 등을 수정했습니다.

## 변경 파일
**Cloud Run 응답 장애 복구 (핵심)**
- `backend/app/api/v1/endpoints/chats.py` — memos Redis 키 타입 충돌(WRONGTYPE) 수정. `get_context`·`list_memos`를 키 타입 보고 list/string 분기하는 안전 읽기로 교체 → 메모 저장한 세션의 채팅·메모 500 복구
- `backend/app/services/llm.py` — Vertex SDK가 안 받는 `request_options` 인자 제거(`USE_VERTEX` 분기) → Cloud Run에서 Gemini 응답 복구 (버전 드리프트로 로컬만 통과하던 문제)

**실시간 교정 (F-QC-02)**
- `frontend/src/pages/chat/ui.jsx`·`ui.css` — 실시간 교정 ON/OFF 토글 추가(기본 OFF), 자동 사이드바 전환 제거
- `backend/f_qc_02_spell_checker/checker.py` — 맞춤법 결과 HTML 엔티티(`&quot;` 등) 복원, 교정 헤더를 '작가이름의 교정'으로

**기타 수정**
- `backend/app/services/tts.py` — 백야 음성을 v1(XTqHG)+KEY_1로 매핑 수정
- `frontend/src/pages/worldview/worldview.jsx` — 세계관 작성 후 기본 진입을 editor→chat으로
- `frontend/src/pages/editor/ui.jsx` — (진입 흐름 연동)
- `frontend/src/pages/main/main.css` — 헤더-타이틀 간격 확대

**문서**
- `docs/dev-logs/jyj_devlog.md` — 2026-06-12 작업 기록(장애 복구·타자기·읽기 무한로딩·문서 현행화)

## 테스트
- [x] 로컬에서 직접 확인함 (Cloud Run 로그로 작가 응답 복구 확인 · 프론트 빌드/기동 정상)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- **배포 영향**: `chats.py`·`llm.py` 수정은 Cloud Run 응답 장애의 직접 원인 복구라 머지 후 **재배포 시 효과**. 인증/SA 문제 아님(Vertex 연결 정상)
- 실시간 교정은 **기본 OFF** — 기존 사용자 영향 없음
- feature/jyj가 dev보다 3 behind라 머지 전 `git merge origin/dev` 권장

</details>

<details open><summary>커밋 11개</summary>

- [`984e3d9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/984e3d9a79af736263150bedbc778ac5409288f5) fix(worldview): 세계관 작성 후 기본 진입 페이지를 editor→chat으로 변경 — woawoal, 2026-06-12 18:40
- [`e4e9d1b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e4e9d1b1d20c6bfafd16b8c832ea0460b0c11d05) fix(chat): memos 키 타입 충돌(WRONGTYPE) 수정 — get_context·list_memos 안전 읽기로 채팅·메모 500 복구 — woawoal, 2026-06-12 18:54
- [`2a64be1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2a64be1482145edab6338b6785dc3a348c229d48) fix(llm): Vertex SDK가 안 받는 request_options 제거(USE_VERTEX 분기) — Cloud Run에서 Gemini 응답 복구 — woawoal, 2026-06-12 19:15
- [`0b61813`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0b61813e52401ded24b3bb5ccb4c94de50ea45e2) fix(tts): 백야 음성을 v1(XTqHG)+동완님 키(KEY_1)로 매핑 수정 — woawoal, 2026-06-12 20:49
- [`4d67681`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4d676817b41f32b6ebb21861e09bdc2a708a4292) fix(proofread): 맞춤법 결과 HTML 엔티티(&quot; 등) 복원 + 교정 헤더를 '작가이름의 교정'으로 변경 — woawoal, 2026-06-12 21:08
- [`c2d1dbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c2d1dbdaa9d81d1397f7f9e24368183a786f269a) docs(devlog): 2026-06-12 — Cloud Run 응답 장애 복구(memos·Vertex)·타자기·읽기 무한로딩·문서 현행화 — woawoal, 2026-06-12 22:01
- [`6ac3bc5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6ac3bc5698a7179ebbf9dd2e452f15a900ff693e) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 22:55
- [`b9a88bf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b9a88bf3df208df619fc0a9cec1b70c3cbd3c0bb) style(main): 헤더와 타이틀 영역 사이 간격 확대(margin-top 56px) — woawoal, 2026-06-12 23:04
- [`ba3246f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ba3246fee5ceed9e8319fed5eb02f4948e6f0bf5) style(main): 헤더와 타이틀 영역 사이 간격 확대 — woawoal, 2026-06-12 23:06
- [`c696044`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c696044cb073abdfa77a5138213f84f15538138f) feat(proofread): 실시간 교정 ON/OFF 토글 추가 — 자동 사이드바 전환 제거(기본 OFF) — woawoal, 2026-06-12 23:18
- [`5b141ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5b141ce1fb9822fe74df631ed6dd53d4c3b89805) Merge origin/dev into feature/jyj — woawoal, 2026-06-13 00:10

</details>

---

<a id="pr-80"></a>
## #80 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-12 23:35 · 머지 2026-06-12 23:44  
변경 파일 12개 (+168 / −212) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/80) · 머지 커밋 [`663450a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/663450a47bc17dfbde2ac7a8c00805893155a8f0)

<details><summary>PR 설명</summary>

## 작업 내용

기존 Intro 페이지를 공통 IntroVideo 컴포넌트 기반 구조로 리팩토링하고, 채팅 종료 후 화면 전환 흐름을 개선했습니다.

## 변경 파일

* `frontend/src/components/IntroVideo.jsx`

  * Intro 영상 재생 공통 컴포넌트 추가
* `frontend/src/pages/intro/intro.jsx`

  * Intro 페이지 구조를 IntroVideo 컴포넌트 기반으로 변경
* `frontend/src/pages/intro/intro.css`

  * 기존 Intro 전용 스타일 제거 및 구조 정리
* `frontend/public/assets/author*/intro.mp4`

  * 작가별 Intro 영상 파일명 통일 및 적용
* 채팅 종료 관련 컴포넌트

  * 종료 후 화면 전환 타이밍 및 처리 로직 개선

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* Intro 영상 재생 로직을 공통 컴포넌트로 분리하여 재사용성을 높였습니다.
* 기존 Intro 페이지 구조를 정리하고 영상 종료 및 스킵 처리 로직을 통합했습니다.
* 채팅 종료 후 화면 전환 흐름을 개선하여 사용자 경험을 정리했습니다.

</details>

<details open><summary>커밋 2개</summary>

- [`a3c4509`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a3c450988dd273ad77b3a2290988349e4e147df3) refactor: IntroVideo 컴포넌트화 및 종료 처리 개선 — Eichi2514, 2026-06-12 23:31
- [`57bd5df`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/57bd5dffc2f12addba0433ce7ecf4d5aca76fd89) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-12 23:32

</details>

---

<a id="pr-79"></a>
## #79 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-12 22:27 · 머지 2026-06-12 22:47  
변경 파일 17개 (+243 / −58) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/79) · 머지 커밋 [`6178baf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6178bafc0f5070efed7b33973dfe8c0ba412b314)

<details><summary>PR 설명</summary>

## 작업 내용

작가 영상 재생 구조를 개선하고 전역 볼륨 기능을 추가했습니다.
로딩 영상 컴포넌트를 공통화하고 페이지 간 영상 볼륨이 동일하게 유지되도록 수정했습니다.

## 변경 파일

* `frontend/src/components/loadingVideo.jsx`

  * 공통 로딩 영상 컴포넌트 추가
  * 랜덤 작가 로딩 영상 재생 기능 적용

* `frontend/src/lib/videoVolume.js`

  * 전역 영상 볼륨 관리 유틸 추가
  * 로컬 스토리지 기반 볼륨 저장 및 동기화 기능 구현

* `frontend/src/pages/chat/ui.jsx`

  * 작가 패널 영상 전역 볼륨 연동 적용

* `frontend/src/pages/editor/ui.jsx`

  * 작가 패널 영상 전역 볼륨 연동 적용

* `frontend/src/pages/intro/intro.jsx`

  * 작가 소개 영상 전역 볼륨 연동 적용

* `frontend/public/assets/author*/read.mp4`

  * 소설 읽기 페이지용 작가 영상 추가

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* 영상 볼륨 설정이 Chat / Editor / Intro / LoadingVideo 간 공통으로 유지됩니다.
* 영상 파일이 없는 경우 기존 이미지가 표시되도록 Fallback 처리되어 있습니다.

</details>

<details open><summary>커밋 2개</summary>

- [`460ab46`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/460ab468b877b4053a6035603cca30299f963664) feat: 작가 리액션 영상 및 전역 볼륨 시스템 추가 — Eichi2514, 2026-06-12 22:05
- [`9ff653e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9ff653e721766842033eec1d15d3853dd2f9152e) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-12 22:06

</details>

---

<a id="pr-78"></a>
## #78 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-12 18:05 · 머지 2026-06-12 19:52  
변경 파일 17개 (+745 / −232) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/78) · 머지 커밋 [`9081c3f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9081c3f47f4eb623c9f8a796d988204e1ff45ffa)

<details><summary>PR 설명</summary>

## 작업 내용
오탈자 교정(F-QC-02 기반) 기능 + 개인 오답노트 + 집필/채팅 UX 개선. 빨간 밑줄 대신 작가가 "메모처럼" 짚어주고, 자주 틀리는 패턴을 학습해 코칭한다. 더불어 소설 변환 시 본문에 섞이던 `[세계관 추가 제안]` 분리, 작가 패널 드래그 리사이즈, 로딩 표시 등 UX 정리.

## 변경 파일
**백엔드**
- `services/proofread.py` (신규) — F-QC-02(네이버 맞춤법기)를 정답지로, 어절 diff로 오류쌍 추출 + confusion 소사전(되/돼 등) 분류. LLM 판단 X(환각 차단)
- `api/v1/endpoints/proofread.py` (신규) — `POST /chats/{id}/proofread`(검출+오답노트 누적+작가 톤 멘트), `GET /users/{id}/error-notebook`
- `models/user.py` + `migrations/..._add_error_profile_to_users.py` — `error_profile` JSON 컬럼(개인 오답노트)
- `api/v1/router.py` — proofread 라우터 등록
- `api/v1/endpoints/novels.py` — 소설 변환 시 `[세계관 추가 제안]` 블록을 원고 본문에서 분리(convert/generate)
- `api/v1/endpoints/chats.py` — 머지 충돌 해결(reactions·AUTHOR_ID_MAP import)

**프론트**
- `lib/chatApi.js` — `proofread()` 추가
- `pages/chat/ui.jsx`·`ui.css` — ✏️ 교정 탭(메모와 분리)·검출 시 자동 표시, 채팅 기록/소설 변환 로딩 표시(마루부리 자막폰트), 원고 라벨 정리
- `pages/editor/ui.jsx`·`ui.css` — ✏️ 교정 탭 + **적용/넘기기·적용완료 누적 체크리스트**, 작가 패널 드래그 리사이즈

## 테스트
- [x] 로컬에서 직접 확인함 — proofread 검출(어절 diff) 로컬 테스트 통과, 프론트 모듈 transform 200, 백엔드 import OK
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- ⚠️ **`error_profile` 마이그레이션 필요** — dev/운영 DB에 `alembic upgrade head`(rev `i9j0k1l2m3n4`, nullable이라 기존 배포본 무해)
- proofread는 F-QC-02(네이버 스크래핑) 기반 → 네트워크 의존, 실패 시 graceful(`[]`)로 흐름 안 막음
- **채팅**은 교정 검출 시 자동 표시(넘기기만), **에디터**는 적용/넘기기 + 적용완료 누적 체크리스트(글에 바로 반영)
- `[세계관 추가 제안]`은 현재 **본문에서 분리만** — 메모 사이드바 라우팅은 메모 저장(list vs string) 충돌 정리 후 follow-up 예정
- PR에 `#75(ygh)`·`#76(fix/tts)` 머지 포함

</details>

<details open><summary>커밋 12개</summary>

- [`37e2b3b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/37e2b3b7a543869a26eafe940d69f2fb8a0cd989) fix(main): 로그인 버튼을 로그아웃과 같은 위치(작가 패널 하단)로 이동 — 헤더 로그인 제거 — woawoal, 2026-06-11 22:44
- [`f5ed8f2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f5ed8f2805972102565025f60cf61ab8f5350ee2) feat(chat,read): 작가 패널 기본 너비 최대(760px) + 소설읽기 로딩 영상 테마 배경·중앙 표시 — woawoal, 2026-06-11 22:48
- [`e57d901`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e57d901c18cd478c14d9c1c035ae138206478339) docs(devlog): 2026-06-11 #11 UI 폴리시 추가 (패널 기본너비·소설읽기 로딩·로그인 버튼 위치) — woawoal, 2026-06-11 22:51
- [`043ddd0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/043ddd0011322bff7bd3f4b3f22b7c36fb8aa76d) docs(기능정의서): dev 현황 동기화 — 상태 현행화·F-PR-03/04 추가·엔진 Vertex·§4 업무분담.md로 분리 — woawoal, 2026-06-11 23:08
- [`847264d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/847264d78495a0eee2493f8548b62ce871d053e3) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 12:59
- [`e49338d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e49338d7076681cf4d516a4996193e595ee48721) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 13:35
- [`3850e74`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3850e745852dc9dfd5e42389ddd61f5b25329ca3) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 13:59
- [`81c1d8a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81c1d8afe6f92d059c163ef1c4e8598ffd1c4770) feat(qc): 오탈자 교정(F-QC-02 기반)+개인 오답노트 — 작가 메모 표시, error_profile — woawoal, 2026-06-12 14:33
- [`010f0a7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/010f0a7f72aad5c70f57039492cc76dea0bdc784) docs(readme): NodeVelture 기준 전면 재작성 — 실제 구현(Vertex·Neon·RAG 3종·React/Vite) 반영 — woawoal, 2026-06-12 14:34
- [`7dd73d9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7dd73d9fbedb061c1630e7b0c463b7536e5ba8a1) Merge + 오탈자 교정 UI 개선·세계관 제안 본문 분리 — woawoal, 2026-06-12 16:46
- [`f61265a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f61265a3258b0680c9490534110a751ef833e762) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 17:51
- [`7e924b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7e924b496c3137fee9e324afc027b2c167810798) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-12 17:51

</details>

---

<a id="pr-77"></a>
## #77 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-12 17:42 · 머지 2026-06-12 17:48  
변경 파일 19개 (+91 / −23) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/77) · 머지 커밋 [`d93bc95`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d93bc95c23786f8881b97de156defe99f5297f75)

<details><summary>PR 설명</summary>

## 작업 내용

작가별 리액션 영상 시스템을 추가했습니다.

사용자 입력 상황에 따라 작가별 반응 영상을 재생할 수 있도록 영상 리소스를 추가하고 연동했습니다.

## 변경 파일

- frontend/public/assets/author1/* : 백야 리액션 영상 추가
- frontend/public/assets/author2/* : 차로운 리액션 영상 추가
- frontend/public/assets/author3/* : 한여름 리액션 영상 추가
- frontend/public/assets/author4/* : 김도현 리액션 영상 추가
- 리액션 영상 재생 로직 관련 파일 수정

## 테스트

- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

- 작가별 start / tension / joy / delays 리액션 영상 추가
- 리액션 영상은 상황에 따라 재생되도록 구성
- 추후 리액션 종류 추가 시 동일 구조로 확장 가능

</details>

<details open><summary>커밋 2개</summary>

- [`bdc7f3f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bdc7f3fbcdc8a92cf703de0292200f39c5c513f9) feat: 작가 리액션 영상 시스템 추가 — Eichi2514, 2026-06-12 17:34
- [`8bb4fd1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8bb4fd12fae4d4c49422fec426c3b06006548084) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-12 17:35

</details>

---

<a id="pr-76"></a>
## #76 fix/tts

**✅ 머지** · @wan03224 · `fix/tts` → `dev` · 생성 2026-06-12 15:58 · 머지 2026-06-12 16:02  
변경 파일 1개 (+1 / −1) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/76) · 머지 커밋 [`d8b6cab`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d8b6caba360e34092f71406f52f9633e30cbe90b)

<details><summary>PR 설명</summary>

## 작업 내용
tts 나오지 않는 오류 해결

## 변경 파일
tts.py
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 1개</summary>

- [`51d70cc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/51d70cc0ccbc9a9d4614b37fe41587ead412781a) fix/tts — wan03224, 2026-06-12 15:57

</details>

---

<a id="pr-75"></a>
## #75 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-12 14:31 · 머지 2026-06-12 14:37  
변경 파일 13개 (+268 / −94) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/75) · 머지 커밋 [`bf21b23`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bf21b238492d894d6534a5cd6b52fd601dbbaef9)

<details><summary>PR 설명</summary>

## 작업 내용

작가별 로딩 영상 적용 범위를 확장하고, Chat / Editor 페이지의 작가 패널 표시 방식을 통일했습니다.

기존 한여름 작가에만 적용되어 있던 로딩 영상을 전체 작가(4명)로 확장했으며, 작가 패널에서는 영상이 존재할 경우 영상을 우선 표시하고 없을 경우 기존 이미지를 표시하도록 개선했습니다.

## 변경 파일

* Chat 페이지

  * 작가 패널 영상 우선 표시 기능 추가
  * 영상 미존재 시 이미지로 대체되는 Fallback 처리 적용

* Editor 페이지

  * 작가 패널 영상 우선 표시 기능 추가
  * 영상 미존재 시 이미지로 대체되는 Fallback 처리 적용

* 작가 리소스

  * 작가별 로딩 영상 파일 추가
  * 기존 한여름 작가 시범 적용 구조를 전체 작가(4명)로 확장

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* Chat / Editor 페이지의 작가 패널 표시 로직을 동일한 방식으로 통일했습니다.
* 작가별 경청(대기) 영상이 존재할 경우 영상을 우선 재생합니다.
* 영상 파일이 없는 경우 기존 이미지가 자동으로 표시됩니다.

</details>

<details><summary>커밋 30개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49
- [`506c88b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/506c88b66340f8770b3257f8fc885706809fe0b9) feat: World Example 기능 추가 — Eichi2514, 2026-06-09 17:27
- [`c34a2b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c34a2b49c29cb949adb6c439d062758f8813841f) feat: 예시 세계관 적용 기능 구현 및 김도현 작가 디자인 적용 — Eichi2514, 2026-06-09 22:14
- [`c0178a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0178a8271fedc2a8dcebb18404ca62004277a21) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 22:19
- [`4dd4a53`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dd4a53293aad4e685e64e99b9864a1f01b4aef1) 개발일지 수정 — Eichi2514, 2026-06-10 10:45
- [`cd95644`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cd95644c7e9e99614276d780259462513f2fd2f9) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 10:49
- [`d7d4562`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d7d456204f1d6f0f477ae62fca02e4ce64638853) merge: dev into feature/ygh — Eichi2514, 2026-06-10 10:52
- [`a708dfa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a708dfa87f1b7d4842d41f199a95e95bb07f8d1b) feat: Neon Auth 연동 및 로그인 기반 사용자 관리 적용 — Eichi2514, 2026-06-10 18:21
- [`3c8fe6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3c8fe6e469b4117a9d74e5f193ce8f2c52b55ae7) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 18:35
- [`71f4054`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71f40546295309ef39c1d04fe0959c5a7c6e844d) feat : 누락파일 추가 — Eichi2514, 2026-06-10 18:37
- [`19c46c5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/19c46c5d9e302dd33e87a554ec25fda88931d8cd) feat: 관리자용 토큰 분석 대시보드 구현 — Eichi2514, 2026-06-11 10:14
- [`d855ec1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d855ec184f2e392d54ccf2ad9daa5c54e99e9765) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 10:34
- [`9dcbf36`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9dcbf36d437bd32ab47268018fbfc88a301be938) feat: 사용자 정보 연동 구조 개선 — Eichi2514, 2026-06-11 11:47
- [`b5a8abb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b5a8abb62995720576199702ceff4620cb4961bb) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 11:54
- [`83f89ef`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/83f89ef19dfc004d3a0ee5a77f08a4b48457fa14) fix(migration): users.is_admin 컬럼 마이그레이션 추가 (#65 누락) — woawoal, 2026-06-11 12:57
- [`76dec56`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/76dec564f2db9fdb1339225768bb0cad48986553) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 14:31
- [`bda96b3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bda96b367efddb1da80b9b29fcd797e5d98c49c0) feat: 소설 읽기 UX 및 메인 페이지 UI 개선 — Eichi2514, 2026-06-11 19:11
- [`ac995ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ac995cefa9e854bedb4a808340d9103ff8be899f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 19:13
- [`9d12838`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9d128387b6acd308014d9ee7c704887bf4b312aa) Merge branch 'feature/ygh' of https://github.com/woawoal/NodeVelture into feature/ygh — Eichi2514, 2026-06-11 19:18
- [`742d19b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/742d19bd4844e244ce25b1fcb1aa46eb4ff52fde) Merge branch 'feature/ygh' of https://github.com/woawoal/NodeVelture into feature/ygh — Eichi2514, 2026-06-11 19:19
- [`8c82b5a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8c82b5a4c494a61be7e5b89f32cc2fa065575356) feat : 작가 패널 영상 표시 기능 개선 — Eichi2514, 2026-06-12 13:05
- [`638bae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/638bae95a55becaa45a9acf5975e5993312b0744) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-12 13:21
- [`9cc81c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9cc81c953628cf59c461c81174c1d0b07d01a216) fix: merge 충돌 해결 — Eichi2514, 2026-06-12 14:25
- [`d0bbe46`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d0bbe463b556c69242681f15c7f8b67568f6220d) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-12 14:27

</details>

---

<a id="pr-74"></a>
## #74 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-12 13:42 · 머지 2026-06-12 13:51  
변경 파일 27개 (+2568 / −157) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/74) · 머지 커밋 [`b0ae772`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b0ae772bc44708e4f218d085c9291da8f04b1fe8)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 32개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52
- [`4499806`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/449980633f871c24588386152364defd9adf1bfb) feat(pge): 입력 추천 기능 — 💡 버튼으로 AI 대사 3개 추천 — pge, 2026-06-09 22:18
- [`fa4b29a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fa4b29aa9ed36af5b4bb602acfafac62cf70f94e) merge: origin/dev 머지 - 충돌 해결 (suggestions 기능 유지, dev memo/suggest 엔드포인트 통합) — pge, 2026-06-10 10:27
- [`e4770f5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e4770f5f5a2d0edbcd303d8946be6a23251ee3a8) feat(pge): SSE 단일 응답 아키텍처, 채팅 말풍선 UI 개선, LLMRouter 제거 — pge, 2026-06-10 10:32
- [`868786e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/868786e79932fd6a8b2d128a992c050046f35a92) fix(pge): 소설 읽기 페이지 AI 작가 이름 표시 오류 수정 — pge, 2026-06-10 10:40
- [`605f92e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/605f92e07e05dc8692df12c1f1555a77458f3d3d) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 11:04
- [`609394e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/609394ef596713c813b24067f2fc5593a6cf5cb9) fix(pge): chats.py get_author_prompt 임포트 누락 수정 — pge, 2026-06-10 11:09
- [`5930c4f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5930c4f8aa5e49f44c5d20e20cd88c267b31fb0b) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 19:24
- [`38f1088`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/38f1088545f007aa69d269bd0d02d2f7dabdcea5) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 09:43
- [`2a0c271`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2a0c27182fca43f602d8f5a4c8a3c41f39b589ae) Feature/pge: 에디터 페이지, 참여형/집필형 모드 전환, storylist 리네임 — pge, 2026-06-11 10:38
- [`a1915af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a1915afd6803031e7c03fa90a67937c194895439) Merge origin/dev into feature/pge, resolve chats.py conflict — pge, 2026-06-11 10:40
- [`56649ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56649cea416ac8995445b1b1be2a9fc7f2f24843) feat: 작가 AI 히스토리 작가별 분리 + 토큰 최적화 — pge, 2026-06-11 11:08
- [`3f5e3d5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f5e3d59e97efa00ef5ddda4c69f78056d8a004d) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 13:47
- [`36ddde6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/36ddde6f16b521efd1f20394bba27ded86fc0d76) Feature/pge - 마이페이지 대시보드 및 집필 연동 개선 — pge, 2026-06-11 14:10
- [`240d846`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/240d8465d44133f0242bccdc59b957d0a003d85b) fix(migration): mypage 마이그레이션 down_revision c3d4e5f6a7b8 → e5f6a7b8c9d0 — woawoal, 2026-06-11 14:18
- [`368a6a1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/368a6a15953d821467afdd48d99da84b5c848ea9) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 17:45
- [`5f615bd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5f615bd5ad83821a3d3120a17b5908d00262f11d) Feature/pge - personas.py 오른쪽 패널 연동 (피드백/추천문장 프롬프트 분리) — pge, 2026-06-11 17:48
- [`51a2e1f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/51a2e1f14bbf55efb201fd96fcd384a347360a9e) Merge branch 'feature/pge' of https://github.com/woawoal/NodeVelture into feature/pge — pge, 2026-06-11 17:48
- [`3d0167a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3d0167aa8259b8a09d61a0a596c1d064a9357c80) Feature/pge - 취향저격AI, LLM 타임아웃, 스트림 버그 수정 — pge, 2026-06-12 13:37
- [`0174395`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0174395a71fa1d228f967500aa1d0145eca1e9e7) Merge origin/dev into feature/pge - resolve conflicts — pge, 2026-06-12 13:40

</details>

---

<a id="pr-73"></a>
## #73 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-12 13:06 · 머지 2026-06-12 13:31  
변경 파일 9개 (+277 / −24) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/73) · 머지 커밋 [`07f2208`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/07f22085cd6d7342767d61ae97b1222a7e2ff72d)

<details><summary>PR 설명</summary>

## 작업 내용
Voice Mirroring 온보딩 완성도 보강 — 채팅 대사 추천에 voice-suggest 연동, 말투 설정 폼 저장/복원, 마이페이지 말투 카드 추가.

## 변경 파일
- `frontend/src/lib/chatApi.js` — `getVoiceSuggestions` 함수 추가
- `frontend/src/pages/chat/ui.jsx` — 말투 프로파일 있으면 voice-suggest 호출, 없으면 기존 추천으로 폴백. 추천 칩에 label 표시
- `frontend/src/pages/chat/ui.css` — `.suggestion-chip__label` 스타일 추가
- `frontend/src/pages/voice/voice.jsx` — 폼 상태 localStorage 자동 저장·복원, 완료 화면에 수정하기 버튼 추가
- `frontend/src/pages/voice/voice.css` — `.voice-btn-secondary` 스타일 추가
- `frontend/src/pages/mypage/mypage.jsx` — 말투 프로파일 카드(분석 태그 표시), 말투 설정 NAV 항목 추가
- `frontend/src/pages/mypage/mypage.css` — voice card 스타일 추가
- `frontend/src/pages/storylist/storylist.jsx` — 헤더에 내 서재 버튼 추가

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- voice-suggest 폴백 구조: 프로파일 없거나 API 실패 시 기존 `getSuggestions`로 자동 전환 (기존 사용자 영향 없음)
- localStorage 키: `voice_profile_answers` — 폼 작성 중 나가도 내용 유지됨
- 마이페이지 말투 카드는 프로파일 미설정 시 "설정하기 →", 설정 완료 시 분석 태그 + "수정 →" 표시

</details>

<details><summary>커밋 26개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27
- [`da9ae59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/da9ae59bac2a9da8901ddd655b50a16e398db478) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 21:05
- [`a6951a4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a6951a403b0d034c9144555216cf73d220860bff) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 11:17
- [`600dcd7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/600dcd7a091bde4518dde67b21f8301c3600a1bd) feat: personas 출력 규칙 강화 및 Neon DB 연동 보완 — fake150907, 2026-06-10 11:40
- [`59bd4b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/59bd4b0062bcc0aca7f25102be1b452483cbb4b6) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-10 12:01
- [`78c3133`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/78c3133f8dbda2a6496c33f4350445d4eff2583a) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 16:25
- [`565c656`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/565c6560832e5b8c4f6790d54c2fcc6b219271b2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:46
- [`a62eeb1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a62eeb188a6e64567858d035322adb0800382c96) feat: add F-WD-06 world tags + F-AS-02/F-CH-09 chat endpoints — fake150907, 2026-06-10 19:48
- [`6feb847`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6feb847bc73c5b63dabc52c12b16c85066ae883d) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:49
- [`a0d0619`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a0d061934665159d71c4a0d7e467e4fa27f2eca3) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 20:03
- [`20d3007`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/20d3007cfef6a706a2dc86fb59084b15ef7b1b35) feat(voice): add voice mirroring profile analysis and suggestion endpoints — fake150907, 2026-06-11 03:07
- [`7fbe5c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7fbe5c94fa8f96915b54e37121ef362da252a6d2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 03:09
- [`a61f767`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a61f767f101e8a0422ff8f7f02087f62705b9875) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-11 09:41
- [`863d3a7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/863d3a7e3b9985de7b2af1c725f896d6f65e1601) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 10:38
- [`8a8b9a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8a8b9a8df1b0eef03879abffb567a9fc54d951e5) feat: add voice mirroring onboarding page and user-scoped endpoint (F-VM) — fake150907, 2026-06-11 13:40
- [`e030beb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e030beb596a8d2c5b35f2c9b8e126de8f8a0f46e) Merge branch dev into feature/ygy — fake150907, 2026-06-11 13:49
- [`8d13369`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8d1336971e8591846bc672c81375862e45a09d62) fix(merge): resolve chats.py conflict - keep chat_context service separation — fake150907, 2026-06-11 14:05
- [`b33a86a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b33a86a1940b0d8fcbcfd3362e1f0c6988eda5ba) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 15:59
- [`55fd273`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/55fd27399741c8e32e7c5a57446e59e33aa23174) feat(voice-mirror): enhance onboarding flow and integrate voice-suggest — fake150907, 2026-06-12 11:33
- [`9873eb9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9873eb90c9402f444bd02e293c4056b4081c40d6) fix(merge): resolve conflicts with dev - keep voice-suggest and author-reaction — fake150907, 2026-06-12 11:40

</details>

---

<a id="pr-72"></a>
## #72 Feat/tts

**✅ 머지** · @wan03224 · `feat/tts` → `dev` · 생성 2026-06-12 02:20 · 머지 2026-06-12 12:37  
변경 파일 5개 (+467 / −245) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/72) · 머지 커밋 [`1d5adf7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1d5adf72397bb906221925a8fd1615ba7450b87a)

<details><summary>PR 설명</summary>

## 작업 내용
F-AV-02 첫 문장 낙독 — ElevenLabs TTS 연동 완료. Gemini 응답 narration 첫 50자 내외를 음성으로 변환해 reply 이벤트 후 event:audio 로 전달.

## 변경 파일
- `backend/app/services/tts.py` 신규
  - ElevenLabs eleven_multilingual_v2 모델 연동
  - 작가별 음성 ID 매핑 (백야/차로운/한여름/김도현)
  - 계정 2개로 API 키 분리 (ELEVENLABS_API_KEY_1 / ELEVENLABS_API_KEY_2)
  - narration 50자 내외 추출 로직 (`extract_first_sentence()`)
- `backend/app/api/v1/endpoints/chats.py` 수정
  - `stream_response()`에 TTS 변환 로직 추가
  - reply 이벤트 먼저 전달 후 TTS 변환 시작
  - 변환 완료 시 event:audio 로 base64 음성 데이터 전달
  - TTS 실패 시 음성 없이 정상 진행 (에러 핸들링)
- `backend/app/api/v1/endpoints/authors.py` 수정 (F-AS-05)
  - 작가 리액션 정적 데이터 추가 (5가지 상황)
  - `GET /authors/{author_id}/reactions` 전체 리액션 세트 반환
  - `GET /authors/{author_id}/reactions/{trigger}` 특정 상황 리액션 반환

## 테스트
- [x] 로컬에서 직접 확인함 (event:audio 수신 및 output.mp3 재생 성공)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `.env` 및 `config.py`에 추가 필요:
  ```
  ELEVENLABS_API_KEY_1=...
  ELEVENLABS_API_KEY_2=...
  ```
- ElevenLabs 무료 플랜은 라이브러리 음성 API 미지원 — Voice Design으로 직접 만든 음성 ID 사용
- TTS 음성은 메모리에만 존재 (base64 전달 후 서버에 파일 저장 없음) — 용량 걸정 없음
- 프론트(가은님) 이벤트 처리:
  ```javascript
  es.addEventListener("audio", (e) => {
    const { audio } = JSON.parse(e.data)
    const blob = new Blob([Uint8Array.from(atob(audio), c => c.charCodeAt(0))], { type: 'audio/mpeg' })
    new Audio(URL.createObjectURL(blob)).play()
  })
  ```

</details>

<details><summary>커밋 21개</summary>

- [`1a4e8a3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1a4e8a362cae4567d0353aaf7e6b9a35b9fc2e0d) refact/F-WD-06,F-QC-01 — wan03224, 2026-06-10 10:49
- [`5cd8298`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cd8298a9f704efc08e64f6f4f0b842193f79951) refact/F-AS-02/03 — wan03224, 2026-06-10 11:00
- [`9fe1020`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9fe10201c763debe182969e8d8cee62798eed416) refact/personas.py, feat/F-CH-09 — wan03224, 2026-06-10 11:06
- [`0c573c6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0c573c63209bf12f1592aa9ed65df138e0c88bd3) refact/F-EV-03 — wan03224, 2026-06-10 11:16
- [`833d8fe`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/833d8fe1ca526ddad543fc6ec79c27deb68ac487) refact/F-EV-06 — wan03224, 2026-06-10 11:28
- [`b4f2afd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b4f2afd6b810ce005edff75429b78b88da1d8659) Merge remote-tracking branch 'origin/dev' into feat/kdw_prompt_design — wan03224, 2026-06-10 11:39
- [`fd445af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fd445af5c47b49036a2aef08ea014df3b36b49e5) fix/__init__.py — wan03224, 2026-06-10 11:44
- [`650bfa5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/650bfa5d9612b18c59cd5f1bdbef1b2bcb166adc) doc/devlog — wan03224, 2026-06-10 11:45
- [`def0ece`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/def0ece1cadad4b1fc81c18981a6565effa6fb2b) merge/personas.py — wan03224, 2026-06-10 21:02
- [`b07e79c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b07e79c8d12224075d2e729a6aab6df91b7926ee) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feat/kdw_prompt_design — wan03224, 2026-06-10 21:02
- [`7609baa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7609baa2a5c314db8d2ab12ee0c0961a80a29f2d) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feat/kdw_prompt_design — wan03224, 2026-06-10 21:44
- [`965febf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/965febf61a69e23859d2bc217033b9ae4a0c1df5) feat/tts.py, chats.py — wan03224, 2026-06-10 22:12
- [`cedcf5b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cedcf5b4cf0a8fd48a17cb53e7bc4a9583343376) fix/apply chats.py, rollback dialogues.py — wan03224, 2026-06-10 23:10
- [`3f46a90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f46a908df70f0ad61921ff933c980684919a282) doc/devlog — wan03224, 2026-06-10 23:13
- [`776d540`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/776d54069624b6ca9270dd5c5664d022486b7fa3) fix(tts): OpenAI 클라이언트 lazy 초기화 — import 시 키 없어도 안전 — woawoal, 2026-06-11 09:23
- [`4a4e1ea`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a4e1ea4ce41b557ca59a2f2d27ab60d2482b359) feat(tts): 음성을 별도 event:audio로 분리 — 텍스트 응답 지연 제거 — woawoal, 2026-06-11 09:28
- [`141d12e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/141d12ef3733a4ff8bc13f92983978eebc117573) feat/TTS reply seperate tts_ready event — wan03224, 2026-06-11 14:36
- [`1635796`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1635796a5febdde3b0770bc8a7ff4c2336050c02) merge: TTS event:audio 리모트 버전 채택 — wan03224, 2026-06-11 14:41
- [`43e71ec`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/43e71ec19a937f111e35df156ca41b5ae495169a) feat/tts,config,chats , docs/kdw_devlog — wan03224, 2026-06-12 02:18
- [`3aa9416`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3aa941674711308cfe43ebebb6f66737e419a68d) Merge branch 'dev' into feat/tts — wan03224, 2026-06-12 02:41
- [`ffee1be`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ffee1be6ce59b9cc91c98cf0d30ff61ec5192be9) fix(chat): dev 머지 깨짐 복구 — 중복 select+빈 if 제거, MemosBody 정의 복구 — woawoal, 2026-06-12 09:02

</details>

---

<a id="pr-71"></a>
## #71 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-11 22:28 · 머지 2026-06-11 22:29  
변경 파일 2개 (+43 / −9) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/71) · 머지 커밋 [`99a614b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/99a614b7307871593f4539ae1c3a429ba2f136a0)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 60개</summary>

- [`2f59004`](https://github.com/woawoal/NodeVelture/commit/2f59004539c62f108b5c81afbe6714e5d5bfaff9) (원본) fix(chat): 채팅 응답 JSON 모드 강제 + 파서 견고화(null·깨진 JSON) + E2E 새 컨트랙트 대응 — woawoal, 2026-06-09 20:07
- [`33e9d47`](https://github.com/woawoal/NodeVelture/commit/33e9d47872b89fc5a09febb20ff4e65f5ab6f64e) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 (Gemini 임베딩 + 코사인 top-K) — woawoal, 2026-06-09 20:40
- [`b20ae8e`](https://github.com/woawoal/NodeVelture/commit/b20ae8e7b278f812bbcaa8cf3d9c456980725a75) (원본) fix(prompt): 출력 한국어 강제 한 줄 추가 (Groq 다국어 글자 누수 완화) — woawoal, 2026-06-09 20:40
- [`e1ab335`](https://github.com/woawoal/NodeVelture/commit/e1ab33501e5ddc8aa0490fed0411c7b043ed1baa) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 + 시연 데모 — woawoal, 2026-06-09 20:51
- [`fc0e9aa`](https://github.com/woawoal/NodeVelture/commit/fc0e9aade65f85defeae6d8f91b133cc279d204e) (원본) feat(chat): 설정 일관성 검수 (F-QC-01) — RAG 기억과 대조해 모순 탐지 — woawoal, 2026-06-09 21:23
- [`68efd8f`](https://github.com/woawoal/NodeVelture/commit/68efd8f806805b7b201bbd625a8ce34d341a0eff) (원본) feat(novel): 문체 RAG — 작가별 문체 샘플 few-shot 검색 주입 + 문서 상태 갱신 — woawoal, 2026-06-09 21:35
- [`9fd7090`](https://github.com/woawoal/NodeVelture/commit/9fd7090cc14c66de4a1c830ca6c09d254cd17bf2) (원본) feat(chat): 작가 메모 주입(F-CH-11) + 다음 전개 제안(F-AS) + 컨텍스트 윈도우 절약(F-SY-10) — woawoal, 2026-06-09 21:52
- [`a348556`](https://github.com/woawoal/NodeVelture/commit/a348556576d69a5c8c6151959e2c745e1e7bad81) (원본) feat(api-logs): 모델별·세션별 토큰 사용량 집계 (F-SY-09) — woawoal, 2026-06-09 21:52
- [`433811d`](https://github.com/woawoal/NodeVelture/commit/433811d766c5b9ea37f3642b30075700d5ae2198) (원본) feat(eval): 맨손 vs 우리 근거 리포트 측정 도구 (F-EV-06) — woawoal, 2026-06-09 21:53
- [`d66b7ff`](https://github.com/woawoal/NodeVelture/commit/d66b7ff6c0b45e1ac86679383df5f9d0f473729f) (원본) docs: 기능정의서·업무분담 상태 갱신 (F-SY-09·F-CH-11·F-AS·F-SY-10·F-EV-06) — woawoal, 2026-06-09 21:53
- [`d7f6606`](https://github.com/woawoal/NodeVelture/commit/d7f66067f1308a1edadcb7650ee656522169b68f) (원본) feat(novel): 문체 RAG 보강 — 샘플 풀 확대(4→12/작가) + 목소리만 참고하도록 프롬프트 강화 — woawoal, 2026-06-09 22:07
- [`4207d24`](https://github.com/woawoal/NodeVelture/commit/4207d24d925892239fa2448d073bcdeed5acf2d5) (원본) feat(novel): 문체 RAG on/off 토글(use_style) + 다회 평균 시연 데모 — woawoal, 2026-06-09 22:17
- [`42424c8`](https://github.com/woawoal/NodeVelture/commit/42424c8bf4d04d155ba2da31fe4d43150e6f0bea) (원본) docs(rag): RAG 3종(기억·검수·문체) 성능 지표 측정 결과 문서 — woawoal, 2026-06-09 22:21
- [`df8418a`](https://github.com/woawoal/NodeVelture/commit/df8418a17c53ffd7f7c9cddec7d26f251f570699) (원본) docs(devlog): 2026-06-09 개발일지 — RAG 3종·채팅 안정화·백엔드 백로그·Neon 전환 — woawoal, 2026-06-09 22:36
- [`3ad6653`](https://github.com/woawoal/NodeVelture/commit/3ad665367da65cdc53d14ec520c891a3200ef33c) (원본) docs: 2026-06-09 개발일지 작성 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:39
- [`f52e031`](https://github.com/woawoal/NodeVelture/commit/f52e0318a4b4b5a19a81a5fe071719cb5677348a) (원본) docs(devlog): 2026-06-09 개발일지 보강 — LLM 파이프라인·프론트 테마·문서 현행화 누락분 추가 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:44
- [`00f3cb0`](https://github.com/woawoal/NodeVelture/commit/00f3cb05b626c511c492e08e4f0e5ac5adf09ad3) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 22:44
- [`eab9881`](https://github.com/woawoal/NodeVelture/commit/eab98817feeb778f1fd42070d1275ec4a31971e0) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 23:22
- [`c912c48`](https://github.com/woawoal/NodeVelture/commit/c912c488d211037482d09d525671d12c13609b5a) (원본) docs: 2026-06-10 아침 스크럼 반영 — 업무분담·기능정의서 (랜덤/AI 세계관·로그인·preset 확대·few-shot·Neon✅) — woawoal, 2026-06-10 09:47
- [`d180f03`](https://github.com/woawoal/NodeVelture/commit/d180f036fccf3573bfe306971c2a9818ea72a26c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 11:04
- [`afad6ae`](https://github.com/woawoal/NodeVelture/commit/afad6ae6e2c2b5e7991affc81ead228986f31318) (원본) fix(chat): 머지 누락된 get_author_prompt import 복구 (채팅 크래시) + 업무분담 PR 반영 — woawoal, 2026-06-10 11:09
- [`cdd0e17`](https://github.com/woawoal/NodeVelture/commit/cdd0e17692c9425f18aef08a2472e92bef58f08c) (원본) feat(front): 작가 테마 새로고침 유지 — useAuthorTheme 훅 + 전 페이지 적용(chat/read는 session.author_id) — woawoal, 2026-06-10 11:24
- [`cf66a9c`](https://github.com/woawoal/NodeVelture/commit/cf66a9c07ba91de9583e4843e06736374ee712f0) (원본) docs(업무분담): 작가 대표 대사(quote) 초안 → 다듬기 할 일 추가 — woawoal, 2026-06-10 11:47
- [`bb43350`](https://github.com/woawoal/NodeVelture/commit/bb4335021c990a3f288f63e634822ed1aa7f4ee8) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 12:09
- [`5902361`](https://github.com/woawoal/NodeVelture/commit/5902361fe69f068d3d43766aa3e333b4533c2c82) (원본) feat(llm): Vertex AI(ADC) 지원 — USE_VERTEX 시 Gemini 2.5 Flash + 임베딩을 Vertex로 — woawoal, 2026-06-10 13:02
- [`0e79877`](https://github.com/woawoal/NodeVelture/commit/0e79877edf23c2d4e3606961cf4271bd8871eb69) (원본) docs(server-ops): 2026-06-10 LLM 엔진 Vertex 전환 이슈 기록 (키 형식·ADC 우회·모델·속도·Redis) — woawoal, 2026-06-10 13:18
- [`f41d769`](https://github.com/woawoal/NodeVelture/commit/f41d7696cd50b7c475fc59d5060fda225467ee46) (원본) docs(scrum): 2026-06-10 중간 진도 점검 (자유양식·데모 분담·검증 반영) — woawoal, 2026-06-10 13:25
- [`659b8c6`](https://github.com/woawoal/NodeVelture/commit/659b8c6af24af42dd9394b4d3d0562fa5d3c5c82) (원본) docs(scrum): 2026-06-10 중간 진도 점검 HTML (기능정의서 스타일) — woawoal, 2026-06-10 13:44
- [`36e602c`](https://github.com/woawoal/NodeVelture/commit/36e602ca764388eff5a94fd58cba23fd161ab587) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 분담 추가 — woawoal, 2026-06-10 16:17
- [`c2ddcbf`](https://github.com/woawoal/NodeVelture/commit/c2ddcbf845bdde4e8462e01bb7c43b16ec85e9b3) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 — 역할별 기존 할일에 통합 — woawoal, 2026-06-10 16:20
- [`4822ee8`](https://github.com/woawoal/NodeVelture/commit/4822ee83e8fb588bee41f228e3a5185589b9223a) (원본) docs: F-AV-04 응답 감정→아바타 자막 기능 추가 (기능정의서·업무분담 동기화) — woawoal, 2026-06-10 16:56
- [`6f86dd3`](https://github.com/woawoal/NodeVelture/commit/6f86dd324298eb505529738db7819b8f73f0ca99) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:02
- [`64a32b0`](https://github.com/woawoal/NodeVelture/commit/64a32b01e1cf77b6cd6dba456994d6af514b9c38) (원본) feat(llm): Gemini thinking off로 응답 속도 개선(8s→2s) + 페르소나 정량평가 스크립트 — woawoal, 2026-06-10 17:12
- [`9ca844b`](https://github.com/woawoal/NodeVelture/commit/9ca844b15393d4be9feeef2d8e4134f0db0ad57e) (원본) docs: 06-10 14:00 강사님 스크럼 + 중간점검 체크리스트(날짜 컨벤션) + 업무분담 머지PR 완료 체크 — woawoal, 2026-06-10 17:12
- [`1dbcfae`](https://github.com/woawoal/NodeVelture/commit/1dbcfaebe403d8cee3985642709f2bb65c6870c7) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:37
- [`2a2cb45`](https://github.com/woawoal/NodeVelture/commit/2a2cb45987bf701423760d48ecc21dbea2c77e02) (원본) chore(deploy): Cloud Run 배포용 Dockerfile + .dockerignore — woawoal, 2026-06-10 19:47
- [`9d21816`](https://github.com/woawoal/NodeVelture/commit/9d21816bcedd55bd64fbd76d4b181e8dfc2569a4) (원본) chore(deploy): Cloud Run 배포 구성(Dockerfile·.dockerignore) + server-ops 배포 기록 — woawoal, 2026-06-10 19:48
- [`f303686`](https://github.com/woawoal/NodeVelture/commit/f303686e7a6be524a85b04e2d61fb198a1a0b17c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 20:01
- [`54d1524`](https://github.com/woawoal/NodeVelture/commit/54d1524803a86f2e86a11999c3977683b3cf38d0) (원본) docs(업무분담): F-PR-03 개인화 프롬프트(취향 기반 추천·코칭) 추가 — 개인화는 코치 층만, 소설 출력엔 정체성 주입 금지 원칙 명시 — woawoal, 2026-06-10 20:54
- [`cbb438e`](https://github.com/woawoal/NodeVelture/commit/cbb438e9a911474b8a8b9825833446cc4769195c) (원본) feat(reaction): F-AS-05 작가 리액션 — 감정 분류(LLM closed-set) + 작가 톤 풀에서 문장 추출 — woawoal, 2026-06-10 21:07
- [`2ce1ec3`](https://github.com/woawoal/NodeVelture/commit/2ce1ec389f4469ad1980bc9fc35419150edcd618) (원본) docs(devlog): 2026-06-10 작업 기록 (Vertex 전환·작가 리액션·개인화 경계·팀 PR 머지) — woawoal, 2026-06-10 21:09
- [`b5a988b`](https://github.com/woawoal/NodeVelture/commit/b5a988bb39b5e4d5f660965595b016eae6e211cd) (원본) fix(backend): pin groq/openai versions to avoid pip backtracking on Cloud Run build — woawoal, 2026-06-10 21:51
- [`a99e689`](https://github.com/woawoal/NodeVelture/commit/a99e689fd3cff9ae0a94cd1150f95e824ce807a5) (원본) docs(업무분담): 분담 기준을 기능 단위 책임제로 변경 — woawoal, 2026-06-11 09:28
- [`dc1ea78`](https://github.com/woawoal/NodeVelture/commit/dc1ea7830b6cffee0949a1b0817bf28ae9d030e1) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-11 10:45
- [`7a92e21`](https://github.com/woawoal/NodeVelture/commit/7a92e2169b71b56238e126e01e4cf5170e6e7eae) (원본) feat(chat): 작가 아바타 협업 UI — 생각중·기억소환·일관성지적·메모 받아적기 — woawoal, 2026-06-11 10:46
- [`f80a916`](https://github.com/woawoal/NodeVelture/commit/f80a916bd45bd6ad27921978933fc12f1e79d060) (원본) docs(업무분담): 가은 마이페이지·가연 로그인/말투 팝업(F-VM) 추가 — storylist 중복·개인화 경계 주의 명시 — woawoal, 2026-06-11 11:44
- [`1d7385c`](https://github.com/woawoal/NodeVelture/commit/1d7385cddf4ed596eb3bc8e76bcbf46c3559cd4e) (원본) chore(front): 로그인 의존성 미설치 시 빈 스텁으로 우회 — 앱 기동 보장 — woawoal, 2026-06-11 13:57
- [`834b467`](https://github.com/woawoal/NodeVelture/commit/834b467afa488efa52786a5fbc3508faf9948ffd) (원본) chore(deploy): GCP 조직 정책 — allowedPolicyMemberDomains 공개 허용 (Cloud Run 공개 접근) — woawoal, 2026-06-11 13:57
- [`7bbe39f`](https://github.com/woawoal/NodeVelture/commit/7bbe39fcf1a5916c5e9ac1a2856b5bc8cd2b756e) (원본) fix(chat): 전송 즉시 '작가가 쓰는 중' 표시로 체감 지연 제거 — woawoal, 2026-06-11 15:21
- [`a1b8853`](https://github.com/woawoal/NodeVelture/commit/a1b885344782843e500da4a5b22ad9b416f2e5b4) (원본) docs(업무분담): 로컬 편집 반영 — woawoal, 2026-06-11 15:21
- [`d5a8f4d`](https://github.com/woawoal/NodeVelture/commit/d5a8f4d912cb6910acfb17913cba78f3a3383d45) (원본) Merge origin/dev into feature/jyj: voice 엔드포인트·mypage 통합 — woawoal, 2026-06-11 15:32
- [`41134e1`](https://github.com/woawoal/NodeVelture/commit/41134e1f303c7c3d733442d55648ff32488ee0e4) (원본) chore(front): ui.jsx를 dev 최신 버전으로 반영 (시연 미진행 → dev UI 채택) — woawoal, 2026-06-11 15:33
- [`563afc2`](https://github.com/woawoal/NodeVelture/commit/563afc2b571f7e7fc0d3a3ce1578b10e47b9802d) (원본) feat(chat): F-AS-05 작가 리액션 자막 — 사진 위 영화자막 스타일 + /reaction 연동 — woawoal, 2026-06-11 19:20
- [`838b1d0`](https://github.com/woawoal/NodeVelture/commit/838b1d012f79b1c8fea4e097af354ae757254236) (원본) docs: 스크럼·업무분담 갱신 — woawoal, 2026-06-11 19:22
- [`5c50f40`](https://github.com/woawoal/NodeVelture/commit/5c50f40548dc0842b74bc63b902388c52bb4b1ac) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-11 19:28
- [`cf18b3e`](https://github.com/woawoal/NodeVelture/commit/cf18b3ea687a649338c8aa6da0a502f2550feae3) (원본) docs(업무분담): 17:30 회의 — 관심사 추천 RAG(가은)·오탈자 메모태그(윤정) 추가 — woawoal, 2026-06-11 19:31
- [`c9b4ead`](https://github.com/woawoal/NodeVelture/commit/c9b4ead530dd41e31f3a7265dd89efadda897795) (원본) feat(chat): 작가 리액션 자막 + 채팅 페이지 UI 폴리시 — woawoal, 2026-06-11 22:05
- [`b885d52`](https://github.com/woawoal/NodeVelture/commit/b885d5249068a283104433a90f02f4b53c13b08f) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-11 22:17
- [`6d73511`](https://github.com/woawoal/NodeVelture/commit/6d735115a173e6f49dbf528e679b5d0416fa7e10) (원본) docs(devlog): 2026-06-11 작업 전면 보강 — 팀 PR 머지·마이그레이션·배포 게이트·아바타 UI 등 누락분 추가 — woawoal, 2026-06-11 22:25
- [`aefad01`](https://github.com/woawoal/NodeVelture/commit/aefad011d4a916c65dcd450e27d5c59667df7892) (원본) fix(read): 로딩 영상 없을 때 무한대기 → onError·타임아웃 폴백 (작가1·2·4 소설 안 열리던 문제) — woawoal, 2026-06-11 22:28

</details>

---

<a id="pr-70"></a>
## #70 feat(chat): F-AS-05 작가 리액션(자막+엔드포인트) + 배포/빌드 보조 + 문서

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-11 19:51 · 머지 2026-06-11 22:10  
변경 파일 20개 (+915 / −150) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/70) · 머지 커밋 [`bf85c42`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bf85c42da41b8e2ef9afe2508e4aa4835a2fe1df)

<details><summary>PR 설명</summary>

## 작업 내용
F-AS-05 작가 리액션을 **백엔드 엔드포인트 + 프론트 아바타 자막**으로 완성하고, 배포/빌드 우회 보조와 문서를 반영합니다.

## 변경 파일
**F-AS-05 작가 리액션**
- `backend/.../chats.py` — `POST /chats/{id}/reaction` 복구(#64/#66 재작성 때 누락됐던 것) — 감정 분류(LLM) + `reactions.py` 작가 톤 풀에서 추출
- `frontend/src/lib/chatApi.js` — `getAuthorReaction()`
- `frontend/src/pages/chat/ui.jsx`·`ui.css` — 작가 사진 위 **영화 자막 스타일**(흰 글씨+그림자) 리액션 표시, 4.5초 후 사라짐

**배포/빌드 보조**
- `backend/policy.yaml` — GCP 조직 정책(공개 접근 허용)
- `backend/requirements.txt` — groq/openai 버전 핀
- `frontend/.../neonStub.*`·`vite.config.js` — 로그인 의존성 미설치 시 빈 스텁 우회(앱 기동 보장)

**문서**
- `docs/scrum/scrum.md` — 06-11 강사님 스크럼
- `docs/업무분담.md` — 분담 갱신

## 테스트
- [x] 로컬 확인 — 프론트 빌드 통과, 리액션 자막 동작(로컬 백엔드 /reaction)
- [x] import OK

## ⚠️ 참고 — #69와 중복
- 리액션 **백엔드 엔드포인트**는 별도 PR **#69**에도 있음. **둘 중 하나만 머지**해야 함(중복).
- 권장: 이 PR로 백엔드+프론트 함께 가고 **#69는 닫기**. (또는 #69 먼저 머지 후 이 PR에서 chats.py 충돌 해결)

</details>

<details><summary>커밋 57개</summary>

- [`2f59004`](https://github.com/woawoal/NodeVelture/commit/2f59004539c62f108b5c81afbe6714e5d5bfaff9) (원본) fix(chat): 채팅 응답 JSON 모드 강제 + 파서 견고화(null·깨진 JSON) + E2E 새 컨트랙트 대응 — woawoal, 2026-06-09 20:07
- [`33e9d47`](https://github.com/woawoal/NodeVelture/commit/33e9d47872b89fc5a09febb20ff4e65f5ab6f64e) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 (Gemini 임베딩 + 코사인 top-K) — woawoal, 2026-06-09 20:40
- [`b20ae8e`](https://github.com/woawoal/NodeVelture/commit/b20ae8e7b278f812bbcaa8cf3d9c456980725a75) (원본) fix(prompt): 출력 한국어 강제 한 줄 추가 (Groq 다국어 글자 누수 완화) — woawoal, 2026-06-09 20:40
- [`e1ab335`](https://github.com/woawoal/NodeVelture/commit/e1ab33501e5ddc8aa0490fed0411c7b043ed1baa) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 + 시연 데모 — woawoal, 2026-06-09 20:51
- [`fc0e9aa`](https://github.com/woawoal/NodeVelture/commit/fc0e9aade65f85defeae6d8f91b133cc279d204e) (원본) feat(chat): 설정 일관성 검수 (F-QC-01) — RAG 기억과 대조해 모순 탐지 — woawoal, 2026-06-09 21:23
- [`68efd8f`](https://github.com/woawoal/NodeVelture/commit/68efd8f806805b7b201bbd625a8ce34d341a0eff) (원본) feat(novel): 문체 RAG — 작가별 문체 샘플 few-shot 검색 주입 + 문서 상태 갱신 — woawoal, 2026-06-09 21:35
- [`9fd7090`](https://github.com/woawoal/NodeVelture/commit/9fd7090cc14c66de4a1c830ca6c09d254cd17bf2) (원본) feat(chat): 작가 메모 주입(F-CH-11) + 다음 전개 제안(F-AS) + 컨텍스트 윈도우 절약(F-SY-10) — woawoal, 2026-06-09 21:52
- [`a348556`](https://github.com/woawoal/NodeVelture/commit/a348556576d69a5c8c6151959e2c745e1e7bad81) (원본) feat(api-logs): 모델별·세션별 토큰 사용량 집계 (F-SY-09) — woawoal, 2026-06-09 21:52
- [`433811d`](https://github.com/woawoal/NodeVelture/commit/433811d766c5b9ea37f3642b30075700d5ae2198) (원본) feat(eval): 맨손 vs 우리 근거 리포트 측정 도구 (F-EV-06) — woawoal, 2026-06-09 21:53
- [`d66b7ff`](https://github.com/woawoal/NodeVelture/commit/d66b7ff6c0b45e1ac86679383df5f9d0f473729f) (원본) docs: 기능정의서·업무분담 상태 갱신 (F-SY-09·F-CH-11·F-AS·F-SY-10·F-EV-06) — woawoal, 2026-06-09 21:53
- [`d7f6606`](https://github.com/woawoal/NodeVelture/commit/d7f66067f1308a1edadcb7650ee656522169b68f) (원본) feat(novel): 문체 RAG 보강 — 샘플 풀 확대(4→12/작가) + 목소리만 참고하도록 프롬프트 강화 — woawoal, 2026-06-09 22:07
- [`4207d24`](https://github.com/woawoal/NodeVelture/commit/4207d24d925892239fa2448d073bcdeed5acf2d5) (원본) feat(novel): 문체 RAG on/off 토글(use_style) + 다회 평균 시연 데모 — woawoal, 2026-06-09 22:17
- [`42424c8`](https://github.com/woawoal/NodeVelture/commit/42424c8bf4d04d155ba2da31fe4d43150e6f0bea) (원본) docs(rag): RAG 3종(기억·검수·문체) 성능 지표 측정 결과 문서 — woawoal, 2026-06-09 22:21
- [`df8418a`](https://github.com/woawoal/NodeVelture/commit/df8418a17c53ffd7f7c9cddec7d26f251f570699) (원본) docs(devlog): 2026-06-09 개발일지 — RAG 3종·채팅 안정화·백엔드 백로그·Neon 전환 — woawoal, 2026-06-09 22:36
- [`3ad6653`](https://github.com/woawoal/NodeVelture/commit/3ad665367da65cdc53d14ec520c891a3200ef33c) (원본) docs: 2026-06-09 개발일지 작성 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:39
- [`f52e031`](https://github.com/woawoal/NodeVelture/commit/f52e0318a4b4b5a19a81a5fe071719cb5677348a) (원본) docs(devlog): 2026-06-09 개발일지 보강 — LLM 파이프라인·프론트 테마·문서 현행화 누락분 추가 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:44
- [`00f3cb0`](https://github.com/woawoal/NodeVelture/commit/00f3cb05b626c511c492e08e4f0e5ac5adf09ad3) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 22:44
- [`eab9881`](https://github.com/woawoal/NodeVelture/commit/eab98817feeb778f1fd42070d1275ec4a31971e0) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 23:22
- [`c912c48`](https://github.com/woawoal/NodeVelture/commit/c912c488d211037482d09d525671d12c13609b5a) (원본) docs: 2026-06-10 아침 스크럼 반영 — 업무분담·기능정의서 (랜덤/AI 세계관·로그인·preset 확대·few-shot·Neon✅) — woawoal, 2026-06-10 09:47
- [`d180f03`](https://github.com/woawoal/NodeVelture/commit/d180f036fccf3573bfe306971c2a9818ea72a26c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 11:04
- [`afad6ae`](https://github.com/woawoal/NodeVelture/commit/afad6ae6e2c2b5e7991affc81ead228986f31318) (원본) fix(chat): 머지 누락된 get_author_prompt import 복구 (채팅 크래시) + 업무분담 PR 반영 — woawoal, 2026-06-10 11:09
- [`cdd0e17`](https://github.com/woawoal/NodeVelture/commit/cdd0e17692c9425f18aef08a2472e92bef58f08c) (원본) feat(front): 작가 테마 새로고침 유지 — useAuthorTheme 훅 + 전 페이지 적용(chat/read는 session.author_id) — woawoal, 2026-06-10 11:24
- [`cf66a9c`](https://github.com/woawoal/NodeVelture/commit/cf66a9c07ba91de9583e4843e06736374ee712f0) (원본) docs(업무분담): 작가 대표 대사(quote) 초안 → 다듬기 할 일 추가 — woawoal, 2026-06-10 11:47
- [`bb43350`](https://github.com/woawoal/NodeVelture/commit/bb4335021c990a3f288f63e634822ed1aa7f4ee8) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 12:09
- [`5902361`](https://github.com/woawoal/NodeVelture/commit/5902361fe69f068d3d43766aa3e333b4533c2c82) (원본) feat(llm): Vertex AI(ADC) 지원 — USE_VERTEX 시 Gemini 2.5 Flash + 임베딩을 Vertex로 — woawoal, 2026-06-10 13:02
- [`0e79877`](https://github.com/woawoal/NodeVelture/commit/0e79877edf23c2d4e3606961cf4271bd8871eb69) (원본) docs(server-ops): 2026-06-10 LLM 엔진 Vertex 전환 이슈 기록 (키 형식·ADC 우회·모델·속도·Redis) — woawoal, 2026-06-10 13:18
- [`f41d769`](https://github.com/woawoal/NodeVelture/commit/f41d7696cd50b7c475fc59d5060fda225467ee46) (원본) docs(scrum): 2026-06-10 중간 진도 점검 (자유양식·데모 분담·검증 반영) — woawoal, 2026-06-10 13:25
- [`659b8c6`](https://github.com/woawoal/NodeVelture/commit/659b8c6af24af42dd9394b4d3d0562fa5d3c5c82) (원본) docs(scrum): 2026-06-10 중간 진도 점검 HTML (기능정의서 스타일) — woawoal, 2026-06-10 13:44
- [`36e602c`](https://github.com/woawoal/NodeVelture/commit/36e602ca764388eff5a94fd58cba23fd161ab587) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 분담 추가 — woawoal, 2026-06-10 16:17
- [`c2ddcbf`](https://github.com/woawoal/NodeVelture/commit/c2ddcbf845bdde4e8462e01bb7c43b16ec85e9b3) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 — 역할별 기존 할일에 통합 — woawoal, 2026-06-10 16:20
- [`4822ee8`](https://github.com/woawoal/NodeVelture/commit/4822ee83e8fb588bee41f228e3a5185589b9223a) (원본) docs: F-AV-04 응답 감정→아바타 자막 기능 추가 (기능정의서·업무분담 동기화) — woawoal, 2026-06-10 16:56
- [`6f86dd3`](https://github.com/woawoal/NodeVelture/commit/6f86dd324298eb505529738db7819b8f73f0ca99) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:02
- [`64a32b0`](https://github.com/woawoal/NodeVelture/commit/64a32b01e1cf77b6cd6dba456994d6af514b9c38) (원본) feat(llm): Gemini thinking off로 응답 속도 개선(8s→2s) + 페르소나 정량평가 스크립트 — woawoal, 2026-06-10 17:12
- [`9ca844b`](https://github.com/woawoal/NodeVelture/commit/9ca844b15393d4be9feeef2d8e4134f0db0ad57e) (원본) docs: 06-10 14:00 강사님 스크럼 + 중간점검 체크리스트(날짜 컨벤션) + 업무분담 머지PR 완료 체크 — woawoal, 2026-06-10 17:12
- [`1dbcfae`](https://github.com/woawoal/NodeVelture/commit/1dbcfaebe403d8cee3985642709f2bb65c6870c7) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:37
- [`2a2cb45`](https://github.com/woawoal/NodeVelture/commit/2a2cb45987bf701423760d48ecc21dbea2c77e02) (원본) chore(deploy): Cloud Run 배포용 Dockerfile + .dockerignore — woawoal, 2026-06-10 19:47
- [`9d21816`](https://github.com/woawoal/NodeVelture/commit/9d21816bcedd55bd64fbd76d4b181e8dfc2569a4) (원본) chore(deploy): Cloud Run 배포 구성(Dockerfile·.dockerignore) + server-ops 배포 기록 — woawoal, 2026-06-10 19:48
- [`f303686`](https://github.com/woawoal/NodeVelture/commit/f303686e7a6be524a85b04e2d61fb198a1a0b17c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 20:01
- [`54d1524`](https://github.com/woawoal/NodeVelture/commit/54d1524803a86f2e86a11999c3977683b3cf38d0) (원본) docs(업무분담): F-PR-03 개인화 프롬프트(취향 기반 추천·코칭) 추가 — 개인화는 코치 층만, 소설 출력엔 정체성 주입 금지 원칙 명시 — woawoal, 2026-06-10 20:54
- [`cbb438e`](https://github.com/woawoal/NodeVelture/commit/cbb438e9a911474b8a8b9825833446cc4769195c) (원본) feat(reaction): F-AS-05 작가 리액션 — 감정 분류(LLM closed-set) + 작가 톤 풀에서 문장 추출 — woawoal, 2026-06-10 21:07
- [`2ce1ec3`](https://github.com/woawoal/NodeVelture/commit/2ce1ec389f4469ad1980bc9fc35419150edcd618) (원본) docs(devlog): 2026-06-10 작업 기록 (Vertex 전환·작가 리액션·개인화 경계·팀 PR 머지) — woawoal, 2026-06-10 21:09
- [`b5a988b`](https://github.com/woawoal/NodeVelture/commit/b5a988bb39b5e4d5f660965595b016eae6e211cd) (원본) fix(backend): pin groq/openai versions to avoid pip backtracking on Cloud Run build — woawoal, 2026-06-10 21:51
- [`a99e689`](https://github.com/woawoal/NodeVelture/commit/a99e689fd3cff9ae0a94cd1150f95e824ce807a5) (원본) docs(업무분담): 분담 기준을 기능 단위 책임제로 변경 — woawoal, 2026-06-11 09:28
- [`dc1ea78`](https://github.com/woawoal/NodeVelture/commit/dc1ea7830b6cffee0949a1b0817bf28ae9d030e1) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-11 10:45
- [`7a92e21`](https://github.com/woawoal/NodeVelture/commit/7a92e2169b71b56238e126e01e4cf5170e6e7eae) (원본) feat(chat): 작가 아바타 협업 UI — 생각중·기억소환·일관성지적·메모 받아적기 — woawoal, 2026-06-11 10:46
- [`f80a916`](https://github.com/woawoal/NodeVelture/commit/f80a916bd45bd6ad27921978933fc12f1e79d060) (원본) docs(업무분담): 가은 마이페이지·가연 로그인/말투 팝업(F-VM) 추가 — storylist 중복·개인화 경계 주의 명시 — woawoal, 2026-06-11 11:44
- [`1d7385c`](https://github.com/woawoal/NodeVelture/commit/1d7385cddf4ed596eb3bc8e76bcbf46c3559cd4e) (원본) chore(front): 로그인 의존성 미설치 시 빈 스텁으로 우회 — 앱 기동 보장 — woawoal, 2026-06-11 13:57
- [`834b467`](https://github.com/woawoal/NodeVelture/commit/834b467afa488efa52786a5fbc3508faf9948ffd) (원본) chore(deploy): GCP 조직 정책 — allowedPolicyMemberDomains 공개 허용 (Cloud Run 공개 접근) — woawoal, 2026-06-11 13:57
- [`7bbe39f`](https://github.com/woawoal/NodeVelture/commit/7bbe39fcf1a5916c5e9ac1a2856b5bc8cd2b756e) (원본) fix(chat): 전송 즉시 '작가가 쓰는 중' 표시로 체감 지연 제거 — woawoal, 2026-06-11 15:21
- [`a1b8853`](https://github.com/woawoal/NodeVelture/commit/a1b885344782843e500da4a5b22ad9b416f2e5b4) (원본) docs(업무분담): 로컬 편집 반영 — woawoal, 2026-06-11 15:21
- [`d5a8f4d`](https://github.com/woawoal/NodeVelture/commit/d5a8f4d912cb6910acfb17913cba78f3a3383d45) (원본) Merge origin/dev into feature/jyj: voice 엔드포인트·mypage 통합 — woawoal, 2026-06-11 15:32
- [`41134e1`](https://github.com/woawoal/NodeVelture/commit/41134e1f303c7c3d733442d55648ff32488ee0e4) (원본) chore(front): ui.jsx를 dev 최신 버전으로 반영 (시연 미진행 → dev UI 채택) — woawoal, 2026-06-11 15:33
- [`563afc2`](https://github.com/woawoal/NodeVelture/commit/563afc2b571f7e7fc0d3a3ce1578b10e47b9802d) (원본) feat(chat): F-AS-05 작가 리액션 자막 — 사진 위 영화자막 스타일 + /reaction 연동 — woawoal, 2026-06-11 19:20
- [`838b1d0`](https://github.com/woawoal/NodeVelture/commit/838b1d012f79b1c8fea4e097af354ae757254236) (원본) docs: 스크럼·업무분담 갱신 — woawoal, 2026-06-11 19:22
- [`5c50f40`](https://github.com/woawoal/NodeVelture/commit/5c50f40548dc0842b74bc63b902388c52bb4b1ac) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-11 19:28
- [`cf18b3e`](https://github.com/woawoal/NodeVelture/commit/cf18b3ea687a649338c8aa6da0a502f2550feae3) (원본) docs(업무분담): 17:30 회의 — 관심사 추천 RAG(가은)·오탈자 메모태그(윤정) 추가 — woawoal, 2026-06-11 19:31
- [`c9b4ead`](https://github.com/woawoal/NodeVelture/commit/c9b4ead530dd41e31f3a7265dd89efadda897795) (원본) feat(chat): 작가 리액션 자막 + 채팅 페이지 UI 폴리시 — woawoal, 2026-06-11 22:05

</details>

---

<a id="pr-69"></a>
## #69 fix(chat): F-AS-05 작가 리액션 엔드포인트 dev 복구

**❌ 닫힘** · @woawoal · `fix/restore-reaction` → `dev` · 생성 2026-06-11 19:46 · 닫힘 2026-06-11 19:53  
변경 파일 1개 (+61 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/69)

<details><summary>PR 설명</summary>

## 작업 내용
#64/#66에서 chats.py를 chat_context로 재작성하면서 **`POST /chats/{id}/reaction` 엔드포인트가 누락**됐습니다. `reactions.py`(작가 톤 풀)는 dev에 남아있지만 호출하는 엔드포인트가 없어 死코드였고, 프론트 작가 리액션 자막(F-AS-05)이 dev/배포본에서 404로 안 떴습니다. 엔드포인트를 dev 구조에 맞춰 복구합니다.

## 변경 파일
- `backend/app/api/v1/endpoints/chats.py` — `import re`·`reactions` import + `classify_emotion`(감정 6종 closed-set 분류) + `ReactionRequest` + `POST /{chat_id}/reaction` 복구

## 테스트
- [x] import OK, 라우트 등록 확인 (`/api/v1/chats/{chat_id}/reaction`)
- LLM은 감정 분류만, 실제 문장은 `reactions.py` 작가별 풀에서 추출 → 작가 문체 보장

## 참고
- 프론트(아바타 자막)는 별도 PR에서 `/reaction` 호출.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 1개</summary>

- [`c68880d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c68880de76a6aec74ea671cee3d72f7cac806ed5) fix(chat): F-AS-05 작가 리액션 엔드포인트 dev에 복구 — woawoal, 2026-06-11 19:45

</details>

---

<a id="pr-68"></a>
## #68 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-11 19:22 · 머지 2026-06-11 19:28  
변경 파일 10개 (+1360 / −56) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/68) · 머지 커밋 [`9090fde`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9090fde8b28346e4e1bfccd61266f679d93b68c3)

<details><summary>PR 설명</summary>

## 작업 내용

소설 읽기 페이지의 로딩 UX를 개선하고, 메인 페이지의 하단 메뉴를 사이드 패널 구조로 변경하여 화면 활용도와 접근성을 개선했습니다.

## 변경 파일

- `frontend/src/pages/read/read.jsx`
  - 소설 읽기 페이지 로딩 영상 재생 기능 추가
  - 데이터 로딩 상태와 영상 재생 상태 분리

- `frontend/src/pages/read/read.css`
  - 로딩 영상 UI 및 전환 효과 스타일 추가

- `frontend/src/pages/main/main.jsx`
  - 하단 버튼 영역을 사이드 패널로 이동
  - 드래그 기반 패널 리사이즈 기능 추가
  - 관리자 전용 메뉴 분기 처리 적용

- `frontend/src/pages/main/main.css`
  - 사이드 패널 및 리사이즈 핸들 스타일 추가
  - 메인 화면 레이아웃 구조 개선

- `frontend/public/assets/author3/loading.mp4`
  - 한여름 작가 전용 로딩 영상 추가

- `frontend/public/assets/login.png`
  - 로그인 화면 배경 이미지 추가

- `frontend/src/pages/login/login.jsx`
  - 로그인 화면 레이아웃 개선

- `frontend/src/pages/login/login.css`
  - 로그인 화면 디자인 및 반응형 스타일 수정

- `docs/dev-logs/ygh_devlog.md`
  - 개발일지 업데이트

## 테스트

- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

- 현재 로딩 영상은 한여름(3번) 작가만 적용된 상태입니다.
- 나머지 작가 로딩 영상은 제작 완료 후 순차적으로 적용 예정입니다.
- 채팅 페이지 리액션 영상 및 작가별 립싱크 기능을 후속 작업으로 진행할 예정입니다.

</details>

<details><summary>커밋 26개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49
- [`506c88b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/506c88b66340f8770b3257f8fc885706809fe0b9) feat: World Example 기능 추가 — Eichi2514, 2026-06-09 17:27
- [`c34a2b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c34a2b49c29cb949adb6c439d062758f8813841f) feat: 예시 세계관 적용 기능 구현 및 김도현 작가 디자인 적용 — Eichi2514, 2026-06-09 22:14
- [`c0178a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0178a8271fedc2a8dcebb18404ca62004277a21) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 22:19
- [`4dd4a53`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dd4a53293aad4e685e64e99b9864a1f01b4aef1) 개발일지 수정 — Eichi2514, 2026-06-10 10:45
- [`cd95644`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cd95644c7e9e99614276d780259462513f2fd2f9) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 10:49
- [`d7d4562`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d7d456204f1d6f0f477ae62fca02e4ce64638853) merge: dev into feature/ygh — Eichi2514, 2026-06-10 10:52
- [`a708dfa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a708dfa87f1b7d4842d41f199a95e95bb07f8d1b) feat: Neon Auth 연동 및 로그인 기반 사용자 관리 적용 — Eichi2514, 2026-06-10 18:21
- [`3c8fe6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3c8fe6e469b4117a9d74e5f193ce8f2c52b55ae7) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 18:35
- [`71f4054`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71f40546295309ef39c1d04fe0959c5a7c6e844d) feat : 누락파일 추가 — Eichi2514, 2026-06-10 18:37
- [`19c46c5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/19c46c5d9e302dd33e87a554ec25fda88931d8cd) feat: 관리자용 토큰 분석 대시보드 구현 — Eichi2514, 2026-06-11 10:14
- [`d855ec1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d855ec184f2e392d54ccf2ad9daa5c54e99e9765) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 10:34
- [`9dcbf36`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9dcbf36d437bd32ab47268018fbfc88a301be938) feat: 사용자 정보 연동 구조 개선 — Eichi2514, 2026-06-11 11:47
- [`b5a8abb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b5a8abb62995720576199702ceff4620cb4961bb) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 11:54
- [`83f89ef`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/83f89ef19dfc004d3a0ee5a77f08a4b48457fa14) fix(migration): users.is_admin 컬럼 마이그레이션 추가 (#65 누락) — woawoal, 2026-06-11 12:57
- [`76dec56`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/76dec564f2db9fdb1339225768bb0cad48986553) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 14:31
- [`bda96b3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bda96b367efddb1da80b9b29fcd797e5d98c49c0) feat: 소설 읽기 UX 및 메인 페이지 UI 개선 — Eichi2514, 2026-06-11 19:11
- [`ac995ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ac995cefa9e854bedb4a808340d9103ff8be899f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 19:13
- [`9d12838`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9d128387b6acd308014d9ee7c704887bf4b312aa) Merge branch 'feature/ygh' of https://github.com/woawoal/NodeVelture into feature/ygh — Eichi2514, 2026-06-11 19:18
- [`742d19b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/742d19bd4844e244ce25b1fcb1aa46eb4ff52fde) Merge branch 'feature/ygh' of https://github.com/woawoal/NodeVelture into feature/ygh — Eichi2514, 2026-06-11 19:19

</details>

---

<a id="pr-67"></a>
## #67 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-11 14:17 · 머지 2026-06-11 14:36  
변경 파일 8개 (+829 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/67) · 머지 커밋 [`5404893`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5404893f67d35e8f0990855782f25ca2f2403723)

<details><summary>PR 설명</summary>

## 작업 내용
Voice Mirroring(F-VM) 온보딩 기능 구현 — 사용자가 자신의 말투를 입력하면 LLM이 분석해 프로파일을 저장하고, 이후 소설 대사 추천에 반영된다. 첫 로그인 시 말투 설정을 유도하는 팝업도 추가했다.

## 변경 파일
- `backend/app/api/v1/endpoints/users.py` — `POST /users/{user_id}/voice-profile`, `GET /users/{user_id}/voice-profile` 엔드포인트 추가. 세션 없이 user_id만으로 호출 가능해 온보딩 흐름에 적합.
- `backend/migrations/versions/c3d4e5f6a7b8_add_voice_profile_to_users.py` — `users` 테이블에 `voice_profile (JSON, nullable)` 컬럼 추가 마이그레이션.
- `backend/app/services/tts.py` — openai module-level import → lazy import로 변경. 패키지 미설치 환경에서 서버 startup crash 방지.
- `frontend/src/pages/voice/voice.jsx` (신규) — 말투 작성 페이지. 필수 5개(당황/서운함/미안함/거절/설렘) + 선택 8개 + 장르 4개(호러/추리/로맨스/일상) + 자유 문장 입력 구조.
- `frontend/src/pages/voice/voice.css` (신규) — 장르 칩 테두리, 선택 문항 토글, 완료 화면 스타일.
- `frontend/src/lib/voiceApi.js` (신규) — `saveVoiceProfile()` / `getVoiceProfile()` API 클라이언트.
- `frontend/src/pages/main/main.jsx` — 첫 로그인 시 말투 설정 유도 팝업(`VoicePopup`) 추가. localStorage 기반 재노출 방지.
- `frontend/src/pages/main/main.css` — 팝업 오버레이/카드/버튼 스타일 추가.
- `frontend/src/App.jsx` — `/voice-profile` 라우트 추가.

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 말투 분석은 `POST /users/{user_id}/voice-profile` 사용. `POST /chats/{chat_id}/voice-profile`(세션 기반)도 별도 유지됨.
- `alembic upgrade head` 실행 필요 (`voice_profile` 컬럼 추가).
- 다음 작업 예고: F-PR-01 사용자 취향 프로필(MBTI·장르·취미) 저장 엔드포인트.

</details>

<details><summary>커밋 23개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27
- [`da9ae59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/da9ae59bac2a9da8901ddd655b50a16e398db478) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 21:05
- [`a6951a4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a6951a403b0d034c9144555216cf73d220860bff) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 11:17
- [`600dcd7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/600dcd7a091bde4518dde67b21f8301c3600a1bd) feat: personas 출력 규칙 강화 및 Neon DB 연동 보완 — fake150907, 2026-06-10 11:40
- [`59bd4b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/59bd4b0062bcc0aca7f25102be1b452483cbb4b6) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-10 12:01
- [`78c3133`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/78c3133f8dbda2a6496c33f4350445d4eff2583a) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 16:25
- [`565c656`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/565c6560832e5b8c4f6790d54c2fcc6b219271b2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:46
- [`a62eeb1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a62eeb188a6e64567858d035322adb0800382c96) feat: add F-WD-06 world tags + F-AS-02/F-CH-09 chat endpoints — fake150907, 2026-06-10 19:48
- [`6feb847`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6feb847bc73c5b63dabc52c12b16c85066ae883d) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:49
- [`a0d0619`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a0d061934665159d71c4a0d7e467e4fa27f2eca3) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 20:03
- [`20d3007`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/20d3007cfef6a706a2dc86fb59084b15ef7b1b35) feat(voice): add voice mirroring profile analysis and suggestion endpoints — fake150907, 2026-06-11 03:07
- [`7fbe5c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7fbe5c94fa8f96915b54e37121ef362da252a6d2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 03:09
- [`a61f767`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a61f767f101e8a0422ff8f7f02087f62705b9875) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-11 09:41
- [`863d3a7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/863d3a7e3b9985de7b2af1c725f896d6f65e1601) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 10:38
- [`8a8b9a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8a8b9a8df1b0eef03879abffb567a9fc54d951e5) feat: add voice mirroring onboarding page and user-scoped endpoint (F-VM) — fake150907, 2026-06-11 13:40
- [`e030beb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e030beb596a8d2c5b35f2c9b8e126de8f8a0f46e) Merge branch dev into feature/ygy — fake150907, 2026-06-11 13:49
- [`8d13369`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8d1336971e8591846bc672c81375862e45a09d62) fix(merge): resolve chats.py conflict - keep chat_context service separation — fake150907, 2026-06-11 14:05

</details>

---

<a id="pr-66"></a>
## #66 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-11 14:13 · 머지 2026-06-11 14:30  
변경 파일 28개 (+2727 / −1104) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/66) · 머지 커밋 [`ea14c71`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ea14c7103bef93eca03fbd4084698075e962b1d3)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 27개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52
- [`4499806`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/449980633f871c24588386152364defd9adf1bfb) feat(pge): 입력 추천 기능 — 💡 버튼으로 AI 대사 3개 추천 — pge, 2026-06-09 22:18
- [`fa4b29a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fa4b29aa9ed36af5b4bb602acfafac62cf70f94e) merge: origin/dev 머지 - 충돌 해결 (suggestions 기능 유지, dev memo/suggest 엔드포인트 통합) — pge, 2026-06-10 10:27
- [`e4770f5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e4770f5f5a2d0edbcd303d8946be6a23251ee3a8) feat(pge): SSE 단일 응답 아키텍처, 채팅 말풍선 UI 개선, LLMRouter 제거 — pge, 2026-06-10 10:32
- [`868786e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/868786e79932fd6a8b2d128a992c050046f35a92) fix(pge): 소설 읽기 페이지 AI 작가 이름 표시 오류 수정 — pge, 2026-06-10 10:40
- [`605f92e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/605f92e07e05dc8692df12c1f1555a77458f3d3d) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 11:04
- [`609394e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/609394ef596713c813b24067f2fc5593a6cf5cb9) fix(pge): chats.py get_author_prompt 임포트 누락 수정 — pge, 2026-06-10 11:09
- [`5930c4f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5930c4f8aa5e49f44c5d20e20cd88c267b31fb0b) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 19:24
- [`38f1088`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/38f1088545f007aa69d269bd0d02d2f7dabdcea5) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 09:43
- [`2a0c271`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2a0c27182fca43f602d8f5a4c8a3c41f39b589ae) Feature/pge: 에디터 페이지, 참여형/집필형 모드 전환, storylist 리네임 — pge, 2026-06-11 10:38
- [`a1915af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a1915afd6803031e7c03fa90a67937c194895439) Merge origin/dev into feature/pge, resolve chats.py conflict — pge, 2026-06-11 10:40
- [`56649ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56649cea416ac8995445b1b1be2a9fc7f2f24843) feat: 작가 AI 히스토리 작가별 분리 + 토큰 최적화 — pge, 2026-06-11 11:08
- [`3f5e3d5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f5e3d59e97efa00ef5ddda4c69f78056d8a004d) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 13:47
- [`36ddde6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/36ddde6f16b521efd1f20394bba27ded86fc0d76) Feature/pge - 마이페이지 대시보드 및 집필 연동 개선 — pge, 2026-06-11 14:10
- [`240d846`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/240d8465d44133f0242bccdc59b957d0a003d85b) fix(migration): mypage 마이그레이션 down_revision c3d4e5f6a7b8 → e5f6a7b8c9d0 — woawoal, 2026-06-11 14:18

</details>

---

<a id="pr-65"></a>
## #65 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-11 12:26 · 머지 2026-06-11 13:00  
변경 파일 14개 (+1890 / −22) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/65) · 머지 커밋 [`008399f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/008399febc2c8281954bff41c9064daea5b91e57)

<details><summary>PR 설명</summary>

## 작업 내용

관리자 전용 토큰 분석 대시보드를 구현하고 사용자별 토큰 사용량 통계를 조회할 수 있도록 개선했습니다.
또한 토큰 사용량 저장 시 로그인 사용자(user_id)가 함께 기록되도록 수정하여 사용자별 집계가 가능하도록 구조를 개선했습니다.

## 변경 파일

* Token Dashboard 관련 화면 및 API 연동

  * 관리자 전용 토큰 분석 대시보드 UI 구현
  * 기간별 토큰 사용량 조회 및 시각화 기능 추가

* 토큰 사용량 통계 API

  * 사용자별 통계 데이터 응답 구조 추가
  * 토큰 사용량 집계 및 정렬 로직 개선

* 사용자 권한 관리

  * users 테이블 role 컬럼 추가
  * 관리자 권한 검증 로직 및 접근 제어 적용

* API 로그 저장 로직

  * 토큰 사용량 저장 시 user_id 연동
  * 사용자별 토큰 사용량 집계가 가능하도록 로그 저장 구조 수정

## 테스트

* [x] 로컬에서 직접 확인함
* [ ] pytest 통과 (CI 확인)

## 참고 사항

* 관리자(role=admin) jyj, asd 계정만 토큰 분석 대시보드 접근 가능
* 기존 토큰 사용량 로그에 user_id가 없는 데이터는 비회원 처리

</details>

<details><summary>커밋 21개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49
- [`506c88b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/506c88b66340f8770b3257f8fc885706809fe0b9) feat: World Example 기능 추가 — Eichi2514, 2026-06-09 17:27
- [`c34a2b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c34a2b49c29cb949adb6c439d062758f8813841f) feat: 예시 세계관 적용 기능 구현 및 김도현 작가 디자인 적용 — Eichi2514, 2026-06-09 22:14
- [`c0178a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0178a8271fedc2a8dcebb18404ca62004277a21) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 22:19
- [`4dd4a53`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dd4a53293aad4e685e64e99b9864a1f01b4aef1) 개발일지 수정 — Eichi2514, 2026-06-10 10:45
- [`cd95644`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cd95644c7e9e99614276d780259462513f2fd2f9) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 10:49
- [`d7d4562`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d7d456204f1d6f0f477ae62fca02e4ce64638853) merge: dev into feature/ygh — Eichi2514, 2026-06-10 10:52
- [`a708dfa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a708dfa87f1b7d4842d41f199a95e95bb07f8d1b) feat: Neon Auth 연동 및 로그인 기반 사용자 관리 적용 — Eichi2514, 2026-06-10 18:21
- [`3c8fe6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3c8fe6e469b4117a9d74e5f193ce8f2c52b55ae7) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 18:35
- [`71f4054`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71f40546295309ef39c1d04fe0959c5a7c6e844d) feat : 누락파일 추가 — Eichi2514, 2026-06-10 18:37
- [`19c46c5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/19c46c5d9e302dd33e87a554ec25fda88931d8cd) feat: 관리자용 토큰 분석 대시보드 구현 — Eichi2514, 2026-06-11 10:14
- [`d855ec1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d855ec184f2e392d54ccf2ad9daa5c54e99e9765) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 10:34
- [`9dcbf36`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9dcbf36d437bd32ab47268018fbfc88a301be938) feat: 사용자 정보 연동 구조 개선 — Eichi2514, 2026-06-11 11:47
- [`b5a8abb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b5a8abb62995720576199702ceff4620cb4961bb) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-11 11:54
- [`83f89ef`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/83f89ef19dfc004d3a0ee5a77f08a4b48457fa14) fix(migration): users.is_admin 컬럼 마이그레이션 추가 (#65 누락) — woawoal, 2026-06-11 12:57

</details>

---

<a id="pr-64"></a>
## #64 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-11 10:41 · 머지 2026-06-11 10:57  
변경 파일 21개 (+2338 / −800) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/64) · 머지 커밋 [`bec079a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bec079a17bb39b66dfb5ce53be83b609d030a63d)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 23개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52
- [`4499806`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/449980633f871c24588386152364defd9adf1bfb) feat(pge): 입력 추천 기능 — 💡 버튼으로 AI 대사 3개 추천 — pge, 2026-06-09 22:18
- [`fa4b29a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fa4b29aa9ed36af5b4bb602acfafac62cf70f94e) merge: origin/dev 머지 - 충돌 해결 (suggestions 기능 유지, dev memo/suggest 엔드포인트 통합) — pge, 2026-06-10 10:27
- [`e4770f5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e4770f5f5a2d0edbcd303d8946be6a23251ee3a8) feat(pge): SSE 단일 응답 아키텍처, 채팅 말풍선 UI 개선, LLMRouter 제거 — pge, 2026-06-10 10:32
- [`868786e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/868786e79932fd6a8b2d128a992c050046f35a92) fix(pge): 소설 읽기 페이지 AI 작가 이름 표시 오류 수정 — pge, 2026-06-10 10:40
- [`605f92e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/605f92e07e05dc8692df12c1f1555a77458f3d3d) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 11:04
- [`609394e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/609394ef596713c813b24067f2fc5593a6cf5cb9) fix(pge): chats.py get_author_prompt 임포트 누락 수정 — pge, 2026-06-10 11:09
- [`5930c4f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5930c4f8aa5e49f44c5d20e20cd88c267b31fb0b) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-10 19:24
- [`38f1088`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/38f1088545f007aa69d269bd0d02d2f7dabdcea5) Merge remote-tracking branch 'origin/dev' into feature/pge — pge, 2026-06-11 09:43
- [`2a0c271`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2a0c27182fca43f602d8f5a4c8a3c41f39b589ae) Feature/pge: 에디터 페이지, 참여형/집필형 모드 전환, storylist 리네임 — pge, 2026-06-11 10:38
- [`a1915af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a1915afd6803031e7c03fa90a67937c194895439) Merge origin/dev into feature/pge, resolve chats.py conflict — pge, 2026-06-11 10:40

</details>

---

<a id="pr-63"></a>
## #63 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-11 03:12 · 머지 2026-06-11 09:46  
변경 파일 5개 (+476 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/63) · 머지 커밋 [`6725792`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/672579232caaaa763f90c6d06c94ab9d18f7a5d5)

<details><summary>PR 설명</summary>

## 작업 내용
Voice Mirroring 기능(F-VM) 구현 — 사용자 문장 샘플로 말투 프로파일을 분석·저장하고,
등장인물 대사 상황에 맞는 사용자 대사 후보 5개를 추천한다.
아울러 F-AS-02(막힘 도우미), F-CH-09(조연 등장인물 반응) 엔드포인트도 함께 추가했다.

## 변경 파일
- `backend/app/api/v1/endpoints/chats.py` — POST `/voice-profile`, POST `/voice-suggest`, POST `/stuck`, POST `/npc-react` 엔드포인트 추가; dev 머지 충돌 해결(`key_last_reaction` 공존)
- `backend/app/prompts/__init__.py` — `VOICE_PROFILE_SYSTEM` 프롬프트, `build_voice_suggest_prompt()` 빌더 추가
- `backend/app/models/user.py` — `voice_profile` JSON 컬럼 추가 (말투 프로파일 영구 저장)
- `backend/migrations/versions/c3d4e5f6a7b8_add_voice_profile_to_users.py` — users 테이블에 `voice_profile` 컬럼 추가 마이그레이션
- `docs/dev-logs/ygy_devlog.md` — 개발일지 2026-06-11 항목 추가

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `voice_profile`은 Redis가 아닌 `users` 테이블에 영구 저장됨 (세션 종료 후에도 유지 목적)
- `/voice-suggest` 호출 전 `/voice-profile`을 먼저 호출해 프로파일이 존재해야 함
- F-PR-01 백엔드(사용자 취향 스키마·엔드포인트) 다음 PR 예고

</details>

<details><summary>커밋 19개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27
- [`da9ae59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/da9ae59bac2a9da8901ddd655b50a16e398db478) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 21:05
- [`a6951a4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a6951a403b0d034c9144555216cf73d220860bff) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 11:17
- [`600dcd7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/600dcd7a091bde4518dde67b21f8301c3600a1bd) feat: personas 출력 규칙 강화 및 Neon DB 연동 보완 — fake150907, 2026-06-10 11:40
- [`59bd4b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/59bd4b0062bcc0aca7f25102be1b452483cbb4b6) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-10 12:01
- [`78c3133`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/78c3133f8dbda2a6496c33f4350445d4eff2583a) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 16:25
- [`565c656`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/565c6560832e5b8c4f6790d54c2fcc6b219271b2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:46
- [`a62eeb1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a62eeb188a6e64567858d035322adb0800382c96) feat: add F-WD-06 world tags + F-AS-02/F-CH-09 chat endpoints — fake150907, 2026-06-10 19:48
- [`6feb847`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6feb847bc73c5b63dabc52c12b16c85066ae883d) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:49
- [`a0d0619`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a0d061934665159d71c4a0d7e467e4fa27f2eca3) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 20:03
- [`20d3007`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/20d3007cfef6a706a2dc86fb59084b15ef7b1b35) feat(voice): add voice mirroring profile analysis and suggestion endpoints — fake150907, 2026-06-11 03:07
- [`7fbe5c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7fbe5c94fa8f96915b54e37121ef362da252a6d2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-11 03:09
- [`a61f767`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a61f767f101e8a0422ff8f7f02087f62705b9875) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-11 09:41

</details>

---

<a id="pr-62"></a>
## #62 Feat/tts

**✅ 머지** · @wan03224 · `feat/tts` → `dev` · 생성 2026-06-10 23:14 · 머지 2026-06-11 09:31  
변경 파일 3개 (+140 / −61) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/62) · 머지 커밋 [`cad554f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cad554f0d14d2ea1758394f9a9429b741cd767f4)

<details><summary>PR 설명</summary>

## 작업 내용
F-AV-02 첫 문장 낭독 — OpenAI TTS 연동. Gemini 응답의 narration 첫 문장을 음성으로 변환해 reply 이벤트와 동시에 전달.

## 변경 파일
- `backend/app/services/tts.py` 신규 — OpenAI tts-1 모델 연동. 작가별 음성 매핑(백야→onyx / 차로운→echo / 한여름→nova / 김도현→fable). narration 첫 문장 추출 로직 포함.
- `backend/app/api/v1/endpoints/chats.py` — stream_response()에 TTS 변환 로직 추가. parse_ai_response() 후 narration 첫 문장을 TTS 변환 → base64 인코딩 → reply 이벤트에 audio 필드로 포함해 텍스트와 동시 전달. TTS 실패 시 음성 없이 정상 진행.

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- OPENAI_API_KEY 환경변수 필요 (config.py에 이미 있음)
- 프론트(가은님) 처리: reply 이벤트의 audio 필드(base64) → Blob 디코딩 → Audio 재생
  ```javascript
  if (data.audio) {
    const blob = new Blob([Uint8Array.from(atob(data.audio), c => c.charCodeAt(0))], { type: 'audio/mpeg' })
    new Audio(URL.createObjectURL(blob)).play()
  }
  ```
- TTS 모델: tts-1 (15$/1M chars), 신규 가입 5$ 크레딧 사용
- TTS 변환 시간(1~2초) 동안 블로킹 후 텍스트+음성 동시 전달 — 딜레이 없이 나레이션과 낭독이 함께 시작됨
- 다음 PR 예고: F-PR-02 사용자 취향 말투 조정 프롬프트

</details>

<details><summary>커밋 16개</summary>

- [`1a4e8a3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1a4e8a362cae4567d0353aaf7e6b9a35b9fc2e0d) refact/F-WD-06,F-QC-01 — wan03224, 2026-06-10 10:49
- [`5cd8298`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cd8298a9f704efc08e64f6f4f0b842193f79951) refact/F-AS-02/03 — wan03224, 2026-06-10 11:00
- [`9fe1020`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9fe10201c763debe182969e8d8cee62798eed416) refact/personas.py, feat/F-CH-09 — wan03224, 2026-06-10 11:06
- [`0c573c6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0c573c63209bf12f1592aa9ed65df138e0c88bd3) refact/F-EV-03 — wan03224, 2026-06-10 11:16
- [`833d8fe`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/833d8fe1ca526ddad543fc6ec79c27deb68ac487) refact/F-EV-06 — wan03224, 2026-06-10 11:28
- [`b4f2afd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b4f2afd6b810ce005edff75429b78b88da1d8659) Merge remote-tracking branch 'origin/dev' into feat/kdw_prompt_design — wan03224, 2026-06-10 11:39
- [`fd445af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fd445af5c47b49036a2aef08ea014df3b36b49e5) fix/__init__.py — wan03224, 2026-06-10 11:44
- [`650bfa5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/650bfa5d9612b18c59cd5f1bdbef1b2bcb166adc) doc/devlog — wan03224, 2026-06-10 11:45
- [`def0ece`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/def0ece1cadad4b1fc81c18981a6565effa6fb2b) merge/personas.py — wan03224, 2026-06-10 21:02
- [`b07e79c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b07e79c8d12224075d2e729a6aab6df91b7926ee) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feat/kdw_prompt_design — wan03224, 2026-06-10 21:02
- [`7609baa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7609baa2a5c314db8d2ab12ee0c0961a80a29f2d) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feat/kdw_prompt_design — wan03224, 2026-06-10 21:44
- [`965febf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/965febf61a69e23859d2bc217033b9ae4a0c1df5) feat/tts.py, chats.py — wan03224, 2026-06-10 22:12
- [`cedcf5b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cedcf5b4cf0a8fd48a17cb53e7bc4a9583343376) fix/apply chats.py, rollback dialogues.py — wan03224, 2026-06-10 23:10
- [`3f46a90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f46a908df70f0ad61921ff933c980684919a282) doc/devlog — wan03224, 2026-06-10 23:13
- [`776d540`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/776d54069624b6ca9270dd5c5664d022486b7fa3) fix(tts): OpenAI 클라이언트 lazy 초기화 — import 시 키 없어도 안전 — woawoal, 2026-06-11 09:23
- [`4a4e1ea`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a4e1ea4ce41b557ca59a2f2d27ab60d2482b359) feat(tts): 음성을 별도 event:audio로 분리 — 텍스트 응답 지연 제거 — woawoal, 2026-06-11 09:28

</details>

---

<a id="pr-61"></a>
## #61 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-10 21:35 · 머지 2026-06-10 21:44  
변경 파일 7개 (+245 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/61) · 머지 커밋 [`7fb22b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7fb22b2a5ec1dfa56a5d3fb577561f615a288182)

<details><summary>PR 설명</summary>

## 작업 내용
F-AS-05 작가 리액션 구현(사용자 대사 → 감정 분류 후 작가 톤 말풍선)과 Cloud Run 배포 구성을 추가했습니다.
감정은 LLM이 6종 closed-set으로 분류만 하고, 실제 문장은 작가별 풀에서 꺼내 **작가 문체를 100% 보장**합니다.

## 변경 파일
- `backend/app/core/reactions.py` (신규) — 작가별 × 감정 6종(tension·fear·sadness·joy·calm·resolve) 리액션 풀 + `pick_reaction`(작가/감정 폴백·직전 리액션 회피)
- `backend/app/api/v1/endpoints/chats.py` — `classify_emotion`(LLM closed-set JSON) + `POST /chats/{id}/reaction` 엔드포인트
- `backend/Dockerfile`·`backend/.dockerignore` (신규) — Cloud Run 배포 구성
- `backend/docs/server-ops.md` — Vertex 전환 트러블슈팅 + 배포 기록
- `docs/업무분담.md`·`docs/dev-logs/jyj_devlog.md` — F-PR-03 개인화 경계(코치 층만, 소설 출력엔 정체성 주입 금지) + 06-10 작업 기록

## 테스트
- [x] 로컬에서 직접 확인함 — import OK, `pick_reaction` 작가/감정별 출력 확인, **E2E 스모크 9/9**(Neon+Upstash+Vertex)
- [ ] pytest 통과 (CI 확인) — pytest 스위트 없음, 인프로세스 스모크로 대체

## 참고 사항
- 리액션 문장 풀은 **씨앗 2개씩** — 내용 확장은 동완님(F-CH-16 협업 멘트 세트) 담당. 윤정은 API·꺼내는 로직만.
- `classify_emotion`은 리액션 요청당 **LLM 호출 1회** 추가(작은 closed-set). 프론트가 `/reaction` **호출 빈도를 조절**(매 턴 X, 켤 때만 등)하면 비용 통제됨.
- **마이그레이션 없음** — 새 컬럼/DB 변경 없음.
- 개인화 원칙: 개인화는 추천·코칭 층에만, 소설 문체는 작가 페르소나가 책임 (F-PR-03).

</details>

<details><summary>커밋 41개</summary>

- [`2f59004`](https://github.com/woawoal/NodeVelture/commit/2f59004539c62f108b5c81afbe6714e5d5bfaff9) (원본) fix(chat): 채팅 응답 JSON 모드 강제 + 파서 견고화(null·깨진 JSON) + E2E 새 컨트랙트 대응 — woawoal, 2026-06-09 20:07
- [`33e9d47`](https://github.com/woawoal/NodeVelture/commit/33e9d47872b89fc5a09febb20ff4e65f5ab6f64e) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 (Gemini 임베딩 + 코사인 top-K) — woawoal, 2026-06-09 20:40
- [`b20ae8e`](https://github.com/woawoal/NodeVelture/commit/b20ae8e7b278f812bbcaa8cf3d9c456980725a75) (원본) fix(prompt): 출력 한국어 강제 한 줄 추가 (Groq 다국어 글자 누수 완화) — woawoal, 2026-06-09 20:40
- [`e1ab335`](https://github.com/woawoal/NodeVelture/commit/e1ab33501e5ddc8aa0490fed0411c7b043ed1baa) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 + 시연 데모 — woawoal, 2026-06-09 20:51
- [`fc0e9aa`](https://github.com/woawoal/NodeVelture/commit/fc0e9aade65f85defeae6d8f91b133cc279d204e) (원본) feat(chat): 설정 일관성 검수 (F-QC-01) — RAG 기억과 대조해 모순 탐지 — woawoal, 2026-06-09 21:23
- [`68efd8f`](https://github.com/woawoal/NodeVelture/commit/68efd8f806805b7b201bbd625a8ce34d341a0eff) (원본) feat(novel): 문체 RAG — 작가별 문체 샘플 few-shot 검색 주입 + 문서 상태 갱신 — woawoal, 2026-06-09 21:35
- [`9fd7090`](https://github.com/woawoal/NodeVelture/commit/9fd7090cc14c66de4a1c830ca6c09d254cd17bf2) (원본) feat(chat): 작가 메모 주입(F-CH-11) + 다음 전개 제안(F-AS) + 컨텍스트 윈도우 절약(F-SY-10) — woawoal, 2026-06-09 21:52
- [`a348556`](https://github.com/woawoal/NodeVelture/commit/a348556576d69a5c8c6151959e2c745e1e7bad81) (원본) feat(api-logs): 모델별·세션별 토큰 사용량 집계 (F-SY-09) — woawoal, 2026-06-09 21:52
- [`433811d`](https://github.com/woawoal/NodeVelture/commit/433811d766c5b9ea37f3642b30075700d5ae2198) (원본) feat(eval): 맨손 vs 우리 근거 리포트 측정 도구 (F-EV-06) — woawoal, 2026-06-09 21:53
- [`d66b7ff`](https://github.com/woawoal/NodeVelture/commit/d66b7ff6c0b45e1ac86679383df5f9d0f473729f) (원본) docs: 기능정의서·업무분담 상태 갱신 (F-SY-09·F-CH-11·F-AS·F-SY-10·F-EV-06) — woawoal, 2026-06-09 21:53
- [`d7f6606`](https://github.com/woawoal/NodeVelture/commit/d7f66067f1308a1edadcb7650ee656522169b68f) (원본) feat(novel): 문체 RAG 보강 — 샘플 풀 확대(4→12/작가) + 목소리만 참고하도록 프롬프트 강화 — woawoal, 2026-06-09 22:07
- [`4207d24`](https://github.com/woawoal/NodeVelture/commit/4207d24d925892239fa2448d073bcdeed5acf2d5) (원본) feat(novel): 문체 RAG on/off 토글(use_style) + 다회 평균 시연 데모 — woawoal, 2026-06-09 22:17
- [`42424c8`](https://github.com/woawoal/NodeVelture/commit/42424c8bf4d04d155ba2da31fe4d43150e6f0bea) (원본) docs(rag): RAG 3종(기억·검수·문체) 성능 지표 측정 결과 문서 — woawoal, 2026-06-09 22:21
- [`df8418a`](https://github.com/woawoal/NodeVelture/commit/df8418a17c53ffd7f7c9cddec7d26f251f570699) (원본) docs(devlog): 2026-06-09 개발일지 — RAG 3종·채팅 안정화·백엔드 백로그·Neon 전환 — woawoal, 2026-06-09 22:36
- [`3ad6653`](https://github.com/woawoal/NodeVelture/commit/3ad665367da65cdc53d14ec520c891a3200ef33c) (원본) docs: 2026-06-09 개발일지 작성 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:39
- [`f52e031`](https://github.com/woawoal/NodeVelture/commit/f52e0318a4b4b5a19a81a5fe071719cb5677348a) (원본) docs(devlog): 2026-06-09 개발일지 보강 — LLM 파이프라인·프론트 테마·문서 현행화 누락분 추가 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:44
- [`00f3cb0`](https://github.com/woawoal/NodeVelture/commit/00f3cb05b626c511c492e08e4f0e5ac5adf09ad3) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 22:44
- [`eab9881`](https://github.com/woawoal/NodeVelture/commit/eab98817feeb778f1fd42070d1275ec4a31971e0) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 23:22
- [`c912c48`](https://github.com/woawoal/NodeVelture/commit/c912c488d211037482d09d525671d12c13609b5a) (원본) docs: 2026-06-10 아침 스크럼 반영 — 업무분담·기능정의서 (랜덤/AI 세계관·로그인·preset 확대·few-shot·Neon✅) — woawoal, 2026-06-10 09:47
- [`d180f03`](https://github.com/woawoal/NodeVelture/commit/d180f036fccf3573bfe306971c2a9818ea72a26c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 11:04
- [`afad6ae`](https://github.com/woawoal/NodeVelture/commit/afad6ae6e2c2b5e7991affc81ead228986f31318) (원본) fix(chat): 머지 누락된 get_author_prompt import 복구 (채팅 크래시) + 업무분담 PR 반영 — woawoal, 2026-06-10 11:09
- [`cdd0e17`](https://github.com/woawoal/NodeVelture/commit/cdd0e17692c9425f18aef08a2472e92bef58f08c) (원본) feat(front): 작가 테마 새로고침 유지 — useAuthorTheme 훅 + 전 페이지 적용(chat/read는 session.author_id) — woawoal, 2026-06-10 11:24
- [`cf66a9c`](https://github.com/woawoal/NodeVelture/commit/cf66a9c07ba91de9583e4843e06736374ee712f0) (원본) docs(업무분담): 작가 대표 대사(quote) 초안 → 다듬기 할 일 추가 — woawoal, 2026-06-10 11:47
- [`bb43350`](https://github.com/woawoal/NodeVelture/commit/bb4335021c990a3f288f63e634822ed1aa7f4ee8) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 12:09
- [`5902361`](https://github.com/woawoal/NodeVelture/commit/5902361fe69f068d3d43766aa3e333b4533c2c82) (원본) feat(llm): Vertex AI(ADC) 지원 — USE_VERTEX 시 Gemini 2.5 Flash + 임베딩을 Vertex로 — woawoal, 2026-06-10 13:02
- [`0e79877`](https://github.com/woawoal/NodeVelture/commit/0e79877edf23c2d4e3606961cf4271bd8871eb69) (원본) docs(server-ops): 2026-06-10 LLM 엔진 Vertex 전환 이슈 기록 (키 형식·ADC 우회·모델·속도·Redis) — woawoal, 2026-06-10 13:18
- [`f41d769`](https://github.com/woawoal/NodeVelture/commit/f41d7696cd50b7c475fc59d5060fda225467ee46) (원본) docs(scrum): 2026-06-10 중간 진도 점검 (자유양식·데모 분담·검증 반영) — woawoal, 2026-06-10 13:25
- [`659b8c6`](https://github.com/woawoal/NodeVelture/commit/659b8c6af24af42dd9394b4d3d0562fa5d3c5c82) (원본) docs(scrum): 2026-06-10 중간 진도 점검 HTML (기능정의서 스타일) — woawoal, 2026-06-10 13:44
- [`36e602c`](https://github.com/woawoal/NodeVelture/commit/36e602ca764388eff5a94fd58cba23fd161ab587) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 분담 추가 — woawoal, 2026-06-10 16:17
- [`c2ddcbf`](https://github.com/woawoal/NodeVelture/commit/c2ddcbf845bdde4e8462e01bb7c43b16ec85e9b3) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 — 역할별 기존 할일에 통합 — woawoal, 2026-06-10 16:20
- [`4822ee8`](https://github.com/woawoal/NodeVelture/commit/4822ee83e8fb588bee41f228e3a5185589b9223a) (원본) docs: F-AV-04 응답 감정→아바타 자막 기능 추가 (기능정의서·업무분담 동기화) — woawoal, 2026-06-10 16:56
- [`6f86dd3`](https://github.com/woawoal/NodeVelture/commit/6f86dd324298eb505529738db7819b8f73f0ca99) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:02
- [`64a32b0`](https://github.com/woawoal/NodeVelture/commit/64a32b01e1cf77b6cd6dba456994d6af514b9c38) (원본) feat(llm): Gemini thinking off로 응답 속도 개선(8s→2s) + 페르소나 정량평가 스크립트 — woawoal, 2026-06-10 17:12
- [`9ca844b`](https://github.com/woawoal/NodeVelture/commit/9ca844b15393d4be9feeef2d8e4134f0db0ad57e) (원본) docs: 06-10 14:00 강사님 스크럼 + 중간점검 체크리스트(날짜 컨벤션) + 업무분담 머지PR 완료 체크 — woawoal, 2026-06-10 17:12
- [`1dbcfae`](https://github.com/woawoal/NodeVelture/commit/1dbcfaebe403d8cee3985642709f2bb65c6870c7) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:37
- [`2a2cb45`](https://github.com/woawoal/NodeVelture/commit/2a2cb45987bf701423760d48ecc21dbea2c77e02) (원본) chore(deploy): Cloud Run 배포용 Dockerfile + .dockerignore — woawoal, 2026-06-10 19:47
- [`9d21816`](https://github.com/woawoal/NodeVelture/commit/9d21816bcedd55bd64fbd76d4b181e8dfc2569a4) (원본) chore(deploy): Cloud Run 배포 구성(Dockerfile·.dockerignore) + server-ops 배포 기록 — woawoal, 2026-06-10 19:48
- [`f303686`](https://github.com/woawoal/NodeVelture/commit/f303686e7a6be524a85b04e2d61fb198a1a0b17c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 20:01
- [`54d1524`](https://github.com/woawoal/NodeVelture/commit/54d1524803a86f2e86a11999c3977683b3cf38d0) (원본) docs(업무분담): F-PR-03 개인화 프롬프트(취향 기반 추천·코칭) 추가 — 개인화는 코치 층만, 소설 출력엔 정체성 주입 금지 원칙 명시 — woawoal, 2026-06-10 20:54
- [`cbb438e`](https://github.com/woawoal/NodeVelture/commit/cbb438e9a911474b8a8b9825833446cc4769195c) (원본) feat(reaction): F-AS-05 작가 리액션 — 감정 분류(LLM closed-set) + 작가 톤 풀에서 문장 추출 — woawoal, 2026-06-10 21:07
- [`2ce1ec3`](https://github.com/woawoal/NodeVelture/commit/2ce1ec389f4469ad1980bc9fc35419150edcd618) (원본) docs(devlog): 2026-06-10 작업 기록 (Vertex 전환·작가 리액션·개인화 경계·팀 PR 머지) — woawoal, 2026-06-10 21:09

</details>

---

<a id="pr-60"></a>
## #60 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-10 19:57 · 머지 2026-06-10 20:00  
변경 파일 5개 (+154 / −2) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/60) · 머지 커밋 [`3f4fb82`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3f4fb82f7de121ae12053ce80603b2484dfd005a)

<details><summary>PR 설명</summary>

## 작업 내용
F-WD-06 세계관 태그 컬럼 추가 및 자동 분류 엔드포인트 구현,
F-AS-02 창작 막힘 힌트 엔드포인트, F-CH-09 조연 다중 반응 엔드포인트 추가.

## 변경 파일
- `backend/app/models/world.py` — World 모델에 tags(JSON) 컬럼 추가
- `backend/app/schemas/world.py` — WorldResponse에 tags 필드 추가
- `backend/migrations/versions/b2c3d4e5f6a7_add_tags_to_worlds.py` — Alembic 마이그레이션 (worlds.tags 컬럼)
- `backend/app/api/v1/endpoints/worlds.py` — POST /{id}/tags/classify (LLM 2단계 자동 분류), PATCH /{id}/tags (수동 수정) 추가
- `backend/app/api/v1/endpoints/chats.py` — POST /stuck (STUCK_HELP_SYSTEM, 힌트 3개), POST /npc-react (build_multi_npc_prompt, 조연 다중 반응) 추가

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 마이그레이션은 로컬 Neon DB에 적용 완료 (`b2c3d4e5f6a7`, down_revision: `a1b2c3d4e5f6`)
- `/npc-react` 요청 시 `recent_dialogue` 미입력이면 Redis에서 최근 4턴 자동 조회
- F-QC-01 일관성 체크(consistency.py)는 기존 stream_response에 이미 구현돼 있어 별도 변경 없음

</details>

<details open><summary>커밋 15개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27
- [`da9ae59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/da9ae59bac2a9da8901ddd655b50a16e398db478) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 21:05
- [`a6951a4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a6951a403b0d034c9144555216cf73d220860bff) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 11:17
- [`600dcd7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/600dcd7a091bde4518dde67b21f8301c3600a1bd) feat: personas 출력 규칙 강화 및 Neon DB 연동 보완 — fake150907, 2026-06-10 11:40
- [`59bd4b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/59bd4b0062bcc0aca7f25102be1b452483cbb4b6) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-10 12:01
- [`78c3133`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/78c3133f8dbda2a6496c33f4350445d4eff2583a) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 16:25
- [`565c656`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/565c6560832e5b8c4f6790d54c2fcc6b219271b2) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:46
- [`a62eeb1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a62eeb188a6e64567858d035322adb0800382c96) feat: add F-WD-06 world tags + F-AS-02/F-CH-09 chat endpoints — fake150907, 2026-06-10 19:48
- [`6feb847`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6feb847bc73c5b63dabc52c12b16c85066ae883d) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 19:49

</details>

---

<a id="pr-59"></a>
## #59 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-10 18:23 · 머지 2026-06-10 19:22  
변경 파일 15개 (+3753 / −71) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/59) · 머지 커밋 [`85cc31c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/85cc31c67ef5c2d3b4931d2cb6d0600cfb1cfab0)

<details><summary>PR 설명</summary>

## 작업 내용

Neon Auth 기반 로그인 시스템을 연동하고, 로그인 사용자를 기준으로 데이터가 생성·조회되도록 사용자 관리 구조를 개선했습니다. 또한 비로그인 사용자의 주요 기능 접근을 제한하여 인증 기반 서비스 구조를 적용했습니다.

## 변경 파일

- `frontend`
  - Neon Auth SDK 연동
  - 로그인 / 회원가입 화면 구현
  - 로그인 상태에 따른 UI 분기 처리
  - 비로그인 사용자 접근 제어 적용

- `backend/app/api/v1/endpoints/users.py`
  - Neon Auth 사용자 자동 동기화 API 구현
  - 최초 로그인 시 users 테이블 자동 생성 처리

- `worlds / characters / sessions 관련 API`
  - DUMMY_USER_ID 제거
  - 로그인 사용자 기준 user_id 연동
  - 세션 생성 및 조회 시 사용자 기준 처리

## 테스트

- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

- Neon Auth 사용자와 기존 users 테이블을 연동하는 구조로 변경했습니다.
- 기존 DUMMY_USER_ID 기반 데이터 생성 로직을 제거했습니다.
- Neon Auth 기본 로그인 UI는 적용되어 있으나 프로젝트 디자인에 맞는 커스터마이징이 추가로 필요합니다.
- 이후 토큰 분석 대시보드 및 이벤트성 UI 작업을 진행할 예정입니다.

</details>

<details><summary>커밋 16개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49
- [`506c88b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/506c88b66340f8770b3257f8fc885706809fe0b9) feat: World Example 기능 추가 — Eichi2514, 2026-06-09 17:27
- [`c34a2b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c34a2b49c29cb949adb6c439d062758f8813841f) feat: 예시 세계관 적용 기능 구현 및 김도현 작가 디자인 적용 — Eichi2514, 2026-06-09 22:14
- [`c0178a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0178a8271fedc2a8dcebb18404ca62004277a21) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 22:19
- [`4dd4a53`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dd4a53293aad4e685e64e99b9864a1f01b4aef1) 개발일지 수정 — Eichi2514, 2026-06-10 10:45
- [`cd95644`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cd95644c7e9e99614276d780259462513f2fd2f9) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 10:49
- [`d7d4562`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d7d456204f1d6f0f477ae62fca02e4ce64638853) merge: dev into feature/ygh — Eichi2514, 2026-06-10 10:52
- [`a708dfa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a708dfa87f1b7d4842d41f199a95e95bb07f8d1b) feat: Neon Auth 연동 및 로그인 기반 사용자 관리 적용 — Eichi2514, 2026-06-10 18:21
- [`3c8fe6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3c8fe6e469b4117a9d74e5f193ce8f2c52b55ae7) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 18:35
- [`71f4054`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/71f40546295309ef39c1d04fe0959c5a7c6e844d) feat : 누락파일 추가 — Eichi2514, 2026-06-10 18:37

</details>

---

<a id="pr-58"></a>
## #58 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-10 17:16 · 머지 2026-06-10 17:20  
변경 파일 16개 (+662 / −42) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/58) · 머지 커밋 [`9c9404b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9c9404bdeb6bafb7354b2f1b93e1f10e4a43210b)

<details><summary>PR 설명</summary>

## 작업 내용
LLM 엔진을 **Vertex AI(Gemini 2.5 Flash-lite)로 전환** — Groq 언어누수(한자/일본어) 해결 + 응답 **8s→2s**.
프론트 **작가 테마가 새로고침에도 유지**되도록 하고, 머지로 빠졌던 **문체 RAG 연결을 복구**했습니다.
+ 페르소나 정량 평가 도구, 6/10 강사님 스크럼·중간점검 체크리스트, 기능정의서/업무분담 동기화.

## 변경 파일
**백엔드**
- `services/llm.py` — Vertex AI(ADC) 지원 + flash-lite·thinking off(8s→2s) + 임베딩 (`USE_VERTEX=false`면 기존 동작 그대로)
- `api/v1/endpoints/novels.py` — 문체 RAG(`use_style`) 연결 **복구** (머지로 빠졌던 것)
- `api/v1/endpoints/chats.py` — 일관성 검수 연동 소폭 정합
- `scripts/persona_eval.py`(신규) — 작가 문체 분류 정확도·통계 정량 평가
- `docs/server-ops.md` — Vertex 전환 트러블슈팅(키 형식·ADC 우회·모델·속도·Redis)

**프론트**
- `hooks/useAuthorTheme.js`(신규) + `chat`·`chatlist`·`intro`·`read`·`worldview` — 작가별 테마 새로고침 유지 (chat/read는 `session.author_id` 기준)

**문서**
- `docs/기능정의서.md`·`docs/업무분담.md` — 06-10 회의 신규기능 F-ID 동기화(F-AV 아바타·F-PR 개인화·F-AS-05·F-CH-16/17·F-AV-04) + 머지 PR 완료 체크
- `docs/scrum/2026-06-10.md/.html`·`scrum.md` — 중간점검 체크리스트 + 14:00 강사님 스크럼

## 테스트
- [x] 로컬에서 직접 확인함 — **E2E 스모크 9/9**(Neon+Upstash+Vertex), Vertex 생성·스트리밍·임베딩 동작, 프론트 빌드 통과
- [ ] pytest 통과 (CI 확인) — pytest 스위트 없음, 인프로세스 스모크(`scripts/e2e_smoke.py`)로 대체

## 참고 사항
- **새 의존성**: `google-cloud-aiplatform`(Vertex), `psycopg2-binary`(alembic). 프론트는 `npm install`(react-markdown) 필요.
- **Vertex 쓰려면 `.env`**: `USE_VERTEX=true` + `GOOGLE_CLOUD_PROJECT` + ADC(`gcloud auth application-default login`) + billing. 미설정 시 `LLM_PROVIDER` 폴백(Groq/Gemini)으로 동작. (`.env`는 gitignore — 각자 설정)
- 신규 GCP 프로젝트라 Vertex는 **gemini-2.5 계열만** 가용(2.0/1.5/3.x 404).
- **미완/후속**: 06-10 회의 기능(아바타 F-AV·개인화 F-PR)은 현재 **문서·F-ID만** 확정(구현 예정). 평가 정량화는 GPT·다회 평균 권장.

</details>

<details><summary>커밋 34개</summary>

- [`2f59004`](https://github.com/woawoal/NodeVelture/commit/2f59004539c62f108b5c81afbe6714e5d5bfaff9) (원본) fix(chat): 채팅 응답 JSON 모드 강제 + 파서 견고화(null·깨진 JSON) + E2E 새 컨트랙트 대응 — woawoal, 2026-06-09 20:07
- [`33e9d47`](https://github.com/woawoal/NodeVelture/commit/33e9d47872b89fc5a09febb20ff4e65f5ab6f64e) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 (Gemini 임베딩 + 코사인 top-K) — woawoal, 2026-06-09 20:40
- [`b20ae8e`](https://github.com/woawoal/NodeVelture/commit/b20ae8e7b278f812bbcaa8cf3d9c456980725a75) (원본) fix(prompt): 출력 한국어 강제 한 줄 추가 (Groq 다국어 글자 누수 완화) — woawoal, 2026-06-09 20:40
- [`e1ab335`](https://github.com/woawoal/NodeVelture/commit/e1ab33501e5ddc8aa0490fed0411c7b043ed1baa) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 + 시연 데모 — woawoal, 2026-06-09 20:51
- [`fc0e9aa`](https://github.com/woawoal/NodeVelture/commit/fc0e9aade65f85defeae6d8f91b133cc279d204e) (원본) feat(chat): 설정 일관성 검수 (F-QC-01) — RAG 기억과 대조해 모순 탐지 — woawoal, 2026-06-09 21:23
- [`68efd8f`](https://github.com/woawoal/NodeVelture/commit/68efd8f806805b7b201bbd625a8ce34d341a0eff) (원본) feat(novel): 문체 RAG — 작가별 문체 샘플 few-shot 검색 주입 + 문서 상태 갱신 — woawoal, 2026-06-09 21:35
- [`9fd7090`](https://github.com/woawoal/NodeVelture/commit/9fd7090cc14c66de4a1c830ca6c09d254cd17bf2) (원본) feat(chat): 작가 메모 주입(F-CH-11) + 다음 전개 제안(F-AS) + 컨텍스트 윈도우 절약(F-SY-10) — woawoal, 2026-06-09 21:52
- [`a348556`](https://github.com/woawoal/NodeVelture/commit/a348556576d69a5c8c6151959e2c745e1e7bad81) (원본) feat(api-logs): 모델별·세션별 토큰 사용량 집계 (F-SY-09) — woawoal, 2026-06-09 21:52
- [`433811d`](https://github.com/woawoal/NodeVelture/commit/433811d766c5b9ea37f3642b30075700d5ae2198) (원본) feat(eval): 맨손 vs 우리 근거 리포트 측정 도구 (F-EV-06) — woawoal, 2026-06-09 21:53
- [`d66b7ff`](https://github.com/woawoal/NodeVelture/commit/d66b7ff6c0b45e1ac86679383df5f9d0f473729f) (원본) docs: 기능정의서·업무분담 상태 갱신 (F-SY-09·F-CH-11·F-AS·F-SY-10·F-EV-06) — woawoal, 2026-06-09 21:53
- [`d7f6606`](https://github.com/woawoal/NodeVelture/commit/d7f66067f1308a1edadcb7650ee656522169b68f) (원본) feat(novel): 문체 RAG 보강 — 샘플 풀 확대(4→12/작가) + 목소리만 참고하도록 프롬프트 강화 — woawoal, 2026-06-09 22:07
- [`4207d24`](https://github.com/woawoal/NodeVelture/commit/4207d24d925892239fa2448d073bcdeed5acf2d5) (원본) feat(novel): 문체 RAG on/off 토글(use_style) + 다회 평균 시연 데모 — woawoal, 2026-06-09 22:17
- [`42424c8`](https://github.com/woawoal/NodeVelture/commit/42424c8bf4d04d155ba2da31fe4d43150e6f0bea) (원본) docs(rag): RAG 3종(기억·검수·문체) 성능 지표 측정 결과 문서 — woawoal, 2026-06-09 22:21
- [`df8418a`](https://github.com/woawoal/NodeVelture/commit/df8418a17c53ffd7f7c9cddec7d26f251f570699) (원본) docs(devlog): 2026-06-09 개발일지 — RAG 3종·채팅 안정화·백엔드 백로그·Neon 전환 — woawoal, 2026-06-09 22:36
- [`3ad6653`](https://github.com/woawoal/NodeVelture/commit/3ad665367da65cdc53d14ec520c891a3200ef33c) (원본) docs: 2026-06-09 개발일지 작성 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:39
- [`f52e031`](https://github.com/woawoal/NodeVelture/commit/f52e0318a4b4b5a19a81a5fe071719cb5677348a) (원본) docs(devlog): 2026-06-09 개발일지 보강 — LLM 파이프라인·프론트 테마·문서 현행화 누락분 추가 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:44
- [`00f3cb0`](https://github.com/woawoal/NodeVelture/commit/00f3cb05b626c511c492e08e4f0e5ac5adf09ad3) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 22:44
- [`eab9881`](https://github.com/woawoal/NodeVelture/commit/eab98817feeb778f1fd42070d1275ec4a31971e0) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 23:22
- [`c912c48`](https://github.com/woawoal/NodeVelture/commit/c912c488d211037482d09d525671d12c13609b5a) (원본) docs: 2026-06-10 아침 스크럼 반영 — 업무분담·기능정의서 (랜덤/AI 세계관·로그인·preset 확대·few-shot·Neon✅) — woawoal, 2026-06-10 09:47
- [`d180f03`](https://github.com/woawoal/NodeVelture/commit/d180f036fccf3573bfe306971c2a9818ea72a26c) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 11:04
- [`afad6ae`](https://github.com/woawoal/NodeVelture/commit/afad6ae6e2c2b5e7991affc81ead228986f31318) (원본) fix(chat): 머지 누락된 get_author_prompt import 복구 (채팅 크래시) + 업무분담 PR 반영 — woawoal, 2026-06-10 11:09
- [`cdd0e17`](https://github.com/woawoal/NodeVelture/commit/cdd0e17692c9425f18aef08a2472e92bef58f08c) (원본) feat(front): 작가 테마 새로고침 유지 — useAuthorTheme 훅 + 전 페이지 적용(chat/read는 session.author_id) — woawoal, 2026-06-10 11:24
- [`cf66a9c`](https://github.com/woawoal/NodeVelture/commit/cf66a9c07ba91de9583e4843e06736374ee712f0) (원본) docs(업무분담): 작가 대표 대사(quote) 초안 → 다듬기 할 일 추가 — woawoal, 2026-06-10 11:47
- [`bb43350`](https://github.com/woawoal/NodeVelture/commit/bb4335021c990a3f288f63e634822ed1aa7f4ee8) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 12:09
- [`5902361`](https://github.com/woawoal/NodeVelture/commit/5902361fe69f068d3d43766aa3e333b4533c2c82) (원본) feat(llm): Vertex AI(ADC) 지원 — USE_VERTEX 시 Gemini 2.5 Flash + 임베딩을 Vertex로 — woawoal, 2026-06-10 13:02
- [`0e79877`](https://github.com/woawoal/NodeVelture/commit/0e79877edf23c2d4e3606961cf4271bd8871eb69) (원본) docs(server-ops): 2026-06-10 LLM 엔진 Vertex 전환 이슈 기록 (키 형식·ADC 우회·모델·속도·Redis) — woawoal, 2026-06-10 13:18
- [`f41d769`](https://github.com/woawoal/NodeVelture/commit/f41d7696cd50b7c475fc59d5060fda225467ee46) (원본) docs(scrum): 2026-06-10 중간 진도 점검 (자유양식·데모 분담·검증 반영) — woawoal, 2026-06-10 13:25
- [`659b8c6`](https://github.com/woawoal/NodeVelture/commit/659b8c6af24af42dd9394b4d3d0562fa5d3c5c82) (원본) docs(scrum): 2026-06-10 중간 진도 점검 HTML (기능정의서 스타일) — woawoal, 2026-06-10 13:44
- [`36e602c`](https://github.com/woawoal/NodeVelture/commit/36e602ca764388eff5a94fd58cba23fd161ab587) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 분담 추가 — woawoal, 2026-06-10 16:17
- [`c2ddcbf`](https://github.com/woawoal/NodeVelture/commit/c2ddcbf845bdde4e8462e01bb7c43b16ec85e9b3) (원본) docs(업무분담): 06-10 팀 회의(15:00) 채팅 페이지 고도화 — 역할별 기존 할일에 통합 — woawoal, 2026-06-10 16:20
- [`4822ee8`](https://github.com/woawoal/NodeVelture/commit/4822ee83e8fb588bee41f228e3a5185589b9223a) (원본) docs: F-AV-04 응답 감정→아바타 자막 기능 추가 (기능정의서·업무분담 동기화) — woawoal, 2026-06-10 16:56
- [`6f86dd3`](https://github.com/woawoal/NodeVelture/commit/6f86dd324298eb505529738db7819b8f73f0ca99) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-10 17:02
- [`64a32b0`](https://github.com/woawoal/NodeVelture/commit/64a32b01e1cf77b6cd6dba456994d6af514b9c38) (원본) feat(llm): Gemini thinking off로 응답 속도 개선(8s→2s) + 페르소나 정량평가 스크립트 — woawoal, 2026-06-10 17:12
- [`9ca844b`](https://github.com/woawoal/NodeVelture/commit/9ca844b15393d4be9feeef2d8e4134f0db0ad57e) (원본) docs: 06-10 14:00 강사님 스크럼 + 중간점검 체크리스트(날짜 컨벤션) + 업무분담 머지PR 완료 체크 — woawoal, 2026-06-10 17:12

</details>

---

<a id="pr-57"></a>
## #57 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-10 11:43 · 머지 2026-06-10 12:08  
변경 파일 3개 (+219 / −10) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/57) · 머지 커밋 [`9b3cc10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9b3cc1063dbb542eb72d591d43f6e771cc1fdff0)

<details><summary>PR 설명</summary>

## 작업 내용
Neon 클라우드 DB 연동 및 personas.py 출력 품질 개선.
팀 공유 DB 전환에 필요한 SSL 처리와 migration 정합성 작업, 페르소나별 금지 표현·스타일 규칙 추가.

## 변경 파일
- `backend/app/database.py` — `_prepare_db_url()` 추가 (Neon asyncpg SSL 자동 처리)
- `backend/migrations/env.py` — `_prepare_db_url` 적용 (Alembic도 동일 URL 변환)
- `backend/app/models/session.py` — dev 머지 충돌 해결 (`author_id`, `context_summary`, `current_state`, `story_summary` 모두 포함)
- `backend/migrations/versions/a1b2c3d4e5f6_...py` — `down_revision` 충돌 해결 (`e1f2a3b4c5d6`으로 통일)
- `backend/requirements.txt` — `psycopg2-binary==2.9.9` 추가 (팀원 Neon 연동 오류 대응)
- `backend/app/core/personas.py` — 공통/페르소나별 스타일 규칙 추가, hanyeoreum 신체 반응 직접 표현 제거
- `docs/dev-logs/ygy_devlog.md` — 개발 로그 업데이트

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `.env`의 `DATABASE_URL`을 Neon URL로 교체해야 로컬에서 Neon DB에 연결됨. 팀원들은 `.env.example` 참고.
- `personas.py`의 `_RULE_DIR` (`backend/app/prompts/persona_rules/`)은 jyj RAG 작업 연동 준비용. 해당 폴더에 파일 없으면 내장 규칙으로 자동 fallback됨.
- F-WD-06, F-AS-02/03, F-CH-09, F-QC-01 엔드포인트는 동완님 프롬프트 파일 수령 후 다음 PR에서 진행 예정.

</details>

<details open><summary>커밋 11개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27
- [`da9ae59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/da9ae59bac2a9da8901ddd655b50a16e398db478) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 21:05
- [`a6951a4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a6951a403b0d034c9144555216cf73d220860bff) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-10 11:17
- [`600dcd7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/600dcd7a091bde4518dde67b21f8301c3600a1bd) feat: personas 출력 규칙 강화 및 Neon DB 연동 보완 — fake150907, 2026-06-10 11:40
- [`59bd4b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/59bd4b0062bcc0aca7f25102be1b452483cbb4b6) Merge remote-tracking branch 'origin/dev' into HEAD — woawoal, 2026-06-10 12:01

</details>

---

<a id="pr-56"></a>
## #56 Feat/kdw prompt design

**✅ 머지** · @wan03224 · `feat/kdw_prompt_design` → `dev` · 생성 2026-06-10 11:30 · 머지 2026-06-10 11:48  
변경 파일 7개 (+679 / −74) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/56) · 머지 커밋 [`0242d3d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0242d3d7bd0b3eb1dd6e655561200e6a3bea6d65)

<details><summary>PR 설명</summary>

## 작업 내용
AI 파트 프롬프트 전체 설계 완료 — 세계관 태그 분류(F-WD-06), 일관성 검수(F-QC-01), 창작 유도/막힘 도움(F-AS-02/03), 조연 다중 반응(F-CH-09), 평가 루브릭(F-EV-03/06), 작가 프롬프트 narration/dialogue 정합까지 한 브랜치에 묶음.

## 변경 파일
- `data/world_tags.json` — 세계관 멀티라벨 마스터 태그 사전 신규 (154개, 11개 카테고리)
- `backend/app/services/world_tag_classifier.py` — F-WD-06 신규. 1차 키워드 필터로 후보 압축 후 LLM closed-set 분류. 결과는 World.tags(DB) 저장, 사용자 편집 가능
- `backend/app/prompts/__init__.py` — 4개 상수 추가/교체
  - `CONSISTENCY_SYSTEM` 교체 — 모순 판단 기준 명확화, severity 기준 구체화, suggestion 필드 추가 (F-QC-01)
  - `SUGGEST_NEXT_SYSTEM` 추가 — 창작 유도 선택지 3개 (F-AS-02)
  - `STUCK_HELP_SYSTEM` 추가 — 막힘 도움 힌트 (F-AS-03)
  - `MULTI_NPC_SYSTEM` + `build_multi_npc_prompt()` 추가 — 조연 다중 동시 반응 (F-CH-09)
- `backend/app/services/evaluate.py` — `EVAL_SYSTEM` 교체. 항목별 5점 척도 기준 명시, style_weakness 필드 추가 (F-EV-03/06)
- `backend/scripts/evidence_report.py` — 덮어쓰기. 시나리오 3개, 3회 평균, BASELINE_SYSTEM 강화, JSON 자동 저장 (F-EV-06)
- `backend/app/core/personas.py` — `get_author_prompt(mode="author")` 마지막 문구를 narration/dialogue JSON 구조에 맞게 수정

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 가연님 작업 필요
  - `World` 모델 `tags` 컬럼(JSON 배열) 추가 + 마이그레이션
  - `POST /worlds/{id}/tags/classify`, `PATCH /worlds/{id}/tags` 엔드포인트 신규
  - `POST /chats/{id}/suggest`, `POST /chats/{id}/stuck` 엔드포인트 분리
  - `POST /chats/{id}/npc-react` 엔드포인트 신규 (responses[] 스키마)
  - `consistency.py` 호출부(`chats.py`) — suggestion 필드 추가됐으니 응답 스키마 확인

</details>

<details open><summary>커밋 8개</summary>

- [`1a4e8a3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1a4e8a362cae4567d0353aaf7e6b9a35b9fc2e0d) refact/F-WD-06,F-QC-01 — wan03224, 2026-06-10 10:49
- [`5cd8298`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cd8298a9f704efc08e64f6f4f0b842193f79951) refact/F-AS-02/03 — wan03224, 2026-06-10 11:00
- [`9fe1020`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9fe10201c763debe182969e8d8cee62798eed416) refact/personas.py, feat/F-CH-09 — wan03224, 2026-06-10 11:06
- [`0c573c6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0c573c63209bf12f1592aa9ed65df138e0c88bd3) refact/F-EV-03 — wan03224, 2026-06-10 11:16
- [`833d8fe`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/833d8fe1ca526ddad543fc6ec79c27deb68ac487) refact/F-EV-06 — wan03224, 2026-06-10 11:28
- [`b4f2afd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b4f2afd6b810ce005edff75429b78b88da1d8659) Merge remote-tracking branch 'origin/dev' into feat/kdw_prompt_design — wan03224, 2026-06-10 11:39
- [`fd445af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fd445af5c47b49036a2aef08ea014df3b36b49e5) fix/__init__.py — wan03224, 2026-06-10 11:44
- [`650bfa5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/650bfa5d9612b18c59cd5f1bdbef1b2bcb166adc) doc/devlog — wan03224, 2026-06-10 11:45

</details>

---

<a id="pr-55"></a>
## #55 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-10 10:54 · 머지 2026-06-10 11:00  
변경 파일 20개 (+1768 / −60) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/55) · 머지 커밋 [`045b6e7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/045b6e7376cb59b31f99ce9eccc485f6e165ac06)

<details><summary>PR 설명</summary>

## 작업 내용
예시 세계관 적용
* 플레이스 홀더에 랜덤 세계관 보여주기
* 랜덤 3개의 예시 적용 기능 구현

## 변경 파일
World Example 관련 파일들
worldview 관련 파일들
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
없음

</details>

<details open><summary>커밋 13개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49
- [`506c88b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/506c88b66340f8770b3257f8fc885706809fe0b9) feat: World Example 기능 추가 — Eichi2514, 2026-06-09 17:27
- [`c34a2b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c34a2b49c29cb949adb6c439d062758f8813841f) feat: 예시 세계관 적용 기능 구현 및 김도현 작가 디자인 적용 — Eichi2514, 2026-06-09 22:14
- [`c0178a8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0178a8271fedc2a8dcebb18404ca62004277a21) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 22:19
- [`4dd4a53`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4dd4a53293aad4e685e64e99b9864a1f01b4aef1) 개발일지 수정 — Eichi2514, 2026-06-10 10:45
- [`cd95644`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cd95644c7e9e99614276d780259462513f2fd2f9) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-10 10:49
- [`d7d4562`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d7d456204f1d6f0f477ae62fca02e4ce64638853) merge: dev into feature/ygh — Eichi2514, 2026-06-10 10:52

</details>

---

<a id="pr-54"></a>
## #54 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-10 10:34 · 머지 2026-06-10 10:47  
변경 파일 10개 (+544 / −113) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/54) · 머지 커밋 [`7e713c9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7e713c95a14cb805239c83764c31c4705bbd4d54)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 17개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52
- [`4499806`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/449980633f871c24588386152364defd9adf1bfb) feat(pge): 입력 추천 기능 — 💡 버튼으로 AI 대사 3개 추천 — pge, 2026-06-09 22:18
- [`fa4b29a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fa4b29aa9ed36af5b4bb602acfafac62cf70f94e) merge: origin/dev 머지 - 충돌 해결 (suggestions 기능 유지, dev memo/suggest 엔드포인트 통합) — pge, 2026-06-10 10:27
- [`e4770f5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e4770f5f5a2d0edbcd303d8946be6a23251ee3a8) feat(pge): SSE 단일 응답 아키텍처, 채팅 말풍선 UI 개선, LLMRouter 제거 — pge, 2026-06-10 10:32
- [`868786e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/868786e79932fd6a8b2d128a992c050046f35a92) fix(pge): 소설 읽기 페이지 AI 작가 이름 표시 오류 수정 — pge, 2026-06-10 10:40

</details>

---

<a id="pr-53"></a>
## #53 Feature/syd

**✅ 머지** · @yudeukshin · `feature/syd` → `dev` · 생성 2026-06-09 23:43 · 머지 2026-06-10 17:01  
변경 파일 9개 (+465 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/53) · 머지 커밋 [`1ca97dc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1ca97dc1d8a17a75356268b120501a5057635c17)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
- 사용자의 첫 진입 시 발생할 수 있는 '빈 화면의 공포(White Page Syndrome)'를 방지하기 위해 4대 장르별 초기 세계관 프리셋(F-WD-07) 텍스트 데이터를 구축했습니다.
- [장르 비교 모드] 및 [RAG 기반 실시간 작가노트 시스템]의 임베딩 효율을 극대화할 수 있도록 장르별 공간 복선, 심층 인물 설정, 플롯 단계별 RAG 검색 핵심 키워드를 포함하여 상세 명세화했습니다.

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- `docs/preset_data.md` (또는 `data/preset_data.json`)
  - 4대 페르소나(백야, 차로운, 한여름, 김도현)의 문체 엣지를 극명하게 이끌어낼 수 있는 [호러/추리/로맨스/에세이] 프리셋 시나리오 4종 신규 추가.
  - 프론트엔드 React 카드 UI 컴포넌트 하드코딩 바인딩 및 백엔드 DB 세션 저장을 위한 데이터 소스 표준화.

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)
<!-- 테스트 확인한 방법 요약 -->
- 마크다운 파서 및 팀 공식 README 컴포넌트 명세와의 시각적 가독성·포맷 일치 여부를 로컬 에디터 환경에서 전수 검증했습니다.

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->
- **프론트엔드(박가은, 유건혁 님):** 본 데이터는 인프라나 DB 설계 변경 없이 프론트의 카드 뉴스나 프리셋 선택 드롭다운 UI에 하드코딩 데이터셋으로 즉시 바인딩하여 데모를 구성할 수 있습니다.
- **AI 엔지니어(김동완 님) 및 백엔드:** 추후 `F-EV-06 샘플 수집` 및 모델 성능 평가(LLM-as-Judge, 코사인 유사도 역산) 파이프라인 가동 시 본 프리셋의 3단계 플롯과 RAG 키워드를 기준 앵커 데이터로 활용할 예정입니다.
- **다음 작업 예고:** 본 프리셋 데이터를 기반으로 상용 LLM과 우리 페르소나 엔진의 출력을 비교하는 `F-EV-06` 성능 평가용 로우 데이터 취합 작업을 이어갈 예정입니다.

</details>

<details open><summary>커밋 12개</summary>

- [`c8b6a30`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c8b6a3045eb30b01c426177745ef90dfd621d642) docs: 경쟁 서비스 분석 및 타겟층 정의서 추가 — yudeukshin, 2026-06-09 14:13
- [`b3bf3a5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b3bf3a54749640eff4f3a8a518d00e920c58246c) merge: origin/dev 최신 변경사항을 feature/syd에 반영 — yudeukshin, 2026-06-09 15:23
- [`26db0ce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/26db0cee846d6e265796f7241cade5d474080e4a) model: Colab 샘플 학습 모델(saved_model_sample) 복원 — yudeukshin, 2026-06-09 16:12
- [`9fd19c0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9fd19c0a8dadb14e5ad704b9d4b3dcdd7fe6603f) feat(qc): F-QC-02 한국어 맞춤법 검사 독립 모듈 추가 — yudeukshin, 2026-06-09 23:13
- [`005910d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/005910ded029ef3b51dded34bc7bc598acd8c781) refactor(qc): F-QC-02 맞춤법 검사를 f_qc_02_spell_checker 폴더로 통합 — yudeukshin, 2026-06-09 23:17
- [`4c8972b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4c8972b5ad7700d33cb60b7b54df9a6a00f6dd9b) docs(wd): F-WD-07 공식 세계관 프리셋 명세 추가 — yudeukshin, 2026-06-09 23:20
- [`1fd623c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1fd623c284e656de8942aaf6fac7cd9987f9a28e) merge: origin/dev 최신 변경사항을 feature/syd에 반영 — yudeukshin, 2026-06-09 23:40
- [`2dc4de3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2dc4de33fba17163197b97b40f00296225ae313f) chore(model): saved_model_sample.zip을 saved_sample.zip으로 이름 변경 — yudeukshin, 2026-06-10 13:13
- [`304323e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/304323e34f68102178ef6d1b5248dc918f8f8aa7) merge: origin/dev 최신 변경사항을 feature/syd에 반영 — yudeukshin, 2026-06-10 13:15
- [`a47e4b6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a47e4b66ee01fa53ae2e61a4f1633b13abecf475) docs(wd): F-WD-07 프리셋 명세를 장르별 16종 전수 명세서로 확장 — yudeukshin, 2026-06-10 13:20
- [`1489784`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/148978447bf44619046c5184ee145f05a254a80f) docs(ev): F-EV-06 모델 성능 평가용 샘플 수집 데이터셋 추가 — yudeukshin, 2026-06-10 13:40
- [`7cc55c5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7cc55c5821f86f4da1dfac3f5e31d6c4582debd3) chore: #53에서 모델 가중치 제거 (regression 방지), docs·스펠체커만 유지 — woawoal, 2026-06-10 16:49

</details>

---

<a id="pr-52"></a>
## #52 Feature/pge

**❌ 닫힘** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-09 22:55 · 닫힘 2026-06-09 22:57  
변경 파일 6개 (+1701 / −119) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/52)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 14개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52
- [`4499806`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/449980633f871c24588386152364defd9adf1bfb) feat(pge): 입력 추천 기능 — 💡 버튼으로 AI 대사 3개 추천 — pge, 2026-06-09 22:18

</details>

---

<a id="pr-51"></a>
## #51 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-09 22:46 · 머지 2026-06-09 23:21  
변경 파일 20개 (+1143 / −46) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/51) · 머지 커밋 [`443ebed`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/443ebed672a3a67439e3066aeb1c76176ad44604)

<details><summary>PR 설명</summary>

## 작업 내용
강사님 6/9 피드백("RAG 없으면 ChatGPT와 차별점 없다")에 대응해, RAG 기반 차별점 3종
(세계관 일관성 기억 · 설정 일관성 검수 · 작가 문체)을 구축하고, 어시스턴트·토큰분석 등
백엔드 백로그를 일괄 구현했습니다. 채팅 응답은 가은님 #49(narration/dialogue 구조화)에 맞춰
JSON 모드로 안정화했습니다.

## 변경 파일
**RAG 3종 (차별점)**
- `services/memory.py` — 누적 요약(증분) + 의미검색 `retrieve_relevant`(코사인 top-K)
- `services/llm.py` — `embed()`(Gemini 임베딩) 추가, `generate(json_mode=)` 유효 JSON 강제
- `services/consistency.py`(신규) — 설정/기억과 새 응답 대조해 모순 탐지 (F-QC-01)
- `services/style.py`(신규) + `data/style_samples.json` — 장면별 작가 문체 few-shot RAG (F-NV-08)
- `services/llm_router.py` — 소설 변환에 문체 예시 주입 + `use_style` 토글

**채팅/엔드포인트**
- `api/v1/endpoints/chats.py` — 세계관·줄거리 주입, RAG 검색, 메모(F-CH-11)·제안(F-AS)·
  검수 토글, 컨텍스트 윈도우 절약(F-SY-10)
- `api/v1/endpoints/api_logs.py` — 모델별·세션별 토큰 집계 (F-SY-09)
- `api/v1/endpoints/novels.py` — `use_style` 토글 전달
- `prompts/__init__.py` — JSON 파서 견고화(null·깨진 JSON), 한국어 강제, 검수/제안 프롬프트

**측정/시연**
- `services/evaluate.py`(신규) — 소설 품질 LLM 채점(4축) (F-EV-06)
- `scripts/{rag_demo,consistency_demo,style_demo,evidence_report}.py`(신규) — 시연/근거 측정
- `scripts/e2e_smoke.py` — 새 컨트랙트(event:reply) 대응

**문서**
- `docs/rag/성능지표.md`(신규), `기능정의서.md`·`업무분담.md`·`dev-logs/jyj_devlog.md` 갱신

## 테스트
- [x] 로컬에서 직접 확인함 — E2E 스모크 9/9, 데모 3종(6턴 전 기억 회상 / 형사↔의사 모순 탐지 / 문체 ON>OFF +1.0), 엔드포인트 스모크(memo·suggest·by-model)
- [ ] pytest 통과 (CI 확인) — 정식 pytest 스위트 없음, 인프로세스 스모크(`scripts/e2e_smoke.py`)로 대체

## 참고 사항
- **새 파이썬 의존성 없음** — 임베딩은 기존 `google-generativeai` 사용.
- 토큰 절약을 위해 `check_consistency`는 기본 off, RAG/문체는 on (모두 토글 가능).
- **미완/후속**: ① Groq Llama 언어 누수(한자·일본어 산발) → GPT 전환 시 해소(엔진은 `.env` 한 줄)
  ② F-EV-06 신뢰 리포트는 GPT·긴 시나리오·다회 평균 필요 ③ RAG pgvector 확장은 보류(in-app 코사인으로 동작 중)
- 프론트 연결 대기: 메모 패널·제안 버튼(가은), 토큰 대시보드(건혁) — 백엔드 API는 준비 완료.

</details>

<details><summary>커밋 17개</summary>

- [`2f59004`](https://github.com/woawoal/NodeVelture/commit/2f59004539c62f108b5c81afbe6714e5d5bfaff9) (원본) fix(chat): 채팅 응답 JSON 모드 강제 + 파서 견고화(null·깨진 JSON) + E2E 새 컨트랙트 대응 — woawoal, 2026-06-09 20:07
- [`33e9d47`](https://github.com/woawoal/NodeVelture/commit/33e9d47872b89fc5a09febb20ff4e65f5ab6f64e) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 (Gemini 임베딩 + 코사인 top-K) — woawoal, 2026-06-09 20:40
- [`b20ae8e`](https://github.com/woawoal/NodeVelture/commit/b20ae8e7b278f812bbcaa8cf3d9c456980725a75) (원본) fix(prompt): 출력 한국어 강제 한 줄 추가 (Groq 다국어 글자 누수 완화) — woawoal, 2026-06-09 20:40
- [`e1ab335`](https://github.com/woawoal/NodeVelture/commit/e1ab33501e5ddc8aa0490fed0411c7b043ed1baa) (원본) feat(chat): RAG 의미검색으로 이전 사건 기억 보강 + 시연 데모 — woawoal, 2026-06-09 20:51
- [`fc0e9aa`](https://github.com/woawoal/NodeVelture/commit/fc0e9aade65f85defeae6d8f91b133cc279d204e) (원본) feat(chat): 설정 일관성 검수 (F-QC-01) — RAG 기억과 대조해 모순 탐지 — woawoal, 2026-06-09 21:23
- [`68efd8f`](https://github.com/woawoal/NodeVelture/commit/68efd8f806805b7b201bbd625a8ce34d341a0eff) (원본) feat(novel): 문체 RAG — 작가별 문체 샘플 few-shot 검색 주입 + 문서 상태 갱신 — woawoal, 2026-06-09 21:35
- [`9fd7090`](https://github.com/woawoal/NodeVelture/commit/9fd7090cc14c66de4a1c830ca6c09d254cd17bf2) (원본) feat(chat): 작가 메모 주입(F-CH-11) + 다음 전개 제안(F-AS) + 컨텍스트 윈도우 절약(F-SY-10) — woawoal, 2026-06-09 21:52
- [`a348556`](https://github.com/woawoal/NodeVelture/commit/a348556576d69a5c8c6151959e2c745e1e7bad81) (원본) feat(api-logs): 모델별·세션별 토큰 사용량 집계 (F-SY-09) — woawoal, 2026-06-09 21:52
- [`433811d`](https://github.com/woawoal/NodeVelture/commit/433811d766c5b9ea37f3642b30075700d5ae2198) (원본) feat(eval): 맨손 vs 우리 근거 리포트 측정 도구 (F-EV-06) — woawoal, 2026-06-09 21:53
- [`d66b7ff`](https://github.com/woawoal/NodeVelture/commit/d66b7ff6c0b45e1ac86679383df5f9d0f473729f) (원본) docs: 기능정의서·업무분담 상태 갱신 (F-SY-09·F-CH-11·F-AS·F-SY-10·F-EV-06) — woawoal, 2026-06-09 21:53
- [`d7f6606`](https://github.com/woawoal/NodeVelture/commit/d7f66067f1308a1edadcb7650ee656522169b68f) (원본) feat(novel): 문체 RAG 보강 — 샘플 풀 확대(4→12/작가) + 목소리만 참고하도록 프롬프트 강화 — woawoal, 2026-06-09 22:07
- [`4207d24`](https://github.com/woawoal/NodeVelture/commit/4207d24d925892239fa2448d073bcdeed5acf2d5) (원본) feat(novel): 문체 RAG on/off 토글(use_style) + 다회 평균 시연 데모 — woawoal, 2026-06-09 22:17
- [`42424c8`](https://github.com/woawoal/NodeVelture/commit/42424c8bf4d04d155ba2da31fe4d43150e6f0bea) (원본) docs(rag): RAG 3종(기억·검수·문체) 성능 지표 측정 결과 문서 — woawoal, 2026-06-09 22:21
- [`df8418a`](https://github.com/woawoal/NodeVelture/commit/df8418a17c53ffd7f7c9cddec7d26f251f570699) (원본) docs(devlog): 2026-06-09 개발일지 — RAG 3종·채팅 안정화·백엔드 백로그·Neon 전환 — woawoal, 2026-06-09 22:36
- [`3ad6653`](https://github.com/woawoal/NodeVelture/commit/3ad665367da65cdc53d14ec520c891a3200ef33c) (원본) docs: 2026-06-09 개발일지 작성 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:39
- [`f52e031`](https://github.com/woawoal/NodeVelture/commit/f52e0318a4b4b5a19a81a5fe071719cb5677348a) (원본) docs(devlog): 2026-06-09 개발일지 보강 — LLM 파이프라인·프론트 테마·문서 현행화 누락분 추가 + 업무분담 F-CH-10 중복 정리 — woawoal, 2026-06-09 22:44
- [`00f3cb0`](https://github.com/woawoal/NodeVelture/commit/00f3cb05b626c511c492e08e4f0e5ac5adf09ad3) (원본) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 22:44

</details>

---

<a id="pr-50"></a>
## #50 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-09 20:53 · 머지 2026-06-09 21:04  
변경 파일 4개 (+1571 / −118) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/50) · 머지 커밋 [`d9c430c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d9c430c85aef53849b2cffd8b9147d27be359803)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 13개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26
- [`54e3228`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/54e3228d647db5ef3574bee9f2007a06a48559eb) feat(pge): 채팅 UI 개선 — 메모 책갈피, 마크다운, 주인공 이름 — pge, 2026-06-09 20:51
- [`410c9a6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/410c9a618e2dd2208c65661a293b9d228a4ea964) merge: origin/dev 머지 - 충돌 해결 (채팅 UI 개선 유지) — pge, 2026-06-09 20:52

</details>

---

<a id="pr-49"></a>
## #49 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-09 19:27 · 머지 2026-06-09 19:33  
변경 파일 18개 (+717 / −118) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/49) · 머지 커밋 [`1cb21c6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1cb21c6281f857b4c9b5de3dbfcf385831e32669)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 11개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26
- [`aca4d90`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca4d90d1aed760feb7aa1fa91cbd98ec279cbd9) refactor(pge): chats.py llm.generate() 추상화 적용, llm.py usage_out 지원 추가 — pge, 2026-06-09 19:23
- [`4554ae9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4554ae9ac0c1e5ac07d5c5096c5d624f690122b6) merge: origin/dev 머지 - _build_world_context, memory RAG-lite 통합 — pge, 2026-06-09 19:25
- [`f808d10`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f808d1053b69e526ee77d6ae98aed9fe68f68ea8) chore(pge): 백업 및 임시 파일 정리 — pge, 2026-06-09 19:26

</details>

---

<a id="pr-48"></a>
## #48 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-09 19:05 · 머지 2026-06-09 19:22  
변경 파일 9개 (+609 / −131) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/48) · 머지 커밋 [`8f7e042`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8f7e04279056c7bc2c5b857b54ebcbe1669f0c1c)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details><summary>커밋 27개</summary>

- [`749a38f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/749a38f40f7e0bffb512220156f9da2dc95aa24d) refactor(prompts): 런타임 프롬프트 3종 personas.py로 통합 + 죽은 system_prompts 정리 + 설계 문서 추가 — woawoal, 2026-06-08 18:06
- [`4870e54`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4870e54ba12ff10c0a7597ecc225d66bee6dac2c) test(backend): E2E 스모크 스크립트 추가 (유저~소설변환 전 체인 인프로세스 검증) — woawoal, 2026-06-08 18:53
- [`0d526f0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d526f0924ee46b923fdf597a434dce6c3697df7) feat(novels): 소설 변환 LLMRouter 실연결 (대화 로그 → 작가 문체 + 세계관 주입, 폴백 포함) — woawoal, 2026-06-08 19:38
- [`294b362`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/294b362fe368da212351b0381558ba68ccdfaa18) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:20
- [`ff7239e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff7239ea4230f1a6922f81823c01db4058a9b9c2) fix(prompts): build_novel_system persona 미지정 시 폴백 + 호출부 인자 위치 교정 — woawoal, 2026-06-08 20:33
- [`d61ae80`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d61ae804d3602648f5e9071020e39354d0ddcc7d) fix(llm): 폴백 모델 gemini-1.5-flash(단종 404) → gemini-2.0-flash + 단가 갱신 — woawoal, 2026-06-08 20:48
- [`1f5dcbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1f5dcbd13c734b2865b27c5d274518d8345327a7) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:58
- [`cad528d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cad528d8ba9d1482ef37110dee211dca5e45df88) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 21:34
- [`f99fd17`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f99fd17de60a1a7c8d812c2dc56b49c0d339e983) docs(jyj): 2026-06-08 개발일지 작성 (DB 포트충돌 해결·E2E·소설변환 연결·문서 정비) — woawoal, 2026-06-09 00:20
- [`01328b8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/01328b8530f9d7760cbd0671ab379b000f81b999) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 09:35
- [`f621dbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f621dbd58221196fba6f9acaf2a1e1805f3c802e) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 09:41
- [`e07419b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e07419be9a20c4acaff9af728f35b3a4fabf62cc) feat(novels): author_id 작가 persona 문체 연동 + Gemini 모델 .env 설정화 — woawoal, 2026-06-09 10:47
- [`dedfa35`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dedfa356c501ba816d65f8bc06364d47bc376f9c) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 13:07
- [`99c811e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/99c811e506da3d6e4cca6200b720e88938b96955) feat(llm): Groq 엔진 추가 + 엔진 토글 + 모델/키 폴백 추상화, author_id 문체 연동 — woawoal, 2026-06-09 13:17
- [`d6bb3d8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d6bb3d8a7435180e7e4b406ffba83ca64d734389) docs: 기능정의서 md·html 현행화 (Groq엔진·소설변환/읽기·author_id 완료 반영) — woawoal, 2026-06-09 13:30
- [`db00c44`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/db00c44b0107371176b405251f599c9771f6df49) docs: PROJECT_STATUS 현행화 (Groq엔진·소설변환/읽기·author_id 완료, 리스크 갱신) — woawoal, 2026-06-09 13:34
- [`4f603a5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4f603a5de6ef8f61ba1524b9d661db47e9ecf44d) feat(llm): 정교 LLM 파이프라인 (프로바이더 체인·n키 순환·429분기·쿨다운·백오프) — woawoal, 2026-06-09 13:50
- [`fb7194a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fb7194a17a7791039c385c3b4e1ed8c636eb5234) feat(llm): OpenAI(GPT) 프로바이더 추가 + 크로스 프로바이더 폴백 + .env.example 가이드 — woawoal, 2026-06-09 14:06
- [`7c94819`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7c94819efb3e39a35b2ea62076ac31d411f6f47e) fix(front): 채팅 작가별 테마 + 메모 패널 재배치/확대 + chatlist 중복함수 제거 — woawoal, 2026-06-09 14:27
- [`7708909`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7708909a54d479984b391426955b89d7422e1091) docs(scrum): 2026-06-09 스크럼 정리 (피드백 대응·PR큐·파트별 진행·블로커) — woawoal, 2026-06-09 15:36
- [`ff334d0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff334d05f89dd1b0c6c4882afbe6eafde10305eb) feat(front): 작가별 테마 전 화면 적용 (채팅·목록·소설읽기) + 메모 패널 정리 — woawoal, 2026-06-09 15:58
- [`5461eeb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5461eeb57783784cc251be2cdb432d69e3cdbf36) docs(scrum): 2026-06-09 16:00 강사님 스크럼 기록 (RAG 필수·어시스턴트·토큰 분석) — woawoal, 2026-06-09 16:51
- [`7206523`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7206523c8e217544cc6b816027c3bf56d849781d) feat(chat): 대화 누적 요약(RAG-lite)으로 긴 대화 세계관 일관성 유지 — woawoal, 2026-06-09 17:18
- [`21476b4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/21476b4639548d97e6fc01f6ee8f1ce36b898eb9) docs: 기능정의서 갱신 — 16:00 스크럼 반영(RAG·어시스턴트·검수·토큰분석) + 업무분담 — woawoal, 2026-06-09 17:27
- [`234da69`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/234da69d832bbe09f3e8dc136c9df51fed5f32c1) docs: 팀 공유용 업무분담 문서 분리 생성 — woawoal, 2026-06-09 17:49
- [`5a67062`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5a67062d927fc6b7200a89721a8e8d9224082ef3) docs(scrum): 스크럼 기록을 scrum/scrum.md로 일원화(dev-logs 중복 제거) + 업무분담 — woawoal, 2026-06-09 19:04
- [`333b180`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/333b180338b71dbba6ab6fdf3fbabe5cb3f1e6b5) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 19:14

</details>

---

<a id="pr-47"></a>
## #47 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-09 17:33 · 머지 2026-06-09 17:46  
변경 파일 3개 (+35 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/47) · 머지 커밋 [`24f584a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24f584a679f07806cea4d38abe46767c551bfc3f)

<details><summary>PR 설명</summary>

## 작업 내용
팀 공유 DB 환경 구축을 위해 Neon 서버리스 PostgreSQL을 연동했습니다. 로컬 Docker 없이도 모든 팀원이 동일한 DB에 접근할 수 있습니다.

## 변경 파일
- `backend/app/database.py` — Neon URL(`?sslmode=require`) → asyncpg 호환 형식 자동 변환 로직 추가
- `backend/migrations/env.py` — Alembic도 동일한 URL 변환 적용 (asyncpg로 migration 실행)
- `backend/app/models/session.py` — 머지 충돌 해결 (`context_summary` + `current_state` + `story_summary` 모두 유지)
- `backend/migrations/versions/a1b2c3d4e5f6_add_context_summary_to_sessions.py` — `down_revision` 충돌 해결 (`e1f2a3b4c5d6`으로 수정)
- `backend/.env.example` — Neon URL 형식 예시 추가

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `alembic upgrade head` 실행 완료 — Neon DB에 테이블 전부 생성됨. 팀원들은 따로 실행 불필요.
- `.env`의 `DATABASE_URL`을 Neon connection string으로 교체하면 바로 사용 가능. (connection string은 DM으로 공유)
- 로컬 Docker DB 계속 사용하고 싶은 팀원은 `.env` 그대로 유지하면 됨.
- `database.py`의 `_prepare_db_url()`이 `postgresql://` → `postgresql+asyncpg://` 변환 + SSL 처리를 자동으로 해주므로 URL을 수정 없이 그대로 붙여넣기 가능.

</details>

<details open><summary>커밋 7개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52
- [`970fe37`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/970fe379f809f3e2ff3421738c4afed0bf70a5dd) feat(db): Neon 클라우드 DB 연동 — fake150907, 2026-06-09 17:22
- [`81353ee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/81353ee5a0974bf931e2b3512955ebd1c4827aad) Merge branch 'feature/ygy' of https://github.com/woawoal/NodeVelture into feature/ygy — fake150907, 2026-06-09 17:27

</details>

---

<a id="pr-46"></a>
## #46 Feature/pge

**❌ 닫힘** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-09 17:27 · 닫힘 2026-06-09 17:28  
변경 파일 18개 (+1136 / −113) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/46)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 8개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30
- [`574fe14`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/574fe1428d8182ce56ec9c3a22a11cea17691c54) feat(pge): 프롬프트 모듈, narration/dialogue 분리, LLM 멀티프로바이더 지원 — pge, 2026-06-09 15:34
- [`aca3fd3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aca3fd39e41f51e23b6dbfff810cdfb0364dbd89) merge: origin/dev 머지 및 충돌 해결 — pge, 2026-06-09 15:50
- [`68331c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/68331c2884d4c644ff446c372fdd8336b8ade40b) revert(pge): personas.py dev 버전으로 복원 — pge, 2026-06-09 15:50
- [`3b45a9e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3b45a9e6e99ff747048bd7e7acbf82ddc8bafed2) fix(pge): chatApi/ui를 dev chats.py event:token 방식에 맞게 수정 — pge, 2026-06-09 15:52
- [`f673be2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f673be204b1f2df2be95fd58c9ecb0cdf6c89456) feat(pge): chats.py OpenAI 복원 및 SSE/프롬프트 버그 수정 — pge, 2026-06-09 17:26

</details>

---

<a id="pr-45"></a>
## #45 Docs/devlog

**✅ 머지** · @wan03224 · `docs/devlog` → `dev` · 생성 2026-06-09 14:52 · 머지 2026-06-09 15:22  
변경 파일 2개 (+94 / −83) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/45) · 머지 커밋 [`4398683`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/43986837cfba8e65f0c22fd262b6e96c55737b08)

<details><summary>PR 설명</summary>

## 작업 내용
프롬프트 3종(세계관 조언 / 대화 / 소설 초안)을 `personas.py` 한 곳으로 통합하고, 대화 입력 형식 규칙 및 작가별 문체 주입 로직을 구현했습니다.

## 변경 파일
- `backend/app/core/personas.py` — 프롬프트 3종 통합 및 전면 보강
  - `build_world_prompt(persona_id)` 신규 — 주연/조연/엑스트라 구분 조언, 작가별 시각 반영
  - `get_author_prompt()` 보강 — `mode="character"` 추가, 입력 형식 규칙 3종(`"대사"` / `'속마음'` / `*서술*`) 적용, 성격 기반 동적 반응으로 고정 예시 제거
  - `build_novel_system(persona_id, world_context)` 신규 — 작가별 문체 주입, 대사/속마음/서술 구분, 세계관 추가 제안 블록
  - `_AUTHOR_PERSONALITY` 내부 딕셔너리 추가 — 성격/worldview_focus/novel_style 작가별 분리 관리
  - 기존 `PERSONA_PROMPTS` / `get_author_prompt(mode="author")` 동작 유지 (chats.py, llm_router.py 호환)

## 테스트
- [] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `build_novel_system()`에 `persona_id` 파라미터 추가함
- 입력 형식 3종(`"대사"` / `'속마음'` / `*서술*`)은 프론트 UI와 반드시 맞춰야 함 — 사용자가 이 형식으로 입력하도록 안내 필요
- `character_personality`가 `mode="character"` 호출 시 핵심 파라미터 — 없으면 캐릭터가 무개성하게 답하므로 프론트에서 세계관 등장인물 성격을 반드시 전달해야 함
- `model/prompts/system_prompts.py`는 학습/실험 전용으로 런타임에서 import하지 않음 (과거 깨진 이슈 재발 방지)

</details>

<details open><summary>커밋 7개</summary>

- [`3e7c6cc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3e7c6cc8d8e47ec6b082fcfdbf7c03a553c090b5) add prompts/word context, build_novel_system — wan03224, 2026-06-08 19:07
- [`7d3d985`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7d3d9855337b025c0bedae98409cfd66fd759f01) kdw_devlog — wan03224, 2026-06-09 14:47
- [`6795131`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/67951315d1d37de7463cdf7644eaa9f2fc8f637c) devlog — wan03224, 2026-06-09 14:49
- [`afa2051`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/afa2051892b84e1fb1360bd606df3ab9c0df6f95) Merge branch 'dev' into docs/devlog — wan03224, 2026-06-09 15:02
- [`244d04e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/244d04e90c35f28c5fac284c5f341a0264ebadfc) fix/commit error — wan03224, 2026-06-09 15:10
- [`aa3164f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aa3164f9e926f372341bd0641f910160be220a72) fix/personas — wan03224, 2026-06-09 15:16
- [`21fe2ac`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/21fe2ac612255568e7b738f98eb241ec9c1f23de) fix(personas): build_novel_system #36 폴백 유지 (regression 방지) — woawoal, 2026-06-09 15:21

</details>

---

<a id="pr-44"></a>
## #44 docs: 경쟁 서비스 분석 및 타겟층 정의서 추가

**✅ 머지** · @yudeukshin · `feature/syd` → `dev` · 생성 2026-06-09 14:44 · 머지 2026-06-09 14:57  
변경 파일 2개 (+97 / −1) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/44) · 머지 커밋 [`0a57f4c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0a57f4cb15407855c96f582baf2b0f1009075193)

<details><summary>PR 설명</summary>

## 📊 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
CoAuthor 서비스의 기획적 차별성과 기술적 당위성을 확보하기 위해 국내외 경쟁사(제타, Character.AI, NovelAI)의 한계를 분석한 문서를 추가했습니다. 메인인 Gemini API의 평이한 톤을 보완할 'RAG + 파인튜닝' 하이브리드 설계 및 Multi-LoRA 구조에 대해 최신 NLP 학술 논문(ACL, NeurIPS 등)을 기반으로 기술적 근거를 수립했습니다.

## 📁 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- `docs/market_analysis_and_target.md`: 시장 경쟁 분석, 서비스 포지셔닝 및 핵심 타겟층 정의서 문서 추가
- `model/README.md`: 자체 파인튜닝 모델 아키텍처 및 평가 파이프라인의 이론적 배경(학술 논문 근거) 업데이트

## 🧪 테스트
- [x] 로컬에서 마크다운(Markdown) 렌더링 및 가독성 직접 확인함
- [ ] pytest 통과 (CI 확인) — (본 PR은 정적 문서 자산 추가 건이므로 테스트 생략)

## 📝 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

### 1. 서비스 포지셔닝 및 구조적 차별성
- **3원 구조 확립:** 기존 챗봇의 `User ↔ AI` 단순 잡담 구조를 탈피하여, `User ↔ AI ↔ Output(작품)`의 생산성 지향 공동 집필(Co-writing) 서비스로 포지셔닝했습니다.
- **학술 근거 (ACL 2025 - PATHs):** 사용자가 복잡한 협업 창작 태스크를 수행할 때 단순 단발성 명령이 아닌 스타일 수정, 피드백 등 유기적인 다턴(Multi-turn) 협업 세션을 원한다는 최신 연구 결과를 기반으로 우리의 3대 핵심 기능(협업·장르비교·코칭)을 매칭했습니다.

### 2. 하이브리드 AI 구조 (RAG + Fine-tuning)
- **명확한 역할 분담:** 밋밋하고 평이한 **Gemini API**의 한계를 극복하기 위해, 기억과 팩트는 RAG(`Postgres + pgvector`)가 전담하고, 작가 고유의 문체와 리듬은 자체 파인튜닝 모델(`Qwen2.5-7B-Instruct`)이 공급하도록 이원화했습니다.
- **Multi-LoRA 서빙 (S-LoRA 논문 기반):** 단일 모델 학습 시 발생하는 개념 간섭(Concept Loss)을 방지하고 인프라 비용을 절감하기 위해, 단일 베이스 위에 4개의 독립된 장르별 LoRA Adapter를 구축하고 vLLM을 통해 실시간 스왑(Swap) 및 동적 배칭을 수행하는 아키텍처 근거를 정립했습니다.

### 3. 평가 매커니즘의 고도화 (NeurIPS - LLM-as-a-Judge)
- 정성적 변화를 증명하기 위해 구시대적인 텍스트 매칭 지표(BLEU 등)를 폐기하고, 최신 학계 트렌드인 **LLM-as-a-Judge(`model/evaluation/llm_judge.py`)** 방법론을 채택하여 **페르소나 일관성(Target 4.0+)** 및 **장르 구분도(유사도 < 0.6)**를 정량적으로 방어합니다.

### 🚀 다음 작업 예고 (Next PR)
- 본 분석 문서를 바탕으로 2주차 목표인 `Qwen2.5-7B-Instruct` 기반 QLoRA 1차 실험 및 4개 작가별 어댑터 가중치 추출 스크립트 PR이 업로드될 예정입니다.

</details>

<details open><summary>커밋 1개</summary>

- [`c8b6a30`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c8b6a3045eb30b01c426177745ef90dfd621d642) docs: 경쟁 서비스 분석 및 타겟층 정의서 추가 — yudeukshin, 2026-06-09 14:13

</details>

---

<a id="pr-43"></a>
## #43 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-09 14:42 · 머지 2026-06-09 14:54  
변경 파일 5개 (+118 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/43) · 머지 커밋 [`1521893`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/152189324fbf226353864115bf2f9519e9006afd)

<details><summary>PR 설명</summary>

## 작업 내용
10턴 초과 시 오래된 대화를 LLM으로 요약해 `sessions.context_summary`에 저장하고, 이후 요청부터 `[요약 + 최근 10턴]`만 LLM에 전달하는 ContextManager를 구현했습니다. 토큰 낭비 방지 및 긴 대화 세션에서의 컨텍스트 창 초과 대응이 목적입니다.

## 변경 파일
- `backend/app/services/llm_router.py` — `summarize_history()` 메서드 추가 (Gemini로 오래된 대화 3~4문장 요약)
- `backend/app/api/v1/endpoints/dialogues.py` — `turn_count > 10` 시 요약 트리거 + `context_summary` 주입, 히스토리 조회 limit 20 → 10
- `backend/app/models/session.py` — `context_summary TEXT` 컬럼 추가
- `backend/migrations/versions/a1b2c3d4e5f6_add_context_summary_to_sessions.py` — migration 수동 작성 (Alembic Windows asyncpg IPv6 문제 우회, Docker exec로 직접 ALTER TABLE 실행)
- `docs/dev-logs/ygy_devlog.md` — 2026-06-09 작업 내용 추가

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- Alembic이 Windows 환경에서 asyncpg + localhost 조합 시 IPv6(::1)으로 먼저 시도해 WinError 1225 발생 → Docker exec로 직접 SQL 실행 후 migration 파일 수동 작성으로 우회. `alembic upgrade head`는 실행하지 않아도 됩니다.
- 현재 구현은 매 요청마다 turn_count > 10이면 re-summarize 수행 (요청당 LLM 호출 1회 추가). 이후 비용 최적화 필요 시 요약 주기 조건 추가 예정.
- `dialogues.py`의 `stream_character_response()` 파라미터 `dialogue_history`는 이제 최대 12개(요약 2개 + 최근 10개)로 고정됩니다.

</details>

<details open><summary>커밋 5개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00
- [`a33ecf9`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a33ecf92bc92ff7121c2ce3df40ef3d1c4a49d52) feat(context): ContextManager 구현 — 10턴 초과 시 대화 요약 주입 — fake150907, 2026-06-09 14:39
- [`5470d6e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5470d6ef501ad943271508267dca9d84fb76b5c8) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 14:44
- [`6c30126`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c30126923d74b31107bb4ddae16e0202cb815eb) fix(migration): context_summary down_revision 81fac960a2a7 → e1f2a3b4c5d6 — woawoal, 2026-06-09 14:52

</details>

---

<a id="pr-42"></a>
## #42 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-09 14:42 · 머지 2026-06-09 14:44  
변경 파일 15개 (+633 / −263) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/42) · 머지 커밋 [`9964031`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/99640313946bc3baf2d6ccb9520e66fa0efcce54)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
응답 엔진을 단일 Gemini에서 **멀티 프로바이더 LLM 엔진**으로 확장했습니다. Gemini/Groq/OpenAI를 추상화해 **프로바이더 체인 폴백 + n-키 순환 + 429 분기·쿨다운·백오프**로 레이트리밋/장애에 견디게 하고, `author_id` 기반 **작가별 문체 연동**과 채팅 작가별 테마 UI를 붙였습니다.

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- `backend/app/services/llm.py` (신규) — 멀티 프로바이더 LLM 파이프라인: 프로바이더 체인, n-키 순환, 429 분기/쿨다운/지수 백오프
- `backend/app/services/gemini.py` (신규) — Gemini 호출 어댑터(Vertex/AI Studio 분기 + 키 순환 + 모델 초기화)
- `backend/app/services/llm_router.py` — 위 추상화 사용하도록 리팩터(모델·폴백을 `.env`로 외부화)
- `backend/app/core/config.py` — `GEMINI_MODEL`/`GEMINI_FALLBACK_MODEL`·프로바이더/키 설정 추가
- `backend/app/api/v1/endpoints/novels.py` — `author_id` → 작가 persona 문체로 소설 변환 연동
- `backend/app/api/v1/endpoints/chats.py` — 엔진 추상화 연동
- `backend/requirements.txt` — Groq/OpenAI SDK 등 의존성 추가
- `backend/.env.example` — 프로바이더·다중 키·모델 설정 가이드
- `backend/scripts/e2e_smoke.py` — 엔진 변경 반영
- `frontend/src/pages/chat/ui.jsx`·`ui.css` — 채팅 작가별 테마 + 메모 패널 재배치/확대
- `frontend/src/pages/chatlist/chatlist.jsx` — 중복 함수 제거
- `docs/PROJECT_STATUS.md`·`기능정의서.md`·`.html` — 멀티엔진·소설변환·author_id 완료 현행화

## 테스트
- [ ] 로컬에서 직접 확인함 — E2E 스모크(`python -m scripts.e2e_smoke`) 재실행으로 소설 변환까지 확인 필요(엔진 추상화 변경분)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->
- 새 프로바이더(Groq/OpenAI) 사용 시 `.env`에 키 필요(없으면 Gemini만 사용). `.env.example` 참고.
- `requirements.txt` 추가 의존성 있으니 `pip install -r requirements.txt` 필요.
- DB 마이그레이션 변경 없음(author_id 등은 #38에서 이미 반영).

</details>

<details><summary>커밋 19개</summary>

- [`749a38f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/749a38f40f7e0bffb512220156f9da2dc95aa24d) refactor(prompts): 런타임 프롬프트 3종 personas.py로 통합 + 죽은 system_prompts 정리 + 설계 문서 추가 — woawoal, 2026-06-08 18:06
- [`4870e54`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4870e54ba12ff10c0a7597ecc225d66bee6dac2c) test(backend): E2E 스모크 스크립트 추가 (유저~소설변환 전 체인 인프로세스 검증) — woawoal, 2026-06-08 18:53
- [`0d526f0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d526f0924ee46b923fdf597a434dce6c3697df7) feat(novels): 소설 변환 LLMRouter 실연결 (대화 로그 → 작가 문체 + 세계관 주입, 폴백 포함) — woawoal, 2026-06-08 19:38
- [`294b362`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/294b362fe368da212351b0381558ba68ccdfaa18) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:20
- [`ff7239e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff7239ea4230f1a6922f81823c01db4058a9b9c2) fix(prompts): build_novel_system persona 미지정 시 폴백 + 호출부 인자 위치 교정 — woawoal, 2026-06-08 20:33
- [`d61ae80`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d61ae804d3602648f5e9071020e39354d0ddcc7d) fix(llm): 폴백 모델 gemini-1.5-flash(단종 404) → gemini-2.0-flash + 단가 갱신 — woawoal, 2026-06-08 20:48
- [`1f5dcbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1f5dcbd13c734b2865b27c5d274518d8345327a7) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:58
- [`cad528d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cad528d8ba9d1482ef37110dee211dca5e45df88) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 21:34
- [`f99fd17`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f99fd17de60a1a7c8d812c2dc56b49c0d339e983) docs(jyj): 2026-06-08 개발일지 작성 (DB 포트충돌 해결·E2E·소설변환 연결·문서 정비) — woawoal, 2026-06-09 00:20
- [`01328b8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/01328b8530f9d7760cbd0671ab379b000f81b999) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 09:35
- [`f621dbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f621dbd58221196fba6f9acaf2a1e1805f3c802e) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 09:41
- [`e07419b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e07419be9a20c4acaff9af728f35b3a4fabf62cc) feat(novels): author_id 작가 persona 문체 연동 + Gemini 모델 .env 설정화 — woawoal, 2026-06-09 10:47
- [`dedfa35`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dedfa356c501ba816d65f8bc06364d47bc376f9c) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 13:07
- [`99c811e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/99c811e506da3d6e4cca6200b720e88938b96955) feat(llm): Groq 엔진 추가 + 엔진 토글 + 모델/키 폴백 추상화, author_id 문체 연동 — woawoal, 2026-06-09 13:17
- [`d6bb3d8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d6bb3d8a7435180e7e4b406ffba83ca64d734389) docs: 기능정의서 md·html 현행화 (Groq엔진·소설변환/읽기·author_id 완료 반영) — woawoal, 2026-06-09 13:30
- [`db00c44`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/db00c44b0107371176b405251f599c9771f6df49) docs: PROJECT_STATUS 현행화 (Groq엔진·소설변환/읽기·author_id 완료, 리스크 갱신) — woawoal, 2026-06-09 13:34
- [`4f603a5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4f603a5de6ef8f61ba1524b9d661db47e9ecf44d) feat(llm): 정교 LLM 파이프라인 (프로바이더 체인·n키 순환·429분기·쿨다운·백오프) — woawoal, 2026-06-09 13:50
- [`fb7194a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fb7194a17a7791039c385c3b4e1ed8c636eb5234) feat(llm): OpenAI(GPT) 프로바이더 추가 + 크로스 프로바이더 폴백 + .env.example 가이드 — woawoal, 2026-06-09 14:06
- [`7c94819`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7c94819efb3e39a35b2ea62076ac31d411f6f47e) fix(front): 채팅 작가별 테마 + 메모 패널 재배치/확대 + chatlist 중복함수 제거 — woawoal, 2026-06-09 14:27

</details>

---

<a id="pr-41"></a>
## #41 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-09 12:51 · 머지 2026-06-09 13:06  
변경 파일 10개 (+47 / −38) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/41) · 머지 커밋 [`92be860`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/92be860213d1faac22754da9213a20a544672bd4)

<details><summary>PR 설명</summary>

## 작업 내용
- 한여름 작가 디자인 추가
- 등장인물 설정시 처음은 주인공 다음부터는 조연으로 수정
- 주인공 1명 필수 제약조건 추가

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- worldview.jsx

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 7개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06
- [`d83a9b2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d83a9b23e3c509e09b409c4a5d8f687a8e045550) feat: 한여름 작가 디자인 추가 — Eichi2514, 2026-06-09 12:47
- [`12ad975`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/12ad97537252d30f8b00e4f5aecaee5ad143e06f) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-09 12:49

</details>

---

<a id="pr-40"></a>
## #40 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-09 09:40 · 머지 2026-06-09 13:01  
변경 파일 1개 (+44 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/40) · 머지 커밋 [`eba2c29`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/eba2c29de7d129e63cf92361c1d4425b1d4fcfd4)

<details><summary>PR 설명</summary>

## 작업 내용
백엔드 소설 변환을 실제 LLM에 연결(F-NV-02)하고, 흩어진 런타임 프롬프트를 personas.py로 통합,
전 체인 E2E 검증 스크립트 추가. DB 포트 충돌·폴백 모델 등 안정화 + 기획/현황 문서 정비.
(코드분 대부분은 앞선 머지로 dev 반영 완료, 이 PR은 2026-06-08 개발일지 정리)

## 변경 파일
- `backend/app/api/v1/endpoints/novels.py` — 소설 변환 플레이스홀더 → `LLMRouter.generate_novel` 연결 (세계관 주입 + LLM 실패 시 폴백)
- `backend/app/core/personas.py` — 런타임 프롬프트 3종(세계관/대화/초안) 통합 (이후 동완님 리치버전 정합)
- `backend/app/services/llm_router.py` — 폴백 모델 `gemini-2.0-flash` 교체(1.5 단종 404), `build_novel_system` 인자 위치 교정
- `backend/scripts/e2e_smoke.py` — 백엔드 전 체인 E2E 스모크 (신규)
- `backend/docker-compose.yml`·`migrations/env.py`·`database.py` — DB 호스트 포트 5433 이전(네이티브 PG 충돌 회피) + 커넥션 복원력(pool_pre_ping)
- `docs/` — PROJECT_STATUS, 사용자_시나리오, 기능정의서(md/html), 문체모델_연동_설계, 프롬프트_설계, scrum, server-ops, setup, jyj_devlog

## 테스트
- [x] 로컬에서 직접 확인함 — `python -m scripts.e2e_smoke` 9단계 전부 통과 (유저→세계관→캐릭터→세션→메시지→AI 스트리밍→채팅종료→소설변환)
- [ ] pytest 통과 (CI 확인) — 현재 테스트는 health 체크만 존재

## 참고 사항
- ⚠️ **Gemini 429 쿼터 소진** 상태 — AI 생성은 폴백으로 동작 중. 새 키 또는 리셋 필요
- `/users/register` passlib+bcrypt 버그(인증 후순위) → `bcrypt==4.0.1` 핀으로 해결 가능
- 미완: **메모 주입**(가은님과 합의 필요), **소설 footer 작가명**(Session에 `author_id` 저장 필요)
- **AI 오프닝은 비용 고려해 AI 호출 없이 세계관 setting 기반 템플릿** 방향으로 결정
- 전역 에러 핸들링 미들웨어는 **가연님** 담당

</details>

<details open><summary>커밋 10개</summary>

- [`749a38f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/749a38f40f7e0bffb512220156f9da2dc95aa24d) refactor(prompts): 런타임 프롬프트 3종 personas.py로 통합 + 죽은 system_prompts 정리 + 설계 문서 추가 — woawoal, 2026-06-08 18:06
- [`4870e54`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4870e54ba12ff10c0a7597ecc225d66bee6dac2c) test(backend): E2E 스모크 스크립트 추가 (유저~소설변환 전 체인 인프로세스 검증) — woawoal, 2026-06-08 18:53
- [`0d526f0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d526f0924ee46b923fdf597a434dce6c3697df7) feat(novels): 소설 변환 LLMRouter 실연결 (대화 로그 → 작가 문체 + 세계관 주입, 폴백 포함) — woawoal, 2026-06-08 19:38
- [`294b362`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/294b362fe368da212351b0381558ba68ccdfaa18) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:20
- [`ff7239e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff7239ea4230f1a6922f81823c01db4058a9b9c2) fix(prompts): build_novel_system persona 미지정 시 폴백 + 호출부 인자 위치 교정 — woawoal, 2026-06-08 20:33
- [`d61ae80`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d61ae804d3602648f5e9071020e39354d0ddcc7d) fix(llm): 폴백 모델 gemini-1.5-flash(단종 404) → gemini-2.0-flash + 단가 갱신 — woawoal, 2026-06-08 20:48
- [`1f5dcbd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1f5dcbd13c734b2865b27c5d274518d8345327a7) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:58
- [`cad528d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cad528d8ba9d1482ef37110dee211dca5e45df88) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 21:34
- [`f99fd17`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f99fd17de60a1a7c8d812c2dc56b49c0d339e983) docs(jyj): 2026-06-08 개발일지 작성 (DB 포트충돌 해결·E2E·소설변환 연결·문서 정비) — woawoal, 2026-06-09 00:20
- [`01328b8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/01328b8530f9d7760cbd0671ab379b000f81b999) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-09 09:35

</details>

---

<a id="pr-39"></a>
## #39 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-09 02:00 · 머지 2026-06-09 09:31  
변경 파일 2개 (+90 / −3) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/39) · 머지 커밋 [`ada6ff4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ada6ff4b1006e980e6ab17137796fed672c94ccc)

<details><summary>PR 설명</summary>

## 작업 내용
devlog 작성..!

</details>

<details open><summary>커밋 2개</summary>

- [`74450e2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74450e2e3737885073ec92e0f40f39f72f3c15a2) feat: add global error handling middleware — fake150907, 2026-06-08 21:23
- [`4a16b6f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4a16b6f385c66e0f3242387c140c35dcaa55459e) Merge branch 'dev' into feature/ygy — fake150907, 2026-06-09 02:00

</details>

---

<a id="pr-38"></a>
## #38 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-08 21:40 · 머지 2026-06-09 09:41  
변경 파일 14개 (+849 / −9) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/38) · 머지 커밋 [`9970449`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/99704496e07136903c5267f62b5c3e161537f37e)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 3개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44
- [`b36e114`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b36e1147bf12c1b353c1055c4ad583aaf94d8341) feat(pge): 이어쓰기 복원 및 author_id 저장 — pge, 2026-06-08 21:38
- [`00f0bee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/00f0beef230460f3aca871eca5c9550ebc9f63e7) fix(migration): d4e5f6a7b8c9 마이그레이션 누락 추가 및 체인 복구 — pge, 2026-06-09 09:30

</details>

---

<a id="pr-37"></a>
## #37 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-08 21:10 · 머지 2026-06-08 21:25  
변경 파일 16개 (+140 / −97) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/37) · 머지 커밋 [`51372cb`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/51372cb5523fea51391eea71b5b60febe3ea1dc9)

<details><summary>PR 설명</summary>

## 작업 내용
작가별 테마 색상 선정 및 초안 적용

## 변경 파일
- 메인, 소개, 세계관 css 수정

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
참고 해주세요

</details>

<details open><summary>커밋 5개</summary>

- [`5601997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/56019975e64c535d9289ba58e6405423242606b5) feat: 작가별 테마 색상 선정 및 초안 적용 — Eichi2514, 2026-06-08 20:40
- [`24dc726`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24dc7263d257269c7e1b674cd82e56ba335ca126) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 20:52
- [`e0d6175`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0d61751a401ad408b3145dcc2e0e375c1bab109) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:00
- [`5cb70af`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5cb70aff3f546c5da1878648483a42daed6e3790) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 21:01
- [`8e70494`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8e7049477dede4a050da7b1316255a3571f0658d) feat: Merge 충돌 해결 — Eichi2514, 2026-06-08 21:06

</details>

---

<a id="pr-36"></a>
## #36 fix(novel): 소설 LLM 변환 활성화 + 크래시·폴백모델 수정 (E2E 9/9)

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-08 20:52 · 머지 2026-06-08 20:58  
변경 파일 3개 (+48 / −14) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/36) · 머지 커밋 [`d1c64bd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d1c64bd766c7c73c1782cd195d2a944471c0f4f7)

<details><summary>PR 설명</summary>

## 작업 내용
dev에서 소설 변환(1-3단계)이 동작하도록 수정합니다. 현재 dev는 ① novels.py가 placeholder(대화로그 원문 이어붙임)이고, ② `build_novel_system` 시그니처와 호출부가 어긋나 크래시, ③ 폴백 모델이 단종(404)된 3중 문제로 소설 LLM 변환이 사실상 깨져 있었습니다.

## 변경 파일
- `backend/app/api/v1/endpoints/novels.py` — 소설 변환을 placeholder → **실제 LLM 변환**(LLMRouter 연결)로 구현. 대화 없으면 400 처리.
- `backend/app/core/personas.py` — `build_novel_system(persona_id='', world_context='')`: persona 미지정/미등록 시 **작가 중립 프롬프트로 폴백**(ValueError 크래시 제거). 세션에 작가 persona 미저장인 현 구조 대응(P1).
- `backend/app/services/llm_router.py` — 호출부 인자 위치 교정(world_description → world_context), 폴백 모델 `gemini-1.5-flash`(단종 404) → `gemini-2.0-flash`(유효+별도 quota), 단가 갱신.

## 테스트
- [x] 로컬에서 직접 확인함 — **E2E 스모크 9/9 통과** (`python -m scripts.e2e_smoke`): 유저→세계관→캐릭터→세션→메시지→AI 스트리밍→채팅종료→**소설 LLM 변환**→조회
- [x] 소설이 raw 폴백이 아닌 **실제 3인칭 문체로 변환됨** 확인
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 작가별 문체 적용은 세션에 persona 저장이 없어 현재는 중립 폴백. 추후 persona 저장 시 전달만 추가하면 작가 문체 적용 가능.
- 소설 변환이 dev에서 깨진 상태라 **우선 머지 권장**.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 6개</summary>

- [`749a38f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/749a38f40f7e0bffb512220156f9da2dc95aa24d) refactor(prompts): 런타임 프롬프트 3종 personas.py로 통합 + 죽은 system_prompts 정리 + 설계 문서 추가 — woawoal, 2026-06-08 18:06
- [`4870e54`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4870e54ba12ff10c0a7597ecc225d66bee6dac2c) test(backend): E2E 스모크 스크립트 추가 (유저~소설변환 전 체인 인프로세스 검증) — woawoal, 2026-06-08 18:53
- [`0d526f0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0d526f0924ee46b923fdf597a434dce6c3697df7) feat(novels): 소설 변환 LLMRouter 실연결 (대화 로그 → 작가 문체 + 세계관 주입, 폴백 포함) — woawoal, 2026-06-08 19:38
- [`294b362`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/294b362fe368da212351b0381558ba68ccdfaa18) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 20:20
- [`ff7239e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ff7239ea4230f1a6922f81823c01db4058a9b9c2) fix(prompts): build_novel_system persona 미지정 시 폴백 + 호출부 인자 위치 교정 — woawoal, 2026-06-08 20:33
- [`d61ae80`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d61ae804d3602648f5e9071020e39354d0ddcc7d) fix(llm): 폴백 모델 gemini-1.5-flash(단종 404) → gemini-2.0-flash + 단가 갱신 — woawoal, 2026-06-08 20:48

</details>

---

<a id="pr-35"></a>
## #35 feat(pge): 소설 읽기 페이지(/read/:storyId) 구현

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-08 19:45 · 머지 2026-06-08 19:48  
변경 파일 6개 (+760 / −3) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/35) · 머지 커밋 [`82a714f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/82a714f13d9f35b18e2067b8185d3da44e966a84)

<details><summary>PR 설명</summary>

- /read/:storyId 라우트 추가 (read.jsx / read.css)
- 목차 자동 생성, 스크롤 진행률, 글자 크기 조절, txt 내보내기
- chatlist에서 completed 세션에 '읽기' 버튼 추가
- chatApi.js에 getNovel() 함수 추가

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`8757ebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8757ebf5e94d6654f21ba27c7ebe56e8f68665ed) feat(pge): 소설 읽기 페이지(/read/:storyId) 구현 — pge, 2026-06-08 19:44

</details>

---

<a id="pr-34"></a>
## #34 add prompts/word context, build_novel_system

**✅ 머지** · @wan03224 · `fix/prompts` → `dev` · 생성 2026-06-08 19:09 · 머지 2026-06-08 19:21  
변경 파일 2개 (+363 / −49) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/34) · 머지 커밋 [`4b144f7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4b144f75e512a748a577107d3bb41e6059c5d5b8)

<details><summary>PR 설명</summary>

## 작업 내용
프롬프트 3종(세계관 조언 / 대화 / 소설 초안)을 `personas.py` 한 곳으로 통합하고, 대화 입력 형식 규칙 및 작가별 문체 주입 로직을 구현했습니다.

## 변경 파일
- `backend/app/core/personas.py` — 프롬프트 3종 통합 및 전면 보강
  - `build_world_prompt(persona_id)` 신규 구현 — 주연/조연/엑스트라 구분 조언, 작가별 시각 반영
  - `get_author_prompt()` 보강 — `mode="character"` 추가, 성격 기반 동적 반응, 입력 형식 규칙(`"대사"` / `'속마음'` / `*서술*`) 적용
  - `build_novel_system(persona_id, world_context)` 신규 구현 — 작가별 문체 주입, 대사/속마음/서술 구분, 세계관 추가 제안 블록 포함
  - `_AUTHOR_PERSONALITY` 내부 딕셔너리 추가 — 성격/worldview_focus/novel_style 작가별 분리
  - 기존 `PERSONA_PROMPTS` / `get_author_prompt(mode="author")` 동작 유지 (chats.py, llm_router.py 호환)

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `build_novel_system()`에 `persona_id` 파라미터 추가함 — 작가별 문체 반영을 위해 필요 (설계 문서 원본엔 없었으나 팀 합의로 추가)
- `mode="character"` 호출 시 `character_personality`가 핵심 파라미터 — 없으면 캐릭터가 무개성하게 답하므로 프론트에서 반드시 세계관 등장인물 성격을 전달해야 함
- 입력 형식 3종(`"대사"` / `'속마음'` / `*서술*`)은 프론트 UI와 맞춰야 함 — 사용자가 이 형식으로 입력하도록 안내 필요
- `model/prompts/system_prompts.py`는 학습/실험 전용으로 런타임에서 import하지 않음 (과거 깨짐 이슈 재발 방지)
- 다음 PR 예고: 1-2 character 모드 E2E 테스트, LLM-as-Judge 평가 루프 연동

</details>

<details open><summary>커밋 1개</summary>

- [`3e7c6cc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3e7c6cc8d8e47ec6b082fcfdbf7c03a553c090b5) add prompts/word context, build_novel_system — wan03224, 2026-06-08 19:07

</details>

---

<a id="pr-33"></a>
## #33 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-08 19:00 · 머지 2026-06-08 19:01  
변경 파일 9개 (+266 / −41) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/33) · 머지 커밋 [`eb1c211`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/eb1c21120ea7528ed92a1beef73cb3fbb96cefff)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 2개</summary>

- [`749a38f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/749a38f40f7e0bffb512220156f9da2dc95aa24d) refactor(prompts): 런타임 프롬프트 3종 personas.py로 통합 + 죽은 system_prompts 정리 + 설계 문서 추가 — woawoal, 2026-06-08 18:06
- [`4870e54`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4870e54ba12ff10c0a7597ecc225d66bee6dac2c) test(backend): E2E 스모크 스크립트 추가 (유저~소설변환 전 체인 인프로세스 검증) — woawoal, 2026-06-08 18:53

</details>

---

<a id="pr-32"></a>
## #32 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-08 17:35 · 머지 2026-06-08 17:43  
변경 파일 12개 (+1166 / −159) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/32) · 머지 커밋 [`74a31b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/74a31b0db0b009d6e740367fcee00a90e17ec7ae)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
백엔드 DB 연결 안정화(끊긴 커넥션 자동 복원)와 서비스 시나리오·기능정의서 확정, 실행/운영 문서 정리를 dev에 반영합니다. 현재 브랜치는 dev(#26~#30)를 머지한 상태라 아래 diff는 jyj 고유 변경분만 표시됩니다.

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- `backend/app/database.py` — 커넥션 풀에 `pool_pre_ping`/`pool_recycle` 추가 → 유휴 중 끊긴 DB 연결 자동 복원
- `backend/docker-compose.yml` — PostgreSQL 호스트 포트 5433로 변경 (네이티브 PG와 충돌 회피)
- `backend/migrations/env.py` — Alembic이 `.env`의 DB URL을 사용하도록 수정
- `docs/기능정의서.md` / `.html` — 사용자 시나리오 확정 반영 (발표용 html 포함)
- `docs/사용자_시나리오.md` — 등장인물·나레이션 AI 자동구분, 메모 즉시주입, 사용자=주인공 입력 고정(MVP)
- `docs/문체모델_연동_설계.md` — 문체 모델 후처리 부착 지점·흐름·인터페이스 정의
- `backend/docs/setup.md` — conda 기준 실행 순서 + ngrok 고정 도메인 공유 가이드
- `backend/docs/server-ops.md` — DB 끊김 진단법 (실제 주원인: 컨테이너 종료)
- `docs/PROJECT_STATUS.md`, `docs/dev-logs/scrum.md`·`README.md` — 현황 최신화 + 스크럼 기록/작성 규칙

## 테스트
- [x] 로컬에서 직접 확인함 — `pool_pre_ping`으로 끊긴 커넥션 자동 복원 동작 확인 (나머지는 문서 변경이라 빌드 영향 없음)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->
- 이 브랜치는 dev(#26~#30)를 머지한 상태입니다. 모델 가중치(LFS) 제거는 별도 PR #31에서 진행 중이라 머지 순서와 무관합니다.
- `.claude/settings.json` 로컬 권한 설정이 일부 커밋에 섞여 있습니다 — dev에 불필요하면 제외 가능합니다.

</details>

<details><summary>커밋 23개</summary>

- [`a13067f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a13067ff5313619fd11d0c13f7eaf0a7f0306bb1) docs(dev-logs): 개발일지 최신순 작성 규칙 추가 — woawoal, 2026-06-08 10:22
- [`ee42599`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ee42599d40666db3dc6c41e10ac5c14e5c41d850) docs(setup): conda 기준 실행 순서 정리 및 ngrok 고정 도메인 팀 공유 가이드 추가 — woawoal, 2026-06-08 10:48
- [`63e761c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/63e761c19984378ef04b6410a1b912d8be453162) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 11:02
- [`a5dd1c8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a5dd1c85686db5393d8f2855e331688822b303ce) docs(setup): conda 기준 실행 순서 정리 및 ngrok 고정 도메인 팀 공유 가이드 추가 — woawoal, 2026-06-08 11:15
- [`77a020f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/77a020f4128ac7c1aca16f13e3d81a018217af55) docs(dev-logs): 강사님 스크럼 기록 추가 (6/1·6/2·6/4·6/5, 최신순) — woawoal, 2026-06-08 11:25
- [`89d5649`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/89d564966a2ae8b89886f6dd8b5e5991428558d1) docs: 프로젝트 현황 최신화 + 스크럼 기록/실행 가이드 정리 — woawoal, 2026-06-08 11:49
- [`fd58999`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/fd589991e8ab83943ef0f9d3ff97c3bf88fce81f) fix(db): 커넥션 풀 pool_pre_ping/recycle 추가로 끊긴 연결 자동 복원 + 서버 운영 문서 추가 — woawoal, 2026-06-08 12:32
- [`5456a63`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5456a63d47647be23715f5b2dd8accc41471d4bf) docs: 문체 모델 연동 설계 문서 추가 (후처리 부착 지점/흐름/인터페이스) — woawoal, 2026-06-08 13:29
- [`054c2ca`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/054c2ca7c21de243001117179e8159e2ee052ffa) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 13:29
- [`6709bb6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6709bb675c478635868d1cf21be088ccb8552d81) docs(dev-logs): 6/8 팀 결정 반영 (RAG 재정의·서비스 정의 확정, 추리극 오해 피드백 제외) — woawoal, 2026-06-08 13:55
- [`694fa1b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/694fa1b5a33f060b7882829df453abe12dee595f) docs(server-ops): DB 끊김 실제 주원인(컨테이너 종료) 진단법 보강 — woawoal, 2026-06-08 14:00
- [`a03eebf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a03eebf276517217a1f7f310f6f9e043d8fcaf3b) docs: 기능정의서 추가 (md + 발표용 html) — woawoal, 2026-06-08 14:03
- [`e320d36`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e320d360c2481fe71dbf96514dcc0afd11803d84) docs: 사용자 시나리오 확정 (등장인물/나레이션 AI 자동구분 + 메모 즉시주입) — woawoal, 2026-06-08 14:45
- [`c6bd931`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c6bd93198995c31dc73c8a574bb2f9737f096c6c) docs: 기능정의서 갱신 (시나리오 확정 반영 - AI 자동구분/메모 주입/RAG 재정의) — woawoal, 2026-06-08 14:49
- [`802cfa2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/802cfa2dbc39f3386c3e1b24d230f7e3c6033727) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-08 14:53
- [`e513905`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e5139051bfd67ee1783eb917b37a2f2eebf6c0ae) docs: 잔여 문서 시나리오/RAG 표현 통일 (PROJECT_STATUS·문체모델) — woawoal, 2026-06-08 15:08
- [`17ee590`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/17ee590c59e20377ec3d34e5ed74d3d6c4b91d82) docs: 사용자 입력 주인공 고정 명시 (MVP, 추후 확장 여지) — woawoal, 2026-06-08 15:14
- [`57169ed`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/57169edbf6ad876efbbce86c8d31e80d5b9a0685) docs: 기능정의서에 사용자=주인공 입력 고정 반영 (md·html) — woawoal, 2026-06-08 15:15
- [`31189f6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/31189f6adfa3fa16284eb5a43550409b8941c426) fix(db): 도커 PG 호스트 포트 5433로 변경 (네이티브 PostgreSQL 충돌 회피) + alembic이 .env URL 사용 — woawoal, 2026-06-08 15:32
- [`0ff365e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0ff365e401cb19362703d485a83ff85b97b9eec0) docs(dev-logs): 6/8 강사님 스크럼 기록 (태그 기반 세계관 / 진도 압박) — woawoal, 2026-06-08 16:07
- [`aa02c63`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aa02c6317d3e3486cfa8614cfd759e081bb7e4d5) docs: 확정 시나리오 반영 (세계관 폼/채팅 종료 버튼/메모 즉시주입) - 시나리오·기능정의서 — woawoal, 2026-06-08 16:44
- [`05c7ad2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/05c7ad2c859148e4bcf32c82e44b9afba5759e89) Merge origin/dev into feature/jyj (#26~#30 반영) — woawoal, 2026-06-08 17:32
- [`9f30df5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9f30df5c4b293aab51004594f167fdf7f742185d) chore: 개인 .claude/settings.json 변경분을 PR에서 제외 (dev 버전으로 복원) — woawoal, 2026-06-08 17:39

</details>

---

<a id="pr-31"></a>
## #31 chore(model): 샘플 파인튜닝 모델 가중치를 레포에서 제거

**✅ 머지** · @woawoal · `chore/remove-model-weights` → `dev` · 생성 2026-06-08 17:23 · 머지 2026-06-08 17:44  
변경 파일 13개 (+0 / −30234) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/31) · 머지 커밋 [`2491c8e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2491c8e9ba071db4f61978efdb6a49bd35c0c348)

<details><summary>PR 설명</summary>

## 작업 내용
#28에서 추가된 **파이프라인 검증용 샘플 모델**이 Git LFS로 약 **840MB**(safetensors 435MB + zip 404MB)를 차지해, **dev를 pull할 때마다 대용량 LFS 다운로드**가 발생합니다. PR #28 본문에도 `최종 목표(Qwen2.5-7B)와 단계가 다른 검증용 샘플`로 명시돼 있어, 모델 가중치는 레포가 아닌 **HF Hub 등 외부 저장소로 분리**하기로 하고 제거합니다.

## 변경 파일
**삭제 (모델 아티팩트)**
- `model/finetune/saved_model_sample/` 전체 (safetensors, tokenizer.json, training_args, pickle 등)
- `model/finetune/artifacts/saved_model_sample.zip`
- `.gitattributes` (위 경로 전용 LFS 룰만 존재했음 → 삭제)

**수정**
- `.gitignore` — #28이 추가한 예외 라인(`!model/finetune/saved_model_sample/`)을 되돌려 **모델 가중치 재추가 방지**

**유지**
- `model/finetune/style_finetune_design.md` (문체 파인튜닝 설계서)
- `docs/dev-logs/syd_devlog.md` (개발일지)
- `model/finetune/train.py`

## 참고 사항
- 이 PR은 **HEAD에서 파일을 제거**합니다. 머지 후 **새 clone은 가중치를 받지 않지만**, 과거 history에는 LFS 객체가 남습니다(재clone 시 HEAD 기준만 받으므로 실사용엔 충분). history까지 완전 제거는 별도 협의 필요.
- 샘플 모델은 @yudeukshin 님이 HF Hub에 올리고 devlog/설계서에 링크로 연결하는 방향 제안드립니다.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

</details>

<details open><summary>커밋 1개</summary>

- [`5528692`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5528692115a9a9aba77b4674c8c2f036124c4d78) chore(model): 샘플 파인튜닝 모델 가중치를 레포에서 제거 — woawoal, 2026-06-08 17:23

</details>

---

<a id="pr-30"></a>
## #30 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-08 17:09 · 머지 2026-06-08 17:11  
변경 파일 9개 (+416 / −76) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/30) · 머지 커밋 [`e0ca9d6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e0ca9d69a23fd67de175159b3afa7f45066f70da)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 3개</summary>

- [`1d6e04e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1d6e04e2b2051d306f1529249576b21761c29f86) feat(pge): CORS 수정, 작가 fallback, 채팅 UI 프로필 이미지 — pge, 2026-06-08 16:45
- [`91fa370`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/91fa370fae8cc14ff7f55b3e424409aea966b5b2) merge: origin/dev 최신화 반영 — pge, 2026-06-08 16:57
- [`513c1a1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/513c1a188520fbd3b87b8cb0be16abba769ccc10) merge: origin/dev 최신화 반영 (main.jsx 충돌 해결) — pge, 2026-06-08 17:08

</details>

---

<a id="pr-29"></a>
## #29 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-08 17:00 · 머지 2026-06-08 17:05  
변경 파일 11개 (+343 / −230) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/29) · 머지 커밋 [`70a5cc4`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/70a5cc41a6e19c59e15026a23592b10d2e03a0b4)

<details><summary>PR 설명</summary>

## 작업 내용
intro 페이지 추가

## 변경 파일
intro.css
intro.jsx
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 3개</summary>

- [`53fd3ff`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/53fd3ffcd757bbc59b061459e6484efbda6d55e4) feat: intro 페이지 추가 — Eichi2514, 2026-06-08 16:36
- [`45416e1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/45416e11e197eeb7a1ce76c0a65185338862feff) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 16:53
- [`c73330f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c73330fbd0a58559554327e8705bedd2f52db843) fix: main에 안쓰는 아이콘 삭제 — Eichi2514, 2026-06-08 16:59

</details>

---

<a id="pr-28"></a>
## #28 Feature/syd

**✅ 머지** · @yudeukshin · `feature/syd` → `dev` · 생성 2026-06-08 15:06 · 머지 2026-06-08 15:12  
변경 파일 15개 (+30907 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/28) · 머지 커밋 [`bd937fd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bd937fd54d983138bf2183dd032ba4d7b1b30578)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
AI 엔지니어(2) 담당으로 문체 파인튜닝 설계서 작성, Colab 샘플 학습(2k) 완료, 개발일지 정리를 feature/syd에 반영했습니다. 팀이 파이프라인을 검증하고 2차 스타일 변환 실험을 이어갈 수 있도록 설계·샘플 모델·문서를 공유하는 목적입니다.

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- `model/finetune/style_finetune_design.md` — Qwen2.5-7B 기반 문체 파인튜닝 설계 (베이스 모델, 데이터, QLoRA 전략)
- `model/finetune/saved_model_sample/` — Colab 샘플 학습 결과물 (kcbert 분류, 2,000샘플)
- `model/finetune/artifacts/saved_model_sample.zip` — 샘플 모델 zip 백업 (Git LFS)
- `docs/dev-logs/syd_devlog.md` — 6/5·6/8 작업 내용, 이슈, 남은 할 일 기록
- `.gitattributes`, `.gitignore` — 대용량 모델 파일 Git LFS 및 예외 경로 설정

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->
- 샘플 모델은 `beomi/kcbert-base` 문체 class 0/1 분류용이며, 최종 목표인 Qwen2.5-7B 페르소나 문체 변환과는 단계가 다릅니다 (파이프라인 검증용).
- 모델 파일은 Git LFS로 업로드했습니다. clone 후 `git lfs pull`이 필요합니다.
- 구매도서 말뭉치는 내부 실험용이며, 배포용 데이터는 Gutenberg·공유마당 등 공개 라이선스 데이터로 분리 예정입니다.
- 로컬 20만 샘플 전체 학습은 아직 진행 중이며, 이번 PR에는 포함되지 않았습니다.
- 다음 작업: 전체 학습 완료 → QLoRA 본격 실험 → `model/finetune/train.py` 연동 → LLM-as-Judge 1차 평가

</details>

<details open><summary>커밋 9개</summary>

- [`202c972`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/202c972d5882131a2d2841360202ac87d503036c) docs: 문체 파인튜닝 모델 설계서 추가 — yudeukshin, 2026-06-05 17:15
- [`62dff41`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/62dff412a459a7df943ff0348c89bad4075c75b6) docs: 2026-06-05 개발일지 추가 — yudeukshin, 2026-06-05 17:24
- [`e8baac6`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e8baac66db296f5cf532d1eac4182d81a9fb5148) docs: 2026-06-08 개발일지 추가 — yudeukshin, 2026-06-08 13:40
- [`7d8ad89`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7d8ad89dd118064a4c38331f976dbbd08db54f0e) model: Colab 샘플 학습 모델(saved_model_sample.zip) 추가 — yudeukshin, 2026-06-08 13:57
- [`4d7da7e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4d7da7e19f0085471a9542d9a9f7c3d43afbdb08) merge: origin/dev 최신 변경사항을 feature/syd에 반영 — yudeukshin, 2026-06-08 14:04
- [`3c0e628`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3c0e6281ed498a9993c727dc0ac5775f1bdea810) docs: syd_devlog 추가 및 날짜별 개발일지 통합 — yudeukshin, 2026-06-08 14:28
- [`f57228e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f57228ef882b09a3cc5b41f74e201a8006315865) model: saved_model_sample 폴더 추가 (Colab 샘플 학습 결과) — yudeukshin, 2026-06-08 14:40
- [`b398b67`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b398b6786f2b6534e3f80369b5ea9ac20a51eac1) merge: origin/dev 최신 변경사항을 feature/syd에 반영 — yudeukshin, 2026-06-08 14:55
- [`745a2ea`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/745a2eaf6da460d59f61d161890c2d602616d78b) docs: syd_devlog 최신 일자 순으로 정렬 — yudeukshin, 2026-06-08 14:58

</details>

---

<a id="pr-27"></a>
## #27 feat: add token usage tracking and ApiLog persistence

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-08 14:50 · 머지 2026-06-08 14:52  
변경 파일 7개 (+499 / −144) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/27) · 머지 커밋 [`7268b4f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7268b4fff5d31ea66d5cb40ca4a9f30c50cb7a3f)

<details><summary>PR 설명</summary>

## 작업 내용
Gemini LLM 호출 시 토큰 사용량(입력/출력 토큰, 추정 비용)을 `api_logs` 테이블에 저장하고 조회 API를 추가했습니다. 프로젝트 평가 기준 "응답 엔진 운영 효율(10점)" 대응 작업입니다.

## 변경 파일
- `services/llm_router.py` — 스트리밍 완료 후 `usage_metadata`에서 토큰 수집, `event: log` SSE 이벤트로 엔드포인트에 전달. `calc_cost()` 함수 추가 (Gemini 단가 기준 USD 계산)
- `endpoints/dialogues.py` — `event: log` 감지 후 `ApiLog` DB 저장. `StreamingResponse` 내부 세션 lifecycle 버그 수정 (`Depends(get_db)` → `AsyncSessionLocal()` 독립 세션)
- `endpoints/chats.py` — 동일한 세션 버그 수정, AI 응답 저장 시 `ApiLog` 함께 저장
- `endpoints/api_logs.py` — 신규. `GET /api-logs/`, `/summary?days=N`, `/total` 조회 API
- `schemas/api_log.py` — 신규. `ApiLogResponse`, `ApiLogSummary` 스키마
- `router.py` — `authors` 유지 + `api_logs` 라우터 추가 (충돌 해결 병합)

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `StreamingResponse` + `Depends(get_db)` 조합에서 `generate()` 내부의 `flush()`가 commit되지 않는 버그가 있었음. `generate()` 안에서는 `AsyncSessionLocal()`로 독립 세션을 생성해야 commit이 보장됨
- `event: log` SSE 이벤트는 클라이언트에 전달되지 않고 엔드포인트 레이어에서만 소비됨
- 토큰 단가: gemini-2.5-flash 기준 입력 $0.15/1M, 출력 $0.60/1M (2025년 기준)
- 현재 Google AI Studio 무료 티어 사용 중으로 실제 과금은 없으나, 토큰 비용 추적 구조를 갖춰 유료 전환 시에도 모니터링 가능
- `GET /api/v1/api-logs/total` — 전체 누적 비용 확인용 (발표 시 활용 가능)

</details>

<details open><summary>커밋 1개</summary>

- [`7f876ed`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7f876edb8e8ce53ac3e6dea781051a17d3f14d12) feat: add token usage tracking and ApiLog persistence — fake150907, 2026-06-08 14:42

</details>

---

<a id="pr-26"></a>
## #26 feat(pge): 채팅 세션 연동, 소설 자동저장, 소설목록 페이지 구현

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-08 13:21 · 머지 2026-06-08 13:24  
변경 파일 14개 (+581 / −35) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/26) · 머지 커밋 [`8a6a79d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8a6a79deef2e083c7069f113b9748bd3828463a7)

<details><summary>PR 설명</summary>

- sessions 테이블 기반 chatId 연결 구조 (world+user+protagonist 허브)
- chat 페이지: chatId→session→world_id 체인으로 세계관/캐릭터 DB 로드
- 소설 자동저장: 채팅 종료 시 complete→novel/generate 순서로 처리
- /chatlist 페이지 신규 추가 (세션 목록, 이어쓰기 버튼)
- chatApi.js / worldviewApi.js 상대경로 통일 (CORS 해결)
- config.py .env 절대경로 수정 (실행 위치 무관)
- 메모 패널 토글 버튼 소형화, AbortError 수정
- dev 브랜치 머지 후 충돌 해결 (작가 API 연동, worldview 스텝 UI)

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`db4edce`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/db4edced573a59e17ab3600c16162d1eebc66044) feat(pge): 채팅 세션 연동, 소설 자동저장, 소설목록 페이지 구현 — pge, 2026-06-08 13:20

</details>

---

<a id="pr-25"></a>
## #25 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-08 10:50 · 머지 2026-06-08 11:00  
변경 파일 32개 (+1098 / −391) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/25) · 머지 커밋 [`0972588`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/09725885223c2d09916053abd4bf004232a78e3a)

<details><summary>PR 설명</summary>

## 작업 내용
세계관 페이지 작가와 대화하는 형태로 백야작가 먼저 테스트 도입
작가 정보 백엔드에서 가져오는 구조로 변경

## 변경 파일
worldview 관련 파일들
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
시각적 효과가 많아서 캡쳐화면으로는 시연에 제한이 있어 실행해보시면 좋습니다

</details>

<details open><summary>커밋 5개</summary>

- [`2f39930`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2f39930c290e95dbbaa71b5e52faff4f52dd96e9) refactor: 작가정보 백엔드로 변경 — Eichi2514, 2026-06-05 19:06
- [`33b8f0b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/33b8f0be27002babececc769113ada091a1d2750) feat: 세계관 페이지 대화 형식으로 변경 — Eichi2514, 2026-06-06 13:53
- [`4e2963e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4e2963ee7ee6a033c571e4d09c45cd1561dd8dde) 백야 작가 세계관 페이지 선택한 작가랑 대화 형식으로 변경 — Eichi2514, 2026-06-08 09:54
- [`d95ae65`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d95ae65682a909d6bd381ffc425b6e20499461ee) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-08 10:25
- [`e759bae`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e759bae443036f7db80df1bf0337661215f1e6e6) authors.py 위치 변경 및 단일작가 엔드포인트 추가 — Eichi2514, 2026-06-08 10:48

</details>

---

<a id="pr-24"></a>
## #24 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-08 09:53 · 머지 2026-06-08 10:06  
변경 파일 4개 (+76 / −3) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/24) · 머지 커밋 [`2e926c3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2e926c3adc84545adc9d442eebd290042e334fd4)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 2개</summary>

- [`27caa50`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/27caa507874d1f6b899bccde1991504afb5685b6) docs(pge): 2026-06-05 개발일지 작성 — pge, 2026-06-05 17:53
- [`60d421f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/60d421f8f9f3016949e5ff4ae576ef43060279f0) feat(pge): 채팅 페이지에 DB 세계관/캐릭터 데이터 연동 — pge, 2026-06-08 09:53

</details>

---

<a id="pr-23"></a>
## #23 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-05 17:49 · 머지 2026-06-05 17:52  
변경 파일 8개 (+50 / −89) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/23) · 머지 커밋 [`218630f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/218630f53f6db450815e85457e67cc12523e9a56)

<details><summary>PR 설명</summary>

## 작업 내용
사용하지 않는 죽은 스텁 코드를 제거하고(코드 구조 정리), 2026-06-05 개발일지를 작성했습니다.

## 변경 파일
- **삭제** `backend/app/api/routes/` (chat·coaching·compare + `__init__`) — 초기 설계 잔재로, main.py에 등록되지 않아 어디서도 import되지 않는 미사용 라우터
- **삭제** `backend/app/schemas/chat.py·coaching.py·compare.py` — 위 죽은 스텁 전용 스키마 (다른 곳 참조 0건 확인)
- `docs/dev-logs/jyj_devlog.md` — 2026-06-05 개발일지 추가 (팀 PR 통합/DB 정리/Atlas·Upstash 연결/모델 설계 검토)

## 테스트
- [ ] 로컬에서 직접 확인함  ← 삭제 후 `app.main` import/서버 부팅 정상 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 삭제한 3개 라우터(`routes/chat·coaching·compare`)는 초기 `together`/`coaching`/`compare` 컨셉 스캐폴딩으로, 라이브 채팅이 `chats.py`로 통합되며 미사용 상태였습니다. import 참조가 전무함을 확인 후 제거했습니다.
- 라이브 동작부(`chats.py`, `llm_router` 등)는 건드리지 않았습니다.
- #5(저장소/구조 경계 정리)의 코드 청소 일환입니다.

</details>

<details open><summary>커밋 3개</summary>

- [`2d50797`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2d50797a31e13f996688b5529c3bf760bbc6c5a3) docs: 2026-06-05 개발일지 작성 (팀 PR 통합/DB 정리/Atlas·Upstash 연결/모델 설계 검토) — woawoal, 2026-06-05 17:15
- [`e960991`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e960991417f7415e92ef904ef866378bdc622aa2) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-05 17:28
- [`9fac348`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/9fac348a7a50cfee5c99db97a793edbc9eeac42b) chore: 미사용 죽은 스텁 제거 (routes/chat·coaching·compare + 관련 schemas) — woawoal, 2026-06-05 17:42

</details>

---

<a id="pr-22"></a>
## #22 Feature/pge

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-05 17:35 · 머지 2026-06-05 17:42  
변경 파일 5개 (+4 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/22) · 머지 커밋 [`f84e08e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f84e08e14716a092c76c1b939ee4b94f83889e2e)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 2개</summary>

- [`bbaa391`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bbaa391e58939246e5e2d1893623c4799eafc107) fix(pge): CORS 전체 허용 및 채팅 API 프록시 경로 적용 — pge, 2026-06-05 17:25
- [`e51b960`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e51b9604c12815a42eac3d098d8bd87d976c904c) refactor(pge): chats.py v1 엔드포인트로 이동 및 API 경로 통일 — pge, 2026-06-05 17:33

</details>

---

<a id="pr-21"></a>
## #21 refactor: remove MongoDB, migrate all endpoints to PostgreSQL

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-05 17:08 · 머지 2026-06-05 17:21  
변경 파일 19개 (+361 / −314) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/21) · 머지 커밋 [`492805b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/492805bfdd62dc643576c000a21ed2bbd9897e50)

<details><summary>PR 설명</summary>

## 작업 내용
MongoDB 제거 후 PostgreSQL 단일 DB 구조로 전환.
worlds, characters 엔드포인트도 MongoDB → SQLAlchemy로 재작성.

## 변경 파일
- `app/api/v1/endpoints/worlds.py` — MongoDB Motor 쿼리 → SQLAlchemy 전환
- `app/api/v1/endpoints/characters.py` — MongoDB Motor 쿼리 → SQLAlchemy 전환
- `app/api/v1/endpoints/dialogues.py` — MongoDB Motor 쿼리 → SQLAlchemy 전환
- `app/api/v1/endpoints/novels.py` — MongoDB 대화 조회 → SQLAlchemy 전환
- `app/api/chats.py` — MongoDB 의존성 제거, PostgreSQL 저장 연동
- `app/models/dialogue.py` — Pydantic DocumentModel → SQLAlchemy ORM 복원
- `app/models/session.py` — dialogues relationship 복원
- `app/models/__init__.py` — Dialogue import 복원
- `app/schemas/dialogue.py` — str → UUID 타입 복원
- `app/services/llm_router.py` — motor, rag_service import 제거
- `app/services/rag_service.py` — 삭제 (MongoDB 임베딩 서비스 제거)
- `app/main.py` — motor import 제거
- `app/database.py` — MongoDB 연결 코드 제거
- `docker-compose.yml` — MongoDB 볼륨 제거
- `requirements.txt` — motor, sentence-transformers 제거
- `migrations/versions/81fac960a2a7_add_dialogues_table.py` — dialogues 테이블 PostgreSQL migration 추가

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- MongoDB 코드 전체 제거, PostgreSQL 단일 DB로 일원화
- RAG 벡터 임베딩 기능 제거 (sentence-transformers 불필요 판단)
- chats.py는 Redis(실시간 캐시) + PostgreSQL(영구 저장) 구조 유지
- alembic upgrade head 실행 필요 (dialogues 테이블 신규 추가)

</details>

<details open><summary>커밋 2개</summary>

- [`e004c4f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e004c4fc7dd576a94d79d0a89802dfd171b5a7f5) refactor: remove MongoDB, migrate all endpoints to PostgreSQL — fake150907, 2026-06-05 17:07
- [`397e910`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/397e91085242346a731bdacf888d36b6021301ee) ygy_devlog.md 작성 — fake150907, 2026-06-05 17:12

</details>

---

<a id="pr-20"></a>
## #20 README.md 최신화

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-05 16:50 · 머지 2026-06-05 16:59  
변경 파일 2개 (+37 / −18) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/20) · 머지 커밋 [`bfda5df`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bfda5dfc87dfbfb1e32b91feda7763e95a5af4b5)

<details><summary>PR 설명</summary>

## 작업 내용
- README.md 최신화

## 변경 파일
- README.md

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
아직 진행되지 않은 사항은 미완성

</details>

<details open><summary>커밋 1개</summary>

- [`0114f8b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/0114f8b5cc555966deddc4fd8a29a5bc5c8081c7) README.md 최신화 — Eichi2514, 2026-06-05 16:48

</details>

---

<a id="pr-19"></a>
## #19 feat: resolve merge conflict - combine Redis cache + MongoDB persistence in chats.py

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-05 15:09 · 머지 2026-06-05 16:05  
변경 파일 3개 (+147 / −10) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/19) · 머지 커밋 [`7fdcbea`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7fdcbea489630802680112c3c29d41d7089e53b5)

<details><summary>PR 설명</summary>

## 작업 내용
팀장님 chats.py(Redis 캐시 구조)에 MongoDB 영구 저장 + 임베딩 기능 연결.
병합 충돌 해결 후 두 구조를 합침.

## 변경 파일
- `app/api/chats.py` — Redis 캐시 + MongoDB 영구 저장 병합 (충돌 해결)
  - send_message: Redis 히스토리 + MongoDB 임베딩 저장 동시 처리
  - stream_response: Redis context로 프롬프트 빌드 + AI 응답 MongoDB 저장
- `migrations/versions/ebf18b184d2e_update_models.py` — 모델 수정사항 반영 마이그레이션
  - characters: user_id 추가, system_prompt→prompt, background/appearance 제거
  - users: email, hashed_password nullable
  - worlds: rules nullable

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- dev에서 Redis 캐시 구조가 추가되어 있었음, 충돌 해결하며 두 구조 통합
- alembic upgrade head 실행 필요

</details>

<details open><summary>커밋 1개</summary>

- [`6e24063`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6e240634263c8eeb8fb1f5420aab2a0e58a24c1b) feat: resolve merge conflict - combine Redis cache + MongoDB persistence in chats.py — fake150907, 2026-06-05 15:02

</details>

---

<a id="pr-18"></a>
## #18 llm_router,llm_judge,coaching,personas,dialogues

**✅ 머지** · @wan03224 · `fix/llm-prompts` → `dev` · 생성 2026-06-05 14:51 · 머지 2026-06-05 15:08  
변경 파일 5개 (+564 / −85) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/18) · 머지 커밋 [`3d02a47`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/3d02a477ba2773be274c901c81320fddc6535770)

<details><summary>PR 설명</summary>

## 작업 내용
AI 파트 핵심 모듈 구현 — LLM 실제 호출 연결 및 페르소나 프롬프트 고도화

## 변경 파일
- `backend/app/services/llm_router.py` — Gemini 2.5 Flash 실제 호출 구현. 협업 모드(SSE 스트리밍), 코칭 모드, 장르 비교 모드(4인 병렬), 대화
→소설 변환 메서드 완성. PRIMARY 
→ FALLBACK(gemini-1.5-flash) 자동 전환 및 Redis 캐시 연동.
- `backend/app/core/personas.py` — 시스템 프롬프트를 WORLD RULE + CHARACTER RULE + GUARD RAIL + FEW-SHOT 구조로 고도화. 기존 단순 설명 
→ 장르 법칙·말투·이탈 방지 로직 포함.
- `backend/app/api/v1/endpoints/dialogues.py` — LLMRouter 실제 연결. 사용자 발화 저장 → RAG 검색 → Gemini 스트리밍 
→ AI 응답 MongoDB 저장까지 end-to-end 파이프라인 완성.
- `backend/app/schemas/coaching.py` — 페르소나 ID 오타 수정.
- `model/evaluation/llm_judge.py` — LLM-as-Judge 평가 파이프라인 구현. 단일/배치 평가, JSON 파싱 방어, score 범위 검증(1~5), few-shot 채점 예시 포함.

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `llm_router.py`의 `CacheService.get/set` 시그니처가 현재 `cache.py` 구현과 맞는지 확인 필요 (namespace 인자 방식)
- `llm_judge.py`는 `backend/` 외부(`model/`)에 위치해 `app.core.config` import를 위해 CLI 실행 시 sys.path 수동 설정 필요 — 추후 패키지 구조 정리 예정

</details>

<details open><summary>커밋 1개</summary>

- [`41d3e49`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/41d3e49fac2b02a8df24ce72a7287703b98ced24) llm_router,llm_judge,coaching,personas,dialogues — wan03224, 2026-06-05 14:48

</details>

---

<a id="pr-17"></a>
## #17 feat(pge): worldviewApi.js 추가 - 세계관/캐릭터 저장 API

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-05 14:43 · 머지 2026-06-05 14:44  
변경 파일 1개 (+46 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/17) · 머지 커밋 [`a2e5997`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a2e5997992ec2226dd1edd6fed575e40689acd55)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`dbbde50`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dbbde5004abf82ec4f62bbd4f8dc6c994d29aef3) feat(pge): worldviewApi.js 추가 - 세계관/캐릭터 저장 API — pge, 2026-06-05 14:43

</details>

---

<a id="pr-16"></a>
## #16 feat(pge): worlds/characters MongoDB 연동으로 변경

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-05 14:35 · 머지 2026-06-05 14:42  
변경 파일 7개 (+182 / −146) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/16) · 머지 커밋 [`4cd53b0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/4cd53b0ec131858b8ca9b0ef8ba578963daea2dd)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 1개</summary>

- [`dcd8e6a`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/dcd8e6aa8757ea8f5a6d5843da261123ac2c627a) feat(pge): worlds/characters MongoDB 연동으로 변경 — pge, 2026-06-05 14:34

</details>

---

<a id="pr-15"></a>
## #15 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-05 14:11 · 머지 2026-06-05 14:12  
변경 파일 4개 (+418 / −24) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/15) · 머지 커밋 [`96c1f8d`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/96c1f8d06fb04c76ae8236b89b11f2c067693224)

<details><summary>PR 설명</summary>

## 작업 내용
Redis 기반 프롬프트 컨텍스트 관리를 구현해 채팅 시 최근 대화·상태·등장인물·요약을 Redis에 저장하고 프롬프트로 조립하도록 했습니다. 더불어 프로젝트 전체 현황 문서를 추가해 완료/진행중/로드맵을 한눈에 정리했습니다.

## 변경 파일
- **`backend/app/api/chats.py`** — Redis 프롬프트 컨텍스트 관리 구현
  - 세션별 Redis 키 규칙(history/state/characters/summary/turn) 정의
  - `get_context` / `init_context_if_empty` / `append_history`(최근 20개 유지) 헬퍼 추가
  - `build_prompt`: 세계관·등장인물·사건요약·현재상태·최근대화를 조립해 Gemini에 전달
  - 5턴마다 `sync_to_db` 동기화 훅 추가 (DB 연동은 가연님 파트, 현재 stub)
- **`docs/PROJECT_STATUS.md`** (신규) — 서비스 전체 현황(완료/진행중/로드맵/이슈) 정리
- **`docs/dev-logs/jyj_devlog.md`** — 2026-06-04 개발일지 및 전체 로드맵 추가, 최신순 정렬

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- `sync_to_db`는 아직 stub입니다 — 5턴마다 Redis→DB 동기화 실구현은 가연님 DB 연동 후 다음 PR에서 진행 예정입니다.
- 현재 채팅 흐름은 **Redis + Gemini**만 사용하며, RAG(MongoDB)·관계형 DB(Postgres) 라인과는 아직 통합되지 않았습니다.
- `.claude/settings.json` 변경은 로컬 Claude Code 권한 설정이라 리뷰 대상이 아닙니다.

</details>

<details open><summary>커밋 7개</summary>

- [`7759c92`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/7759c92f39d8cef29c49b9e7918d7ca9bccf1c88) docs: 개발일지 최신순 정렬 및 2026-06-04 일지 작성 — woawoal, 2026-06-04 17:08
- [`5dd33fc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5dd33fcd5808edb32438974fc6d37ea2c5b08731) docs: 개발일지 내일 할 일 및 전체 로드맵 추가 — woawoal, 2026-06-04 17:10
- [`d32b869`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/d32b8690a163d70a985d4aa432b0217efb55b5d2) docs: 로드맵 우선순위 수정 (전체 흐름 동작 확인 우선) — woawoal, 2026-06-04 17:11
- [`a3aa1a2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a3aa1a29fd5a586f1f1d421f6b5baf9df8fa7f6d) feat: Redis 기반 프롬프트 컨텍스트 관리 구현 (상태/등장인물/요약/대화) — woawoal, 2026-06-04 17:21
- [`1f30441`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1f3044147d7b6258dc1b668eb6d7ab9fcc7bb76a) docs: 프로젝트 전체 현황 문서 추가 (완료/진행중/로드맵/내일 할 일) — woawoal, 2026-06-04 17:33
- [`98df907`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/98df90730805ef0c47374d904a6b6db96550aea5) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-05 11:09
- [`b75973c`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/b75973c76b38c81db715215cf072ae3d501ac29d) Merge remote-tracking branch 'origin/dev' into feature/jyj — woawoal, 2026-06-05 11:29

</details>

---

<a id="pr-14"></a>
## #14 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-05 11:03 · 머지 2026-06-05 11:11  
변경 파일 6개 (+66 / −7) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/14) · 머지 커밋 [`08990d3`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/08990d31a040e702184d356a7e335e49598455f2)

<details><summary>PR 설명</summary>

## 작업 내용
나머지 작가 3인 자기소개 영상 추가

## 변경 파일
- main 관련 파일

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 2개</summary>

- [`cfdbcf2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cfdbcf2ef9a5c445ea11cc3cd8fea424f59702f2) feat : 나머지 작가 3인 자기소개 기능 추가 — Eichi2514, 2026-06-05 10:45
- [`2462c98`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2462c982bdf54aafaab7aa5f32bda199c975eed3) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-05 10:46

</details>

---

<a id="pr-13"></a>
## #13 feat(pge): 채팅 UI 구현 및 dev 최신 동기화

**✅ 머지** · @pge1223 · `feature/pge` → `dev` · 생성 2026-06-04 17:52 · 머지 2026-06-04 17:58  
변경 파일 9개 (+522 / −5) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/13) · 머지 커밋 [`a4e0365`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a4e036595e0f75b3f24f29957f6844aff1978416)

<details><summary>PR 설명</summary>

- 채팅 페이지 추가 (pages/chat/ui.jsx, ui.css)
  - SSE 스트리밍 수신 및 실시간 말풍선 렌더링
  - 작가 메모 사이드 패널 슬라이드 토글
  - 대사 자동 줄바꿈 포맷팅 (formatText)
- 쓰기 페이지 골격 추가 (pages/write/)
- API 클라이언트 추가 (lib/chatApi.js)
  - sendMessage / connectChatStream 분리
- Vite 프록시 설정 (CORS 우회, ngrok 헤더 처리)
- gitignore에 frontend/pge_doc/ 추가
- dev 브랜치 최신 동기화 (backend 전체, worldview, assets)
- pge 개발일지 추가 (docs/dev-logs/pge_devlog.md)

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 2개</summary>

- [`c02a607`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c02a6070a10062d619e090d542d8a83ee0e25651) feat(pge): 채팅 UI 구현 및 dev 최신 동기화 — pge, 2026-06-04 17:51
- [`14994d7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/14994d7e0fc38df808c6f5a41094e7b67712e6ba) Merge branch 'dev' into feature/pge — woawoal, 2026-06-04 17:57

</details>

---

<a id="pr-12"></a>
## #12 ygy_devlog

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-04 17:31 · 머지 2026-06-04 17:44  
변경 파일 1개 (+122 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/12) · 머지 커밋 [`5b280bf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5b280bfd69ea8c102b3884b9ec970ccc46505a10)

<details><summary>PR 설명</summary>

윤가연이 지금까지 한 작업 로그..!

</details>

<details open><summary>커밋 2개</summary>

- [`ea1058e`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ea1058e68c34c0440981411c21a594d3b3479da0) ygy_devlog — fake150907, 2026-06-04 17:30
- [`6d3828f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6d3828f863ca315e1dd4543618c0b69c6fd59606) ygy_devlog.md 내용 작성 — fake150907, 2026-06-04 17:42

</details>

---

<a id="pr-11"></a>
## #11 Feature/ygh

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-04 17:19 · 머지 2026-06-04 17:25  
변경 파일 13개 (+799 / −29) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/11) · 머지 커밋 [`2dd22ec`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2dd22ecf87fe0cbe86ede624f75130fa7d3ed1f7)

<details><summary>PR 설명</summary>

## 작업 내용
- 세계관 페이지 초안 작성
- 백야 작가 마우스 올리면 영상 재생되게 수정

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- forntend의
- main이랑 worldview 관련 파일들

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 3개</summary>

- [`44ed930`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/44ed9301434d8afc47a5151e990c75d5b3dfea0f) feat: 세계관 페이지 초안 추가, 메인페이지랑 연결 — Eichi2514, 2026-06-04 11:20
- [`5eb7951`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5eb7951c572ca3f7428d11604f5968e1361f5ed4) 세계관 페이지 수정 및 메인페이지 동영상 적용 — Eichi2514, 2026-06-04 17:12
- [`1cee0c2`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1cee0c26433629d4750b34df861957a67d4d7d7c) Merge branch 'dev' into feature/ygh — Eichi2514, 2026-06-04 17:16

</details>

---

<a id="pr-10"></a>
## #10 Feature/ygy

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-04 15:10 · 머지 2026-06-04 15:13  
변경 파일 6개 (+16 / −22) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/10) · 머지 커밋 [`e59fe41`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/e59fe412426cca90d80691ab7e546b0afb983559)

<details><summary>PR 설명</summary>

## 작업 내용
최신화..!
## 변경 파일


## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항

</details>

<details open><summary>커밋 2개</summary>

- [`ec1351f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ec1351f4493802dbe0c6fe6c69c6a63b27afbe5c) feat: 캐릭터/유저/월드 모델 수정 및 스키마 반영 — fake150907, 2026-06-04 14:50
- [`8d9f8de`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/8d9f8de3044857ff86562a90fed6136dad8e946a) Merge remote-tracking branch 'origin/dev' into feature/ygy — fake150907, 2026-06-04 15:01

</details>

---

<a id="pr-9"></a>
## #9 feat: 캐릭터/유저/월드 모델 수정 및 스키마 반영

**❌ 닫힘** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-04 14:56 · 닫힘 2026-06-04 14:56  
변경 파일 6개 (+16 / −22) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/9)

<details><summary>PR 설명</summary>

## 작업 내용
캐릭터/유저/월드 모델 수정 및 스키마 반영

## 변경 파일
- `backend/app/models/character.py` : background·appearance 제거, system_prompt → prompt 통합, user_id(랜덤 식별자) 추가, dialogues relationship 제거
- `backend/app/models/user.py` : email, hashed_password nullable 처리
- `backend/app/models/world.py` : rules nullable 처리
- `backend/app/schemas/character.py` : 모델 변경사항 반영 (prompt, user_id 추가, background·appearance 제거)
- `backend/app/schemas/user.py` : email, password optional 처리
- `backend/app/schemas/world.py` : rules optional 처리

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- 로그인 없이 기기별 랜덤 ID로 사용자 구분하는 방식으로 변경 (추후 정식 로그인 구현 예정)
- 로그인 없이 기기별 랜덤 ID로 캐릭터 소유자 구분 (users 테이블과 연결 없음)

</details>

<details open><summary>커밋 1개</summary>

- [`ec1351f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ec1351f4493802dbe0c6fe6c69c6a63b27afbe5c) feat: 캐릭터/유저/월드 모델 수정 및 스키마 반영 — fake150907, 2026-06-04 14:50

</details>

---

<a id="pr-8"></a>
## #8 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-04 14:45 · 머지 2026-06-04 14:58  
변경 파일 4개 (+59 / −24) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/8) · 머지 커밋 [`aa3d046`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/aa3d046b84e6ad0b8434c4239d9a7130fe9140e9)

<details><summary>PR 설명</summary>

## 작업 내용
프론트엔드 Chat API 스펙에 맞춰 채팅 엔드포인트를 구현하고, Gemini 2.5 Flash API를 연결해 실제 AI 응답이 동작하도록 함

## 변경 파일
- `backend/app/api/chats.py` (신규)
  - POST /api/chats/{chatId}/messages — 사용자 메시지 수신
  - GET /api/chats/{chatId}/stream — SSE 스트리밍 (event: token / done)
  - Gemini 2.5 Flash 연결, 페르소나 프롬프트 적용
- `backend/app/core/config.py` (수정)
  - GEMINI_API_KEY 환경변수 추가
- `backend/requirements.txt` (수정)
  - google-generativeai 패키지 추가
- `backend/.env.example` (수정)
  - 실제 값 제거, 변수명만 표기

## 테스트
- [x] 로컬에서 직접 확인함 (프론트엔드 연결 후 응답 확인)
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- Gemini API 키는 .env에 저장 (gitignore 처리됨)
- DB 미연결 상태 — 메시지 저장은 가연님 파트 연동 후 구현 예정
- 세계관/모드 파라미터(world_context, mode) 추가했으나 프론트 연동은 다음 PR 예고

</details>

<details open><summary>커밋 3개</summary>

- [`be3267f`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/be3267f678a7616678285ddd7bda567dd6e6549d) chore: .env.example 실제 값 제거 — woawoal, 2026-06-04 13:36
- [`22b1784`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/22b178444ed67d2f8bd3915cb31ba10a6ab3792c) feat: Gemini API 연결 및 페르소나 프롬프트 적용 — woawoal, 2026-06-04 13:55
- [`bb801c7`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/bb801c7bdb649729dbf955e01d3079ca588e41b1) feat: Gemini 2.5 Flash API 연결 및 페르소나 프롬프트 적용 — woawoal, 2026-06-04 14:44

</details>

---

<a id="pr-7"></a>
## #7 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-04 10:58 · 머지 2026-06-04 11:21  
변경 파일 5개 (+163 / −64) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/7) · 머지 커밋 [`f124816`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f1248169eb43856f6bba219907bced17f518a372)

<details><summary>PR 설명</summary>

## 작업 내용
프론트엔드 Chat API 스펙에 맞춰 채팅 엔드포인트를 추가하고,
페르소나 파일을 PERSO API 프롬프트 템플릿 구조로 전환함

## 변경 파일
- `backend/app/api/chats.py` (신규)
  - POST /api/chats/{chatId}/messages — 사용자 메시지 수신
  - GET /api/chats/{chatId}/stream — SSE 스트리밍 (event: token / done)
- `backend/app/core/personas.py` (수정)
  - 하드코딩된 Persona 데이터클래스 → PERSO API 시스템 프롬프트 템플릿으로 전환
  - 작가모드 / 등장인물모드 프롬프트 분기 함수 추가
- `backend/docs/todo.md` (신규)
  - 서버 파트 남은 작업 목록 정리

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
- Chat API는 현재 더미 응답 반환 (LLM 미연결)
- DB 연결 후 메시지 저장 로직은 가연님 파트와 연동 예정
- PR #6 머지로 main.py MongoDB 버전 충돌 있음 — 별도 정리 필요

</details>

<details open><summary>커밋 4개</summary>

- [`a9c9026`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/a9c9026190136fb01fda90d5788422fc3d974743) refactor: personas.py를 PERSO API 프롬프트 템플릿으로 전환 — woawoal, 2026-06-04 10:28
- [`f62d880`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f62d8807e09920c38c694bda0233765b6c89c482) docs: 백엔드 서버 파트 TODO 문서 추가 — woawoal, 2026-06-04 10:43
- [`24f2d64`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/24f2d64ecd0c0a79849e23d00ac4d7d42c769310) feat: 프론트엔드 스펙 기반 Chat API 추가 (POST message / GET SSE stream) — woawoal, 2026-06-04 10:45
- [`af148bd`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/af148bd118b0ffcaffe2e85e2b88bdabf907d7b4) Merge branch 'dev' into feature/jyj — woawoal, 2026-06-04 11:11

</details>

---

<a id="pr-6"></a>
## #6 feat: DB 이중 구조 적용 및 RAG 서비스 구현

**✅ 머지** · @fake150907 · `feature/ygy` → `dev` · 생성 2026-06-04 10:35 · 머지 2026-06-04 10:40  
변경 파일 15개 (+309 / −73) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/6) · 머지 커밋 [`336e8bf`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/336e8bfe5893419800773f8017664babf321c808)

<details><summary>PR 설명</summary>

## 작업 내용
DB 이중구조 설계 및 RAG 도입

## 변경 파일
- `backend/docker-compose.yml` : MongoDB 서비스 및 볼륨 추가
- `backend/requirements.txt` : motor, sentence-transformers 패키지 추가
- `backend/app/core/config.py` : MONGODB_URL, MONGODB_DB_NAME 환경변수 추가
- `backend/app/database.py` : Motor 클라이언트 및 get_mongo_db() 의존성 추가
- `backend/app/main.py` : FastAPI lifespan으로 MongoDB 연결/종료 관리
- `backend/app/.env.example` : MongoDB 환경변수 예시 추가
- `backend/app/models/dialogue.py` : SQLAlchemy ORM → Pydantic DocumentModel로 교체, embedding 필드 추가
- `backend/app/models/session.py` : dialogues relationship 제거 (Dialogue가 MongoDB로 이전됨)
- `backend/app/models/__init__.py` : Dialogue import 제거
- `backend/app/schemas/dialogue.py` : ID 타입 UUID → str 변경 (MongoDB 호환), from_attributes 제거
- `backend/app/api/v1/endpoints/dialogues.py` : SQLAlchemy 쿼리 → Motor 쿼리로 전환, 임베딩 자동 저장
- `backend/app/api/v1/endpoints/novels.py` : 대화 로그 조회를 PostgreSQL → MongoDB로 변경
- `backend/app/services/rag_service.py` : 신규 - 임베딩 저장 및 코사인 유사도 기반 RAG 검색
- `backend/app/services/llm_router.py` : PromptBuilder 추가, RAG 컨텍스트 프롬프트 주입 구조 추가
- `backend/migrations/versions/f74e0002f300_init.py` : 최초 Alembic migration (dialogues 테이블 제외)

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
**로컬 실행 시 필요한 추가 작업**
- `pip install -r requirements.txt` 재실행 필요 (motor, sentence-transformers 신규 추가)
- `.env.example` → `.env` 복사 후 MongoDB URL 확인
- `docker compose up -d` 로 MongoDB 컨테이너 실행 필요
- `alembic upgrade head` 로 PostgreSQL 테이블 생성 필요

**미완성 부분**
- RAG 벡터 검색은 MongoDB Atlas 없이 Python 코사인 유사도로 구현 (MVP용, 추후 고도화 예정)
- DB 초기 시드 데이터 미작성 (페르소나 4개 기본 캐릭터 추후 추가 예정)

**다음 PR 예고**
- 시드 데이터 스크립트 작성

</details>

<details open><summary>커밋 1개</summary>

- [`1814dee`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/1814deedf62f4185452c851106eaa2501e79c7dd) feat: DB 이중 구조 적용 및 RAG 서비스 구현 — fake150907, 2026-06-04 05:02

</details>

---

<a id="pr-5"></a>
## #5 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-02 13:40 · 머지 2026-06-02 14:30  
변경 파일 9개 (+1130 / −26) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/5) · 머지 커밋 [`f7a1532`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/f7a1532ae92dfcab8ad4555586de659a6bfc4933)

<details><summary>PR 설명</summary>

backend/
├── README.md                  ← 전체 흐름, 빠른 시작
└── docs/
    ├── architecture.md        ← 레이어 구조, 요청 처리 흐름, AI 연동 계획
    ├── models.md              ← DB 테이블 명세, ERD, 관계 정리
    ├── api.md                 ← 엔드포인트별 요청/응답 예시
    ├── setup.md               ← Docker 사용법, Alembic, 자주 겪는 문제
    └── coding-rules.md        ← 작성 패턴, 스키마 규칙, 브랜치 전략

</details>

<details open><summary>커밋 4개</summary>

- [`ccdb7c8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/ccdb7c8ad2f75d9c87e45d38e076435cb69a29de) docs: 백엔드 README 및 상세 문서 작성 (아키텍처/모델/API/설정/코딩규칙) — woawoal, 2026-06-02 13:38
- [`cf47bab`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/cf47babad29b65d6041012f1303782d0bc31dedb) Merge branch 'dev' into feature/jyj — woawoal, 2026-06-02 13:39
- [`633ea71`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/633ea71c1b12255afd6639909399bfa47b72cd7d) fix: docs 커밋에서 실수로 삭제된 백엔드 핵심 파일 4개 복원 — woawoal, 2026-06-02 14:19
- [`6c5b7cc`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6c5b7ccd4dd8d02f01092fbea6c5fbbe5b89c86f) fix: 프론트엔드 기준으로 페르소나 이름·ID·장르 동기화 — woawoal, 2026-06-02 14:22

</details>

---

<a id="pr-4"></a>
## #4 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-02 13:20 · 머지 2026-06-02 13:24  
변경 파일 37개 (+1021 / −63) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/4) · 머지 커밋 [`50f368b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/50f368bc5bc52119a018b52f909fa25f5bb9c217)

<details><summary>PR 설명</summary>

## 개요
NodeVelture 백엔드를 기존 프로토타입 구조에서 서비스 기획에 맞게 전면 재구성합니다.

## 주요 변경사항

### 인프라
- `docker-compose.yml` 추가: PostgreSQL 15 + Redis 7 컨테이너 구성
- `alembic.ini` + `migrations/` 추가: 비동기 Alembic 마이그레이션 설정
- `requirements.txt` 정리: asyncpg, alembic, passlib 추가 / torch·transformers 제거

### DB 모델 (SQLAlchemy 2.0 async, 7종)
| 모델 | 설명 |
|------|------|
| `User` | 회원 정보 |
| `World` | 사용자가 설계한 세계관 |
| `Character` | 세계관 내 등장인물 (주인공/조연/빌런/나레이터) |
| `Session` | 창작 세션 (active → completed) |
| `Dialogue` | 세션 내 대화 로그 (user / character) |
| `Novel` | 대화 → 소설 초안 변환 결과 |
| `ApiLog` | AI API 호출 로그 (토큰·비용 추적) |

### API v1 엔드포인트
| 경로 | 설명 |
|------|------|
| `POST /api/v1/users/register` | 회원가입 |
| `GET/POST/PUT/DELETE /api/v1/worlds` | 세계관 CRUD |
| `GET/POST/PUT/DELETE /api/v1/worlds/{id}/characters` | 캐릭터 CRUD |
| `POST /api/v1/sessions` | 세션 시작 |
| `PATCH /api/v1/sessions/{id}/complete` | 세션 완료 |
| `GET /api/v1/sessions/{id}/dialogues` | 대화 로그 조회 |
| `POST /api/v1/sessions/{id}/dialogues/stream` | AI 응답 SSE 스트리밍 |
| `POST /api/v1/sessions/{id}/novel/generate` | 소설 초안 생성 |

### 서비스 레이어
- `cache.py`: 인메모리 dict → Redis 비동기 TTL 캐시로 교체
- `llm_router.py`: 페르소나 하드코딩 → Character 모델 기반 스텁으로 재작성 (LLM 연결 예정)

## 미완성 항목 (TODO)
- [ ] LLM API 실제 연결 (`dialogues/stream`, `novel/generate`)
- [ ] JWT 기반 인증/인가
- [ ] `alembic revision --autogenerate` 첫 마이그레이션 파일 생성

## 테스트 방법
```bash
docker-compose up -d
pip install -r requirements.txt
alembic revision --autogenerate -m "init" && alembic upgrade head
uvicorn app.main:app --reload
# http://localhost:8000/docs 에서 Swagger UI 확인

</details>

<details open><summary>커밋 3개</summary>

- [`78763b5`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/78763b5682b11d883c37d133aeeb63baff186bc9) backend 기초 작업 — woawoal, 2026-06-02 13:02
- [`5b4bb9b`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5b4bb9b44f13d0e0d3e5cce3ec17c0ae2671be35) Merge branch 'dev' of https://github.com/woawoal/NodeVelture into dev — woawoal, 2026-06-02 13:02
- [`572cfde`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/572cfde3ced9936fd8f3b4087a0f2f06f49599a9) feat: NodeVelture 백엔드 전체 구조 재구성 (모델/스키마/API v1/Alembic/Docker) — woawoal, 2026-06-02 13:17

</details>

---

<a id="pr-3"></a>
## #3 feat : 프론트 기본환경 구축

**✅ 머지** · @Eichi2514 · `feature/ygh` → `dev` · 생성 2026-06-02 12:46 · 머지 2026-06-02 13:01  
변경 파일 28개 (+2942 / −248) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/3) · 머지 커밋 [`5c730de`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/5c730de71d07be06189d806de497a7cf055be707)

<details><summary>PR 설명</summary>

## 작업 내용
프론트엔드 기본환경 구축

## 변경 파일
frontend/src/assets (폴더)            - 이미지 저장소
frontend/src/components (폴더)   - 여러 페이지에서 사용할 공통 컴포넌트
frontend/src/pages (폴더)            - 각 화면(페이지)별 파일 모음(css는 선택사항)
frontend/src/App.jsx (파일)           - 전체 페이지의 뼈대 및 라우팅(페이지 이동) 관리
frontend/src/index.css (파일)         - 여러 페이지에서 사용할 공통 css
frontend/src/main.jsx (파일)          - 기본 진입점 (수정할일 없음)
그 외 Vite 설치 시 생성되는 기본 설정 파일들
- 

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
없음

</details>

<details open><summary>커밋 1개</summary>

- [`2bc33c0`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/2bc33c036f05fe9c84024f7bae39d4f78613a27a) feat : 프론트 기본환경 구축 — Eichi2514, 2026-06-02 12:45

</details>

---

<a id="pr-2"></a>
## #2 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-01 17:51 · 머지 2026-06-02 11:18  
변경 파일 1개 (+285 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/2) · 머지 커밋 [`80f23c8`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/80f23c876b4586917285b89cb5c0dba1ba7f2196)

<details><summary>PR 설명</summary>

## 작업 내용
<!-- 무엇을 왜 했는지 한두 줄로 -->
nodevelture 기획서 md 파일 생성

## 변경 파일
<!-- 주요 변경 파일과 변경 이유 -->
- 

## 테스트
- [ ] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
<!-- 리뷰어가 알아야 할 맥락, 미완성 부분, 다음 PR 예고 등 -->

</details>

<details open><summary>커밋 2개</summary>

- [`08b6db1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/08b6db1dbd7f980c176d34d85645d0b1a3f8a4b8) NodeVelture 기획서 md 파일 생성 — woawoal, 2026-06-01 17:50
- [`6d70742`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/6d70742ef8b002a218d5540bc743d521f2d6a767) Merge branch 'dev' into feature/jyj — woawoal, 2026-06-01 17:50

</details>

---

<a id="pr-1"></a>
## #1 Feature/jyj

**✅ 머지** · @woawoal · `feature/jyj` → `dev` · 생성 2026-06-01 15:38 · 머지 2026-06-01 16:09  
변경 파일 4개 (+48 / −0) · [원본 PR](https://github.com/woawoal/NodeVelture/pull/1) · 머지 커밋 [`73b0c59`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/73b0c5907b3170c8df3589eb86aa6f82723fcae1)

<details><summary>PR 설명</summary>

## 작업 내용
6/1 개발일지 작성 후 날짜별 파일 대신 단일 누적 파일(jyj_devlog.md)로 구조 변경

## 변경 파일
- `docs/dev-logs/jyj_devlog.md` 신규 생성 (2026-06-01.md 대체)
  - 최신 일지가 맨 위에 쌓이는 단일 파일 방식으로 변경

## 테스트
- [x] 로컬에서 직접 확인함
- [ ] pytest 통과 (CI 확인)

## 참고 사항
앞으로 일지는 이 파일 상단에 계속 추가 예정

</details>

<details open><summary>커밋 3개</summary>

- [`390da05`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/390da05034e012a7dafb34facf407f8d2ee49b08) docs: 2026-06-01 개발일지 작성 — woawoal, 2026-06-01 15:34
- [`18faab1`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/18faab174933767b7c3135eebef0a5475661ba7e) docs: 개발일지 단일 파일로 변경 (jyj_devlog.md) — woawoal, 2026-06-01 15:35
- [`c0eb6fa`](https://github.com/pge1223/AIBootCamp_Project2_NodeVelture/commit/c0eb6fa200b7aa28e37808fbc20f2f35f99acb6e) test: backend/tests 초기 세팅 및 health 엔드포인트 테스트 추가 — woawoal, 2026-06-01 15:42

</details>

---
