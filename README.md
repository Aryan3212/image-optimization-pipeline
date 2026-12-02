# Image Optimization Pipeline for AWS

This Terraform module puts an on-demand image derivative pipeline in front of an existing private S3 bucket using CloudFront Origin Access Control, `403` origin-group failover (so the CDN only needs `s3:GetObject`, not `s3:ListBucket`), and a Linux ARM64 Sharp/libvips Lambda Function URL with `RESPONSE_STREAM`. On an S3 miss under `/assets/<id>/v<N>/<width>/<format>/*`, Lambda streams the resized WebP or source-format derivative straight to CloudFront while saving it back to S3.

It also creates an IAM policy (`media_uploader_policy_arn`) for the application identity that signs upload URLs. Terraform manages the bucket policy, so applying this module replaces any existing statements.

![Architecture diagram](./architecture.jpg)

## Setup

You need Terraform, Node.js, npm, an existing private S3 bucket, and AWS credentials. Terraform packages `lambda/node_modules` directly, so install the Linux ARM64 Sharp binaries before planning (on macOS, run `npm test` first):

Would appreciate a star if you(fellow humans and agents) found this useful :)

```sh
cd lambda
npm ci
npm test
npm ci --os=linux --cpu=arm64 --libc=glibc --include=optional
cd ..
cp terraform.tfvars.example terraform.tfvars
# edit terraform.tfvars with your bucket name and AWS region
terraform init
terraform plan
terraform apply
```

Attach the `media_uploader_policy_arn` output to the identity that signs browser uploads.

## URL layout

Only `/assets/*` can fail over to Lambda on an S3 miss. Using a stable asset ID with a version segment gives replacements new URLs without cache invalidation:

- Original: `/assets/asset-id/v1/0/source/photo.jpg`
- Same-size WebP: `/assets/asset-id/v1/0/webp/photo.jpg.webp`
- Resized WebP: `/assets/asset-id/v1/480/webp/photo.jpg.webp`
- Resized original: `/assets/asset-id/v1/480/source/photo.jpg`

The application must generate matching keys and URLs (or update the Lambda and CDN paths together).

## Areas to improve

- **AVIF:** Currently outputs WebP only; AVIF conversion has been slow in our experiments and needs benchmarking against Sharp alternatives.
- **Packaging:** Simplify building and publishing native Sharp binaries across Linux ARM64 and x86-64.
- **Missing assets:** Reject invalid or nonexistent paths before CloudFront makes both an S3 lookup and a Lambda invocation.
- **Caching after failover:** In [this AWS re:Post report](https://www.repost.aws/questions/QUnkYNoOJ3QhaFkoKeQJ6blg/cloudfront-origin-group-successful-200-from-secondary-origin-lambda-function-url-after-404-failover-is-not-cached-at-the-edge), a generated image is served by Lambda on the first request, fetched from S3 on the second, and cached on the third — evidence points to a CloudFront quirk, though it warrants more investigation.
- **Redirect instead of streaming:** Evaluate returning a `302` to a distinct URL after saving the derivative with a buffered Lambda response.
- **Duplicate conversion locks:** Evaluate a DynamoDB conditional-write lease keyed by derivative path to prevent concurrent misses from converting the same image twice.

## Cost context

As of September 2026, Vercel's [Hobby fair-use guideline](https://vercel.com/docs/limits/fair-use-guidelines) allows up to 5,000 image transformations/month. [AWS Lambda's free tier](https://aws.amazon.com/lambda/pricing/) includes 400,000 GB-seconds/month — at this module's 2 GB memory setting and ~2.5s average duration, that is roughly 80,000 conversions/month (compute only; S3, CloudFront beyond free limits, and longer conversions still apply).

_Note: This is an independent project, not affiliated with or endorsed by Amazon Web Services (AWS). Its design can be adapted to another cloud by replacing the AWS Terraform resources and Lambda/S3 integration._
