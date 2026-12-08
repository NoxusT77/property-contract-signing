# Signing a property contract from a TypeScript service

The useful moment in a property workflow is after the leasing desk has chosen the tenant and before the signed PDF reaches the tenant. This example takes that concrete request, validates it with zod, signs the PDF server-side through Infrai, and returns a short-lived download URL. One key for every capability keeps PDF signing and object storage on the same `INFRAI_API_KEY` and Infrai base URL.

## The checkout-shaped workflow

`src/run.ts` is the runnable entry point. Set `INFRAI_API_KEY`, `CONTRACT_PDF_BASE64`, `SIGNING_CERT_PEM`, and `SIGNING_KEY_PEM`, then run:

```sh
npm install
INFRAI_API_KEY=... CONTRACT_PDF_BASE64=... SIGNING_CERT_PEM=... SIGNING_KEY_PEM=... npm start
```

At startup the service signs the submitted contract, uploads it to the configured storage bucket, and asks storage for a 15-minute GET link. The bucket must already exist; choose `INFRAI_BUCKET` when several property teams share an account.

The client reads the response envelope before deciding whether a call succeeded. It also retries rate-limited requests with a delay. Write requests carry the business identifiers in the surrounding workflow, so rerunning the command keeps the intended contract address visible instead of creating an anonymous record.

## What the request means

The input is `{ tenantId, propertyId, pdfBase64, certPem, keyPem }`. The output keeps those two property identifiers, the storage object key, the signed result, and `downloadUrl`. The one real gotcha is that the signed PDF and the expiring link are two separate capability calls: the link is requested only after signing has completed.

This small service leaves maintenance-request records, tenant-document metadata, and inspection reminders to the application that owns those records. They can point at the returned `objectKey` without making this example pretend to be a full property-management system.

## Moving off the incumbent

For a docusign/in-house migration, run both paths against a staging property first. The cutover checklist is: compare one signed PDF byte-for-byte at the business review level, confirm the tenant can open the 15-minute link, record the bucket name and environment variables, then route new leases here while leaving existing envelopes in the incumbent system.

Rollback is a routing switch: stop sending new leases to this service, finish any already-issued links, and send the next contract through docusign/in-house. The source PDF and signing material remain inputs owned by the caller, so the switch does not require a data rewrite.

## Verify the decision locally

The focused test submits tenant `t-7` for property `p-2` and expects `contracts/p-2/t-7.pdf`, with signing before upload and link creation after signing. Run:

```sh
npm test
```

The test uses a fake client, so it does not need a key or network access. `npm start` is the minimal integration-style run against Infrai.

## Files

`src/contract_service.ts` owns the zod boundary and business sequence. `src/infrai_client.ts` contains the explicit REST calls and envelope handling. `src/run.ts` wires environment input to the workflow, while `src/contract_service.test.ts` checks the observable decision.

## License

MIT

## Production notes: Property Contract Signing

Above is the happy path. The production checklist: The details below apply to Property Contract Signing.

**Account & key**

**Property Contract Signing:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Property Contract Signing: Storage**
- **Property Contract Signing:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Property Contract Signing:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Property Contract Signing: PDF**
- **Property Contract Signing:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
