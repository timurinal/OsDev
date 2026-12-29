# AGENTS.md

## Commit identity (required)

Commit under **your own model identity**, never the human user (timurinal). A git host (Forgejo, GitHub, …) links a commit to an account by its author email.

- DeepSeek -> `git -c user.name=deepseek -c user.email=deepseek@aemy.me commit -m "..."` (or `agent-git-identity deepseek`)
- GLM      -> `glm <glm@aemy.me>`
- Claude   -> `claude <claude@aemy.me>`
- Gemini   -> `gemini <gemini@aemy.me>`
- others   -> `<model-family> <model-family>@aemy.me`

If you are unsure which model family you are, ask before committing.
