# Repository Security, Secret Hygiene & OWASP Guardrails

## 1. Standard .gitignore Rules
.env
.env.*
!.env.example
__pycache__/
*.pyc
.venv/
*.log
secrets/

## 2. Standard .env.example Template
APP_ENV=production
API_SECRET_KEY=replace_with_random_32_char_secret
LLM_API_KEY=replace_with_provider_key
QDRANT_URL=[https://your-cluster.qdrant.io](https://your-cluster.qdrant.io)
QDRANT_API_KEY=replace_with_qdrant_key

## 3. Pre-Push Security Checklist
* [ ] Run `git status` and `git diff` to verify zero `.env` files or raw tokens are staged.
* [ ] Validate external webhook payloads with Pydantic schemas and HMAC signatures.
* [ ] Enforce OWASP LLM01 prompt-injection filtering and output bounds on AI endpoints.
