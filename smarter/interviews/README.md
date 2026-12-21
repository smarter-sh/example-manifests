# Interviews

An Interview is a structured conversation that an LLMClient runs before its ordinary chat: a quiz, a survey, an
order, a booking, a form, a triage, a signed attestation, a poll or a checklist. Each file here is one of those
nine modes, so you can try every mode and copy the one that's closest to what you need.

| File                                                                     | Mode          | What it does                                                                |
| ------------------------------------------------------------------------ | ------------- | --------------------------------------------------------------------------- |
| [`prompt-engineering-quiz.yaml`](prompt-engineering-quiz.yaml)           | `quiz`        | A graded quiz, with an easier question after a wrong answer and a rubric    |
| [`learning-path-survey.yaml`](learning-path-survey.yaml)                 | `survey`      | Offers real Microsoft Learn training, which the LLM looks up with MCP       |
| [`coffee-order.yaml`](coffee-order.yaml)                                 | `order`       | A priced menu, with the lines and the total shown before the person confirms |
| [`office-hours-booking.yaml`](office-hours-booking.yaml)                 | `booking`     | Books a tutor's free time, which the LLM looks up with a plugin             |
| [`workshop-application.yaml`](workshop-application.yaml)                 | `application` | A form whose email, number, date and url answers are checked                |
| [`support-triage.yaml`](support-triage.yaml)                             | `triage`      | Routes a support request to billing, operations or support                  |
| [`acceptable-ai-use-attestation.yaml`](acceptable-ai-use-attestation.yaml) | `attestation` | A signed agreement to an acceptable use policy for AI                       |
| [`next-workshop-poll.yaml`](next-workshop-poll.yaml)                     | `poll`        | One anonymous vote each on the next workshop's topic                        |
| [`llmclient-launch-checklist.yaml`](llmclient-launch-checklist.yaml)     | `checklist`   | The checks to make before an LLMClient goes live                            |

An LLMClient names its Interview in `spec.config.interview`. Five of the
[example LLMClients](../llm-clients/) do: `prompt_coach`, `learning_path_advisor` (with the `microsoft_learn`
MCPClient), `coffee_bar`, `office_hours` (with the `office_hours_calendar` plugin) and `help_desk`. The others are
ready for any LLMClient to name.

None of them names a `submit.tool`, so each run's record is saved with the run and goes nowhere else. To send it
somewhere, e.g. an order to a shop or a ticket to an issue tracker, add `submit.tool` with the name of one of the
LLMClient's tools: a plugin's name, or an MCP server's or an extension's tool. Each file's header comment says where
that fits.

Every platform applies them for its admin, so that every account's LLMClients may name them.

Documentation: https://docs.smarter.sh/smarter-resources/smarter-interview.html
