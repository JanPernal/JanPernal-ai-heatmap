# JanPernal-ai-heatmap

AI usage cost heatmap powered by [ai-heatmap](https://github.com/seunggabi/ai-heatmap).

![AI Heatmap](https://JanPernal.github.io/JanPernal-ai-heatmap/heatmap.svg)

## Usage

```bash
npx --yes clear-npx-cache && npx --yes ai-heatmap@latest update
```

### Cron (daily update)

```bash
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-xxx
GH_TOKEN=ghp_xxx

0 0 * * * npx --yes clear-npx-cache && npx --yes ai-heatmap@latest update
```

## [Dynamic SVG (by Vercel)](https://JanPernal-ai-heatmap.vercel.app/)

![AI Heatmap](https://JanPernal-ai-heatmap.vercel.app/api/heatmap?theme=blue&colorScheme=dark)

```bash
npx --yes clear-npx-cache && npx --yes ai-heatmap@latest deploy
```
