---
lab:
  title: Analyst 에이전트 사용하기
  description: 이 시나리오 기반 실습에서는 Analyst 에이전트로 추세를 탐색하고 이상 징후를 찾으며 데이터의 의미를 효과적으로 전달하는 시각 자료를 만드는 방법을 익힙니다. 팀 성과, 고객 피드백, 운영 지표 등을 보고할 때 원시 수치를 명확한 요약이나 이해관계자에게 제시할 차트로 바꾸는 과정을 경험합니다. AI의 지원을 통해 시간을 절약하고 수작업을 줄이며 분석에 기반한 의사결정에 자신감을 높일 수 있습니다.
  duration: 15 minutes
  level: 100
  islab: true
---

# Analyst 에이전트 사용하기

조직이 데이터를 바탕으로 일하는 비중이 커질수록 원시 데이터를 해석하고 의미 있는 인사이트를 전달하는 능력이 중요해집니다. Microsoft Copilot의 Analyst 에이전트는 자연어 프롬프트를 사용하여 Excel, Forms 등의 데이터를 분석하고 시각화하도록 돕습니다. 이 시나리오 기반 실습에서는 설문 데이터의 추세를 탐색하고 이상 징후를 찾으며 시각 자료를 만듭니다. 원시 데이터를 명확한 요약과 이해관계자에게 제시할 차트로 바꾸어 분석에 필요한 시간과 수작업을 줄이는 과정을 확인합니다.

이 시나리오 기반 실습에서는 Analyst 에이전트로 추세를 탐색하고 이상 징후를 찾으며 데이터의 의미를 효과적으로 전달하는 시각 자료를 만드는 방법을 익힙니다. 팀 성과, 고객 피드백, 운영 지표 등을 보고할 때 원시 수치를 명확한 요약이나 이해관계자에게 제시할 차트로 바꾸는 과정을 경험합니다. AI의 지원을 통해 시간을 절약하고 수작업을 줄이며 분석에 기반한 의사결정에 자신감을 높일 수 있습니다.

### 실습 - Analyst 에이전트로 설문 결과 분석하기

회사의 내부 활동인 Project Nexus의 설문 결과를 분석하는 역할을 맡았습니다. Project Nexus는 새로운 디지털 작업 공간 플랫폼을 통해 부서 간 협업을 개선하기 위한 6주간의 시범 프로그램입니다. IT, HR, Marketing, Operations 부서의 직원들이 일상적인 의사소통, 문서 공유, 작업 관리에 이 플랫폼을 사용했습니다.

시범 운영의 목표는 플랫폼이 생산성을 높이고 의사소통을 간소화하며 직원들이 프로젝트 작업을 기한 내에 완료하도록 돕는지 평가하는 것이었습니다. 운영 후 참여자들은 프로젝트 만족도, 의사소통의 효과, 프로젝트 일정 준수, 플랫폼의 전반적인 사용 경험에 관한 설문에 응답했습니다.

Microsoft Copilot의 기본 제공 Analyst 에이전트를 사용하여 Excel 통합 문서의 설문 결과를 탐색합니다. 직접 작성한 프롬프트나 에이전트의 시작 프롬프트로 데이터를 분석하고, 시각 자료를 만들고, 유용한 인사이트를 찾고, 권장 사항을 생성할 수 있습니다.

다음 단계에 따라 Analyst 에이전트로 Project Nexus 설문 결과를 해석하고 시각화합니다. 프롬프트는 각 예제의 영문 또는 한국어 블록 중 하나를 입력합니다.

1. 웹 브라우저에서 **Project Nexus Survey Results**(Project Nexus 설문 결과) 사본의 링크 `https://github.com/MicrosoftLearning/MS-4004-Empower-workforce-copilot-use-cases/raw/refs/heads/master/ResourceFiles/Project_Nexus_survey_results.xlsx`로 이동합니다. 화면 위쪽의 **파일 다운로드(Download file)** 버튼을 선택하여 기기에 저장합니다.

1. 새 브라우저 탭에서 `https://m365.cloud.microsoft.com`의 **Microsoft Copilot** 으로 이동하고 실습용 자격 증명으로 로그인합니다.

1. 메시지가 표시되면 로그인 상태를 유지하는 옵션을 선택합니다.

1. 환영 메시지가 표시되면 건너뜁니다.

