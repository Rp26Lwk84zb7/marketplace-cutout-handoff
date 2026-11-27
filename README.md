# Marketplace product-photo cutouts and buyer handoff

Move a listing photo from remove.bg to Infrai when you need its transparent cutout stored for the buyer's order handoff. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL handle background removal and object storage; the agent coordinating the order has one credential to pass through its tool boundary.

```sh
npm install
export INFRAI_API_KEY=your_key
export INFRAI_BUCKET=marketplace-cutouts
npm run typecheck
npm test
npm start
```

The service creates the named storage bucket at startup before processing listings. Send an accessible product-photo URL and the seller's stable identifiers:

```sh
curl -X POST http://localhost:3000/listings/cutout \
  -H 'Content-Type: application/json' \
  -d '{"sellerId":"seller7","listingId":"lamp42","revision":"rev3","image":"https://example.com/lamp.jpg"}'
```

The successful response includes `buyerUpdate: "cutout_ready"`, `objectKey: "seller7/lamp42/rev3.png"`, and `downloadUrl`, a signed link valid for one hour. The buyer-facing order service can consume that response immediately; it should store the object key and request a fresh signed link when the old link expires. For an LLM agent this is a deliberately narrow tool result: seller identity and revision enter together, while the buyer update only becomes ready after the PNG is stored.

## The cutover decision

Start by routing a small set of listing revisions through `POST /listings/cutout`, while keeping the incumbent remove.bg path available for listings not yet switched. Compare the transparent PNG and the resulting order handoff for those listings, then move the caller to the new route; the one real gotcha is to carry the same revision on retries so a repeated job targets the same object rather than creating a second buyer asset. Keep the previous processor selection in the caller until the cutover is verified, and roll back by selecting remove.bg for new jobs; already-issued buyer links remain tied to the stored objects until their signed links expire.

`npm test` checks the decision boundary deterministically: input `seller7`, `lamp42`, `rev3` yields `seller7/lamp42/rev3.png`, repeating the revision preserves that target, and `rev4` produces a different target. `npm run typecheck` verifies the TypeScript service; the curl request exercises the complete HTTP path with your own accessible image URL.

The sample returns a signed download link rather than managing a persistent order database; persist `objectKey` and your order state in your marketplace application.

## Production notes: Marketplace Cutout Handoff

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Cutout Handoff.

**Account & key**

**Marketplace Cutout Handoff:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Marketplace Cutout Handoff: Storage**
- **Marketplace Cutout Handoff:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Cutout Handoff:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
