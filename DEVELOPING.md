# Developing & integrating

This document covers `bundeswahlleiterin-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the command-line
tool, start with the **[README](README.md)** and **[Usage.md](Usage.md)** instead.

The package ships both a CLI (`bundeswahl`) and a typed API client
(`BundeswahlClient`) for the Bundeswahlleiterin open-data files (Bundestagswahl
2025), served as CSV by `www.bundeswahlleiterin.de`.

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https`
  (no axios, no fetch polyfill) and a **hand-rolled, dependency-free CSV parser**
  (no `csv-parse`, no `papaparse`).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Typed & parsed** — `ResultRow` / `Party` / `Wahlkreis` shapes over the CSV, with
  counts and percentages parsed to numbers (`null` for empty/`–` cells).
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every
  HTTP response mocked. The CSV parser has its own edge-case suite.

## The one thing to know: it's CSV files, not a REST API

The Bundeswahlleiterin publishes each election's results and reference data as
**CSV files** under an open-data page. There is no JSON API. The files are:
semicolon-delimited, UTF-8 **with a BOM**, German decimals (comma), with a
multi-line human-readable **preamble** before the header row. The results (`kerg2`)
sit at a stable directory path; the reference files (parties, Wahlkreise,
Strukturdaten) are behind opaque `dam/jcr/<uuid>` paths that are fixed for a
completed election, so they are **pinned** in `client.ts` (`BTW2025`).

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
bundeswahl --help
```

## Library usage

```ts
import { BundeswahlClient, BundeswahlParseError } from "@maschinenlesbar.org/bundeswahlleiterin-cli";

const client = new BundeswahlClient();

// Results are filtered client-side (the CSV is a whole dataset)
const zweitstimme = await client.results({ areaType: "Bund", vote: 2, groupType: "Partei" });
zweitstimme.sort((a, b) => (b.prozent ?? 0) - (a.prozent ?? 0));
for (const r of zweitstimme) console.log(r.gruppenname, r.prozent);

const wahlkreise = await client.wahlkreise({ land: "Bayern" });   // 47 rows
const structure = await client.structure({ wahlkreis: "Kiel" });  // one column→value map
const { columnNumbers } = await client.structureTable();            // column → its Spalten-Nr.

try {
  await client.parties();
} catch (err) {
  if (err instanceof BundeswahlParseError) console.error(err.message);
}
```

### Client options

```ts
new BundeswahlClient({
  baseUrl: "https://www.bundeswahlleiterin.de",
  timeoutMs: 15_000,
  maxRetries: 3,               // 429 / 503 and resets are retried (Retry-After, else linear backoff)
  maxResponseBytes: 50 << 20,
  userAgent: "my-app/1.0",
  transport: customTransport,
});
```

Every client option, every filter of `results`, `wahlkreise` and `structure`, and every
`parseCsv` option may be given as `undefined`, which means the same as leaving it out (the
default). The types say so (`?: T | undefined`), so a consumer compiled with
`exactOptionalPropertyTypes` can write `{ baseUrl: process.env.BUNDESWAHL_BASE_URL }`
(`packages/client/test/types.test.ts` compiles such a consumer).

`baseUrl` is checked in the constructor with `validateBaseUrl` (exported; the rules are
`baseUrlProblem` in `validate.ts`, the same function the CLI's `--base-url` parser calls)
on the raw value, before trailing slashes are stripped: a blank value, surrounding
whitespace (which `new URL()` would trim silently), a control character, a scheme other than
http(s), a query or fragment, a backslash (WHATWG reads it as `/` and ends the host there:
`https://u:pw@a.example\@b.example` sends `u:pw` to a.example), a scheme not followed by
exactly `//` and the host (`http:host`, `http:/host`, `http:///host`, which WHATWG repairs into
`http://host` silently), or a `%` in the userinfo that isn't an escape (Node would fail to decode it
for the Authorization header at request time; write `%25`) throws
`BundeswahlValidationError` (`Invalid baseUrl: <reason>`). Only an omitted `baseUrl`
selects the default host. Requests go to the base URL as WHATWG parses it
(`new URL(baseUrl).href` without trailing slashes): the host lower-cased, a default port
dropped, the path percent-encoded where WHATWG does it, so a transport that reads the URL as
text reaches the host every check names. `credentialsIn` reads a userinfo where WHATWG does:
after the slashes and backslashes a special scheme skips (`http:///u:pw@h`), up to a backslash.

