# AWS 01 step-by-step implementation and teardown

## Prerequisites
- AWS account with permission to manage S3, CloudFront, and budgets; use a non-root identity.
- Windows with VS Code and a browser.
- Local `index.html` and `style.css` from repository root.
- Choose `us-east-1` for the S3 bucket.

## Phase 1: Concepts
- **Region**: AWS geographical area that hosts S3 bucket data.
- **Bucket**: named container of S3 objects.
- **Object/key**: file contents / identifying key in that bucket.
- **CloudFront**: CDN with an HTTPS distribution domain.
- **Origin**: private S3 source used by CloudFront.
- **OAC**: signed CloudFront origin requests to S3.
- **Bucket policy**: grants read-only access for the particular distribution.
- **TTL**: freshness lifetime of cache entries.
- **Invalidation**: clears selected cache paths ahead of expiry.

## Phase 2: Prepare S3
1. Open `index.html` locally and confirm styling.
2. AWS Console → S3 → General purpose buckets → Create bucket.
3. Name `aws01-secure-website-<unique-suffix>`; region `us-east-1`; Object Ownership = ACLs disabled; Block all public access = On; default SSE-S3 encryption.
4. Create bucket → Objects → Upload → Add files: `index.html` and `style.css` → Upload.
5. Verify both object keys at bucket root. Permissions tab should show Block Public Access enabled.
6. Test anonymous direct S3 REST object URL in incognito; expected 403.

## Phase 3: CloudFront
1. AWS Console → CloudFront → Distributions → Create distribution.
2. Choose standard/single website as available; Origin type = S3; select the bucket's **regular S3 origin**, not website endpoint.
3. Set OAC on the origin with signing enabled; keep optional paid services off.
4. Use recommended origin access policy or create a bucket policy limited to `s3:GetObject`, `cloudfront.amazonaws.com`, and this distribution's `AWS:SourceArn`.
5. General → Edit → Default root object = `index.html`.
6. Behaviors → Default → Edit → Viewer protocol policy = Redirect HTTP to HTTPS.
7. Open `https://<distribution-domain>/` and verify the website renders.

## Phase 4: Security verification
1. Test CloudFront `/index.html` and `/style.css`: expect HTTP 200 and proper content types.
2. Open S3 object REST URL in an anonymous/incognito session: expect 403. A legitimate IAM administrator may still read it.
3. Confirm S3 Block Public Access remains enabled and ACLs disabled.
4. Inspect bucket policy: only the intended CloudFront distribution should have `s3:GetObject`; not `s3:PutObject` or `s3:DeleteObject`.
5. Test `http://<distribution-domain>/`: expect redirect to HTTPS.

## Phase 5: Cache updates
1. Edit `index.html` heading to `Building brighter futures with cloud innovation.` and change `style.css` body background from `#101a2b` to `#16283f`.
2. Open local file and verify both changes.
3. S3 → Bucket → Objects → Upload → Add files `index.html` and `style.css`; replace same keys.
4. Check the CloudFront site and optionally run `curl.exe -I https://<distribution-domain>/index.html`; caching may temporarily show old content.
5. CloudFront → Distribution → Invalidations → Create invalidation. Enter `/index.html` and `/style.css`; submit.
6. After status is Completed, reopen CloudFront site and verify new heading and background.
7. `curl.exe -I ...` may show a cache hit or miss depending on location and cache state; don't assume a hit on every second request.

## Phase 6: Documentation and cleanup
1. AWS Billing → Budgets: monthly budget and alert thresholds; remember alerts are not hard caps.
2. AWS Billing → Cost Explorer: inspect recent spending for S3 and CloudFront. Some charges may take time to appear.
3. Save **redacted** evidence: S3 objects and permissions, CloudFront general and origin/OAC, successful HTTPS page, anonymous direct S3 403, invalidation completion, updated page. No credentials or user identifiers.
4. Fill `docs/TEST-RESULTS.md` with **observed** results and evidence filenames.
5. CloudFront → Distributions → select distribution → Disable → confirm. When disabled status has finished propagating, select **Delete** and confirm; options may vary by UI and plan.
6. S3 → Bucket → Objects/Empty → choose **Empty** and confirm permanent deletion. Then bucket → Delete → enter name to confirm. Emptying permanently removes its contents; take screenshots and keep local source first.
7. Check CloudFront distribution list and S3 bucket list for resource removal; inspect Budget/Cost Explorer later for delayed usage.
8. Commit source, README, notes, and redacted evidence to GitHub. Do NOT commit AWS secrets.

## Troubleshooting
- CloudFront 403: confirm OAC signed requests, correct regular S3 origin, source-ARN bucket policy, and object key.
- CloudFront root fails but `/index.html` works: check default root object.
- CSS fails: check root `style.css` key, relative link, and `text/css` metadata.
- Old site persists: check S3 object content, invalidation status and paths, and browser cache.
- Deletion fails: disable distribution first; empty bucket before deleting it; account-specific permissions or plan restrictions may require additional steps.

## Documentation links
- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html
- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html
