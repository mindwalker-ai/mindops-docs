---
title: Trace a PHP Application Without an Extension
description: Add traces and the Services view to a PHP application (including PHP 7 and older code bases) with a small tracer file, without Composer, a PHP extension or a web server restart.
sidebar:
  order: 9
---

The official [PHP instrumentation](/mindops-docs/instrumentation/php/) needs the `opentelemetry` extension and a recent PHP version. Many production servers run older PHP, or cannot install extensions. For those, this page adds a **tracer: two small PHP files** that send **one span per web request** to the local agent. You get the application in **Services** (request count, errors, latency) and one trace per sampled request in **Traces**.

**Before you start:** the [base agent](/mindops-docs/collection-agents/linux-agent/) is installed and healthy. It listens for traces on `127.0.0.1:4318`, which is where the tracer sends them.

| You get | You do not get |
|---|---|
| The application in **Services**: requests, errors (HTTP 5xx and PHP fatal errors), latency | **Database Calls** and the **Service Map** |
| One trace per sampled request, named like `GET /orders/{id}` | Spans inside the request (time spent in functions or queries), and logs linked to a trace |

For those, upgrade to the [extension-based instrumentation](/mindops-docs/instrumentation/php/).

## What is sent, and what is not

**Sent:** HTTP method, the route with numbers and long hashes replaced by `{id}` and `{hash}` (only the first three path segments are kept), response status, duration, and the PHP version.

**Not sent:** query string, IP address, headers, cookies, request body, error messages.

## How it stays safe

- Everything is wrapped in `try/catch`; the tracer prints nothing and does not change PHP's error handling.
- The application includes the tracer with `@include_once`: if the tracer files are removed, the application keeps running.
- The span is sent **after** the response is built, with a 50 ms connect and 100 ms write limit on a local connection. On PHP-FPM the visitor does not wait for it at all; on `mod_php` there is no such call, so a few milliseconds are added to traced requests. Measure this on your server (step 5).
- No web server restart or reload is needed.
- The tracer starts in **test mode**: only requests that carry the header `X-MindOps-Test` are traced. You switch to real traffic in step 5, and back with one command.

:::caution[Anyone who knows the header can trace their own request]
A visitor who sends `X-MindOps-Test` gets a span for that request. No extra data is sent, but it adds volume. If your site is public, have the reverse proxy remove that header from outside traffic before you use this in production.
:::

## 1. Check that the server can run it (reads only)

Use the PHP **that serves the web**, not the command-line PHP: their settings differ.

```bash
php -v | head -1
# Settings of the web PHP (PHP-FPM, mod_php); paths vary by distribution
grep -hnE '^\s*(disable_functions|open_basedir)\s*=' /etc/php/*/fpm/php.ini /etc/php/*/apache2/php.ini /etc/php.ini /etc/php.d/*.ini /etc/php/*/fpm/conf.d/*.ini 2>/dev/null | cut -c1-200
grep -rhnE 'php_(admin_)?value\[(disable_functions|open_basedir)\]' /etc/php*/ 2>/dev/null | cut -c1-200
ss -tln | grep ':4318 ' || echo "agent is NOT listening on 4318"
```

**Expected:**
- `disable_functions` is empty or does **not** contain `stream_socket_client`, `random_bytes`, `json_encode`, `register_shutdown_function`, `http_response_code` or `bin2hex`. If it does, **stop**: the tracer cannot work.
- `open_basedir` is empty, or includes the folder you will use for `DIR` (step 2). If it is set and does not, add that folder to it first.
- A line with `127.0.0.1:4318`.

The tracer needs PHP 7.0 or newer (it uses `random_bytes` and `\Throwable`). It was tested on PHP 8.3 with the built-in web server; **PHP 7.4 and real PHP-FPM or `mod_php` setups have not been tried by us**, so keep to test mode until step 4 passes.

## 2. Install the tracer files

Set the four values for **this application**. `SERVICE` is the name that appears in MindOps; use one name per application, for example `shop-web`.

