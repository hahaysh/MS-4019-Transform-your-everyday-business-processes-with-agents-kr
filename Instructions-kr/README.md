# MS-4019 한국어 실습 번역 및 유지관리 지침

## 목적

이 디렉터리는 `Instructions`에 있는 영문 콘텐츠의 디렉터리 구조를 그대로 반영한 한국어 번역본을 관리합니다.

- 영문 원본은 수정하지 않습니다. 업스트림 갱신과 번역 작업을 구분합니다.
- 한국어 파일은 영문 원본과 동일한 폴더명, 파일명, 문서 구조를 유지합니다.
- 자연스러운 한국어를 사용하고 필요한 UI 이름은 영문과 함께 표기합니다.
- 영문 원본이 변경되면 아래 동기화 절차에 따라 번역본을 갱신합니다.

## 번역 경로

| 구분 | 경로 |
| --- | --- |
| 영문 원본 | `Instructions` |
| 한국어 번역 | `Instructions-kr` |
| 영문 미디어 | `Instructions/Labs/Media` |
| 한국어 미디어 | `Instructions-kr/Labs/Media` |
| 다운로드 자산 디렉터리 | `Allfiles` (현재 안내 문서만 있음) |

실습 Markdown 5개와 미디어 PNG 2개를 동일한 상대 경로로 반영합니다. 현재 실습은 로컬 이미지를 참조하지 않지만, 미디어 파일도 변경 없이 복사하여 구조를 유지합니다. Analyst 실습의 Excel 파일은 원문의 외부 다운로드 URL을 그대로 사용합니다.

## 번역 원칙

- 수행 단계는 `~합니다` 형식으로 작성합니다.
- Microsoft Copilot, Microsoft Teams, OneDrive, SharePoint, Power Platform 등 Microsoft 제품명은 원문을 유지합니다.
- 영어 UI의 주요 항목은 첫 의미 있는 사용에서 `한국어(English)` 형식으로 표기합니다.
- YAML의 `title`, `description` 등 설명 값은 번역하고 키와 `duration`, `level`, `islab`, `primarytopics` 등의 구조 값은 보존합니다.
- 제목 수준, 단계 번호와 들여쓰기, 목록, 표, 주의 문구, 코드 구조를 유지합니다.
- 원문에 없는 절차를 추측하여 추가하지 않습니다. 원문 문제는 아래에 기록합니다.
- 링크와 이미지의 대상 경로, 외부 다운로드 URL은 변경하지 않습니다.
- 스키마명, 변수명, URL, Power Fx, Power Automate 식, OData 필터, API 식별자, Excel 열 이름과 종속 데이터 값은 번역하지 않습니다.

## 프롬프트

영문과 한국어 프롬프트를 각각 복사 가능한 `prompt` 코드 블록으로 제공합니다. 학습자는 두 블록 중 하나를 선택하여 입력합니다.

````markdown
```prompt
You are an agent that analyzes tasks.
```

```prompt
작업을 분석하는 에이전트입니다.
```
````

- 영문 프롬프트는 원문의 실제 입력 문자열을 그대로 유지합니다.
- 프롬프트와 응답은 각 언어의 `prompt` 블록에 한 번만 표시합니다. 단계 설명이나 예제 목록에 같은 영문 입력 문자열을 중복 표기하지 않고, 필요한 경우 짧은 한국어 설명을 붙입니다.
- 원문의 인라인 프롬프트는 같은 순서의 `prompt` 블록으로 옮길 수 있습니다. 그 외 인라인 입력값은 기존 형식을 유지합니다. 검증기는 두 위치를 문서 순서대로 확인하여 원문 입력값의 보존 여부를 대조합니다.
- 한국어 프롬프트는 의도를 자연스럽게 전달하며 불필요한 Markdown 장식을 넣지 않습니다.
- URL, `<Topic X>`, `[Topic X]`, `<person's name>` 등의 자리표시자를 보존합니다. 입력 전에 해당 자리표시자를 실제 주제나 이름으로 바꿉니다.
- `Project Satisfaction`, `Communication Effectiveness`, `Timeline Adherence`, `Overall Experience`, `Participant ID` 등 명시된 데이터 열 이름을 한국어 프롬프트에서도 보존합니다.
- 원문이 프롬프트 내용을 직접 지정하지 않고 작성 방법만 안내하는 경우 임의의 예제 프롬프트를 추가하지 않습니다.

## 사람 친화적인 입력값

실제 영문 입력값은 그대로 유지하고 한국어 설명을 코드 범위 밖의 괄호 안에 표기합니다.

```markdown
**`Yes`(예)**
```

