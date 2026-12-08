# LLM Analytics Dashboard

A Streamlit dashboard that shows how much of a website's traffic comes from AI assistants such as ChatGPT, Claude, Perplexity, Gemini and Copilot. It reads Google Analytics 4 and Google Search Console, tags the visits that come from AI sources, and charts them over time.

## Run it

```bash
git clone https://github.com/vbghiregrowth/llm-analytics-dashboard.git
cd llm-analytics-dashboard
pip install -r requirements.txt
cp .env.example .env   # add your own Google credentials
streamlit run app.py
```

See [setup_guide.md](setup_guide.md) for the Google Analytics and Search Console setup. You supply your own credentials; keep them out of git (`.gitignore` already excludes `*.json` key files).

## Limits

- It only sees visits whose referrer identifies an AI source. Some AI visits arrive with no referrer and are not counted.
- It reports traffic you already received. For whether AI assistants recommend you at all, see AI Visibility Check below.

## Related tools by AgentDee

- [SEO Lite Checker](https://github.com/vbghiregrowth/seo-lite-checker): Free SEO and AI search (AEO/GEO) audit, 16 fixes per site
- [AI Visibility Check](https://github.com/vbghiregrowth/ai-visibility-check): Does ChatGPT, Gemini or Claude recommend a business? Branded PDF report
- [AgentDee Social Listening](https://github.com/vbghiregrowth/agentdee-social-listening): Self-hosted social listening for AI agents

Built by [AgentDee](https://agentdee.ai).
