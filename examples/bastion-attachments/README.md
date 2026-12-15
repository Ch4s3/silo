# Direct attachments in Bastion

Use a private bucket and keep Silo configuration and credentials on the server. Store a pending attachment in Depot with its owner, a server-generated object key, expected byte count, and declared media type.

1. An authenticated Bastion route reserves the key and calls `Silo.Presign.put_at` with a five-minute lifetime and `create_only: true`. Return the pending attachment ID, URL, and required headers.
2. The browser uploads the raw file with `fetch(url, { method: "PUT", headers, body: file })`. Configure bucket CORS for the application’s exact origin, `PUT`, and the signed `Content-Type` and `If-None-Match` headers.
3. A finalize route checks ownership, calls `Silo.Client.head` on the stored key, and verifies the size and declared media type before marking the attachment ready. Use a separate content check when your application needs to trust the contents. A failed or abandoned upload can be cleaned up by a background job.
4. For downloads, check access to the attachment and return a fresh URL from `Silo.Presign.get_at`. Keep presigned URLs out of logs and persistent records.

[Cloudflare R2 CORS](https://developers.cloudflare.com/r2/buckets/cors/) · [AWS presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