스키마명, 변수명, 식, 필터, URL, 파일 경로, Excel 열 이름 및 종속 선택값에는 이 방식을 적용하지 않습니다. 실제로 사용하거나 다시 참조하는 이름은 영문을 유지합니다.

## 동기화 절차

1. Git 루트, 현재 브랜치, 원격 저장소와 작업 트리 상태를 확인합니다. 기존 사용자 변경을 보존합니다.
2. 포크의 부모 저장소와 기본 브랜치를 확인하고 최신 원본을 가져옵니다.
3. 마지막 기준 커밋과 새 업스트림 커밋 사이의 `Instructions` 변경을 비교합니다. 추가, 삭제, 이름 변경, 내용 변경을 분류합니다.
4. 원본에 변경이 있으면 업스트림 동기화 작업에서 원본을 먼저 반영합니다. 번역 과정에서는 영문 파일을 수동 수정하지 않습니다.
5. 각 영문 상대 경로를 동일한 한국어 상대 경로에 대응시키고, 변경 내용을 의미 단위로 번역합니다. 기존 한국어 문서를 영문 파일로 덮어쓰지 않습니다.
6. 변경된 미디어와 필수 자산을 같은 상대 경로로 복사하고 전체 맥락을 검토합니다.
7. 가상 환경을 만들지 않고 검증기를 실행합니다. 오류를 해결하고 원본 보존, 프롬프트 쌍, 기술 식별자, 경로를 확인합니다.
8. 모든 파일의 검증을 마친 뒤에만 기준 커밋, 검토일, 파일별 상태를 갱신합니다. 커밋, 푸시, 게시는 별도 요청이 있을 때만 수행합니다.

저장소 루트의 PowerShell에서 실행합니다.

```powershell
git status --short
git fetch https://github.com/MicrosoftLearning/MS-4019-Transform-your-everyday-business-processes-with-agents.git main
git rev-parse FETCH_HEAD
git diff 3354d1a4eb81a8d8e762afd13d30da98975cb5f9 FETCH_HEAD -- Instructions
python .github\skills\mslearn-korean-localization\scripts\validate_translation.py --repo .
git diff --check
git status --short
```

`FETCH_HEAD`는 다른 fetch로 바뀔 수 있으므로 조회한 실제 업스트림 커밋을 다음 동기화 기록에 남깁니다.

## 동기화 상태

| 항목 | 값 |
| --- | --- |
| 과정 | MS-4019 |
| 저장소 | `hahaysh/MS-4019-Transform-your-everyday-business-processes-with-agents-kr` |
| 영문 업스트림 | `MicrosoftLearning/MS-4019-Transform-your-everyday-business-processes-with-agents` |
| 업스트림 기본 브랜치 | `main` |
| 원본 기준 커밋 | `3354d1a4eb81a8d8e762afd13d30da98975cb5f9` |
| 마지막 검토일 | `2026-11-29` |
| 최신 원본 확인 결과 | 업스트림을 fetch했으며 현재 `Instructions`와 차이가 없음 |

파일별 상태는 위의 동일한 원본 기준 커밋을 사용합니다.

| 파일 | 상태 | 검토 내용 |
| --- | --- | --- |
| [03-exercise-analyst-agent.md](Labs/M02-explore-prebuilt-microsoft-365-copilot-agents/03-exercise-analyst-agent.md) | 번역 완료 | 단계, 주의 문구, URL, 21개 프롬프트/응답 쌍, 데이터 열 이름 |
| [05-exercise-researcher-agent.md](Labs/M02-explore-prebuilt-microsoft-365-copilot-agents/05-exercise-researcher-agent.md) | 번역 완료 | 단계, 주의 문구, 21개 프롬프트 쌍, 자리표시자 |
| [10-exercise-agent-choice.md](Labs/M02-explore-prebuilt-microsoft-365-copilot-agents/10-exercise-agent-choice.md) | 번역 완료 | 단계, 주의 문구, 9개 프롬프트 쌍 |
| [6-exercise-create-copilot-chat-agent.md](Labs/M03-build-manage-no-code-agent-sharepoint/6-exercise-create-copilot-chat-agent.md) | 번역 완료 | 구성 절차, UI, 지식 원본 경고, 비공개 상태 안내 |
| [8-exercise-create-sharepoint-agent.md](Labs/M03-build-manage-no-code-agent-sharepoint/8-exercise-create-sharepoint-agent.md) | 번역 완료 | 중첩 단계, 원본 추가 절차, UI, 아이콘 크기 제한 |

## 검증 체크리스트

