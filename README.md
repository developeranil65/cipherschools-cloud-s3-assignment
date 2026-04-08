# AWS S3 Static Website Deployment

This repository contains my personal portfolio website optimized to be hosted entirely on Amazon S3 as a Static Website. 

## Project Structure

Inside the `anil-s3-assignment` folder, you'll find:
- `index.html` - The main structure of the portfolio.
- `style.css` - Custom styles and layout configuration.
- `script.js` - Scroll animations and interactivity.

## How to Deploy to AWS S3

1. **Create an S3 Bucket**
   - Log in to the AWS Management Console and go to S3.
   - Click **Create bucket**.
   - Input a unique bucket name (e.g., `anil-portfolio-static-xyz`).
   - Uncheck "Block all public access" and acknowledge the warning (required for a public-facing static site).
   - Click **Create bucket**.

2. **Enable Static Website Hosting**
   - Go to your newly created bucket and navigate to the **Properties** tab.
   - Scroll down to "Static website hosting" and click **Edit**.
   - Choose **Enable**.
   - For **Index document**, enter `index.html`.
   - Click **Save changes**.

3. **Upload Files**
   - Go to the **Objects** tab in your bucket.
   - Click **Upload**.
   - Add `index.html`, `style.css`, and `script.js` from this folder to the bucket.
   - Click **Upload**.

4. **Bucket Policy for Public Read Access**
   - Go to the **Permissions** tab.
   - Scroll to "Bucket policy" and click **Edit**.
   - Add the following policy (replace `YOUR-BUCKET-NAME` with your actual bucket name):
   
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "PublicReadGetObject",
               "Effect": "Allow",
               "Principal": "*",
               "Action": "s3:GetObject",
               "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
           }
       ]
   }
   ```
   - Click **Save changes**.

5. **Access Your Website**
   - Go back to the **Properties** tab and scroll down to the "Static website hosting" section.
   - Click the "Bucket website endpoint" URL to view your live portfolio!

Enjoy the fast and scalable static portfolio!
