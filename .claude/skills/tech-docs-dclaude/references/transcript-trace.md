# How one API response becomes one row in the report

A worked example of the operation walkthrough in `tech-docs`. The trace has four actors and one easy
mistake: counting the same usage several times.

**Backbone.** Claude Code sends a request to the Anthropic API and logs that it did. The API
streams the response back as content blocks, with a usage object. Claude Code writes one
transcript record per content block, and each record repeats the response's usage. dclaude reads
the file, keeps one call per message id with the last usage it saw, and adds that call to the
turn started by the most recent prompt you typed.

```text
Claude Code                 Anthropic API          transcript (.jsonl)            dclaude
   │ (1) POST /v1/messages     │                          │                          │
   │──────────────────────────>│                          │                          │
   │ (2) api-request record ─────────────────────────────>│                          │
   │ (3) response: content blocks + usage                 │                          │
   │<──────────────────────────│                          │                          │
   │ (4) one assistant record per block ─────────────────>│                          │
   │                           │                          │ (5) read, de-duplicate   │
   │                           │                          │─────────────────────────>│
```

## 1. Claude Code → API: `POST /v1/messages`

The whole conversation so far, with cache markers. dclaude never sees this request; it only sees
what Claude Code writes about it.

## 2. Claude Code → transcript: an `api-request` record

```json
{ "type": "api-request", "id": "req-1", "timestamp": "2026-11-27T01:00:00.000Z" }
```

| Field       | Produced by | Meaning                                                  |
| ----------- | ----------- | -------------------------------------------------------- |
| `id`        | Claude Code | Referenced by the response's records as `requestRef`.    |
| `timestamp` | Claude Code | When the request was sent; dclaude uses it as the start. |

> When a response has no matching `api-request` record, dclaude uses its first record's
> timestamp as the start, so `secs` is shorter than the real wait.

## 3. API → Claude Code: content blocks and usage

The response's text, thinking and tool-use blocks, and one usage object for the whole response.
The token counts are the API's; Claude Code does not compute them.

## 4. Claude Code → transcript: one `assistant` record per block

```json
{
  "type": "assistant",
  "requestRef": "req-1",
  "timestamp": "2026-11-27T01:00:02.000Z",
  "message": {
    "id": "msg_01",
    "model": "claude-opus-5-5",
    "usage": {
      "input_tokens": 3,
      "cache_creation_input_tokens": 100,
      "cache_read_input_tokens": 1000,
      "output_tokens": 50
    }
  }
}
```

| Field           | Produced by   | Meaning                                                 |
| --------------- | ------------- | ------------------------------------------------------- |
| `message.id`    | Anthropic API | The same on every record of one response.               |
| `message.usage` | Anthropic API | Repeated on every record; a later record may be larger. |
| `requestRef`    | Claude Code   | Points back at the `api-request` record in step 2.      |
| `timestamp`     | Claude Code   | When this block was written; the last one is the end.   |

> A response with three blocks writes three records with the same usage. Summing them would
> triple the tokens and the cost. That is the reason for step 5.

## 5. Transcript → dclaude: read and de-duplicate

`parseTranscriptUncached` (in `lib/load/transcripts.mjs`, the loading layer) reads every line,
skipping a line cut off mid-write. For an `assistant` record with usage, it looks up `message.id`:
the first record creates a call in the current turn, and each later one replaces the call's usage
and end time. A `user` record that is a typed prompt
starts a new turn; one that only carries tool results does not.

The call's `input` is computed here, by dclaude: `input_tokens + cache_creation_input_tokens +
cache_read_input_tokens`. Its cost is computed later, in the transformation layer, by `costOf`
(`lib/transform/costs.mjs`) from the price file, and is `null` (shown as `?`) when the model or one of the call's flags has no price.
