# Project architecture rules

- Keep editorial article headlines separate from optional `seoTitle` values so search snippets can be concise without changing visible content.
- Keep cPanel-only redirect templates under `deployment/` because subdomain document roots may differ from the main application build.