# Interviews

An Interview is a structured conversation that an LLMClient runs before its ordinary chat: a quiz, a survey, an
order, a booking, a form, a triage, a signed attestation, a poll or a checklist. The files here show four of those
nine modes. The other five are in [Stackademy](https://github.com/smarter-sh/stackademy/tree/main/data/manifests/website/interviews),
the fictional code academy whose student website uses them, with its own courses, instructors and database.

| File                                                                       | Mode          | What it does                                                                 |
| -------------------------------------------------------------------------- | ------------- | ---------------------------------------------------------------------------- |
| [`coffee-order.yaml`](coffee-order.yaml)                                   | `order`       | A priced menu, with the lines and the total shown before the person confirms |
| [`support-triage.yaml`](support-triage.yaml)                               | `triage`      | Routes a support request to billing, operations or support                   |
| [`acceptable-ai-use-attestation.yaml`](acceptable-ai-use-attestation.yaml) | `attestation` | A signed agreement to an acceptable use policy for AI                        |
| [`llmclient-launch-checklist.yaml`](llmclient-launch-checklist.yaml)       | `checklist`   | The checks to make before an LLMClient goes live                             |

Stackademy's are a graded quiz (`prompt_engineering_quiz`), a survey whose choices the LLM looks up in its course
catalogue (`learning_path_survey`), a booking of an instructor's office hours (`office_hours_booking`), a workshop
application (`workshop_application`), a poll (`next_workshop_poll`), and an order whose cart sells its courses from a
Catalog, with a promo code validator, a quote and a submit tool (`stackademy_enrollment`).

An LLMClient names its Interview in `spec.config.interview`. Two of the [example LLMClients](../llm-clients/) do:
`coffee_bar` and `help_desk`. The others are ready for any LLMClient to name.

None of them names a `submit.tool`, so each run's record is saved with the run and goes nowhere else. To send it
somewhere, e.g. an order to a shop or a ticket to an issue tracker, add `submit.tool` with the name of one of the
LLMClient's tools: a plugin's name, or an MCP server's or an extension's tool. Each file's header comment says where
that fits.

Every platform applies them for its admin, so that every account's LLMClients may name them.

Documentation: https://docs.smarter.sh/smarter-resources/smarter-interview.html
