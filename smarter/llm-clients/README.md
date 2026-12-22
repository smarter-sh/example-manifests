# LLMClients

Example LLMClients, from a minimal one, [`llmclient-simple.yaml`](llmclient-simple.yaml), and pass-throughs to
OpenAI, Google AI and Meta AI, to assistants that combine plugins, MCPClients, extensions and Guardrails: a customer
support agent, a research analyst, a repository explorer, a math tutor, a Smarter developer, and
more. [`llmclient-smarter-chat-demo.yaml`](llmclient-smarter-chat-demo.yaml) shows off what the chat window displays:
animated SVG artwork, mermaid diagrams and charts, math, code, JSON, CSV tables, manifests, GIFs, audio and video.

Two of them start each new chat with an [Interview](../interviews/): `coffee_bar` with an order from a priced menu,
and `help_desk` with a triage that routes each request to a team.

The LLMClients of a school, which teach and serve students, are in
[Stackademy](https://github.com/smarter-sh/stackademy/tree/main/data/manifests), the fictional code academy: a
prompt engineering coach with a graded quiz (`prompt_coach`), a learning path advisor (`learning_path_advisor`), an
office hours desk (`office_hours`), a study tutor that A/B tests its own system prompt (`study_tutor`), an enrollment
desk (`stackademy_enrollment`), and a data analyst that writes SQL against Stackademy's database (`data_analyst`).

[`llmclient-travel-inspiration.yaml`](llmclient-travel-inspiration.yaml) learns what each visitor likes from their
likes and dislikes (`spec.config.profile`), and shows them first the places and photographs like those they liked, for
visitors whose page says that they agreed.

They name resources by name, and every one of them is in this repository (plugins, MCPClients, Guardrails) or is one
of the platform's built-in Providers. Some also list Smarter Extensions, e.g. `weather` or `calculator`, which the
platform installs from the Smarter extensions registry: an LLMClient whose extensions aren't installed is skipped,
with a warning, rather than applied.

Every platform applies them for its admin, and deploys them, except in a local development environment, where they're
only applied. Each new account gets its own copy. An LLMClient that already exists keeps its `deployed` value.

Four are the exception. They are staff-only (`spec.config.prompt.staffOnly: true`): only the platform's staff, the
staff users of the Smarter account, can see them, and they are applied to the Smarter account only, never copied into
another account, and never deployed.

- [`llmclient-smarter-sysadmin.yaml`](llmclient-smarter-sysadmin.yaml), because its `smarter_operations` MCPClient
  reads the platform's pod logs and its users' accounts.
- [`llmclient-smarter-doodle-editor.yaml`](llmclient-smarter-doodle-editor.yaml) and
  [`llmclient-smarter-doodle-artist.yaml`](llmclient-smarter-doodle-artist.yaml), which the platform's own code
  prompts: they choose and draw the doodle of the day on the web console's sign-in page. The editor answers with
  JSON, and the artist with SVG.
- [`llmclient-smarter-llm-price-checker.yaml`](llmclient-smarter-llm-price-checker.yaml), which the platform's own
  code prompts every week with an LLM provider's pricing page: it answers with each model's standard price, as JSON,
  which keeps the platform's LLM prices up to date.

The Stackademy LLMClients, which use a private database through a SqlPlugin, are in their own repository,
https://github.com/smarter-sh/stackademy.

Documentation: https://docs.smarter.sh/en/latest/smarter-resources/smarter-llmclient.html
