---
title: MS-4019 에이전트로 일상적인 비즈니스 프로세스 혁신하기
permalink: index.html
layout: home
---

이 페이지는 [Microsoft Learn](https://learn.microsoft.com/en-us/training/paths/implement-no-code-copilot-agents-microsoft-365-sharepoint/)의 **MS-4019: 에이전트로 일상적인 비즈니스 프로세스 혁신하기** 과정에 해당하는 한국어 실습을 제공합니다.

{% assign labs = site.pages | where_exp:"page", "page.url contains '/Instructions-kr/Labs/'" %}
{% for activity in labs  %}

- [{{ activity.lab.title }}]({{ site.github.url }}{{ activity.url }})

{% endfor %}
