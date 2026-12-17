<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Ju Dohyeon — AI Product Engineer" />
</p>

<p align="center">
  <a href="https://portfolio.dohyeon.kr/">Portfolio</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://blog.dohyeon.kr">Blog</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.instagram.com/dev_dohyeon/">Instagram</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/dohyeon-kr">Open Source</a>
</p>

<br />

## AI 에이전트에게 구현을 맡기고, 기준과 검수는 제가 합니다.

시각디자인에서 출발해 프론트엔드를 가장 오래 다뤘고, 지금은 AI 에이전트 여러 개에 일을 나눠 맡겨 웹·앱·서버를 만들고 운영합니다. 에이전트가 혼자 해도 되는 일과 먼저 물어야 하는 일을 나누고, 올리기 전 리뷰 관문과 되돌리는 방법을 먼저 정합니다.

```text
context → bottleneck → learn → build → observe → accumulate
```

### What I optimize for

- **Context before tools** — 기술보다 먼저 사업, 사용자, 시스템의 구조를 이해합니다.
- **Bottlenecks before features** — 반복되는 문제의 발생 조건 자체를 바꾸는 쪽을 선호합니다.
- **Working software before long debate** — 작은 실체를 빠르게 만들어 가부와 감각을 검증합니다.
- **Observable systems** — 로그, trace, VOC, 실제 사용 데이터를 통해 가설을 확인합니다.
- **Accumulation** — 경험을 코드, 문서, 규칙, 자동화, infrastructure로 남겨 다음 실행 비용을 줄입니다.

<br />

## Selected work

<table>
  <tr>
    <td width="74%" valign="middle">
      <a href="https://github.com/dohyeon-kr/free-rider">
        <img src="./assets/free-rider.svg" width="100%" alt="Free Rider — local-first open-source API client" />
      </a>
    </td>
    <td width="26%" align="center" valign="middle">
      <a href="https://dohyeon-kr.github.io/free-rider/">
        <img src="https://dohyeon-kr.github.io/free-rider/free-rider-app-icon.png" width="180" alt="Free Rider app icon" />
      </a>
      <br />
      <sub><strong>ALL FREE / AGPL-3.0</strong></sub>
    </td>
  </tr>
</table>

### Free Rider

서버와 계정 없이 사용하는 **local-first desktop API client**입니다. 공식 기능을 유료 등급으로 잠그지 않는 **All Free** 정책과 AGPL-3.0 오픈소스 모델을 사용합니다.

OpenAPI 명세를 가져와 변경을 검토·선택 반영하고, 환경/변수와 interceptor를 통해 요청 흐름을 제어하며, 컬렉션을 로컬 Git workflow와 연결합니다. MCP를 통해 AI coding agent가 API 작업을 이어받을 수 있는 방향도 함께 확장하고 있습니다.

**Electron · OpenAPI · Git · QuickJS · MCP · VitePress**  
[Repository](https://github.com/dohyeon-kr/free-rider) · [Documentation](https://dohyeon-kr.github.io/free-rider/) · [Releases](https://github.com/dohyeon-kr/free-rider/releases)

<br />

## Toolbox

| Product surface | Systems & data | Delivery & observability | AI & automation |
| --- | --- | --- | --- |
| React, Next.js | Node.js, NestJS | AWS, Docker | OpenAI API |
| React Native, Expo | REST, OpenAPI | GitHub Actions, Jenkins | MCP |
| Electron, Storybook | PostgreSQL, SQLite | Nginx, EAS | Claude Code, Codex |
| TanStack Query, Zustand | Redis, BullMQ | OpenTelemetry, SigNoz | Playwright automation |

<br />

## More than code

디자인을 공부하고 제품을 만들면서, 인터페이스와 코드만이 아니라 **사람이 어떻게 이해하고 사용하며 협업하는지**까지 개발의 일부라고 생각하게 됐습니다. 그래서 작업 과정에서 얻은 판단 기준과 실패, 협업 방식, 기술적 맥락을 꾸준히 글로 남깁니다.

**[blog.dohyeon.kr](https://blog.dohyeon.kr)** — 개발, 제품, 협업, 일하는 방식  
**[portfolio.dohyeon.kr](https://portfolio.dohyeon.kr/)** — 프로젝트와 작업 사례  
**[@dev_dohyeon](https://www.instagram.com/dev_dohyeon/)** — 짧은 개발 콘텐츠와 기록

<br />

<p align="center">
  <sub>Design → Software. Frontend-heavy, system-wide.</sub>
</p>
