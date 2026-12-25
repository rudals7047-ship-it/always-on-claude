# Always-on Claude

**내 Mac에서, 내 Claude로. 언제 어디서든 폰에서 말하면 Mac 앱이 움직이고, 상시 비서가 먼저 알려주며 중요한 건 확인합니다. 그렇게 운영하며 얻은, 어떤 AI 에이전트에도 통하는 "실전 운영 노하우"를 시행착오 사례로 공개합니다.** · [English](README.en.md)

이 저장소는 두 가지를 담았습니다. ① **AI 에이전트를 무인으로 안정적으로 운영할 때 겪는 문제와 해법(범용 교훈)**, ② 그것을 항상 켜 둔 Mac에서 Claude로 구현한 **사례**입니다. 사례는 휴대폰 메신저(텔레그램)로 요청하면 일정·미리 알림·메일·메시지·날씨를 챙기고 결과를 돌려주는 개인용 AI 비서이며, 이를 **따라 만들 수 있는 일반화한 예제·템플릿**도 함께 담았습니다. 운영 원본(개인 설정·기억·정책 원문)은 담지 않았습니다. 비슷한 것을 만들려는 분이 같은 함정을 피하고 최소 구성부터 세우도록 돕는 것이 목적입니다.

> ⚠️ **면책**: 개인 사용 기록이며 보증하지 않습니다. 메신저·메일 자동화는 서비스 약관 위반이나 계정 제재의 가능성이 있고(특히 비공식 방식), 타인의 대화를 다루는 일이라 법적·윤리적 책임은 각자에게 있습니다. 여기에 실제 개인정보·설정·키는 포함돼 있지 않습니다(자세한 내용은 [보안·개인정보](docs/security-and-privacy.md)).

## 한눈에 보기
| 질문 | 답 |
|---|---|
| 핵심 | ① 내 기기에서 로컬 앱 자동화 ② 내 Claude로 구동 ③ **메신저(텔레그램 등)로 상시 원격 제어** — 폰에서 말하면 집의 Mac이 실행하고 결과를 돌려줌 |
| 무엇인가 | 메신저로 요청 → 맥에서 실행 → 결과를 메신저로 회신하는 상시 비서 |
| 바탕 | Claude Code(CLI). 사용 한도가 있어 설계에 반영해야 함(L-104). 요금·한도 정책은 바뀔 수 있으니 최신 약관 확인 |
| 항상 켜 두는 법 | tmux 세션 + 감독 스크립트 + 매일 정해진 시각 재시작 |
| 정기 업무 | LaunchAgent가 하루 2번 보고(아침·저녁, 일정·마감·메일·날씨)와 백그라운드 감시를 실행 |
| 안전 원칙 | 되돌리기 쉬운 일은 먼저 하고 나중에 보고, 되돌리기 어려운 일(발송·삭제·금전·권한)만 승인 |
| 공개 범위 | 구조 설명 + 일반화한 교훈 + **일반화한 예제 코드·템플릿**. 정책 원문·권한 설정 원본·기억 파일은 제외 |
| 범용 vs 환경 특화 | **범용** 교훈은 모델·OS와 무관하게 통합니다. **환경** 표시는 해당 환경에서만 직접 적용되고 원리만 참고하세요. 다른 환경에서 따라 해 본 검증은 [미확인] |
| 공유용 소개 | https://always-on-claude.vercel.app (카톡·메신저 공유용 한 페이지, 썸네일 포함) |
| 처음 시작 | [따라 만들기](docs/build-your-own.md) → [예제](examples/) · [템플릿](templates/) |
| 망가졌을 때 | [복구 가이드](docs/recovery.md) |

## 왜 이 프로젝트인가 (원격 접속·화면 조작 기능이 이미 있어도)
| 관점 | 설명 |
|---|---|
| 부품이 아니라 시스템 | 원격 접속은 "멀리서 세션에 들어가는 통로", 화면 조작은 "손"입니다. 둘 다 사람이 시킬 때 움직입니다. 이 프로젝트는 시키지 않아도 정해진 시각에 보고하고, 놓친 일을 먼저 찾고, 실패하면 재시도하고, 고장 나면 스스로 알립니다. **상시성과 자율성**은 부품만으로 생기지 않습니다. |
| 화면 없는 경로 우선 | 화면 조작은 느리고 사용자가 기기를 쓰는 동안 방해가 됩니다. DB 읽기, 스크립트, 커넥터로 처리하고 화면은 마지막 수단으로 둡니다. 매일 무인으로 돌리려면 이쪽이 안정적입니다. |
| 안전과 신뢰의 설계 | 무엇을 먼저 하고 무엇을 승인받는지, 무인 실행에서 무엇을 막는지, 중복과 거짓 완료를 어떻게 막는지는 도구가 대신 정해 주지 않습니다. 이 저장소의 교훈이 그 실체입니다. |
| 나에게 맞춘 판단 기준 | 내 업무 일정, 기억, 선호에 맞춘 규칙은 범용 기능이 가져갈 수 없고, 시간이 지날수록 가치가 커집니다. |
| 따라 하는 사람의 지도 | 도구가 쉬워질수록 직접 만드는 사람이 늘고, 그 사람들이 부딪힐 문제는 여기 기록된 문제와 같습니다. |

