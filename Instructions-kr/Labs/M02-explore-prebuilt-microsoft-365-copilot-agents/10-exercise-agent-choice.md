---
lab:
  title: 원하는 기본 제공 에이전트 사용하기
  description: 에이전트를 선택한 뒤 이메일, 모임, 파일, 채팅 스레드 등 자신의 Microsoft 365 데이터를 사용하여 기능을 탐색합니다. 프로젝트를 진전시키거나 놓친 내용을 발견할 수 있는지 확인하는 것이 목표입니다. 실습 마지막에는 다른 기본 제공 에이전트도 사용해 보고 어떤 유형의 요청을 처리하는 데 도움이 되는지 확인합니다.
  duration: 15 minutes
  level: 100
  islab: true
  primarytopics:
    - Microsoft 365
---

# 원하는 기본 제공 에이전트 사용하기

Microsoft Copilot에서 전문화된 AI 에이전트의 종류가 늘어나면서 작업에 맞는 도구를 선택할 수 있게 되었습니다. 기본 제공 에이전트는 자신의 Microsoft 365 데이터를 활용하여 모임 준비, 프로젝트 관리, 놓친 대화 확인, 데이터 분석 등의 업무 흐름을 간소화하도록 설계되었습니다. 이 실습에서는 에이전트 하나를 자유롭게 탐색하고 기능을 테스트하며 일상 업무에서 겪는 실제 생산성 문제에 적용합니다.

> [!NOTE]
> Microsoft 365 실습 테넌트를 사용한다면 시작하기 전에 **Outlook**, **Microsoft Teams**, **OneDrive** 에서 사용할 수 있는 콘텐츠를 확인합니다. 자신의 Microsoft 365 환경을 사용한다면 자신의 데이터를 활용하여 실습을 완료합니다.

### 실습 - 프로젝트에 적합한 에이전트 선택하기

최근 자신의 업무에서 겪은 실제 상황에 에이전트를 적용하여 Microsoft Copilot의 기본 제공 에이전트를 실용적으로 이해합니다. 지난 90일 동안 참여했던 프로젝트 중 조율, 의사소통 또는 후속 조치가 필요했던 일을 떠올립니다. 작성해야 했던 보고서, 진행이 멈춘 팀 결과물, 이메일에 묻힌 고객 요청, 결정 사항이 명확하게 기록되지 않은 연속 모임 등이 될 수 있습니다.

프로젝트의 문제를 해결하거나 유용한 정보를 얻는 데 도움이 될 것으로 생각되는 Microsoft Copilot 기본 제공 에이전트를 선택합니다.

> [!IMPORTANT]
> 이 모듈의 앞선 실습에서는 Analyst와 Researcher 에이전트를 사용했습니다. 이번 실습에서는 이 두 에이전트를 다시 사용하지 않고 다른 기본 제공 에이전트를 선택합니다. 이를 통해 Copilot의 다양한 기능을 경험하고 작업 유형에 가장 적합한 에이전트를 이해할 수 있습니다.

에이전트를 선택한 뒤 이메일, 모임, 파일, 채팅 스레드 등 자신의 Microsoft 365 데이터를 사용하여 기능을 탐색합니다. 프로젝트를 진전시키거나 놓친 내용을 발견할 수 있는지 확인하는 것이 목표입니다. 실습 마지막에는 다른 기본 제공 에이전트도 사용해 보고 어떤 유형의 요청을 처리하는 데 도움이 되는지 확인합니다.

다음 단계를 수행하여 선택한 에이전트가 자신에게 중요한 문제를 해결하는 실질적인 업무 파트너가 될 수 있는지 확인합니다.

1. **Microsoft Edge** 에서 새 탭을 열고 **Microsoft Copilot** URL `https://m365.cloud.microsoft.com`을 입력합니다.

1. **Microsoft Copilot** 탐색 창의 **에이전트(Agents)** 아래에서 **더 많은 에이전트(More agents)** 를 선택합니다.

1. **에이전트 스토어(Agent Store)** 창의 **Microsoft에서 제작(Built by Microsoft)** 섹션에서 원하는 에이전트를 선택합니다. Researcher나 Analyst가 아닌 다른 에이전트를 선택합니다.

1. 자신의 데이터를 사용하여 에이전트와 상호 작용하는 것이 목표입니다. 먼저 기본 제공 프롬프트 제안을 검토하고 에이전트 페이지에 표시된 예제 프롬프트를 한두 개 실행합니다.

1. 예제 프롬프트를 테스트한 뒤 에이전트가 지원하는 쿼리나 작업을 3~5개 실행합니다. 일정, 이메일, 파일, 조직 데이터 등 어떤 데이터에 접근할 수 있는지 살펴봅니다. 프로젝트와 선택한 에이전트에 맞는 프롬프트를 입력합니다. 다음 예제를 참고하여 아이디어를 얻을 수 있습니다. 각 예제에서 영문 또는 한국어 블록 중 하나를 입력합니다.
   - `Analyze a team activity` (에이전트가 지원하는 경우)

     ```prompt
     Analyze a team activity
     ```

     ```prompt
     팀 활동을 분석해 주세요.
     ```

   - `Identify key files, tasks, or trends`

     ```prompt
     Identify key files, tasks, or trends
     ```

     ```prompt
     주요 파일, 작업 또는 추세를 찾아 주세요.
     ```

   - `Ask how to onboard a new system`

     ```prompt
     Ask how to onboard a new system
     ```

     ```prompt
     새 시스템을 도입하는 방법을 알려 주세요.
     ```

   - `Help brainstorm an upcoming project`

     ```prompt
     Help brainstorm an upcoming project
     ```

     ```prompt
     예정된 프로젝트의 아이디어를 구상하도록 도와주세요.
     ```

   - `Provide advice on how to progress through your career path`

     ```prompt
     Provide advice on how to progress through your career path
     ```

     ```prompt
     경력 목표를 향해 발전할 수 있는 방법을 조언해 주세요.
     ```

   - `Provide feedback on a writing project`

     ```prompt
     Provide feedback on a writing project
     ```

     ```prompt
     글쓰기 프로젝트에 대한 피드백을 제공해 주세요.
     ```

1. 이제 요약, 목록, 문서 또는 실행 계획과 같은 구체적인 결과물을 만들어 달라고 요청합니다. 예를 들면 다음과 같습니다.
   - `Review missed messages and generate a follow-up plan`

     ```prompt
     Review missed messages and generate a follow-up plan
     ```

     ```prompt
     놓친 메시지를 검토하고 후속 조치 계획을 만들어 주세요.
     ```

   - `Draft a status update or meeting preparation document`

     ```prompt
     Draft a status update or meeting preparation document
     ```

     ```prompt
     진행 상황 보고나 모임 준비 문서의 초안을 작성해 주세요.
     ```

   - `Create a report that summarizes email threads or conversations`

     ```prompt
     Create a report that summarizes email threads or conversations
     ```

     ```prompt
     이메일 스레드나 대화를 요약한 보고서를 만들어 주세요.
     ```

1. 다른 기본 제공 에이전트도 사용해 봅니다. 먼저 해당 에이전트가 제공하는 예제 프롬프트를 검토하여 어떤 유형의 요청에 특화되어 있는지 확인합니다. 예제 프롬프트를 실행하거나 직접 만든 프롬프트를 입력하여 각 에이전트가 어떤 요청을 처리하는 데 도움이 되는지 파악합니다.