A `user:password@` in the base URL (a mirror behind a login) never reaches the CLI's
output. `credentialsIn(value)` finds the exact userinfo of a URL, parseable or not, and
`redactCredentials(text, list)` replaces each `secret@` with `***@`; `redactUrl` falls
back to them for a value that doesn't parse. Only a URL with a scheme counts (a bare
`a:b@c` is a file name, a party name or a User-Agent as often as a credential), except as
the `--base-url` value, which is read as if it had one; it is found anywhere in an argument
(`urlsWithin`: each `://` found with indexOf and its scheme by walking back, so the search is
linear; at most 64 per argument), not only at its start: a padded `" https://user:pw@host"`, one after a dash,
a control character or inside a phrase reached the filter, `-o` and `--user-agent` refusals,
the `-o` note and commander's echo. Its percent-encoded form with the `@` (as a request URL
carries it) is replaced too. As a backstop, the userinfo of every URL in a stdout text is
replaced by `***` (`redactUrlUserinfo`, client `errors.ts`): one linear pass over the text, a
URL glued onto the one before it (`https://host://u:p@h`) included; the scheme regex it replaced
was quadratic on a run of scheme characters in an answer.
`run()` starts with `withRedactedOutput(deps, argv)`, which collects the credentials of
every argument (and of the value part of `--opt=value`, `redactionFor`) and redacts
every line printed on stdout and every log record on stderr — commander's usage errors
echo rejected values (`argument '…' is invalid`, `unknown command '…'`, `too many
arguments … got 1: …`). The forms a server echoes a userinfo back in are replaced too:
the `Basic` value and the decoded `user:password` on stdout and stderr, the password
alone (4 characters or more) on stderr only, since it may well occur in the data. A
userinfo without a password (`https://TOKEN@host`, `https://TOKEN:@host`, which Node sends
as Basic `TOKEN:`) is a token: its forms are the Basic value of `TOKEN:`, `TOKEN:` and the
token alone, replaced the same way. The log replaces them in each record's *message*, before the record is cut and escaped, and
writes it to the raw stderr: the frame (time, level, topic) is never touched, and a
password with DEL, C1 or bidi characters is matched in its raw form.
`apps/cli/test/conformance-p1-cli-redaction.test.ts` checks ten passwords in seven URL shapes at
nine argv positions (the schemeless shape as the `--base-url` value only).

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

A plain-`http:` base URL gets a warning, not a refusal. `cleartextProblem(baseUrl,
secrets)` (engine, exported) returns one sentence naming the host (`url.host`, never the
userinfo) and what travels unencrypted — the base URL's credentials when it carries
userinfo — or `undefined` for `https:`, an unparseable URL and loopback hosts
(`localhost`, `127.0.0.0/8`, `::1`). The CLI's `action()` wrapper (`shared.ts`,
`warnOnCleartext`) logs it once per run as a `WARN` record of `bundeswahl.http` on stderr, after the
options are parsed and before the first request; `--help`, `--version` and usage errors
never get there. `apps/cli/test/conformance-p20-cleartext-warning.test.ts` checks it.

