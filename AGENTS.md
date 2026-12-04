# Project architecture rules

- Keep editorial article headlines, optional `seoTitle` values, and optional direct-answer summaries separate so SERP titles and answer callouts improve without distorting article content.
- Keep cPanel-only redirect templates under `deployment/` because subdomain document roots may differ from the main application build.