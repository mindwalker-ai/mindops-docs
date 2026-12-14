---
title: Alert Pitfalls
description: Why an alert stays quiet when a server is down, shows No Data while the server is fine, or names the wrong server - and how to build alerts that avoid it. Based on how MindOps evaluates alerts and on what went wrong in the field.
---

An alert can look right in the builder and still fail when it matters. Every pitfall on this page happened on real servers, or follows directly from how MindOps evaluates alerts. Read it before you build the alerts for a new client, and again when an alert surprises you.

## How MindOps checks an alert

Once a minute, MindOps runs the alert's query over its **evaluation window** (for example the last 5 minutes) and gets one line (series) per group, for example one per `host.name`. Each line is compared with the threshold, using the match type (**AT LEAST ONCE**, **ALL THE TIME**, **ON AVERAGE**, **IN TOTAL**, **LAST**). Three consequences explain most surprises:

- **A line that is missing is not compared.** A server that stops sending has no line, so a `BELOW` threshold never sees it.
- **"Alert when data stops coming" looks at the whole query.** It fires only when the query returns **no line at all**, not when one of many servers goes quiet.
- **Time comes from the server that sent the data.** A server whose clock is behind sends data that looks old, and old data falls outside the window.

## The alert stays quiet when a server is down

| Pitfall | Why | Do this instead |
|---|---|---|
| "CPU below ..." or "service state below 1" should fire when the server stops | The stopped server has no line: there is nothing to compare | Turn on **Alert when data stops coming** in an alert that watches **one** server (filter `host.name`) |
| One "data stops coming" alert for all servers | It fires only when **every** server stops | One such alert per important server, **or** count the servers: metric `system.cpu.logical.count`, space aggregation **Count**, no group by, **BELOW** the number of servers. Raise that number each time a server is added |
| Web check alert on `httpcheck.status` without a filter on `http.status_class` | The check sends one value per status class (`1xx` to `5xx`), and exactly one of them is 1 whenever the site answers. A site that answers `500` still adds up to 1 | Filter `http.status_class` on `2xx` (and `3xx` if redirects are normal): the value drops to 0 for a wrong answer, a refused connection and a timeout (after 30 seconds). For the reason in the notification, add an alert on `httpcheck.error` **ABOVE** 0: it carries `error.message` |
| Port checks where one port **hangs** (a firewall or a stuck service drops the connection) | Without a time limit, the port check waits for the operating system, about 2 minutes, and **all** ports of the same check wait with it. Every port then shows gaps, which look like No Data | Give each port target a time limit (below). The hanging port then reports `0` within seconds, and the others are not held up |

On builds licensed per node, the built-in **MindOps – node silent** alert covers servers that stop sending logs: see [Monitored Nodes](/mindops-docs/collection-agents/nodes/).

The time limit for a port check is set per target in the agent's module:

```yaml
receivers:
  tcp_check/ports:
    collection_interval: 60s
    targets:
      - endpoint: 127.0.0.1:5432
        dialer:
          timeout: 5s
```

## The alert shows No Data while the server is fine

| Pitfall | Why | Do this instead |
|---|---|---|
| A filter with a wrong attribute name, for example `active_state` instead of `systemd.unit.active_state` | The query finds nothing. There is no error message: the alert just shows **No Data** | Build the query in **Metrics Explorer** or **Logs** first, with the same filter. It must show a line before you turn it into an alert |
| The server's clock is behind | Its newest data looks minutes old, so a short window is empty. The alert switches between **No Data** and **Resolved**, and on **Settings → Nodes** the server turns **Silent** early | See [A server with a wrong clock](#a-server-with-a-wrong-clock) |
| **Alert when data stops coming** after a few minutes, on data that arrives seldom | Logs of a quiet server can be an hour apart. Each gap triggers the alert | Watch quiet servers with a **metric** (sent every minute), not with logs. Set the minutes clearly above the longest normal gap |
| The alert stays **No Data** although the same query in Metrics Explorer shows a line | Seen once in the field; the cause is not known | Open the alert's **History** to note when it started, then turn the alert off and on again (its switch in the alert list). That starts its evaluation afresh without changing the rule |

