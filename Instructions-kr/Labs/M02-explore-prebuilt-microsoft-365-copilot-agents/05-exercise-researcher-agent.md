---
lab:
  title: Researcher 에이전트 사용하기
  description: 이 실습에서는 익숙한 Microsoft 365 환경에서 Researcher 에이전트가 자신의 데이터를 바탕으로 인사이트를 찾고 정보를 정리하며 완성도 높은 결과물을 만드는 데 어떻게 도움이 되는지 직접 경험합니다. 프로젝트 업데이트 취합, 이해관계자 의견 수집, 경영진과의 논의 준비 등에서 Copilot으로 생산성을 높이고 필요한 정보를 적시에 준비하는 방법을 확인합니다.
  duration: 15 minutes
  level: 100
  islab: true
  primarytopics:
    - Microsoft 365
---

# Researcher 에이전트 사용하기

빠르게 변화하는 업무 환경에서는 많은 정보를 신속하게 종합하는 능력이 정보에 기반한 의사결정과 효과적인 모임 및 발표 준비에 필수적입니다. Microsoft Copilot의 Researcher 에이전트는 Outlook, OneDrive, Teams 전반에서 관련 콘텐츠를 지능적으로 모아 이러한 요구를 지원하도록 설계되었습니다.

이 실습에서는 익숙한 Microsoft 365 환경에서 Researcher 에이전트가 자신의 데이터를 바탕으로 인사이트를 찾고 정보를 정리하며 완성도 높은 결과물을 만드는 데 어떻게 도움이 되는지 직접 경험합니다. 프로젝트 업데이트 취합, 이해관계자 의견 수집, 경영진과의 논의 준비 등에서 Copilot으로 생산성을 높이고 필요한 정보를 적시에 준비하는 방법을 확인합니다.

> [!NOTE]
> Microsoft 365 실습 테넌트를 사용한다면 시작하기 전에 **Outlook**, **Microsoft Teams**, **OneDrive** 에서 사용할 수 있는 콘텐츠를 확인합니다. Researcher는 이러한 앱의 이메일, 대화, 모임, 파일을 분석 원본으로 사용할 수 있습니다. 자신의 Microsoft 365 환경을 사용한다면 자신이 접근할 수 있는 콘텐츠를 사용합니다.

이번 실습에서는 Researcher 에이전트로 Outlook, OneDrive, Teams의 정보를 종합하여 자신의 데이터에 있는 주제에 관한 인사이트를 준비합니다.

### 실습 - Researcher 에이전트로 프로젝트 관련 대화 요약하기

지난 90일 동안 실제로 참여한 프로젝트를 떠올립니다. 수많은 이메일, 모임, 온라인 논의 중에서 이 중요한 활동과 관련된 모든 의사소통 내용을 종합한 요약이 필요한 상황입니다. Microsoft의 기본 제공 Researcher 에이전트는 의사소통 기록을 종합하고 모든 활동을 간결하게 정리하는 데 적합합니다.

간단한 요청으로 지난 한 달 동안 프로젝트와 관련된 이메일과 채팅을 모아 핵심을 정리하도록 지시할 수 있습니다. 에이전트가 여러 정보 중 필요한 내용을 선별하는 과정을 살펴봅니다. 진행 상황뿐 아니라 주요 결정, 어려움, 새로 나타나는 추세를 담은 간결한 요약을 제공합니다. Researcher로 시간을 절약하면서도 중요한 업무 상황을 파악하고 관리하는 방법을 경험합니다.

1. **Microsoft Copilot** 탐색 창의 **에이전트(Agents)** 섹션에서 **Researcher** 를 선택합니다. 표시되지 않으면 **더 많은 에이전트(More agents)** 를 선택하고, **에이전트 스토어(Agent Store)** 창의 **Microsoft에서 제작(Built by Microsoft)** 섹션에서 **Researcher** 를 선택합니다.

1. **Researcher** 에이전트 창이 표시됩니다. 프롬프트 필드에 다음 요청을 입력하되, `<Topic X>`를 조직에서 참여한 실제 프로젝트 이름이나 주제로 바꿉니다. 영문 입력값은 `Help me gather and summarize all recent discussions, documents, and emails related to <Topic X> from the past 90 days`입니다. 영문 또는 한국어 블록 중 하나를 사용합니다.

   ```prompt
   Help me gather and summarize all recent discussions, documents, and emails related to <Topic X> from the past 90 days
   ```

   ```prompt
   지난 90일 동안 <Topic X>와 관련된 모든 최근 논의, 문서, 이메일을 모아 요약하도록 도와주세요.
   ```

1. **Researcher** 에이전트의 응답을 검토합니다. 주제와 사용 가능한 데이터에 따라 보고서를 생성하거나 권장 사항을 제공하거나, 결과를 구체화하기 위해 다음과 같은 후속 질문을 할 수 있습니다.

    - `<Topic X>`의 성과, 업데이트, 문제 등 특별히 관심 있는 측면이 있나요?
    - 상세한 보고서가 필요한가요, 아니면 개괄적인 요약이 필요한가요?
    - 보고서나 프레젠테이션 등 선호하는 요약 형식이 있나요?

