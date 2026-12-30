<<<<<< HEAD
# Static Websites for S3 Hosting

This is a complete static website ready to be uploaded to Amazon S3 for hosting.

## Files Included   

- `index.html` - Main website pages (homepage with all sections)
- `404.html` - Custom 404 error page
- `README.md` - This file

## Features

✅ Fully responsive design (mobile, tablet, desktop)
✅ Modern gradient styling
✅ Smooth animations and transitions
✅ Contact form
✅ Navigation menu
✅ No external dependencies (no CDNs required)
✅ SEO-friendly HTML structure
✅ Fast loading times
✅ 404 error page included

## How to Upload to S3

### Step 1: Create an S3 Bucket

1. Go to [AWS S3 Console](https://s3.amazonaws.com)
2. Click "Create bucket"
3. Enter bucket name (e.g., `my-portfolio-website`)
4. Choose a region close to your users
5. **Uncheck** "Block all public access" (for public website)
6. Click "Create bucket"

### Step 2: Enable Static Website Hosting

1. Go to your bucket → Properties tab
2. Scroll to "Static website hosting"
3. Click "Edit"
4. Enable "Static website hosting"
5. Set **Index document**: `index.html`
6. Set **Error document**: `404.html`
7. Click "Save changes"

### Step 3: Upload Files

**Option A: Using AWS Console**
1. Go to your bucket → Objects tab
2. Click "Upload"
3. Drag and drop or select `index.html` and `404.html`
4. Click "Upload"

**Option B: Using AWS CLI**
```bash
aws s3 cp index.html s3://your-bucket-name/
aws s3 cp 404.html s3://your-bucket-name/
```

**Option C: Using AWS CLI (Sync)**
```bash
aws s3 sync . s3://your-bucket-name/ --exclude "README.md"
```

### Step 4: Set Bucket Policy for Public Access

1. Go to your bucket → Permissions tab
2. Click "Bucket policy"
3. Paste this policy (replace `your-bucket-name`):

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

4. Click "Save"

### Step 5: Access Your Website

Go to your bucket → Properties → Static website hosting endpoint

Your website URL will look like:
```
http://your-bucket-name.s3-website-region.amazonaws.com
```

## Customization

### Change Site Title
In `index.html`, look for:
```html
<title>My Awesome Portfolio</title>
```

### Update Logo/Brand Name
Find this line and change "MyPortfolio":
```html
<div class="logo">MyPortfolio</div>
```

### Modify Content
Edit the following sections in `index.html`:
- Hero section (h1, p tags)
- Features section (feature cards)
- Services section (service items)
- Contact form
- Footer

### Change Colors
Update these gradient colors in the CSS:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

## Adding More Pages

To add new pages:
1. Create a new HTML file (e.g., `about.html`)
2. Use the same HTML structure as `index.html`
3. Upload to S3 like you did with index.html
4. Link to it from the navigation menu

## Performance Tips

- Keep file sizes small
- Minimize CSS/JavaScript
- Optimize images if you add them
- Use S3 CloudFront for global distribution
- Enable gzip compression

## Adding a Custom Domain

1. Register a domain (Route53 or external registrar)
2. In Route53, create an A record pointing to your S3 website
3. Note: S3 bucket name must match your domain name for this to work

## Troubleshooting

**Page shows 404:**
- Check that `index.html` is in the bucket root
- Ensure static website hosting is enabled

**Changes not showing:**
- Clear browser cache (Ctrl+Shift+Delete)
- Wait a few minutes for S3 propagation

**Cannot access website:**
- Check bucket policy allows public access
- Verify static website hosting is enabled
- Check security groups and ACLs

## Cost Considerations

S3 static hosting is very affordable:
- Storage: ~$0.023 per GB/month
- Data transfer: ~$0.09 per GB (first 1GB free)
- No charges for PUT requests on uploads

## Next Steps

1. Upload the files to S3
2. Test your website
3. Add your custom domain
4. Consider CloudFront for faster delivery
5. Set up Route53 for DNS management

## Support

For AWS S3 documentation: https://docs.aws.amazon.com/s3/
For pricing: https://aws.amazon.com/s3/pricing/

---

Happy learning! Your static website is ready to go! 🚀
=======
# Static-page
Practical
>>>>>>> 41c2ebdda31e4fb3e955649c6c57197110c216d9