### A server with a wrong clock

Check it on the server, without changing anything:

```bash
timedatectl | grep -E 'synchronized|NTP service'; date -u
```

Compare `date -u` with a clock you trust. In MindOps, **Metrics Explorer**, **Last 30 minutes**, filter `host.name` = the server: if its line ends some minutes before the right edge of the chart, the server is that much behind.

The fix is the server's clock: tell the owner. Do not set or synchronise a client's clock yourself. Until the owner fixes it, give the alerts for that server an evaluation window clearly larger than the difference, for example **Last 15 minutes** instead of 5 for a server 7 minutes behind, and **Alert when data stops coming** after 20 minutes.

A real outage on that server is then reported that much later. An unsynchronised clock also drifts: measure the difference again after some weeks.

## The alert names the wrong server, or no server

| Pitfall | Why | Do this instead |
|---|---|---|
| "PostgreSQL down" with only `systemd.unit.name = 'postgresql.service'` as filter | Every server with that service is in one line. With **Min**, one stopped database fires the alert, but the notification does not say which server; a server that stops sending is hidden by the others | Filter `host.name` for an alert about one server, or **group by** `host.name` (and the unit, the URL or the endpoint) so that each notification names one server |
| Group by a label with many values (a URL with IDs, a user) | One alert per value: an alert storm | Group by server and service names, not by values that change per request |

## The log alert counts the wrong lines

| Pitfall | Why | Do this instead |
|---|---|---|
| "More than N lines with severity `ERROR`" | Severity comes from the source. Many programs write normal messages to their error output, which the journal and containers record as errors | Look at the lines first (**Logs**, the same filter, one day). Filter on the text of real errors (`body contains ...`) when the severity is not reliable |
| A filter on `systemd.unit` with a name that contains `@`, such as `postgresql@14-main.service` | On servers with a privacy module older than 13-12-2026, such names arrive as `[EMAIL]` | Copy [step 9](/mindops-docs/collection-agents/linux-agent/#9-protect-personal-data) to the server again, then build the filter |
| An alert on the logs of a quiet server | Few lines: a count over a short window is mostly 0 or missing | Use a metric, or a longer window |

## Reading what happened

- **History** of an alert shows each change (**Firing**, **No Data**, **Resolved**). The `lastSeen` value in it is in **UTC**, without a time zone: add your offset (UTC+7 for WIB).
- An alert that switches between **No Data** and **Resolved** every few minutes usually means data arrives late or seldom: a clock behind, or a window shorter than the gaps.

## Test each alert once

An alert that never fired has not been tested. With the owner's permission, in a work window, on **one** server:

| Test | How | Expected |
|---|---|---|
| The server stops sending | `systemctl stop otelcol-contrib`, wait, then `systemctl start otelcol-contrib` | The "data stops coming" alert of that server, or the server count alert, fires within the window plus a few minutes, then resolves |
| A service stops | Only a service the owner agrees may stop for a moment | The service alert fires, then resolves |
| A port or site check fails | Point one check at a port where nothing listens, then back | The check alert fires, then resolves |

Never test by stopping a production web server or database. During planned work, silence the alerts with a [planned maintenance](/mindops-docs/alerts/planned-maintenance-and-routing/) window instead of turning them off.

## Checklist before you hand over

- [ ] Each alert's query shows a line in Metrics Explorer or Logs, with the same filter.
- [ ] Each alert about one server filters or groups by `host.name`.
- [ ] Servers that may stop sending are covered by a "data stops coming" alert per server, or by the server count alert, or by the node-silent alert.
- [ ] Every server's clock was checked ([Plan a Server Integration](/mindops-docs/collection-agents/plan-a-server/)); alerts of servers that are behind have room for it.
- [ ] Quiet servers are watched by metrics, not by log counts.
- [ ] Each alert fired once in a test, and its notification arrived.