1. **Researcher** 결과를 검토한 뒤 범위를 더 구체화할지 결정합니다. 예를 들어 다음과 같이 요청할 수 있습니다.

    - `List any action items for me`.

      ```prompt
      List any action items for me
      ```

      ```prompt
      제가 수행해야 할 작업을 나열해 주세요.
      ```

    - `Provide more details on the meeting with <person's name>`.

      ```prompt
      Provide more details on the meeting with <person's name>
      ```

      ```prompt
      <person's name>과의 모임에 대해 더 자세히 알려 주세요.
      ```

    - `Summarize the key decisions from these communications`.

      ```prompt
      Summarize the key decisions from these communications
      ```

      ```prompt
      이 의사소통 내용에서 주요 결정 사항을 요약해 주세요.
      ```

    - `Draft an email to the team about the project participation`.

      ```prompt
      Draft an email to the team about the project participation
      ```

      ```prompt
      프로젝트 참여에 관해 팀에 보낼 이메일 초안을 작성해 주세요.
      ```

1. Researcher 에이전트에 다른 요청도 자유롭게 제출합니다. 어떤 유형의 요청에 답할 수 있는지 알아보는 기회로 활용합니다. 다음 중 관심 있는 프롬프트를 입력하거나 직접 작성한 프롬프트를 사용합니다.
    - 일반 조사 및 정보 수집:
        - `Summarize all recent documents, chats, and emails related to [Topic X]`.

          ```prompt
          Summarize all recent documents, chats, and emails related to [Topic X]
          ```

          ```prompt
          [Topic X]와 관련된 모든 최근 문서, 채팅, 이메일을 요약해 주세요.
          ```

        - `What decisions have been made about [Topic X] in the past month`?

          ```prompt
          What decisions have been made about [Topic X] in the past month
          ```

          ```prompt
          지난 한 달 동안 [Topic X]에 관해 어떤 결정이 내려졌나요?
          ```

        - `Find and summarize feedback on our updated remote work policy`.

          ```prompt
          Find and summarize feedback on our updated remote work policy
          ```

          ```prompt
          업데이트된 원격 근무 정책에 대한 피드백을 찾아 요약해 주세요.
          ```

        - `List key deliverables and deadlines discussed in recent meetings about [Topic X]`.

          ```prompt
          List key deliverables and deadlines discussed in recent meetings about [Topic X]
          ```

          ```prompt
          [Topic X]에 관한 최근 모임에서 논의한 주요 결과물과 마감일을 나열해 주세요.
          ```

        - `Who are the main contributors to [Topic X]`?

          ```prompt
          Who are the main contributors to [Topic X]
          ```

          ```prompt
          [Topic X]에 기여하는 주요 인물은 누구인가요?
          ```

    - 모임 준비:
        - `Help me prepare for an upcoming meeting by summarizing recent communication and shared files about [Topic X]`.

          ```prompt
          Help me prepare for an upcoming meeting by summarizing recent communication and shared files about [Topic X]
          ```

          ```prompt
          [Topic X]에 관한 최근 의사소통 내용과 공유 파일을 요약하여 예정된 모임을 준비하도록 도와주세요.
          ```

        - `What topics have been discussed in past weekly team syncs`?

          ```prompt
          What topics have been discussed in past weekly team syncs
          ```

          ```prompt
          이전 주간 팀 모임에서는 어떤 주제를 논의했나요?
          ```

        - `What follow-up actions did I miss from last Thursday's leadership meeting`?

          ```prompt
          What follow-up actions did I miss from last Thursday's leadership meeting
          ```

          ```prompt
          지난 목요일 리더십 모임에서 제가 놓친 후속 조치는 무엇인가요?
          ```

    - 진행 상황 및 상태 업데이트:
        - `Summarize the current status and blockers for [Topic X]`.

          ```prompt
          Summarize the current status and blockers for [Topic X]
          ```

          ```prompt
          [Topic X]의 현재 상태와 진행을 가로막는 문제를 요약해 주세요.
          ```

        - `What progress has been made on [Topic X] based on email and Teams updates`?

          ```prompt
          What progress has been made on [Topic X] based on email and Teams updates
          ```

          ```prompt
          이메일과 Teams 업데이트를 바탕으로 [Topic X]가 얼마나 진행되었는지 알려 주세요.
          ```

        - `Generate a one-page update on [Topic X] for next week's check-in`.

          ```prompt
          Generate a one-page update on [Topic X] for next week's check-in
          ```

          ```prompt
          다음 주 진행 상황 점검을 위해 [Topic X]에 관한 한 페이지 분량의 업데이트를 작성해 주세요.
          ```

    - 미해결 질문 및 누락 사항:
        - `What open questions remain about [Topic X]`?

          ```prompt
          What open questions remain about [Topic X]
          ```

          ```prompt
          [Topic X]에 관해 아직 해결되지 않은 질문은 무엇인가요?
          ```

        - `Which action items from the last review meeting are still incomplete`?

          ```prompt
          Which action items from the last review meeting are still incomplete
          ```

          ```prompt
          지난 검토 모임의 작업 항목 중 아직 완료되지 않은 것은 무엇인가요?
          ```

    - 문서 검색 및 인사이트:
        - `Find the latest version of [Topic X] and summarize key updates`.

          ```prompt
          Find the latest version of [Topic X] and summarize key updates
          ```

          ```prompt
          [Topic X]의 최신 버전을 찾아 주요 업데이트를 요약해 주세요.
          ```

        - `List and link to all budget files created in the last 60 days for [Topic X]`.

          ```prompt
          List and link to all budget files created in the last 60 days for [Topic X]
          ```

          ```prompt
          지난 60일 동안 [Topic X]를 위해 만든 모든 예산 파일을 나열하고 링크를 제공해 주세요.
          ```

        - `Summarize contents of shared documents related to [Topic X]`.

          ```prompt
          Summarize contents of shared documents related to [Topic X]
          ```

          ```prompt
          [Topic X]와 관련된 공유 문서의 내용을 요약해 주세요.
          ```
