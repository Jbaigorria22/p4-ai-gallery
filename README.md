# P4 — AI Gallery Storage Pipeline
A secure, cost-conscious AWS storage pipeline for AI-generated images, built first by hand in the console to understand every moving part, then rebuilt as reproducible Infrastructure as Code with Terraform.
This project was built as hands-on practice for the **AWS Certified Solutions Architect Associate (SAA-C03)**, focused on the Secure Architectures and Cost-Optimized Architectures domains.
## Architecture
```
[User] → CloudFront (OAC) → S3 (private, Block Public Access ON)
```
- **S3** stores the images and metadata. Direct access is fully blocked — Block Public Access is on, ACLs are disabled (`BucketOwnerEnforced`), and every object is encrypted server-side (SSE-S3).
- **CloudFront** is the only path to the content. It uses **Origin Access Control (OAC)**, not the older OAI, to sign every request to S3 with SigV4.
- The S3 bucket policy only trusts requests carrying this specific distribution's ARN (`AWS:SourceArn` condition) — not "any CloudFront distribution," but *this one*.
The result: requesting an object directly from the S3 URL returns `AccessDenied`. Requesting the same object through the CloudFront domain serves it correctly. This was verified manually in both the ClickOps and Terraform phases.
## Why it was built twice
The console (ClickOps) phase came first, on purpose. Before writing a single line of Terraform, every resource — the bucket, the OAC, the distribution, the policy — was created and understood by hand, then torn down cleanly. Only once the *why* behind each setting was clear did the project move to code.
This ordering matters more than it might seem: Terraform will happily create resources you don't understand. Doing ClickOps first meant every `resource` block below was a translation of something already reasoned through, not a copy-pasted template.
## Key design decisions
| Decision | Choice | Why |
|---|---|---|
| Access control | CloudFront OAC (not OAI) | Current AWS-recommended pattern; supports precise `SourceArn` conditions |
| Object ownership | `BucketOwnerEnforced` | Disables ACLs entirely — the modern default recommended by AWS since 2023 |
| Encryption | SSE-S3 (AES256) | Sufficient for this use case; SSE-KMS would add key-rotation control at extra cost/complexity not needed here |
| CloudFront price class | `PriceClass_100` | This is a portfolio project — US/Canada/Europe edge locations only, no need to pay for global (`PriceClass_All`) coverage nobody will use |
| Terraform state | Local (no S3 backend) | Single-person project — remote state + locking solves a multi-user concurrency problem this project doesn't have |
| Provider versioning | `~> 5.0` | Pins to the AWS provider's 5.x line — patches and minor releases only, no unannounced breaking changes |
| Region | Variable with default (`us-east-1`) | Hardcoding works but doesn't scale; a variable keeps the region consistent across every file that needs it |
| Bucket naming | Hardcoded | S3 bucket names are globally unique — a fixed real name made more sense than a randomized suffix for this project |
| SSL/TLS Certificate | CloudFront Default (`*.cloudfront.net`) | Cost-optimized for a portfolio project; accepts the trade-off of `TLSv1` as the minimum protocol version. A custom domain + ACM certificate would be required in production to enforce `TLSv1.2+` |
Explicitly **out of scope** (for now): Lambda/event-driven processing, DynamoDB, a custom domain via Route 53, and WAF. These are cost/complexity the project's current goals don't need — noted as possible P4.5/P5 extensions.
## Tech stack
- **Terraform** `>= 1.9.0`, AWS provider `~> 5.0`
- **AWS S3** — private storage, versioned, encrypted
- **AWS CloudFront** — CDN with Origin Access Control
- **AWS IAM** — least-privilege bucket policy (`s3:GetObject` only, scoped by `SourceArn`)
## Project structure
```
p4-ai-gallery/
├── terraform/
│   ├── providers.tf     # Terraform + AWS provider config
│   ├── variables.tf     # aws_region variable
│   ├── s3_bucket.tf     # bucket, versioning, public access block, ownership, encryption
│   ├── cloudfront.tf    # OAC, distribution, bucket policy
│   └── outputs.tf       # CloudFront domain, bucket name
└── .gitignore           # excludes .terraform/, tfstate, tfvars
```
## Deploying
```bash
cd terraform
terraform init
terraform plan   # review the 8 resources before creating anything
terraform apply
```
## Verifying the security boundary
After uploading a test object:
```bash
# Direct S3 access — expected: AccessDenied
curl https://<bucket-name>.s3.<aws-region>.amazonaws.com/test.jpg
# Via CloudFront — expected: the file downloads
curl https://<cloudfront-domain>/test.jpg -o result.jpg
```
## What's next
- Storage tiering: `gallery/thumbnails/` (S3 Standard), `gallery/full-res/` (Intelligent-Tiering), `gallery/archive/` (Glacier via lifecycle rule at 90 days)
- Metadata schema: ULID-based `image_id` (chosen over UUID for lexicographic, timestamp-ordered sorting), storing prompt, model, dimensions, and explicit S3 keys per asset
- AI image generation pipeline feeding the bucket
---
*Built as part of ongoing AWS SAA-C03 exam prep — the goal was never just "make it work," but understanding why each piece is configured the way it is.*
