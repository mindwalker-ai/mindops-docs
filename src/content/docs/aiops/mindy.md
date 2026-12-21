---
title: Mindy
description: Ask Mindy about your services in plain language - what it can read, how to start a conversation, log file analysis, RCA reports, and the language model settings.
sidebar:
  order: 2
---

Mindy is the MindOps assistant. You ask in plain language, Mindy reads your traces, logs and metrics, and answers **in Indonesian** with what happened, the likely cause, what to do now and which systems are affected. It needs the Mindy service: see [Mindy & AIOps Overview](/mindops-docs/aiops/overview/).

## Open Mindy

- **Mindy** in the left menu opens a full-page conversation.
- The Mindy button in the header opens it as a side panel next to the page you are on.
- **Incidents → open a problem → Analyze with Mindy** starts a new conversation about that problem.

Each user sees only their own conversations.

:::caution[Conversations are not kept]
Conversations are held in the Mindy service's memory. **Restarting the Mindy service deletes every conversation.** Download a report (below) of anything you need to keep.
:::

## What Mindy can read

Mindy answers only from what it reads in MindOps. Each step shows in the conversation as it runs.

| Area | What it reads |
|---|---|
| Services and traces | Recent traces and error traces, one trace in full, a service's metrics over time, the logs of a span |
| Problems | The [Incidents](/mindops-docs/aiops/incidents/) list, recent latency anomalies, a seasonal anomaly check of a service |
| Dependencies | Which service calls which, and what an issue in one service affects (the same calls the [Services view](/mindops-docs/apm/services/) draws as the Service Map) |
| Hosts and Kubernetes | Host CPU, memory and disk; saturated hosts; pods, nodes and workloads |
| Dashboards | The panels of a dashboard you mention |
| Log files | A log file you attach to the conversation |

Mindy only reads. It does not restart, scale or change anything. Ask *how do I fix this?* or *should I restart it?* and Mindy answers with the steps for you or your team to take.

:::caution[Older Mindy versions]
Before the fix of December 2026, a message with words such as *restart*, *fix*, *perbaiki*, *scale* or *rollback* showed a built-in example about services that are not yours, with an approval card. If you see that, update the Mindy service; until then, ask *why* or *what should I check* instead.
:::

## Good questions

- *Why is `checkout` slow in the last 30 minutes?*
- *Which services have the most errors since 09:00?*
- *What depends on `payments-db`?*
- *Is CPU on `app-01` higher than usual?*
- *Summarise the errors in this log file.* (with a file attached)

Mention a service, host or dashboard by name so Mindy reads the right data. Starting from a page (a service, a trace, a dashboard) adds that page as context automatically.

## Analyze a log file

Use **Attach log file** in the message box, up to **10 MB** per file. Before Mindy reads it, the file is masked: card and ID numbers, account numbers, e-mail addresses, phone numbers, tokens and passwords are replaced. IP addresses, host names, trace IDs and timestamps stay, because they are evidence.

## Download a report

**Unduh laporan RCA** (download RCA report) in a conversation saves the conversation's findings and evidence as a file. The report is masked the same way as uploaded log files.

## Language model

Mindy's answers come from a language model. Without one, every question gets the notice *Mindy belum tersambung ke model bahasa* (Mindy is not connected to a language model), and the Mindy service log says `no language model configured` at start. Older versions answered with a built-in example about services that are not yours instead. Configure exactly one of these on the Mindy service:

| Model | Variables |
|---|---|
| Any service with an OpenAI-compatible chat completions API | `MINDOPS_LLM_API_KEY`, `MINDOPS_LLM_BASE_URL` (the API's base address), `MINDOPS_LLM_MODEL` |
| A model you run yourself with Ollama, inside your network | `MINDOPS_OLLAMA_BASE_URL=http://<ollama-host>:11434`, `MINDOPS_OLLAMA_MODEL=<model name>`, `MINDOPS_USE_LOCAL_MODEL=true` |

| Other settings | Variable | Default |
|---|---|---|
| Time limit per model call | `MINDOPS_LLM_TIMEOUT_SECONDS` | `90` |
| Model "thinking" mode | `MINDOPS_LLM_THINKING` | `disabled` (faster); `enabled`, `auto`, or `none` for models that do not support the setting |

The defaults of `MINDOPS_LLM_BASE_URL` and `MINDOPS_LLM_MODEL` point to the provider Mindwalker tested Mindy with; set both to your own provider's values. With `MINDOPS_USE_LOCAL_MODEL=true`, Ollama is used even when an API key is set.

:::caution[Telemetry goes to the model]
With a hosted model, the telemetry Mindy reads to answer a question is sent to that provider unmasked. If that is not allowed for your data, use a model inside your network (Ollama). See [Data and privacy](/mindops-docs/aiops/overview/#data-and-privacy).
:::

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No **Mindy** in the menu | `SIGNOZ_GLOBAL_AI__ASSISTANT__URL` not set on the MindOps server, or not a valid URL | Set it and restart the MindOps server |
| Mindy opens but every request fails | The reverse proxy does not forward `/api/v1/assistant/*` to Mindy, or the Mindy service is down | Check the proxy rule and that Mindy is running |
| Mindy requests fail with 401 while MindOps works | `MINDOPS_SIGNOZ_API_URL` is wrong or not reachable from Mindy | Set it to the MindOps server address as seen from Mindy |
| Every question gets *Mindy belum tersambung ke model bahasa* | No language model configured | Configure a [language model](#language-model) |
| Answers are about services you do not have | An older Mindy version without a language model, or with a message containing *restart* or *fix* | Configure a [language model](#language-model); update Mindy |
| Answers take long or time out | Slow model | Raise `MINDOPS_LLM_TIMEOUT_SECONDS`, keep `MINDOPS_LLM_THINKING=disabled` |