```bash
SERVICE="shop-web"
NAMESPACE="mycompany"          # groups related services
ENVIRONMENT="production"       # production, staging, ...
RATE="0.1"                     # share of real requests to trace, 0.1 = 10% (used in step 5)
ENTRY="/var/www/shop/public/index.php"   # the file every web request starts in
DIR="/opt/mindops-php"         # where the tracer files go (one folder per application)
```

These variables last only for the current terminal session: if you reconnect between steps, set them again.

Write the two files (this block only writes files; it is safe to run again):

```bash
install -d -m 755 $DIR
cat > $DIR/prepend.php <<'EOF'
<?php
// MindOps: lightweight tracer for PHP 7 (no extension, no Composer). One SERVER span per web request, sent to the local agent
// (OTLP/HTTP JSON, 127.0.0.1:4318) AFTER the response is done. It must never disturb the application: everything is wrapped in
// try/catch, it prints nothing and does not touch the error handler.
// Sent: method, normalized route (numbers and hashes replaced), status, duration, PHP version.
// NOT sent: query string, IP address, headers, cookies, request body, error messages.
(function () {
    if (PHP_SAPI === 'cli' && getenv('MINDOPS_TRACE_CLI') !== '1') {
        return;
    }
    $rate = (float) '__RATE__'; // head sampling: share of requests that are traced (0.1 = 10%); requests with the X-MindOps-Test header are always sent
    $t0 = microtime(true);
    $test = isset($_SERVER['HTTP_X_MINDOPS_TEST']) && $_SERVER['HTTP_X_MINDOPS_TEST'] !== '';
    // A shutdown function registered INSIDE another one runs last, after the application's own shutdown functions.
    register_shutdown_function(function () use ($t0, $test, $rate) {
        register_shutdown_function(function () use ($t0, $test, $rate) {
            try {
                if (!$test && mt_rand(1, 1000000) > (int) ($rate * 1000000)) {
                    return;
                }
                $t1 = microtime(true);
                $status = (int) http_response_code();
                if ($status < 100) {
                    $status = 200;
                }
                $fatal = false;
                $e = error_get_last();
                if ($e !== null && in_array($e['type'], [E_ERROR, E_PARSE, E_CORE_ERROR, E_COMPILE_ERROR, E_USER_ERROR, E_RECOVERABLE_ERROR], true)) {
                    $fatal = true;
                    if ($status < 500) {
                        $status = 500;
                    }
                }
                $method = isset($_SERVER['REQUEST_METHOD']) ? strtoupper((string) $_SERVER['REQUEST_METHOD']) : (string) getenv('MINDOPS_METHOD');
                if (!in_array($method, ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'HEAD', 'OPTIONS'], true)) {
                    $method = 'OTHER';
                }
                $uri = isset($_SERVER['REQUEST_URI']) ? (string) $_SERVER['REQUEST_URI'] : (string) getenv('MINDOPS_URI');
                $path = parse_url(substr($uri, 0, 2000), PHP_URL_PATH);
                if (!is_string($path) || $path === '') {
                    $path = '/';
                }
                $out = [];
                foreach (array_slice(array_values(array_filter(explode('/', $path), 'strlen')), 0, 3) as $s) {
                    if (ctype_digit($s) || preg_match('/\d{4,}/', $s)) {
                        $s = '{id}';
                    } elseif (preg_match('/^[0-9a-f-]{16,}$/i', $s) || strlen($s) > 40) {
                        $s = '{hash}';
                    }
                    $out[] = $s;
                }
                $route = '/' . implode('/', $out);
                $attrs = [
                    ['http.request.method', ['stringValue' => $method]],
                    ['http.route', ['stringValue' => $route]],
                    ['http.response.status_code', ['intValue' => (string) $status]],
                    ['process.runtime.version', ['stringValue' => PHP_VERSION]],
                ];
                if ($test) {
                    $attrs[] = ['mindops.test', ['boolValue' => true]];
                }
                $a = [];
                foreach ($attrs as $kv) {
                    $a[] = ['key' => $kv[0], 'value' => $kv[1]];
                }
                $span = [
                    'traceId' => bin2hex(random_bytes(16)),
                    'spanId' => bin2hex(random_bytes(8)),
                    'name' => $method . ' ' . $route,
                    'kind' => 2,
                    'startTimeUnixNano' => sprintf('%d', (int) ($t0 * 1000000000)),
                    'endTimeUnixNano' => sprintf('%d', (int) ($t1 * 1000000000)),
                    'attributes' => $a,
                ];
                if ($status >= 500 || $fatal) {
                    $span['status'] = ['code' => 2];
                }
                $body = json_encode(['resourceSpans' => [[
                    'resource' => ['attributes' => [
                        ['key' => 'service.name', 'value' => ['stringValue' => '__SERVICE__']],
                        ['key' => 'service.namespace', 'value' => ['stringValue' => '__NAMESPACE__']],
                        ['key' => 'deployment.environment', 'value' => ['stringValue' => '__ENVIRONMENT__']],
                    ]],
                    'scopeSpans' => [['scope' => ['name' => 'mindops-php-lite', 'version' => '1'], 'spans' => [$span]]],
                ]]]);
                if (!is_string($body)) {
                    return;
                }
                if (function_exists('fastcgi_finish_request')) {
                    @fastcgi_finish_request(); // the client does not wait for the span to be sent
                }
                $sock = @stream_socket_client('tcp://127.0.0.1:4318', $en, $es, 0.05);
                if ($sock) {
                    stream_set_timeout($sock, 0, 100000);
                    @fwrite($sock, "POST /v1/traces HTTP/1.1\r\nHost: 127.0.0.1:4318\r\nContent-Type: application/json\r\nContent-Length: "
                        . strlen($body) . "\r\nConnection: close\r\n\r\n" . $body);
                    @fread($sock, 16);
                    @fclose($sock);
                }
            } catch (\Throwable $x) {
                // silent on purpose: the tracer must never disturb the application
            }
        });
    });
})();
EOF
cat > $DIR/prepend-gate.php <<'EOF'
<?php
// MindOps: tracer loader. Active ONLY for requests with the X-MindOps-Test header, or when the file "all" exists next to this one.
if ((isset($_SERVER['HTTP_X_MINDOPS_TEST']) && $_SERVER['HTTP_X_MINDOPS_TEST'] !== '') || is_file(__DIR__ . '/all')) {
    @include_once __DIR__ . '/prepend.php';
}
EOF
chmod 644 $DIR/*.php
```

