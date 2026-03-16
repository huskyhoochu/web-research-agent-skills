# Brief Template

Use this structure for quick overviews (`--brief` mode). Fill all sections in **Korean**.
Output uses Slack mrkdwn syntax (not standard Markdown).

```
*{topic} — 브리프*

> {date} | {n}개 소스 참조

*요약*
{synthesized_summary_from_initial_discovery}

*핵심 포인트*
• {point_1}
• {point_2}
• {point_3}

*주요 출처*
• <{url_1}|{title_1}>
• <{url_2}|{title_2}>
```

## Slack mrkdwn Syntax Rules

- **Links**: `<https://example.com|표시 텍스트>` (NOT `[text](url)`)
- **Bold**: `*bold*` (NOT `**bold**`)
- **Headers**: Use `*Header Text*` (bold) — Slack has no heading syntax

## Field Guidelines

- **요약**: 2-3 paragraphs synthesizing the Perplexity overview and Tavily search results
- **핵심 포인트**: 5-8 bullet points covering the most important findings
- **주요 출처**: Top 5-8 most relevant sources with clickable Slack links (`<url|title>`)
- Keep the entire brief under ~500 words
