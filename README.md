# @zuvosign/sdk on JSR

The official ZuvoSign client for TypeScript and JavaScript: send documents for signature, follow them with webhooks,
download signed files and verify signed PDFs. The same code as the npm package `@zuvosign/sdk`, published as
TypeScript source for Deno, Node.js and Bun.

## Install

```bash
deno add jsr:@zuvosign/sdk
```

```bash
npx jsr add @zuvosign/sdk
```

## Your first request

Make a test key (it starts with `zs_test_`) under Developers on zuvosign.com. A test key never emails anyone. Keep the
key on your server.

```ts
import { ZuvoSign } from "@zuvosign/sdk";

const zuvo = new ZuvoSign(); // reads ZUVOSIGN_API_KEY

const envelope = await zuvo.envelopes.create({
  title: "Offer letter",
  files: "offer-letter.pdf",
  recipients: [{ name: "Tomas Novak", email: "tomas.novak+sign@example.com" }],
  fields: [{ recipient: 0, type: "signature", page: 1, x: 72, y: 120 }],
  send: true,
});

console.log(envelope.id, envelope.status);
```

In Deno, run it with `--allow-env --allow-net --allow-read` (the key, the API, the PDF). In test mode, an address
with `+sign` before the @ signs by itself a moment later.

## Verify a signed PDF

```ts
const result = await zuvo.verify("signed.pdf");
console.log(result.overall);
```

## Webhooks

```ts
import { verifyWebhook } from "@zuvosign/sdk";

const event = verifyWebhook(rawBody, request.headers.get("zuvosign-signature"), secret);
```

The full guide, with every method, is the npm package's README and https://zuvosign.com/developers/docs.

MIT licence.