> 공식 기능이 좋아지면 직접 만든 실행 부분(감독, 정기 실행, 원격 접속)은 공식 기능으로 갈아 끼우는 것이 맞습니다. 그래도 남는 것은 **무엇을 맡기고, 언제 묻고, 어떻게 믿을 수 있게 운영하는가**에 대한 규칙과 경험이며, 이것이 이 프로젝트의 본질적인 가치입니다.

## 문서
- [**따라 만들기**](docs/build-your-own.md): 최소 구성에서 단계별로(각 단계마다 확인 기준)
- [**복구 가이드**](docs/recovery.md): 새 맥에서 다시 세우는 법, 무엇을 별도 백업해야 하는가
- [예제 코드](examples/README.md) · [템플릿](templates/): 일반화한 참고 코드(시험 범위 표시)
- [구조](docs/architecture.md): 세션, 정기 작업, 승인, 기억이 어떻게 맞물리는가
- [설계 원칙](docs/design-principles.md): 자율성과 안전을 어떻게 나눴는가
- [보안·개인정보](docs/security-and-privacy.md): 무엇을 일부러 공개하지 않았고, 어떤 위험을 다뤘는가
- [한계와 미확인](docs/limitations.md): 아직 검증하지 못한 것

## 교훈 ([docs/lessons/](docs/lessons/))
| 교훈 | 적용 범위 | 요약 |
|---|---|---|
| [L-083](docs/lessons/L-083-launchd-job-lacks-tcc-use-tmux-proxy.md) | 환경(macOS) | 스케줄러(launchd)로 돌린 스크립트만 macOS 권한이 없다 → 권한 있는 프로세스 경유 |
| [L-084](docs/lessons/L-084-llm-worker-relative-path-false-done.md) | 범용 | 무인 LLM 작업자가 엉뚱한 폴더를 집고 "완료"라고 보고한다 |
| [L-085](docs/lessons/L-085-telegram-approval-reply-keyboard.md) | 환경(텔레그램) | 봇 승인 버튼: 폴링 독점 때문에 인라인 콜백을 못 받는다 → 답장 키보드 |
| [L-098](docs/lessons/L-098-third-party-ui-automation-audit-and-side-effects.md) | 환경(macOS) | 서드파티 UI 자동화 도입 전 점검: 소스 감사, 읽음 처리 부작용, 권한 최소화 |
| [L-100](docs/lessons/L-100-dedupe-at-write-path-not-in-prompt.md) | 범용 | 중복 등록 방지는 지시문이 아니라 쓰기 경로에 넣는다 |
| [L-101](docs/lessons/L-101-approval-noise-is-workflow-not-allowlist.md) | 범용 | 승인이 잦을 때 허용 목록 손질보다 역할 분리·정책 정합성이 먼저다 |
| [L-102](docs/lessons/L-102-two-daily-reports-and-separate-watchers.md) | 범용 | 정기 보고는 하루 2번으로 모으고 감시는 분리한다 |
| [L-103](docs/lessons/L-103-ops-logs-outside-user-cleanup-scope.md) | 범용 | 운영 로그·상태는 정리 앱이 건드리는 사용자 라이브러리 밖에 둔다 |
| [L-104](docs/lessons/L-104-usage-limit-retry-and-fuzzy-output-gates.md) | 범용 | 한도 실패는 기다려 재시도, 알림은 완료 기록으로, 모델 출력 판정은 느슨하게 |
| [L-105](docs/lessons/L-105-narrow-tools-on-unattended-paths.md) | 범용 | 무인 실행은 도구를 좁히고, 사람이 있는 경로는 승인으로 |
| [L-106](docs/lessons/L-106-link-preview-title-length-and-cache-key.md) | 범용 | 링크 미리보기 제목은 짧게, 캐시는 주소 단위라 고친 뒤엔 주소를 바꿔 보낸다 |
| [L-107](docs/lessons/L-107-ui-automation-needs-window-state.md) | 환경 특화(macOS) | 화면(접근성) 기반 읽기는 앱 창이 열려 있어야 하고, 모호한 오류는 원인 문장으로 번역한다 |
| [L-108](docs/lessons/L-108-link-preview-refresh-by-url-change.md) | 범용 | 이미지 주소를 바꿔 배포하면 메신저 미리보기가 초기화 없이 갱신될 수 있다(원인은 추정) |
| [L-109](docs/lessons/L-109-direct-file-deploy-binary-and-install-step.md) | 범용 | 파일 직접 전달 배포는 큰 이진 파일을 인라인으로 보내지 말고, 빌드 없는 정적 페이지는 설치·빌드를 건너뛴다 |
| [L-115](docs/lessons/L-115-unattended-tui-blocked-by-new-startup-prompt.md) | 환경 특화(Claude Code) | 무인 상시 세션이 새 시작 확인창에 멈추면 재시작 루프가 된다. 옵션으로 답을 고정하고 멈춘 화면을 남긴다 |
| [L-116](docs/lessons/L-116-hook-fills-tool-input-model-only-calls.md) | 범용 | 무인 LLM의 커넥터 호출은 본문·대상을 훅이 채우고 모델은 부르기만 한다 |
| [L-117](docs/lessons/L-117-two-assistants-split-by-backend-frontend.md) | 범용 | AI 비서 둘은 공유 문서를 통로로, 심은 오류·건수 대조로 검증한 뒤 역할을 나눈다 |
| [L-118](docs/lessons/L-118-verifier-blind-spot-before-calling-it-fabricated.md) | 범용 | 내 검색 도구에 안 보인다고 상대의 보고를 지어냈다고 판단하지 않는다(원인은 추정) |
| [L-129](docs/lessons/L-129-headless-tools-off-still-loads-connectors.md) | 범용 | 예약 실행의 "도구 끔" 호출에도 커넥터 도구가 실려 사용 한도를 소진할 수 있다. 예약 전에 1회 토큰을 잰다 |
| [L-130](docs/lessons/L-130-desktop-app-silent-update-stops-sessions.md) | 환경 특화 | 데스크톱 앱의 자동 업데이트 재시작이 앱 안 세션을 멈춘다 |
| [L-131](docs/lessons/L-131-public-repo-commit-author-email.md) | 범용 | 공개 저장소는 커밋 작성자 주소도 공개된다. 푸시 전 점검에 git 기록을 넣는다 |
| [L-177](docs/lessons/L-177-shell-function-last-status-false-failure.md) | 범용 | 셸 함수 끝의 조건식 때문에 성공한 예약 작업이 실패로 기록된다. 성공 경로도 0을 명시한다 |
| [L-178](docs/lessons/L-178-blind-test-before-delegating-to-second-assistant.md) | 범용 | 두 번째 비서에게 넘길 때는 내 답을 뺀 자료로 시험하고, 넘긴 뒤에도 원본과 대조한다 |
| [L-185](docs/lessons/L-185-look-up-before-asking-or-estimating.md) | 범용 | 비서가 찾을 수 있는 정보는 묻거나 추정하지 말고 먼저 찾아 답에 넣는다. "확인하지 못함"은 원본 화면까지 본 뒤에 쓴다 |
| [L-191](docs/lessons/L-191-floating-time-read-as-utc-and-date-only-check.md) | 범용 | 시간대가 없는 일정을 UTC로 읽으면 시차만큼 어긋난다. 날짜만 비교하는 검증은 이를 놓치므로 시각까지 대조한다 |
| [L-192](docs/lessons/L-192-mixed-facts-in-one-line-from-other-assistant.md) | 범용 | 다른 비서의 답은 한 줄에 여러 사실이 섞여 온다. 나눠 읽고, 날짜와 시각이 모두 맞을 때만 확인된 것으로 본다 |
| [L-193](docs/lessons/L-193-computed-date-needs-recent-notice-check.md) | 범용 | 규칙으로 계산한 날짜(예매 시작일 등)는 운영사의 최근 공지를 확인한 뒤 등록한다. 확정 전이면 알림을 남기고 불확실하다고 적는다 |

## 라이선스
이 문서는 [CC BY 4.0](LICENSE)입니다. 출처만 밝히면 자유롭게 공유·수정할 수 있습니다.