Put your values into the tracer and check the syntax:

```bash
if [[ $SERVICE =~ ^[A-Za-z0-9._-]+$ && $NAMESPACE =~ ^[A-Za-z0-9._-]+$ && $ENVIRONMENT =~ ^[A-Za-z0-9._-]+$ && $RATE =~ ^(0(\.[0-9]+)?|1(\.0+)?)$ ]]; then
  sed -i -e "s/__SERVICE__/$SERVICE/" -e "s/__NAMESPACE__/$NAMESPACE/" -e "s/__ENVIRONMENT__/$ENVIRONMENT/" -e "s/__RATE__/$RATE/" $DIR/prepend.php
else
  echo "STOP: use only letters, digits, . _ - in the names, and a number from 0 to 1 for RATE"
fi
grep -c '__[A-Z]*__' $DIR/prepend.php
php -l $DIR/prepend.php; php -l $DIR/prepend-gate.php
```

**Expected:** `0` (no placeholder left) and two times `No syntax errors detected`. If the number is not `0`, fix the values and run **both** blocks of this step again.

## 3. Add one line to the application (with backup)

The line goes right after the opening `<?php` of the file in `ENTRY` (after a `declare(...)` line, if the file has one). The block keeps a backup, refuses to change a file that does not start with `<?php`, checks the syntax afterwards, and **restores the backup by itself** if the check fails.

