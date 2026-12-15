# Silo

Silo is a standalone March client for S3-compatible object storage. It provides buffered PUT, GET, HEAD, and DELETE operations, plus time-limited GET and PUT URLs for direct transfers.

## Install from a checkout

```toml
[deps]
silo = { path = "../silo", grant = ["IO.Clock", "IO.NetConnect", "IO.NetConnect.TLS"] }
```

Use March 0.9.0 or newer. After publication, use `forge add silo` and apply the same dependency grants for native object requests. A consumer that only constructs presigned URLs can omit those grants and supply its own UTC Unix timestamp. The host app supplies credentials and refreshes temporary credentials when necessary.

## Connect to a bucket

For Cloudflare R2, pass its account S3 endpoint, region `"auto"`, and `Silo.PathStyle` to `Silo.config`. For an AWS general-purpose bucket, pass its regional endpoint, the bucket's region, and `Silo.VirtualHosted`. `Silo.credentials` accepts an optional session token. For local development, `Silo.local_config` permits HTTP to `127.0.0.1`.

```march
let? creds = Silo.credentials(access_key, secret_key, session_token)
let? bucket = Silo.config(endpoint, "auto", "attachments", Silo.PathStyle, creds)
let? _ = Silo.Client.put_bytes(bucket, "uploads/report.pdf", pdf_bytes,
  {content_type: Some("application/pdf"), create_only: true})
Silo.Client.head(bucket, "uploads/report.pdf")
```

Call `Silo.Client.get_bytes` for a binary download and `Silo.Client.delete` to remove the object. A `403` is `Silo.Forbidden`, while a `404` is `Silo.NotFound`. Buffered object bodies are limited to 16 MiB. `create_only` applies `If-None-Match: *` and returns `Silo.PreconditionFailed` if the provider rejects the write on that condition.

```march
Silo.Presign.put_at(bucket, "uploads/report.pdf",
  {content_type: Some("application/pdf"), create_only: true}, now, 300)
```

Send the resulting `url` and `required_headers` to the authorized uploader. The upload must use those headers as returned. `expires_at` describes the signed deadline. Temporary credentials can expire sooner. See the [Bastion attachment flow](examples/bastion-attachments/README.md).

## Verified bounds

Silo validates object keys against the original byte length before percent encoding.
The accepted range is 1–1024 bytes. Presigned URLs accept lifetimes of 1–604800
seconds. Uploads and buffered downloads use a 16 MiB object-body budget, with
response headers and error bodies budgeted separately.

The March checker verifies the key byte bound, the signed deadline's lifetime
window, and the transfer-budget arithmetic in
[`Silo.Bounds`](lib/silo/bounds.march). Public functions accept ordinary strings
and integers and return typed errors for invalid input.

## Verify a provider

```sh
forge check
forge test
MARCH_LIB_PATH="$PWD/lib" ~/.march/versions/v0.9.0/bin/march --compile examples/roundtrip.march -o .march/silo-roundtrip
```

Run `.march/silo-roundtrip` against a dedicated test bucket. Set `SILO_ENDPOINT`, `SILO_BUCKET`, `SILO_ACCESS_KEY_ID`, and `SILO_SECRET_ACCESS_KEY` through the process environment. Use `SILO_REGION` for the actual bucket region and `SILO_ADDRESSING` set to `path`, `virtual`, or `local`. Provide `SILO_SESSION_TOKEN` when using temporary credentials. The smoke test writes two objects under a random `silo-smoke/` prefix, checks binary integrity and signed URL behavior, and attempts cleanup on completion.

Development verification on March 0.9.0 covers the AWS SigV4 reference vectors, HTTP framing, a presign-only consumer with an empty capability grant, and a compiled RustFS round-trip over plain loopback and verified TLS.
