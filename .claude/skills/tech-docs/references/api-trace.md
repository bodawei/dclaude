# Operation across an API trace

A template and a worked example for the walkthrough shape in `SKILL.md`.

## Template

````markdown
## <Operation>

<Backbone: three to five sentences. Who asks, who acts, what comes back. No structures.>

```text
<Actor A>                         <Actor B>                        <Actor C>
   │ (1) METHOD /path                │                                │
   │────────────────────────────────>│ <what B does>                  │
   │ (2) status <shape>              │                                │
   │<────────────────────────────────│                                │
```

### 1. <Actor> → <Actor>: `<METHOD /path>`

<Request: body, query, headers that matter. "No body.">

<Response: status and body literal.>

```json
{ "<field>": "<value>" }
```

| Field | Produced by | Meaning |
| ----- | ----------- | ------- |
| …     | …           | …       |

<What the sender does with the response.>

> <Rationale, provenance, security note, or trade-off.>

### 2. …
````

Each numbered item covers exactly one message. Work that a side performs between messages belongs
in the arc that triggered it. If a message carries a structure, show the literal; if a field has a
non-obvious origin, say who produced it and in which encoding.

## Worked example

An upload that goes around the API server, so the trace has three actors and two encodings.

**Backbone.** The browser asks the API to start an upload. The API records a pending upload and
answers with a short-lived URL and form fields. The browser sends the file bytes straight to
object storage, which never involves our server. The browser then tells the API the upload
finished, and the API moves it from pending to ready.

```text
Browser                            API                              Object store
   │ (1) POST /api/uploads             │                                 │
   │──────────────────────────────────>│ create pending upload           │
   │ (2) 201 { uploadId, uploadUrl,    │                                 │
   │         fields }                  │                                 │
   │<──────────────────────────────────│                                 │
   │ (3) POST uploadUrl (multipart) ────────────────────────────────────>│
   │<─────────────────────────────────────── 204 ───────────────────────│
   │ (4) POST /api/uploads/{id}/complete│                                 │
   │──────────────────────────────────>│ verify object exists, mark ready│
   │ (5) 200 { file }                  │                                 │
   │<──────────────────────────────────│                                 │
```

### 1. Browser → API: `POST /api/uploads`

Body, JSON:

```json
{ "filename": "report.pdf", "size": 10240, "contentType": "application/pdf" }
```

### 2. API → browser: `201 { uploadId, uploadUrl, fields }`

```json
{
  "uploadId": "up_8fJ2",
  "uploadUrl": "https://storage.example.com/bucket/uploads/up_8fJ2",
  "fields": { "policy": "…", "signature": "…" },
  "expiresAt": "2026-11-19T12:10:00.000Z"
}
```

| Field       | Produced by | Meaning                                                             |
| ----------- | ----------- | ------------------------------------------------------------------- |
| `uploadId`  | our API     | Our row id. The storage provider never sees it.                     |
| `uploadUrl` | our API     | Signed URL from the storage provider's SDK; expires in ten minutes. |
| `fields`    | our API     | Form fields the provider requires; pass them through unmodified.    |
| `expiresAt` | our API     | Derived from the signature's expiry, for the client's UI only.      |

> The URL and signature are produced by the storage SDK, but the API decides the key prefix and
> the expiry. The client must not rewrite `fields`; the signature covers their exact values.

### 3. Browser → object store: `POST <uploadUrl>` (multipart)

The bytes go directly to the provider, so they never pass through our API or its logs. The
browser receives `204 No Content`; the provider's response body is empty and is not parsed.

> This is a cross-origin request, so the bucket needs a CORS rule for the app's origin. That rule
> is a deployment dependency, not a runtime one, and it is the usual cause of a "network error"
> here.

### 4. Browser → API: `POST /api/uploads/{id}/complete`

No body. The API checks with the provider that the object exists at the expected key and size,
then flips the row from `pending` to `ready`.

### 5. API → browser: `200 { file }`

```json
{ "file": { "id": "up_8fJ2", "name": "report.pdf", "size": 10240, "state": "ready" } }
```

The browser can now show the file. Nothing is stored twice: the row holds metadata, the bytes live
in the bucket.

## Provenance worksheet

Fill this in while drafting; it is faster than discovering the gaps during review.

| Value | Produced by | Encoding at this hop | Signed or authenticated? | Used by |
| ----- | ----------- | -------------------- | ------------------------ | ------- |
|       |             |                      |                          |         |

## Checklist before publishing

- The backbone can be read alone and still make sense.
- Diagram numbers and prose numbers are the same set, in the same order.
- Every arc says what is sent and what comes back, including "no body" when that is the case.
- Every structure is a literal, at the arc that uses it.
- Every non-obvious field names its producer.
- Encoding changes are called out where they happen.
- Authenticated and merely transported values are distinguishable.
- Server work is described on the server side.
- No step depends on information introduced later.
- Future dimensions (users, tenancy, retries) have a named seam.
- Nothing is described twice in a way that can drift.
