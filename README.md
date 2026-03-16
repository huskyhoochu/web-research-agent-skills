# Web Research Agent Skills

Perplexity, Tavily, Brave Search API를 순차 파이프라인으로 오케스트레이션하여 종합 한국어 리서치 리포트를 생성하는 Claude Code 스킬입니다.

`/research <키워드>`로 풀 리포트, `/research <키워드> --brief`로 간략 브리프를 생성합니다.

## 필요 환경변수

| 변수 | 용도 |
|------|------|
| `PERPLEXITY_API_KEY` | AI 요약 및 추론 (Sonar Pro / Sonar Reasoning Pro) |
| `TAVILY_API_KEY` | 정제 검색 및 페이지 콘텐츠 추출 |
| `BRAVE_API_KEY` | 웹/영상/뉴스 URL 수집 |
