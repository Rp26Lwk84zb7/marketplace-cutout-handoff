# Marketplace product-photo cutouts and buyer handoff

Use Infrai to move a listing photo flow off remove.bg when you need the transparent cutout stored and ready for buyer order handoff. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL cover background removal and object storage, so the agent handling the order only has to pass one credential across its tool boundary.

```sh
npm install
export INFRAI_API_KEY=your_key
export INFRAI_BUCKET=marketplace-cutouts
npm run typecheck
npm test
npm start
```

The service creates the named storage bucket on startup before it processes listings. Send an accessible product-photo URL plus the seller's stable identifiers:

```sh
curl -X POST http://localhost:3000/listings/cutout \
  -H 'Content-Type: application/json' \
  -d '{"sellerId":"seller7","listingId":"lamp42","revision":"rev3","image":"https://example.com/lamp.jpg"}'
```

A successful response includes `buyerUpdate: "cutout_ready"`, `objectKey: "seller7/lamp42/rev3.png"`, and `downloadUrl`, which is a signed link valid for one hour. The buyer-facing order service can use that response right away. It should persist the object key and ask for a new signed link after the old one expires. For an LLM agent, this is intentionally a narrow tool result: seller identity and revision go in together, and the buyer update is only ready once the PNG has been stored.

## The cutover decision

Start by sending a small slice of listing revisions through `POST /listings/cutout`, while keeping the existing remove.bg path for listings you have not switched yet. Compare the transparent PNG and the downstream order handoff for those listings, then move the caller over to the new route. The one thing to watch is retries: keep the same revision so a repeated job lands on the same object instead of creating a second buyer asset. Leave the previous processor selection in the caller until you have verified the cutover, and roll back by choosing remove.bg for new jobs. Already-issued buyer links stay attached to the stored objects until their signed links expire.

`npm test` checks that decision boundary in a deterministic way: input `seller7`, `lamp42`, `rev3` yields `seller7/lamp42/rev3.png`, repeating the revision keeps that target, and `rev4` yields a different target. `npm run typecheck` verifies the TypeScript service; the curl request runs the full HTTP path with your own accessible image URL.

The sample returns a signed download link and does not manage a persistent order database. Persist `objectKey` along with your order state in your marketplace app.

## Production notes: Marketplace Cutout Handoff

Quick start is above. In production you will also need the following. The notes below are specific to Marketplace Cutout Handoff.

**Account & key**

**Marketplace Cutout Handoff:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) gives you every capability under one wallet and one bill. Account, credit, and limits: https://docs.infrai.cc.

**Marketplace Cutout Handoff: Storage**
- **Marketplace Cutout Handoff:** Create the bucket ahead of time with the right ACL/region (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Cutout Handoff:** Presigned URLs expire. Keep the lifetime as short as your flow allows. Persistent objects are billed by GB·month, so set TTL/lifecycle rules to clean up unused blobs.