```bash
BKD=/root/mindops-php-backup
mkdir -p $BKD
if grep -q '__[A-Z]*__' $DIR/prepend.php; then
  echo "STOP: step 2 is not finished (placeholders left in prepend.php)"
elif [ "$(head -1 "$ENTRY")" != "<?php" ]; then
  echo "STOP: the first line of $ENTRY is not <?php (not changed)"
elif grep -q 'mindops-trace' "$ENTRY"; then
  echo "already present in $ENTRY (not changed)"
else
  BK=$BKD/$(basename "$ENTRY").before-mindops-$(date +%Y%m%d-%H%M%S)
  cp -a "$ENTRY" "$BK"
  N=1; sed -n 2p "$ENTRY" | grep -q '^declare(' && N=2   # keep declare(strict_types=1) as the first statement
  sed -i "${N}a @include_once '$DIR/prepend-gate.php'; // mindops-trace" "$ENTRY"
  if php -l "$ENTRY" >/dev/null 2>&1; then echo "OK: $ENTRY (backup: $BK)"; else echo "SYNTAX ERROR: restored from backup"; cp -a "$BK" "$ENTRY"; fi
fi
head -3 "$ENTRY"; ls -l "$ENTRY"
```

**Expected:** `OK: ... (backup: ...)`, and the line `@include_once '/opt/mindops-php/prepend-gate.php'; // mindops-trace` sits right after `<?php` (or after the `declare` line). The file keeps its owner and permissions.

:::note[If the application is managed with git]
The working tree now shows this file as modified. Commit the line, or a later `git pull` that touches the file will conflict (`git stash`, `git pull`, `git stash pop` resolves it). A fresh deploy from a repository without the line removes the tracer; the application keeps working.
:::

## 4. Test with the test header

```bash
URL="https://www.example.com/"      # an address of the application
for H in "" "X-MindOps-Test: 1"; do curl -sk -o /dev/null -w "header='$H' HTTP %{http_code}\n" ${H:+-H "$H"} "$URL"; done
```

**Expected:** two **identical** status codes (the same as before your change). Any new `500` means the tracer interferes: go to [Roll back](#roll-back).

Wait about two minutes. In MindOps open **Services**: your `SERVICE` appears. In **Traces**, filter `service.name = <SERVICE>`: one trace per request that carried the header, with `mindops.test = true`, a route like `GET /` and **no** query string. The request without the header produces no trace.

## 5. Trace real requests

When step 4 is clean, switch on sampling for all visitors. Take a baseline first so you can compare:

```bash
for i in $(seq 1 20); do curl -sk -o /dev/null -w '%{time_total}\n' "$URL"; done | awk '{s+=$1; if($1>m)m=$1} END{printf "before: average %.3f s, slowest %.3f s\n", s/NR, m}'
touch $DIR/all
sleep 300
for i in $(seq 1 20); do curl -sk -o /dev/null -w '%{time_total}\n' "$URL"; done | awk '{s+=$1; if($1>m)m=$1} END{printf "after: average %.3f s, slowest %.3f s\n", s/NR, m}'
```

**Expected:** the two averages are in the same range (compare against how much your own response time normally varies, not a single number). In MindOps, **Traces** now shows traces **without** `mindops.test`, about `RATE` of your requests. Watch your PHP and web server error logs for new lines mentioning `mindops-php` or `prepend`.

:::tip[Counts from sampled traces]
With `RATE="0.1"` the request count in **Services** is about 10% of the real number. Use it for trends, latency and error **rate**; use the web server's access log or its [module](/mindops-docs/collection-agents/modules/overview/) for exact counts. A rare error can fall between samples.
:::

If errors rise, latency stays above its normal range, or the logs show new lines about the tracer, **switch back to test mode at once**:

```bash
rm -f $DIR/all
```

## Roll back

| Goal | Command |
|---|---|
| Back to test mode (only the test header is traced) | `rm -f $DIR/all` |
| Stop tracing at once (the line stays, harmless) | `rm -f $DIR/prepend.php $DIR/prepend-gate.php` |
| Remove the line from the application | `cp -a /root/mindops-php-backup/<backup file> "$ENTRY"` (the file name is printed by step 3), or delete the line containing `mindops-trace` |
| Remove everything | `rm -rf $DIR`, after removing the line |

Traces stop within seconds.

## Several applications on one server

Repeat steps 2 and 3 for each application with its own `SERVICE`, `ENTRY` and `DIR` (for example `/opt/mindops-php-shop` and `/opt/mindops-php-api`). Each folder has its own `all` file, so you switch applications on one at a time.