1. **Microsoft Copilot** 탐색 창의 **에이전트(Agents)** 섹션에서 **Analyst** 를 선택합니다. 표시되지 않으면 **더 많은 에이전트(More agents)** 를 선택하고, **에이전트 스토어(Agent Store)** 창의 **Microsoft에서 제작(Built by Microsoft)** 섹션에서 **Analyst** 를 선택합니다.

1. **Analyst** 에이전트 창이 표시됩니다. 프롬프트 필드에서 더하기 기호(**+**) 모양의 **원본 추가 및 관리(Add and manage sources)** 아이콘을 선택합니다.

1. 메뉴에서 **이미지 및 파일 업로드(Upload images and files)** 를 선택합니다. **파일 탐색기(File Explorer)** 에서 **다운로드(Downloads)** 폴더로 이동하고 앞서 다운로드한 **Project Nexus Survey Results** 파일을 선택한 다음 **열기(Open)** 를 선택합니다.

1. 프롬프트 필드에서 연결된 Project Nexus Survey Results 파일 옆에 다음 프롬프트를 입력합니다. 영문 입력값은 `Analyze this spreadsheet and tell me the top three trends`입니다.

   ```prompt
   Analyze this spreadsheet and tell me the top three trends
   ```

   ```prompt
   이 스프레드시트를 분석하고 가장 중요한 추세 세 가지를 알려 주세요.
   ```

   > [!NOTE]
   > Analyst가 최종 추세 목록을 만들기 위해 여러 Python 명령을 실행하는 과정을 살펴봅니다. 모든 명령을 실행하여 결과를 집계하고 주요 추세 세 가지를 판단하는 데 1분 정도 걸릴 수 있습니다. 각 명령 아래에는 해당 결과의 설명이 표시됩니다. 아래로 계속 스크롤하여 주요 추세 세 가지를 확인합니다.

1. 각 범주를 더 자세히 살펴보려면 다음 프롬프트를 입력합니다. 영문 입력값은 `What is the average rating for each survey category?`입니다.

   ```prompt
   What is the average rating for each survey category?
   ```

   ```prompt
   각 설문 범주의 평균 평점은 얼마인가요?
   ```

1. Analyst 에이전트의 응답을 검토합니다. 후속 작업을 제안하거나 시각적 비교 자료를 만들지 묻는다면 프롬프트 필드에 **`Yes`(예)** 를 입력하고 제출합니다. 다음 영문 또는 한국어 응답을 사용할 수 있습니다.

  ```prompt
  Yes
  ```

  ```prompt
  예
  ```

  시각적 비교 자료 생성을 제안하지 않으면 다음 프롬프트를 입력합니다. 영문 입력값은 `Create a bar chart comparing the average ratings for Project Satisfaction, Communication Effectiveness, Timeline Adherence, and Overall Experience.`입니다.

   ```prompt
   Create a bar chart comparing the average ratings for Project Satisfaction, Communication Effectiveness, Timeline Adherence, and Overall Experience.
   ```

   ```prompt
   Project Satisfaction, Communication Effectiveness, Timeline Adherence, Overall Experience의 평균 평점을 비교하는 막대형 차트를 만들어 주세요.
   ```

   > [!NOTE]
   > 에이전트 응답과 프롬프트 필드 사이에 큰 빈 공간이 나타날 수 있습니다. 이 경우 위로 스크롤하여 응답을 찾고 페이지 맨 아래로 스크롤하여 프롬프트 필드를 찾습니다. 알려진 표시 문제이며 실습을 수행할 때에는 해결되어 있을 수도 있습니다.

1. 필요하면 위로 스크롤하여 이전 프롬프트의 결과를 검토합니다.

