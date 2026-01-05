# AWS Deployment

Deploy Stronzi to AWS S3 and CloudFront for fast, global static hosting.

## Overview

The project includes automated deployment via GitHub Actions that:

1. Builds the application
2. Uploads to S3
3. Invalidates CloudFront cache
4. Deploys on every push to `main`

**Live Demo:** [https://stronzi.gaulatti.com](https://stronzi.gaulatti.com)

## Prerequisites

### AWS Resources

You need:

- **S3 Bucket** - For hosting static files
- **CloudFront Distribution** - For CDN and HTTPS
- **IAM User** - With deployment permissions
- **Route 53** (optional) - For custom domain

### Required Permissions

IAM user needs these permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::your-bucket-name", "arn:aws:s3:::your-bucket-name/*"]
    },
    {
      "Effect": "Allow",
      "Action": ["cloudfront:CreateInvalidation"],
      "Resource": "*"
    }
  ]
}
```

## AWS Setup

### 1. Create S3 Bucket

```bash
aws s3 mb s3://your-bucket-name --region us-east-1
```

**Configure for static hosting:**

1. Go to S3 Console
2. Select your bucket
3. Go to Properties → Static website hosting
4. Enable it
5. Set index document: `index.html`
6. Set error document: `index.html` (for SPA routing)

**Bucket Policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
```

### 2. Create CloudFront Distribution

1. Go to CloudFront Console
2. Create distribution
3. **Origin domain:** Select your S3 bucket
4. **Origin access:** Public
5. **Viewer protocol policy:** Redirect HTTP to HTTPS
6. **Allowed HTTP methods:** GET, HEAD
7. **Cache policy:** CachingOptimized
8. **Price class:** Use all edge locations (or choose based on needs)

**Custom Error Pages:**

Add custom error response:

- **HTTP error code:** 403, 404
- **Response page path:** `/index.html`
- **HTTP response code:** 200

This enables client-side routing.

### 3. Configure Custom Domain (Optional)

**In Route 53:**

1. Create hosted zone (if not exists)
2. Create A record:
   - **Name:** `stronzi` (or your subdomain)
   - **Type:** A - IPv4 address
   - **Alias:** Yes
   - **Route traffic to:** CloudFront distribution

**In CloudFront:**

1. Edit distribution
2. **Alternate domain names (CNAMEs):** `stronzi.yourdomain.com`
3. **SSL certificate:** Request or import certificate via ACM
   - Must be in `us-east-1` region
   - Verify domain ownership

**In ACM (Certificate Manager):**

1. Request public certificate
2. **Domain name:** `stronzi.yourdomain.com`
3. **Validation:** DNS validation (recommended)
4. Add CNAME records to Route 53
5. Wait for validation
6. Use certificate in CloudFront

## GitHub Secrets Setup

### Required Secrets

In your GitHub repository, go to Settings → Secrets and variables → Actions:

**Secrets:**

- `AWS_ACCESS_KEY_ID` - IAM user access key
- `AWS_SECRET_ACCESS_KEY` - IAM user secret key

**Variables:**

- `AWS_REGION` - AWS region (e.g., `us-east-1`)
- `BUCKET_NAME` - S3 bucket name
- `DISTRIBUTION_ID` - CloudFront distribution ID

### Getting Distribution ID

```bash
aws cloudfront list-distributions --query "DistributionList.Items[*].[Id,DomainName]" --output table
```

Or from CloudFront Console → Copy distribution ID

## Deployment Workflow

### Automatic Deployment

The workflow in `.github/workflows/deploy.yml` triggers on:

```yaml
on:
  push:
    branches:
      - main
```

**Workflow steps:**

1. **Checkout code**

   ```yaml
   - uses: actions/checkout@v3
   ```

2. **Setup Node.js 22**

   ```yaml
   - uses: actions/setup-node@v4
     with:
       node-version: 22
   ```

3. **Configure AWS credentials**

   ```yaml
   - uses: aws-actions/configure-aws-credentials@v4.0.2
     with:
       aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
       aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
       aws-region: ${{ vars.AWS_REGION }}
   ```

4. **Install dependencies**

   ```yaml
   - run: npm install
   ```

5. **Build application**

   ```yaml
   - run: npm run build
   ```

6. **Upload to S3**

   ```yaml
   - run: |
       aws s3 rm s3://${{ vars.BUCKET_NAME }} --recursive
       aws s3 sync build/client/ s3://${{ vars.BUCKET_NAME }}
   ```

7. **Invalidate CloudFront cache**
   ```yaml
   - run: |
       aws cloudfront create-invalidation \
         --distribution-id ${{ vars.DISTRIBUTION_ID }} \
         --paths "/index.html"
   ```

### Manual Deployment

Deploy manually from your local machine:

```bash
# 1. Build the application
npm run build

# 2. Sync to S3
aws s3 sync build/client/ s3://your-bucket-name --delete

# 3. Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

### Invalidation Paths

**Minimal (faster, cheaper):**

```bash
--paths "/index.html"
```

**Complete (recommended for major updates):**

```bash
--paths "/*"
```

**Specific paths:**

```bash
--paths "/index.html" "/assets/*"
```

## Build Configuration

### Base URL Configuration

If deploying to a subdirectory, update `vite.config.ts`:

```tsx
export default defineConfig({
  base: '/stronzi/', // Add base path
  plugins: [remix(), tsconfigPaths()]
});
```

### Environment Variables

For build-time configuration, create `.env.production`:

```env
VITE_API_URL=https://api.example.com
VITE_APP_NAME=Stronzi
```

Access in code:

```tsx
const apiUrl = import.meta.env.VITE_API_URL;
```

## Performance Optimization

### CloudFront Settings

**Cache Behavior:**

- **Path pattern:** Default (\*)
- **Compress objects:** Yes
- **Viewer protocol policy:** Redirect HTTP to HTTPS
- **Cache policy:** CachingOptimized
- **Origin request policy:** None

**For API routes (if added later):**

- Create separate behavior for `/api/*`
- **Cache policy:** CachingDisabled
- **Origin request policy:** AllViewer

### S3 Settings

**Versioning:**

- Enable for rollback capability

**Lifecycle rules:**

- Delete old versions after 30 days

**Transfer acceleration:**

- Enable for faster uploads (optional)

## Monitoring

### CloudWatch Metrics

Monitor:

- **Requests** - Total request count
- **Bytes downloaded** - Data transfer
- **Error rate** - 4xx and 5xx errors
- **Cache hit ratio** - CloudFront cache effectiveness

### CloudFront Reports

Access in CloudFront Console:

- Popular objects
- Top referrers
- Usage reports
- Viewers (locations, devices, browsers)

### Logging

**S3 Server Access Logs:**

```bash
# Enable on bucket
aws s3api put-bucket-logging \
  --bucket your-bucket-name \
  --bucket-logging-status \
    '{"LoggingEnabled":{"TargetBucket":"your-logs-bucket","TargetPrefix":"s3-logs/"}}'
```

**CloudFront Access Logs:**

1. CloudFront Console → Distribution
2. Edit → Logging: On
3. S3 bucket for logs
4. Log prefix: `cloudfront-logs/`

## Costs

### Estimated Monthly Costs

**S3:**

- Storage: ~$0.023 per GB
- Requests: ~$0.0004 per 1,000 GET requests
- **Typical:** $0.50 - $2/month

**CloudFront:**

- Data transfer: $0.085 per GB (first 10 TB)
- Requests: $0.0075 per 10,000 HTTPS requests
- **Typical:** $1 - $10/month (depending on traffic)

**Route 53:**

- Hosted zone: $0.50/month
- Queries: $0.40 per million
- **Typical:** $0.50 - $1/month

**Total:** ~$2-13/month for low-medium traffic

### Free Tier

**CloudFront:**

- 1 TB data transfer out per month
- 10,000,000 HTTP/HTTPS requests per month
- Valid for 12 months

**S3:**

- 5 GB storage
- 20,000 GET requests
- 2,000 PUT requests
- Valid for 12 months

## Troubleshooting

### Deployment Fails

**Check GitHub Actions logs:**

1. Go to Actions tab
2. Click failed workflow
3. Review error messages

**Common issues:**

- Invalid AWS credentials → Check secrets
- Insufficient permissions → Update IAM policy
- Bucket doesn't exist → Create bucket
- Region mismatch → Check region configuration

### 403 Errors

**S3 bucket policy issue:**

- Verify bucket policy allows public read
- Check bucket is public

**CloudFront origin issue:**

- Verify origin is configured correctly
- Check origin protocol policy

### 404 Errors

**Missing index.html:**

- Ensure build completed successfully
- Check files uploaded to S3

**SPA routing not working:**

- Add CloudFront custom error response
- 403/404 → /index.html (200)

### Cache Issues

**Old content showing:**

```bash
# Invalidate all
aws cloudfront create-invalidation \
  --distribution-id YOUR_ID \
  --paths "/*"
```

**Bypass cache for testing:**
Add query parameter: `?v=1234`

## Security

### HTTPS Only

Enforce in CloudFront:

- **Viewer protocol policy:** Redirect HTTP to HTTPS

### Bucket Security

- Bucket should **not** be public (use CloudFront)
- Enable versioning for recovery
- Enable encryption at rest

### Access Control

- Use IAM roles for EC2/Lambda (if applicable)
- Rotate access keys regularly
- Use least-privilege permissions

---

[← Back to Docker Deployment](Docker-Deployment.md) | [Next: Alternative Platforms →](Alternative-Platforms.md)
