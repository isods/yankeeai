# Changelog

<!-- release-notes -->

## v1.0.5 - 2026-12-06

### Changes
- feat(chat): prompt first-run users to download a local model
- fix(rag): report scanned-PDF OCR failures and show one composer entry per upload
- fix(chat): stop sending top_p to Anthropic alongside temperature
- feat(ci): allow publishing pre-built release bundles without rebuild
- fix(chat): route custom OpenAI-compatible endpoints through backend

## v1.0.4 - 2026-12-03

### Changes
- style: auto-format code
- feat(chat): show model attribution only where it changes
- feat(chat): show provider/model badge on assistant messages
- refactor(ollama): stream chat through the backend
- fix(auth): persist rotated desktop tokens after /status refresh
- style: auto-format code
- fix(mcp): close stdio sessions on the event loop that spawned them

## v1.0.3 - 2026-11-29

### Changes
- fix(ollama): route model pulls through backend proxy
- Hint to add an API key when a provider's models are unverified
- Announce detected Gemini key tier and check models in background
- Add model list refresh for OpenAI and Anthropic BYOK keys
- Block paid Gemini models at runtime and reset model access on key change
- Rename Endpoints Library modal to Custom Providers
- Detect Gemini key tier and gate paid models
- docs: standardize .devin skills, SEDD playbook, GitHub templates, and A4 user guide PDF
- docs: add v1.0.2 release notes and annotate user guide screenshots
- docs: update Windows-only user guide with live UI screenshots
- docs: update English user and developer documentation
- fix: close MCP subprocess pipes on stop; fall back to git log for empty release notes

## v1.0.2 - 2026-11-22

### Changes
- fix(backend): wrap long regex and ruff-format image utils for CI lint
- fix(backend): wrap long regex and ruff-format image utils for CI lint
- chore: add .gitattributes and normalize line endings to LF
- fix(backend): wrap long regex and ruff-format image utils for CI lint
- style: auto-format code
- style: auto-format code
- style: auto-format code
- chore: add dev, docs-update, and verify skills
- chore: add e2e browser-test skill with per-feature suites
- fix(frontend): bound auth plugin so a wedged backend cannot block app mount
- fix(rag): filter degenerate image strips from retrieved document images
- docs: update user guide to current UI and drop screenshots
- fix(ci): inject release version into Tauri config generation
- style: auto-format code
- feat(chat): add context-aware transformer tool decision model (#67)
- refactor(frontend): deduplicate modals and clean up unused UI components

## v1.0.1 - 2026-11-21

### Changes
- feat: add multi-api vector search
- Feature/embedded table ingestion
- Query image
- Feature/embedded table ingestion
- Feat/chunking strategies + fix citation
- Fix/desktop sidecar and table formatting
- Query image
- Fix/issues 46 47 48
- Feature/mcp servers integration
- Model recommend
- Feature/mcp server
