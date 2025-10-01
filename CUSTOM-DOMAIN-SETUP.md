# Custom Domain Setup Guide

## Connecting Your Squarespace Domain to GitHub Pages

### Part 1: Configure DNS in Squarespace

1. **Log into Squarespace:**
   - Go to your Squarespace account
   - Navigate to **Settings** → **Domains** → **Your Domain**
   - Click on **DNS Settings**

2. **Add DNS Records:**
   You need to add the following DNS records:

   **For Apex Domain (e.g., ankurmehrotra.com):**
   - Add **4 A Records** pointing to GitHub's IP addresses:
     ```
     Type: A
     Host: @
     Value: 185.199.108.153
     
     Type: A
     Host: @
     Value: 185.199.109.153
     
     Type: A
     Host: @
     Value: 185.199.110.153
     
     Type: A
     Host: @
     Value: 185.199.111.153
     ```

   **For www subdomain (e.g., www.ankurmehrotra.com):**
   - Add a **CNAME Record**:
     ```
     Type: CNAME
     Host: www
     Value: ankur-mehrotra.github.io
     ```

3. **Save DNS Changes**
   - Changes can take 24-48 hours to propagate (usually faster, 1-4 hours)

### Part 2: Configure Custom Domain in GitHub

1. **Go to GitHub Repository Settings:**
   - Visit: https://github.com/ankur-mehrotra/ankur-mehrotra-portfolio/settings/pages

2. **Add Custom Domain:**
   - Under "Custom domain", enter your domain (e.g., `ankurmehrotra.com` or `www.ankurmehrotra.com`)
   - Click **Save**

3. **Wait for DNS Check:**
   - GitHub will verify DNS configuration (may take a few minutes to hours)
   - Once verified, you'll see a green checkmark

4. **Enable HTTPS:**
   - Once DNS is verified, check the box "Enforce HTTPS"
   - This ensures secure connection (https://)
   - GitHub provides free SSL certificate

### Part 3: Create CNAME File (Already configured if using GitHub UI)

If you added the domain through GitHub's UI, this is automatic. If you need to do it manually:

Create a file named `CNAME` in the root of your repository with your domain:
```
yourdomain.com
```

### Important Notes:

- **Choose one:** Either use apex domain (ankurmehrotra.com) OR www subdomain (www.ankurmehrotra.com)
- **Recommended:** Use www subdomain for better performance and flexibility
- **SSL Certificate:** GitHub automatically provides free HTTPS via Let's Encrypt
- **Propagation Time:** DNS changes can take 1-48 hours (usually 1-4 hours)

### Verification Steps:

1. **Check DNS Propagation:**
   - Visit: https://dnschecker.org
   - Enter your domain
   - Check if DNS records are propagating globally

2. **Test Your Domain:**
   - Once DNS propagates, visit your domain
   - It should redirect to your GitHub Pages site
   - HTTPS should work after enabling it in GitHub

### Troubleshooting:

**Domain not working?**
- Wait longer (DNS propagation can take time)
- Double-check DNS records in Squarespace
- Ensure CNAME file exists in repository
- Check GitHub Pages settings

**HTTPS not working?**
- Wait 24 hours after DNS verification
- Ensure "Enforce HTTPS" is checked
- Try refreshing the GitHub Pages settings page

**504 Error?**
- DNS hasn't propagated yet
- Wait and try again later

### Alternative: Using Subdomain Only

If you want to use only the www subdomain:

1. In Squarespace DNS, only add the CNAME record (no A records needed)
2. In GitHub, set custom domain to: `www.yourdomain.com`
3. This is often faster to set up and propagate

### What Domain Should You Use?

Let me know your Squarespace domain name, and I can provide specific DNS configuration for your exact domain!