The library keeps them out of what a caller logs, too. The engine holds the base URL in
a real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
never show it) next to its userinfo, raw and percent-decoded, and the forms a server
echoes it back in (the `Basic` value, the decoded `user:password`, the password alone
from 4 characters, and for a userinfo without a password the user name, a token, in the same
forms: `echoedCredentialForms`), and scrubs them from error bodies
(`BundeswahlApiError.body`/`detail`), transport error text and the `cause` chain. The forms
are also matched percent-encoded, and the userinfo also as WHATWG writes it in the request URL
(`p%22%C3%A4` for a typed `p"ä`). An error body that is JSON spelling a credential with escapes
(`\"`, `\u00e4`), which the scrub of the text as sent misses, is kept as its decoded JSON written
again with the credential scrubbed (`scrubBody`), and the `detail` snippet is cut from that body:
`sanitizeServerText` of its first 16 384 characters, then 200, so a 16 MB error page costs
neither seconds nor the heap.
A value the client quotes from a 2xx answer into a parse error (a CSV cell, a header name, a
charset) goes through `RequestEngine.quoteServerValue`: scrubbed first, then quoted as
`quoteValue` does (JSON-quoted, invisible characters escaped, cut at 500 characters). `BundeswahlApiError.url` is the request URL with its userinfo redacted. Whatever
a custom transport throws (a string, fetch's `TypeError` naming the URL) reaches the
caller as a `BundeswahlNetworkError` with the original, scrubbed, as its `cause`.
`apps/cli/test/conformance-p2-library-redaction.test.ts` checks the client, nine failing
transports and five rejected base URLs.

`userAgent` and every `defaultHeaders` value are checked in the constructor with
`assertHeaderValue` (exported; the rules are `headerValueProblem` in `validate.ts`, the
same function the CLI's `--user-agent` parser calls). Only an omitted `userAgent` selects
the default; `""` is an error, as `--user-agent ""` is in the CLI.

`429`/`503` are retried up to `maxRetries` (`0`–`10` in the CLI). Each retry waits
`retryDelayMs * attempt` (200 ms by default), or the response's `Retry-After` —
delay-seconds or an IMF-fixdate HTTP-date, parsed by `parseRetryAfter` — when that is
longer. **Retries never burst**: a `Retry-After` can make a wait longer, never shorter, so
`Retry-After: 0` or a date in the past no longer sends the retries back to back. A
`Retry-After` longer than `MAX_RETRY_AFTER_MS` (30 s) is not retried: the
`BundeswahlApiError` surfaces at once, says so, names the requested wait and carries it as
`retryAfterMs`. `apps/cli/test/conformance-p6-retry-policy.test.ts` checks both. A reset connection (`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's
`UND_ERR_SOCKET`, anywhere in the `cause` chain) is retried like a 503, after
`retryDelayMs * attempt`; a refused connection, a DNS failure and a timeout are not.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`bundeswahl.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `packages/client/test/retry-hook.test.ts`, `apps/cli/test/retry-log.test.ts`.

**Custom transports.** `timeoutMs` and `maxResponseBytes` hold for every transport, not
only the built-in one: the engine races the call against its own deadline and passes an
`AbortSignal` in `HttpRequest.signal` (hand it to `fetch(url, { signal })`) that fires then,
with the engine's timeout error as its reason (the built-in transport stops with that reason, and
for a signal some other caller aborted, the MCP server's tool call: its deadline, a cancellation,
it says "Request aborted by its caller before it finished", never a timeout it didn't have), and
it checks the size of the body it gets back. A transport may return its headers as a fetch `Headers`
object, a `Map` or a record with names in any case (`Retry-After` is read from all of
them), and its body as a `Buffer`, any ArrayBuffer view (fetch's `Uint8Array`) or an
`ArrayBuffer`, from any realm. Whatever a transport throws or returns that isn't a
response (a string body, no status) becomes a `BundeswahlNetworkError`. The built-in transport
joins the chunks of a body as they arrive (every 1024 chunks or 64 KiB), so its memory follows
the bytes received, not the number of chunks a server sends them in.
`apps/cli/test/conformance-p5-transport-contract.test.ts` checks this with a never-answering
transport, `fetch` against a silent server, a 2 MiB body and every body and header shape.

### Methods (one per dataset)

| Method | Dataset | Returns |
|---|---|---|
| `results(query?)` | kerg2 | `ResultRow[]` — filter by `areaType`/`area`/`party`/`vote`/`groupType` |
| `parties()` | btw25_parteien | `Party[]` |
| `wahlkreise({ land? })` | btw25_wahlkreisnamen | `Wahlkreis[]` |
| `structure({ wahlkreis?, includeAggregates? })` | btw2025_strukturdaten | `StructureRow[]` (column→value map; `includeAggregates: true` keeps the 17 Land/Bund summary rows; anything but a boolean is a `BundeswahlValidationError`) |

The dataset paths are exported as `BTW2025` for reference.

**Character set.** `getText` decodes a body by the `charset` its Content-Type declares;
without one (the host declares none) as UTF-8, the pinned files' encoding. An unknown label
and a UTF-8 body labelled as a single-byte charset (which would garble every umlaut) are each
a `BundeswahlParseError`. Bytes that aren't valid in the charset (a re-pin to a Latin-1
variant, a corrupted byte) are replaced with U+FFFD and never silently: the engine option
`onWarning(message)` is told how many and for which request (`GET <url>: 1 character of the
answer was not valid text (invalid bytes in its character set) and replaced with U+FFFD.`),
which the CLI logs as a `WARN` record of `bundeswahl.api`. One bad byte never sinks a whole
file (D2 of the 2026-10-21 fix plan); a throwing hook is ignored. The media type itself is ignored: the host serves
the CSVs as `text/csv`, `text/plain` or `application/octet-stream`. The client asks for no
compression (it sends no `Accept-Encoding`), so a compressed body — a `Content-Encoding`
other than `identity`, or gzip data without one — is a server or proxy compressing anyway:
a `BundeswahlParseError` that says so, rather than a misleading charset diagnosis. A body too
large to become one string (512 MB and more, possible only with `maxResponseBytes: 0` or
`--max-response-bytes 0`) is a `BundeswahlParseError`, `GET <url>: the answer is too large to
read as text (N bytes; the longest string is 536870888 characters).`, from any of the decodes
(the UTF-8 check of a single-byte label, the strict one, the replacing one), not a plain
`Error` ("Unexpected error" in the CLI); only the first 64 KiB of an undecodable body are read
to tell an HTML page. An error status with such a body keeps its `BundeswahlApiError`, without
the body.

## The CSV parser

[`csv.ts`](packages/client/src/csv.ts) is a small, dependency-free parser:

- **`parseCsvRows(text, delimiter=';')`** — an RFC-4180-ish tokenizer: it strips the
  UTF-8 BOM and understands double-quoted fields, `""` escapes, and delimiters/
  newlines inside quotes (more than these files need, but correct if a field ever
  contains a `;`). A trailing newline does not produce a spurious empty row. It stops with a
  `BundeswahlParseError` past `MAX_CSV_ROWS` (200 000 rows, blank lines included) or
  `MAX_CSV_CELLS` (4 000 000 cells), both exported: far more than the largest published file
  (kerg2, about 15 600 rows of 19 cells), and each row is an allocation, so a 4 MB answer of
  line breaks no longer aborts a 512 MB heap (`apps/cli/test/hostile-answers.test.ts`). A
  field of many pieces (each `""` escape ends one) is joined every 16 384 pieces (`TextBuilder`),
  so a cell of millions of escapes costs its text, not a string and a slot per escape.
- **`parseCsv(text, { headerColumns })`** — skips the human-readable preamble to
  the header row, the first row that contains at least half (and at least two) of the
  expected column names in any position (`headerMatchThreshold`), then returns
  `{ header, rows }` with fully-empty rows dropped. The older `headerFirstCell` option
  (the first row whose first cell equals a name, e.g. `"Wahlart"`) is still there, but
  the client no longer uses it: it broke on a reorder that moved the first column.
- **`rowsToObjects(parsed)`** — keys cells by header name (used for the
  dynamic-columned Strukturdaten).
- **`parseGermanNumber(s)`** — comma-decimal → JS number, `null` for empty/`-`/`–`;
  anything else (`0x10`, `1e3`, `1,2,3`) throws a `BundeswahlParseError` rather than
  guessing or reading as `null`. So does a number with more than 15 significant digits
  (`MAX_SIGNIFICANT_DIGITS`; the integer part's leading zeros and the fraction's trailing
  zeros don't count, the fraction's leading zeros do): a double carries 15 digits exactly,
  so a 20-digit count would come back rounded. The message names the cell (cut with
  `cutForMessage`), never the rounded value; the real counts (≈ 61 million) and the
  six-decimal shares are far below the cap. It reads `16.413` as 16413 (a thousands dot), so
  `results()` first checks each number column's convention: unless the column shows
  thousands dots elsewhere (a grouped value that can't be a decimal, and no value of 1000
  or more without them), a one-dot, three-digit value is ambiguous — 16.413 in an
  English-locale re-export — and a `BundeswahlParseError` naming the cell.

The client finds each dataset's header and maps its columns by name (not fixed
position), so the parsing survives a column being added or reordered — the first column
included. A header that repeats a column name is
rejected with a `BundeswahlParseError` in every dataset, since a lookup by name would
silently pick one of the two, and so is a header that lacks a column the mapper reads
(a renamed `Anzahl` would otherwise make that field `null` in every row, and a renamed
`LAND_ABK` would make `--land BY` return `[]`). The published files are rectangular, so
a data row with more or fewer cells than the header is rejected too: that is a body cut
off mid-row, whose last number may be cut at its decimal comma. A `Gebietsart` outside `Bund`/`Land`/`Wahlkreis` (a case variant
such as `BUND` is read as its level) and a `Stimme` other than `1`, `2` or empty are parse
errors naming the cell: a relabelled level would otherwise make `--area-type` match nothing
and answer `[]` with exit 0.

**Completeness.** A body cut inside a row fails the rectangular check; a body cut at a row
boundary, or a file that is only its header, is caught by each dataset's own structure,
so it is a `BundeswahlParseError` instead of partial data or `[]` with exit 0:

- `results` (kerg2): every area ends with its two "Übrige" rows, so the file's last row is
  an "Übrige" Zweitstimme row; every area has exactly one "Wahlberechtigte" row, and they
  add up — the Bund's is the sum of the 16 Länder's, each Land's the sum of its
  Wahlkreise' (`UegGebietsnummer`). A cut at an area boundary breaks a sum. A file with more
  than 16 Länder or 299 Wahlkreise (`BTW2025_WAHLKREISE`) is refused before any sum, and the
  Wahlkreise are summed per Land in one pass, so a hostile answer of many areas costs linear
  time (a scan per Land held 80 000 of them for 20 s, after the body had arrived). Every
  Wahlkreis names someone in its `Gewählt` column (the party elected there, or "–" when the
  winner got no seat): an emptied column read as "no seat" in every Wahlkreis.
- `parties`: the list ends with the "Übrige" group (`Gruppenart_XML` `UEBRIGE`).
- `wahlkreise`: the file has no closing row, so the election's own size is the check:
  Wahlkreise 1–299 (`BTW2025_WAHLKREISE`), each once.
- `structure`: the file ends with the national "Insgesamt" row (`Wahlkreis-Nr.` 999), and
  it has a row for each of the Wahlkreise 1–299, once: a file without one answered that
  Wahlkreis as not existing.

The test fixtures are complete in this sense (`packages/client/test/fixtures.ts`).

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/bundeswahlleiterin-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/bundeswahlleiterin-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/bundeswahlleiterin-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { BundeswahlClient } from
  "@maschinenlesbar.org/bundeswahlleiterin-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/bundeswahlleiterin-client/internal/engine`) for
  what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and
  fixtures from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    csv.ts       # dependency-free CSV tokenizer + parser + German-number helper
    types.ts     # ResultRow / Party / Wahlkreis / StructureRow + ResultsQuery
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, getText (declared charset, else strict UTF-8; HTML/empty guards), errors
    errors.ts    # BundeswahlError / …ApiError / …NetworkError / …ValidationError / …ParseError
    validate.ts  # input rules as pure `…Problem` functions + assertValid (shared with the CLI)
    client.ts    # BundeswahlClient — results/parties/wahlkreise/structure (+ BTW2025 paths)
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr, the -o file: OutputFiles/nodeFiles), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # datasets.ts — one command per dataset
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Closed pipes.** The bin shim installs `handleOutputErrors()` (`io.ts`) before `run()`:
an EPIPE on stdout (`| head`, a `jq` that exits early) exits 0 quietly — it used to print
an unhandled-EPIPE stack trace and exit 1; an EPIPE on stderr is ignored, so a failed run
keeps its own exit code; any other stdout write error is an ERROR record of
`bundeswahl.output` (`Could not write to stdout: …`, in the format argv asks for:
`processLogger`) and exits 1. stdout redirected to a regular file (`> out.json`) is written with
every byte checked (`stdoutWriter`, `writeAll`): Node's stream wrote it with one `writeSync` and
ignored a short count, so a file-size limit or a full disk cut the output short with exit 0; now
the failure (EFBIG, ENOSPC) is stdout's `error`, that same ERROR record, and exit 1.
`apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built bin for both.

**Two seams make the whole thing testable in-process (no subprocesses):**
`Transport` (the single HTTP function; tests inject a mock returning canned CSV) and
`CliDeps` (a client factory + I/O object; `run.ts` returns an exit code instead of
calling `process.exit`).

### Error types

[`errors.ts`](packages/client/src/errors.ts): `BundeswahlApiError` (non-2xx, carries
`status`/`detail`, with `isRetryable`/`isNotFound`), `BundeswahlNetworkError`
(transport failure/timeout; its message names the request, `GET <url> failed: <reason>` with
the userinfo redacted and `(after N retries)` when there were some, for a timeout, the size
cap, a refused connection, a DNS failure and a reset alike, and the original error is its
`cause`), `BundeswahlParseError` (the body was not CSV — usually
an HTML page — or not the expected file; its message names the request the same way,
`GET <url>: …`, userinfo redacted, from `RequestEngine#describeUrl`, for the engine's checks
and the client's: `GET <url>: Malformed CSV: data row 8 has 5 cells, …`), and `BundeswahlValidationError` (a client-side usage error, raised
before any request: a base URL that is blank, has surrounding whitespace, is not http(s)
or has a query/fragment, a numeric
option outside its range, a `userAgent` or `defaultHeaders` value that is blank or holds
a control character (CR/LF included), DEL or a character above U+00FF (and a
`defaultHeaders` name that is not an HTTP token), an unknown `areaType`, a `vote` other than `1`/`2`, a
text filter that could only match nothing (`textProblem`, exported: blank, only invisible
characters or combining marks, a lone surrogate, a control character other than TAB/LF/CR, a
format character other than ZWJ/ZWNJ; the CLI's `parseTextArg` calls the same rule), or a query, options object or client options with a key the method
doesn't take (`results({ Party: "SPD" })` used to return every party; `ENGINE_OPTION_KEYS`
lists the client's) — the library applies the same rules as the CLI's parsers), all
extending `BundeswahlError`.

### Input validation

The library owns every input rule. [`validate.ts`](packages/client/src/validate.ts) holds them as
pure, exported functions: a `Problem` returns the reason a value is invalid, or
`undefined`. `assertValid(name, value, problem)` throws `BundeswahlValidationError` with
`Invalid <name>: <reason>` before any request is made (async methods reject rather than
throw). The CLI's commander parsers call the same `…Problem` functions and turn the
reason into a usage error, and `run.ts` maps a `BundeswahlValidationError` raised during
an action to exit 2, logged as an `ERROR` record of `bundeswahl.cli`, so the CLI and the library cannot
drift apart.
Every rejected input is a `BundeswahlValidationError`, never a raw `TypeError`: a
non-function `transport` or `sleep`, a `defaultHeaders` that isn't an object and a
non-object query all fail in the constructor or before any request. An echoed value (JSON-
quoted, so `"2"` doesn't read like `2`, with DEL, C1, U+2028/2029 and every format character —
a zero-width space, a soft hyphen, a bidi control — escaped as `\uXXXX`: `quoteValue`, exported)
and server text in a message are cut at
`MAX_MESSAGE_VALUE_LENGTH` (500) characters, a server's error text at 200, never inside a
surrogate pair (`cutText`), so the message stays well-formed and bounded for a library
caller too; the error's own properties keep the full value. Server text (an error detail, a
CSV cell or header name quoted in a parse error) is cleaned by `sanitizeServerText`
(exported): it reads at most the first 16 384 characters, drops whole terminal escape
sequences (CSI, OSC and the other control strings, so no `[31m` is left behind), then the
remaining C0/C1 controls, DEL and every format character (bidi controls, zero-width
characters, soft hyphen, BOM), and folds whitespace to one space, all in linear regex
replaces, so a huge hostile cell on an error path costs neither seconds nor the heap
(`apps/cli/test/hostile-answers.test.ts`). The CLI's own parse-time
message for a dash-leading filter value (`parseTextArg`) quotes it the same way
(`quoteValue`), and commander's own echo of a rejected value (`argument '…' is invalid`) has
its control and format characters escaped too (`escapeTerminalText` in `run.ts`), so a refused
value never looks valid. `apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts` checks the declared
charset (P8), malformed 2xx bodies (P9) and twenty wrong-typed calls (P13).
`apps/cli/test/conformance-p10-strict-filters.test.ts` checks unknown, misspelled and `__proto__`
keys, unknown area levels and ballots, wrong-typed values and repeated CLI flags.
Repeated options are refused by one rule, `forbidRepeatedOptions` (`shared.ts`), which
`buildProgram` applies to the whole command tree: a single-value option given twice is
`--x may be given only once.` (exit 2, no request); flags may repeat. A boolean that can be
switched both ways (an optional-value `--x [bool]`, or a `--x`/`--no-x` pair; none in this CLI
today) is counted per attribute from commander's `option:<name>` events, so `--x false --x` is
refused too.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`csv`, `query`, `http`, `engine`,
`client`, `retry-hook`, `types`), with the transport helpers (`helpers.ts`, which
`apps/cli/test/helpers.ts` re-exports next to the CLI's own helpers) and the canned
datasets (`fixtures.ts`); everything that drives the CLI is in `apps/cli/test/`.

- **`csv.test.ts`** — the CSV parser: quotes/escapes/newlines, BOM, preamble skip,
  empty-row dropping, German numbers.
- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback server.
- **`engine.test.ts`** — `getText`, the HTML-page and empty-body guards, `429`/`503`
  retry, error mapping — mocked transport.
- **`client.test.ts`** — per-dataset paths, CSV→typed mapping, and every filter —
  mocked transport.
- **`cli.test.ts`** — command parsing, the `results` filters, the JSON output (DEL, C1 and
  the bidi controls escaped), `--output`, and exit
  codes — mocked client.
- **`output.test.ts`** — the renderer: an answer nested too deeply, or too large for V8's
  longest string, is an `OutputError` that names that cause (an ERROR record of
  `bundeswahl.output`, exit 1), and suggests `--compact` only where `--compact` prints this very
  answer (probed: compact output survives deep nesting on Node 26, not on 22 or 24); `--compact`
  takes V8's fast path unless the answer holds a string or key of 64 Mi characters or more (on
  Node 26 the fast path aborts the process on a string of ~250 MB), found by an iterative scan
  without an allocation per value; terminal controls are escaped in 64 Ki chunks; plus `-o`.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
  P23's.