- [x] 영문과 한국어 파일명 및 상대 경로가 대응합니다.
- [x] YAML 구조, 제목 수준, 단계 번호와 들여쓰기를 유지합니다.
- [x] 이미지와 링크 경로 및 원문 입력값을 유지합니다.
- [x] 미디어 2개를 동일한 상대 경로에 바이너리 변경 없이 복사합니다.
- [x] 원문의 코드 블록을 보존합니다. 현재 영문 실습에는 fenced 코드 블록이 없습니다.
- [x] 영문과 한국어 프롬프트/응답 51쌍을 각각 복사할 수 있습니다.
- [x] 명시된 기술 식별자와 자리표시자를 유지합니다.
- [x] 영문 원본과 기존 사용자 파일을 변경하지 않습니다.

2026-11-29 검증 결과: 지정된 `validate_translation.py --repo .`가 Markdown 5개 모두 통과했습니다. 프롬프트/응답 51쌍과 기술 식별자를 추가 확인했으며, 미디어 2개의 SHA-256 해시가 원본과 일치했습니다. `git diff --check`와 영문 원본 무변경 검사도 통과했습니다.

2026-12-01 프롬프트 표시 개선: 실습 3개의 본문과 예제 목록에서 영문 프롬프트 중복을 제거하고 짧은 한국어 설명으로 정리했습니다. 기존 영문·한국어 프롬프트/응답 51쌍의 내용과 순서는 변경하지 않았습니다. 원본 기준 커밋은 유지하며, 검증기가 인라인 입력값과 `prompt` 블록을 문서 순서대로 대조하도록 조정했습니다.

실제 Microsoft 365 테넌트에서 에이전트 실행 결과나 외부 다운로드의 가용성을 검증하는 것은 이 정적 번역 검증의 범위에 포함하지 않습니다.

## GitHub Pages

2026-11-30 사용자 요청에 따라 GitHub Pages 게시를 완료했습니다. 사이트 인덱스는 한국어 `Instructions-kr/Labs/`만 조회합니다. 영문 실습과 기존 Jekyll 테마는 유지합니다.

- 게시 원본: `main` 브랜치의 루트(`/`).
- 사이트 URL: <https://hahaysh.github.io/MS-4019-Transform-your-everyday-business-processes-with-agents-kr/>
- 게시 상태: Pages API의 `built` 상태를 확인했습니다. 최초 게시 커밋은 `3d07013cc263b3ba28a36cb4e93c512d7d3acccd`입니다.
- 페이지 검증: 홈페이지의 한국어 실습 링크 5개와 각 실습 페이지의 한국어 콘텐츠가 정상 표시됩니다. 루트 주소는 HTTP 200을 반환합니다.
- 자산 검증: `edge-copilot.png`, `launch-exercise.png`, 원문 Excel 다운로드 URL 모두 HTTP 200을 반환합니다.
- 저장소 About의 웹사이트 링크를 위 한국어 사이트 URL로 갱신했습니다.

예상 실습 URL 형식:

```text
https://hahaysh.github.io/MS-4019-Transform-your-everyday-business-processes-with-agents-kr/Instructions-kr/Labs/<module>/<lab>.html
```

## 알려진 원문 문제

- Analyst와 Researcher 실습의 영문 원본은 이전 메뉴 경로를 안내합니다. 한국어 실습은 사용자가 확인한 UI에 맞춰 **플러그 인** > **Microsoft에서 빌드** > 필요 시 **자세히 보기** > 에이전트 선택 > **열기** 경로로 안내합니다.
- Analyst 실습의 도입 문단과 실습 설명에는 비슷한 내용이 반복됩니다. 원문의 맥락과 구조를 보존하여 번역합니다.
- Researcher 도입부에는 지난 한 달의 대화를 정리한다는 설명이 있지만 실제 첫 프롬프트는 지난 90일을 지정합니다. 각 문장의 기간을 그대로 유지합니다.
- 일부 Researcher 예제의 물음표는 인라인 코드 밖에 있습니다. 영문 복사 블록에는 코드 안의 실제 입력값만 유지합니다.
- SharePoint 실습은 개인 OneDrive 사이트 사용과 목록을 지식 원본에 추가하는 선택지도 안내합니다. 해당 기능의 실제 가용성은 테넌트와 UI에 따라 확인해야 하며 원문 안내를 임의로 바꾸지 않습니다.
- Analyst 실습의 응답과 프롬프트 필드 사이에 빈 공간이 나타나는 알려진 표시 문제는 원문의 NOTE에 따라 보존합니다.
- 영문 실습은 front matter의 제목과 본문 H1을 함께 사용하고 H1 다음에 H3를 사용합니다. 원문 구조 보존을 위해 유지하므로 편집기의 `MD025`, `MD001` 경고가 한국어 실습에도 나타날 수 있습니다.