1. 이제 원하는 만큼 Analyst 에이전트로 설문 결과를 분석합니다. 직접 만든 프롬프트를 입력하거나 원하는 분석 유형에 따라 다음 예제를 사용합니다.
   - 정량 분석 프롬프트:
      - `Which category received the highest average rating, and which received the lowest?`

        ```prompt
        Which category received the highest average rating, and which received the lowest?
        ```

        ```prompt
        평균 평점이 가장 높은 범주와 가장 낮은 범주는 무엇인가요?
        ```

      - `How many participants rated the project satisfaction as 4 or higher?`

        ```prompt
        How many participants rated the project satisfaction as 4 or higher?
        ```

        ```prompt
        프로젝트 만족도에 4점 이상을 준 참여자는 몇 명인가요?
        ```

      - `What percentage of participants rated timeline adherence below 3?`

        ```prompt
        What percentage of participants rated timeline adherence below 3?
        ```

        ```prompt
        일정 준수에 3점 미만을 준 참여자의 비율은 얼마인가요?
        ```

      - `Can you identify any correlations between communication effectiveness and overall experience?`

        ```prompt
        Can you identify any correlations between communication effectiveness and overall experience?
        ```

        ```prompt
        의사소통의 효과와 전반적인 경험 사이에 상관관계가 있는지 확인해 주세요.
        ```

   - 정성 분석 프롬프트:
      - `Summarize the most common themes in the comments section.`

        ```prompt
        Summarize the most common themes in the comments section.
        ```

        ```prompt
        의견란에서 가장 자주 등장하는 주제를 요약해 주세요.
        ```

      - `Are there any recurring concerns or suggestions mentioned in the comments?`

        ```prompt
        Are there any recurring concerns or suggestions mentioned in the comments?
        ```

        ```prompt
        의견에서 반복적으로 언급되는 우려 사항이나 제안이 있나요?
        ```

      - `Identify any comments that mention issues with communication or timeline.`

        ```prompt
        Identify any comments that mention issues with communication or timeline.
        ```

        ```prompt
        의사소통이나 일정 문제를 언급한 의견을 찾아 주세요.
        ```

   - 인사이트 및 권장 사항 프롬프트:
      - `Based on the survey data, what are the top three strengths of Project Nexus?`

        ```prompt
        Based on the survey data, what are the top three strengths of Project Nexus?
        ```

        ```prompt
        설문 데이터를 바탕으로 Project Nexus의 가장 큰 강점 세 가지를 알려 주세요.
        ```

      - `What are the key areas for improvement suggested by the participants?`

        ```prompt
        What are the key areas for improvement suggested by the participants?
        ```

        ```prompt
        참여자들이 제안한 주요 개선 영역은 무엇인가요?
        ```

      - `Provide a summary report of the survey findings with actionable recommendations.`

        ```prompt
        Provide a summary report of the survey findings with actionable recommendations.
        ```

        ```prompt
        실행 가능한 권장 사항을 포함한 설문 결과 요약 보고서를 작성해 주세요.
        ```

   - 정량 데이터 시각화 프롬프트:
      - `Generate a pie chart of overall ratings distribution.`

        ```prompt
        Generate a pie chart of overall ratings distribution.
        ```

        ```prompt
        전반적인 평점 분포를 보여 주는 원형 차트를 만들어 주세요.
        ```

      - `Create a radar chart comparing the average ratings across all survey categories.`

        ```prompt
        Create a radar chart comparing the average ratings across all survey categories.
        ```

        ```prompt
        모든 설문 범주의 평균 평점을 비교하는 방사형 차트를 만들어 주세요.
        ```

      - `Plot a histogram of the satisfaction ratings to see their distribution.`

        ```prompt
        Plot a histogram of the satisfaction ratings to see their distribution.
        ```

        ```prompt
        만족도 평점의 분포를 확인할 수 있도록 히스토그램을 그려 주세요.
        ```

      - `Generate a scatter plot to analyze the relationship between Communication Effectiveness and Overall Experience.`

        ```prompt
        Generate a scatter plot to analyze the relationship between Communication Effectiveness and Overall Experience.
        ```

        ```prompt
        Communication Effectiveness와 Overall Experience의 관계를 분석하는 산점도를 만들어 주세요.
        ```

      - `Create a correlation heatmap for all numeric rating categories.`

        ```prompt
        Create a correlation heatmap for all numeric rating categories.
        ```

        ```prompt
        숫자로 평가한 모든 범주의 상관관계 히트맵을 만들어 주세요.
        ```

      - `Make a box plot for each rating category to show the range and quartiles.`

        ```prompt
        Make a box plot for each rating category to show the range and quartiles.
        ```

        ```prompt
        각 평점 범주의 범위와 사분위수를 보여 주는 상자 그림을 만들어 주세요.
        ```

      - `Plot a line graph showing timeline adherence ratings over participants ordered by Participant ID.`

        ```prompt
        Plot a line graph showing timeline adherence ratings over participants ordered by Participant ID.
        ```

        ```prompt
        Participant ID 순서로 참여자를 정렬하여 일정 준수 평점을 보여 주는 꺾은선 그래프를 그려 주세요.
        ```