- **`validate.test.ts`** — `assertValid`, the `run.ts` mapping of
  `BundeswahlValidationError`, and the `parity()` helper (`apps/cli/test/helpers.ts`), which sends
  one input through `run()` and through the library on one recording mock transport so a
  test can assert both give the same outcome.
- **`io.test.ts`** — `handleOutputErrors()` and `stderrAfterStdout` with fake streams: a
  reader that has gone (EPIPE, ENOTCONN), any other stdout write error as an ERROR record
  of `bundeswahl.output`, a record held behind stdout's backlog; and `nodeFiles` refusing a
  directory and, without `--force`, an existing file.
- **`conformance-p*.test.ts`** — the shared conformance tests of the 2026-10-05 fix plan,
  copied from the sibling repos with only their adapter block changed: P1 CLI redaction,
  P2 library redaction, P4/P19 base-URL validation (the P19 case is skipped: no environment
  variable here), P5 the transport contract, P6 the retry policy, P7 pipes and exit codes
  (runs the built bin), P8/P9/P13 charset, malformed bodies and wrong-typed input, P10 strict
  filters, P12 `-o -`, P20 the stderr warning for a plain-`http:` base URL (the env-variable
  and other-secret cases are skipped: no environment variable, no key), P21 the README's
  relative links (README.md ships to npmjs.com, so a link to a document the `files`
  allowlist leaves out must be an absolute GitHub URL), P23 the log on stderr (record
  format, `--log-format jsonl`, no secret in either format). P24 the input corpus (empty here, with
  the reason in its adapter: no text filter or id goes into a request, the filters match the
  downloaded rows client-side; its REFUSED corpus runs through every text filter in
  `parity.test.ts`), P25 the response corpus (only its empty-answer and malformed-answer cases run, each
  checking that the error names the request: the number and big-integer cases are for JSON
  answers, and this API has none), P26 `-o` integrity (runs the built
  bin: under `ulimit -f` a write cut short leaves the old file and no temporary one, and stdout
  redirected to a file and cut short is exit 1 with an ERROR record; a missing
  directory is refused before any request; `/dev/null`, a FIFO and `/dev/stdout` are written in
  place; `--force` through a dangling link creates its target; a 255-byte name is written; a
  signal during the request or the write leaves no claim and no temporary file), P27 big and
  odd answers (runs the built bin under `--max-old-space-size`: 20 M DEL characters in a cell
  print escaped within 512 MB, 90 MB of them is "too large to print", an answer in two million
  one-byte chunks is read within 256 MB; its JSON-only cases, a
  flat array and a lone-surrogate escape, are skipped), P28 hostile error answers (an
  unterminated run of control-string introducers cleaned in linear time, a 16 MB error body in one
  record within 128 MB, a credential spelled with JSON escapes in an error body or quoted from a
  2xx cell scrubbed, a redirect's Location never quoted with it; its JSON-only cases, a number
  literal with a zero run and lone-surrogate escapes, are skipped), P29 base-URL credentials (a
  token userinfo scrubbed, a backslash or a scheme not followed by `//` and the host refused,
  requests to the parsed host, the stdout redaction linear and covering glued URLs), P30 `-o`
  and links (`--force` follows no other user's link in a shared directory, EACCES isn't "exists",
  a stream is checked on the descriptor; `written` is the parties the CLI writes), P31 the release pipeline
  (the SBOM tool locked in `tools/sbom/`, three jobs, only `gh` in the writing one). The test fixtures (`fixtures.ts`) are complete datasets in the sense
  of the client's completeness checks.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, test, `npm pack --workspace apps/cli`, record
  the tarball's and the notes' sha256 as job outputs. **sbom** (read-only): `npm ci
  --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned `tools/sbom/`
  toolchain (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
  never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
  `contents: write`): download both artifacts, check them against the pack job's digests, create
  the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs where the
  tarball is built or where the write token is. Update the tool by changing its version in
  `tools/sbom/package.json` and running `npm install --package-lock-only --ignore-scripts`
  there; like `tools/docs/`, its install is never chained into an npm script.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/bundeswahlleiterin-mcp` (bin
`bundeswahlleiterin-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getElectionResult, findWahlkreise, getStructureData), with their traps built in. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the four tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`BundeswahlClient` as `Client`, `BundeswahlError` as `ClientError`, …, `apiBase`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) and the caller's cancellation, carried to every request through the limiter (the client's calls take no signal of their own), cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../bundeswahlleiterin-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the four tools, the traps). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/bundeswahlleiterin-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/bundeswahlleiterin-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/bundeswahlleiterin-cli` and `…/bundeswahlleiterin-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/bundeswahlleiterin-cli/> in
English and <https://maschinenlesbar.org/bundeswahlleiterin-cli/de/> in German — is
built from `site/` with [Jekyll](https://jekyllrb.com/),
[banira](https://sebs.github.io/banira/) web components and [Fylgja](https://fylgja.dev/) CSS,
and deployed by `docs.yml` together with the TypeDoc API reference under `/api/`. Its content
comes from this repository: the README intro and quick start, the command tree of the built CLI
(`site/scripts/cli-reference.mjs`), `Usage.md`, `GLOSSARY.md` and its German version
`GLOSSARY.de.md`, the skills, and the skill examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The
only repo-specific files are `site/_config.yml` (which also says where the published manifest
and the built program are: `manifest: apps/cli/package.json`, `program:
apps/cli/dist/src/cli/program.js`) and `site/_data/project.yml` (the German intro and the
access requirements); the rest of `site/` is identical in every maschinenlesbar.org
CLI, so change it in all of them together. When the README intro changes, update the German
intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/bundeswahlleiterin-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** —
see **[LICENSING.md](LICENSING.md)**. This project does **not** accept external
code contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `bundeswahl.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors), `api` (the
data host's answers: an error status, the hint after a 3xx, and a malformed answer, a
`BundeswahlParseError`: an HTML page instead of the CSV file, a file without the expected
header, cut off, compressed, empty or in an unknown charset; and the WARN of `onWarning` when
bytes that are not valid in the charset were replaced with U+FFFD), `http` (the connection, the size-cap hint, the cleartext warning) and
`output` (`Wrote N bytes` after `-o`, or any failure to write that file: an `OutputError`, and a
stdout write error). A refused `-o` target — `--force` without `-o`, a directory, an existing
file without `--force`, a file whose directory is missing, not a directory or not writable, a
link loop or a link another user made in a shared directory with `--force`, a path that can't be
inspected (EACCES on the way) — is checked before any request (`checkOutputTarget`,
`OutputFiles.parentProblem`) and is a usage error of `cli` (exit 2); a file that appears during
the request is still refused at the write, as an `output` record (exit 1). The file seam
(`CliDeps.files`, `OutputFiles`; the real one is `nodeFiles` in `io.ts`) writes atomically: a
temporary file beside the target (named within NAME_MAX), created exclusively and renamed over
it, so a failed write leaves the old file and no temporary one; without `--force` the name is
claimed first with an exclusive create, and removed again if the write fails; `--force` keeps
the old file's mode and writes through a symlink, also a dangling one, whose target is created
(`linkTarget`), but only a link the caller or the directory's owner made, or one in a directory
nobody else can write to (neither sticky nor writable by others): the rule of Linux's
`fs.protected_symlinks`, checked at every hop. The CLI resolves links itself and renames onto
the target, so the kernel never sees them and its own check can't apply; a link another user
planted in `/tmp` is refused (EACCES, naming the link). The owners are a seam (`LinkOwners`,
`nodeFilesFor(owners)`; `nodeFiles` is the process's user), so `apps/cli/test/conformance-p30-output-links.test.ts`
plays another user without root. SIGINT, SIGTERM and SIGHUP during a file write remove the claim and the
temporary file and exit `130`, `143`, `129`. A stream (`nodeFiles.state` → `"stream"`: a
character device, a FIFO, a socket, `/dev/stdout`, `/dev/fd/N`) is written in place, with no
claim, no rename and no `--force` needed; it is opened without creating anything
(`O_WRONLY | O_APPEND`) and written only when the descriptor is a stream (`fstat`; a descriptor
path keeps what the shell opened), so a path switched to a link to a regular file after it was
classified takes the way of a file and is refused without `--force`. Code logs through `logOf(deps)` and never writes
diagnostics with `io.err` directly. `run()` builds the logger from argv before commander
parses it (`logFormatFromArgv`, which skips the value of one of the program's own value options, as
commander does, and is used only for the records of a parse error; a `preAction` hook
then sets the format commander parsed, so `--user-agent --log-format=jsonl` logs text),
so commander's own usage errors are records too: its `error: …` an ERROR of
`cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an INFO
record per line, and the program run with options but no command (or `help` with an
unknown name) an ERROR "missing command: `bundeswahl <subcommand>`" before that help, so
every failed run has an ERROR record (`writeCommanderErr`). The log is built with the
run's redaction (`withRedactedOutput`), which replaces a secret in the message only, before it
is escaped: the frame is never touched, and a secret is kept out of the log in either
format. `CliDeps.now` makes the
timestamps testable. stdout carries data only. What happens outside `run()`, in the bin
shim, is logged too, through `processLogger(argv)` (the format argv asks for, the run's
redaction): a stdout write error (`handleOutputErrors`) as an ERROR of `bundeswahl.output`,
the last-resort `Unexpected error: …` when `run()` itself rejects as an ERROR of
`bundeswahl.cli`, and Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) as
WARN records of `bundeswahl.cli`: the shim installs `installWarningLog`, which removes
Node's default `warning` listener and logs `(node) <name>: <message>`. In `defaultDeps`
a record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and
written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands
inside the data. Conformance test P23 checks all of this, and its body is
shared across the *-cli repos.
