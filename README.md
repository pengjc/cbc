# Carolinas Blending Conference Website

This project contains the website for the Carolinas Blending Conference, deployed on AWS S3 and CloudFront.

## Project Structure

```
cbc/
├── src/                    # Website source files
│   ├── index.html
│   ├── register.html
│   ├── schedule.html
│   ├── speakers.html
│   ├── venue.html
│   └── css/
│       └── style.css
├── .env                    # AWS configuration (not in git)
├── .env.example           # Example environment variables
├── package.json           # NPM scripts for deployment
└── README.md             # This file
```

## Quick Start

### Local Development

Start a local development server with live reload:
```bash
npm run dev
```
or
```bash
npm start
```

This will open your browser at http://localhost:8080 and automatically reload when you save changes to any files in the `src/` directory.

### Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure AWS credentials:**
   Make sure you have AWS CLI configured with appropriate credentials:
   ```bash
   aws configure
   ```

3. **Environment variables:**
   The `.env` file contains your AWS configuration. Update it if needed:
   ```
   AWS_S3_BUCKET=carolinas-blending-conference
   AWS_CLOUDFRONT_DISTRIBUTION_ID=E2KS1UXYBJHXGC
   AWS_REGION=us-east-1
   ```

## Deployment Scripts

### Deploy to Production
Sync files to S3 and invalidate CloudFront cache:
```bash
npm run deploy
```

### Sync Only
Upload files to S3 without invalidating cache:
```bash
npm run sync
```

### Invalidate Cache Only
Clear CloudFront cache:
```bash
npm run invalidate
```

### Dry Run
Preview what files would be uploaded without actually uploading:
```bash
npm run deploy:dry-run
```

### Check Environment
Verify your environment variables are loaded:
```bash
npm run check-env
```

## AWS Architecture

- **S3 Bucket:** `carolinas-blending-conference` (private, CloudFront access only)
- **CloudFront Distribution:** `E2KS1UXYBJHXGC`
- **Domain:** carolinasblendingconference.org
- **SSL Certificate:** AWS Certificate Manager (ACM)
- **DNS:** AWS Route 53

## Security

- S3 bucket is private and only accessible through CloudFront
- Origin Access Control (OAC) secures S3 to CloudFront connection
- All traffic uses HTTPS
- SSL certificate auto-renews through ACM

## Domain

- Main site: https://carolinasblendingconference.org
- WWW redirect: https://www.carolinasblendingconference.org
- CloudFront URL: https://d141y1e3rxb85r.cloudfront.net

---

## Legacy Documentation

## Local Testing

Simply open `index.html` in a web browser to test locally.

## AWS Deployment Options

### Option 1: S3 Static Website Hosting (Simple)

This is the easiest option for hosting a static website.

#### Prerequisites
- AWS Account
- AWS CLI installed and configured (`aws configure`)

#### Steps

1. **Create an S3 Bucket**
   ```bash
   # Replace 'your-conference-website' with your desired bucket name
   aws s3 mb s3://your-conference-website
   ```

2. **Enable Static Website Hosting**
   ```bash
   aws s3 website s3://your-conference-website \
     --index-document index.html \
     --error-document index.html
   ```

3. **Update Bucket Policy for Public Access**
   
   Create a file named `bucket-policy.json`:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-conference-website/*"
       }
     ]
   }
   ```
   
   Apply the policy:
   ```bash
   aws s3api put-bucket-policy \
     --bucket your-conference-website \
     --policy file://bucket-policy.json
   ```

4. **Upload Website Files**
   ```bash
   aws s3 sync . s3://your-conference-website \
     --exclude ".git/*" \
     --exclude "*.md" \
     --exclude "*.sh" \
     --exclude "bucket-policy.json"
   ```

5. **Access Your Website**
   
   Your website will be available at:
   ```
   http://your-conference-website.s3-website-us-east-1.amazonaws.com
   ```
   (Replace `us-east-1` with your region)

### Option 2: S3 + CloudFront (Recommended for Production)

This option provides better performance, HTTPS support, and custom domain names.

#### Steps

1. **Create S3 Bucket** (same as Option 1, step 1)

2. **Upload Files** (same as Option 1, step 4)

3. **Create CloudFront Distribution**
   ```bash
   aws cloudfront create-distribution \
     --origin-domain-name your-conference-website.s3.amazonaws.com \
     --default-root-object index.html
   ```
   
   Or use the AWS Console:
   - Go to CloudFront in AWS Console
   - Create Distribution
   - Select your S3 bucket as the origin
   - Set default root object to `index.html`
   - Enable HTTPS
   - Create distribution

4. **Configure Custom Domain (Optional)**
   - Register a domain in Route 53 or use existing domain
   - Create SSL certificate in AWS Certificate Manager
   - Add alternate domain name (CNAME) in CloudFront settings
   - Update DNS records to point to CloudFront distribution

### Option 3: Using the Deployment Scripts

Two scripts are provided for convenience:

**Initial Setup** (run once):
```bash
./init-aws.sh your-conference-website us-east-1
```

This creates the S3 bucket, enables static website hosting, and configures all necessary permissions.

**Sync Changes** (run after each update):
```bash
./sync-to-aws.sh your-conference-website
```

This uploads your files your HTML, CSS, or other files:

```bash
# Sync changes to S3
./sync-to-aws.sh your-conference-website

# Preview changes without uploading
./sync-to-aws.sh your-conference-website --dry-run
```bash
# Sync changes to S3
aws s3 sync . s3://your-conference-website \
  --exclude ".git/*" \
  --exclude "*.md" \
  --exclude "*.sh" \
  --exclude "bucket-policy.json"

# If using CloudFront, create invalidation to clear cache
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

## Cost Estimation

- **S3 Storage**: ~$0.023 per GB/month
- **S3 Requests**: Minimal for static sites
- **CloudFront**: First 1TB transfer free tier, then ~$0.085 per GB
- **Route 53** (if using custom domain): $0.50 per hosted zone per month

For a typical small conference website, expect $1-5/month.

## Customization

### Update Conference Information

Edit the HTML files to update:
- Conference name and dates
- Speaker information
- Schedule details
- Venue location
- Registration pricing

### Modify Styling

Edit `css/style.css` to change:
- Colors (search for color codes like `#667eea`)
- Fonts
- Layout and spacing
- Responsive breakpoints

### Add Images

1. Create an `images/` folder
2. Add your images
3. Reference them in HTML: `<img src="images/your-image.jpg">`
4. Update deployment to include images folder

## Security Best Practices

1. **Use CloudFront with HTTPS** - Provides SSL/TLS encryption
2. **Enable S3 bucket versioning** - Allows rollback if needed
3. **Set appropriate cache headers** - Improves performance
4. **Use AWS WAF** (optional) - Protects against common web exploits
5. **Enable CloudFront access logs** - Monitor traffic

## Troubleshooting

### Website Not Loading
- Check bucket policy allows public read access
- Verify static website hosting is enabled
- Check CloudFront distribution status (wait 10-15 min for deployment)

### CSS Not Loading
- Ensure correct file paths in HTML
- Check MIME types are set correctly
- Clear CloudFront cache with invalidation

### 403 Forbidden Error
- Bucket policy missing or incorrect
- Files not public
- CloudFront origin access identity misconfigured

## Resources

- [AWS S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [Route 53 Documentation](https://docs.aws.amazon.com/route53/)

## Support

For questions or issues, contact: info@techconf2026.com
