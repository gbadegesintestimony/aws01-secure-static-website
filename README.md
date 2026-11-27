# AWS 01: Secure Static Website Hosting

> Learning project: Host a static HTML/CSS site through Amazon CloudFront while keeping the Amazon S3 origin private.

**Status:** Implementation guide and source included. Deployment and test results must be confirmed in your AWS account. Do not claim completed checks until verified.

## Problem statement

A consulting business needs a simple HTTPS website with low operational overhead. No backend, database, virtual server, or authentication service is needed. The website is publicly readable through CloudFront, while anonymous direct reads of its underlying S3 objects should be denied.

## Architecture

```mermaid
flowchart LR
  U[Visitor / Browser] -->|HTTPS| CF[Amazon CloudFront CDN]
  CF -->|Signed origin request via OAC| S3[(Private Amazon S3 bucket)]
  A[Authorized AWS administrator] -->|Upload HTML / CSS| S3
  X[Anonymous direct S3 request] -.->|Denied| S3
```

### Services and concepts

| Concept | Role |
|---|---|
| Amazon S3 | Stores the website's `index.html` and `style.css` objects |
| S3 bucket | Regional container for objects; Block Public Access enabled |
| CloudFront | Public HTTPS entry point and CDN cache |
| Origin | The private S3 bucket CloudFront fetches files from |
| Origin Access Control (OAC) | CloudFront signs origin requests for S3 |
| Bucket policy | Grants `s3:GetObject` only for requests from the intended CloudFront distribution |
| IAM | Authorizes AWS identities to administer/upload files |
| HTTPS / TLS | Encrypts traffic between browser and CloudFront |
| Invalidation | Removes cached content before its regular expiration |
| AWS Budgets | Cost alerts, **not a hard spending cap** |

## Repository contents

- `index.html`: Example BrightPath website.
- `style.css`: Example website stylesheet.
- `docs/IMPLEMENTATION.md`: Step-by-step build, verification, cache update, cost and cleanup walkthrough.
- `docs/TEST-RESULTS.md`: Fill-in checklist for authentic evidence.
- `evidence/`: Save **redacted** screenshots here; do not publish tokens or account identifiers.

## Build and deploy

1. Open `index.html` locally in a browser. Verify the CSS loads.
2. In AWS S3, create a **general-purpose** bucket in `us-east-1`; keep all Block Public Access settings enabled and ACLs disabled.
3. Upload `index.html` and `style.css` at the root of the bucket. Do not enable the S3 website endpoint.
4. In CloudFront, create a standard distribution with that **S3 bucket origin** and enable **OAC with signed requests**.
5. Verify the bucket policy grants the CloudFront service `s3:GetObject` on the bucket objects with the **specific distribution ARN** as `AWS:SourceArn`.
6. Set CloudFront's default root object to `index.html` and redirect viewer HTTP to HTTPS.
7. Open the CloudFront URL; verify HTML/CSS load. Separately open the S3 REST object URL in an incognito browser and verify anonymous `403 AccessDenied`.
8. Change the heading in `index.html` and a CSS background in `style.css`. Re-upload both files and create a CloudFront invalidation for `/index.html` and `/style.css`.
9. Verify the changed site loads through CloudFront. Capture evidence and inspect spending.
10. When done, disable and delete the CloudFront distribution, empty the S3 bucket, and delete the bucket; review billing later for delayed usage.

**See [full implementation instructions](docs/IMPLEMENTATION.md).**

## Verification evidence

| Verification | Expected | Actual result |
|---|---|---|
| CloudFront domain `/` | 200, website renders over HTTPS | _Not recorded_ |
| Direct anonymous S3 REST object URL | 403 AccessDenied | _Not recorded_ |
| HTTP viewer request | Redirects to HTTPS | _Not recorded_ |
| `style.css` via CloudFront | 200, `text/css` | _Not recorded_ |
| Website update after invalidation | New content visible | _Not recorded_ |
| Resources removed after lab | Distribution and bucket deleted | _Not recorded_ |

## Security decisions

- Keep the bucket private and ACLs disabled.
- Prefer CloudFront OAC with a source-ARN restricted bucket policy; never make S3 objects public just to fix CloudFront 403 errors.
- Grant CloudFront **read-only** permissions, not upload or deletion permissions.
- Use an appropriately permissioned AWS identity instead of root for administration.
- Do not commit secrets, credentials, or account-identifying screenshots.
- Public website content is intentionally visible to anyone through the distribution; OAC is **not user login**.

## Cost and cleanup

This small lab uses S3 storage/requests and CloudFront delivery/requests/invalidations. Actual charges depend on account, CloudFront plan, region, traffic, and usage. Check the official [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/) and [S3 pricing](https://aws.amazon.com/s3/pricing/). Set AWS Budgets alerts, but do not mistake them for a hard cap.

Delete the CloudFront distribution first (**disable**, allow status change, then **delete**). Then empty the S3 bucket and delete it. Check for leftover logging buckets or optional paid add-ons if any were created.

## Lessons learned (complete after running)

1. Why a public CDN can retrieve data from a private S3 origin.
2. Difference between identity-based IAM policies and resource-based bucket policies.
3. How CloudFront's cache can serve previous versions of files.
4. Difference between an HTTP browser refresh and a CloudFront invalidation.
5. How to prove both successful website access and denied direct-origin access.

## References

- [CloudFront OAC for private S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Invalidate CloudFront files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html)
- [Delete a CloudFront distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html)
- [Delete an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html)
