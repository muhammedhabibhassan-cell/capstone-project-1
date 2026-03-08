TVET Student Photo & Signature Capture App

A static web application for capturing student photos and signatures, deployed on AWS S3 and CloudFront.
Project Information
Resource	Details
S3 Bucket Name	app-capt-album
S3 Website URL	http://app-capt-album.s3-website-us-east-1.amazonaws.com
CloudFront Domain	d20ynkvvolnojt.cloudfront.net
CloudFront URL	https://d20ynkvvolnojt.cloudfront.net
Distribution ID	E3KCU5Q1F9TZQ6
AWS Account ID	950288991702
Region	us-east-1
Features

    Camera photo capture with flash, grid, and zoom controls

    Signature pad with pressure sensitivity

    Student search functionality

    Progress tracking with completion badges

    Responsive design for mobile and desktop

    Mock data for testing (3 centers, 6 students)

Technologies Used

    Frontend: HTML5, CSS3, JavaScript (ES6+)

    Cloud Services: AWS S3, AWS CloudFront

    Icons: Font Awesome 6

    Version Control: Git/GitHub

Deployment Architecture
text

┌─────────┐     ┌──────────┐     ┌─────────┐
│ Browser │────▶│CloudFront│────▶│   S3    │
└─────────┘     │   CDN    │     │  Bucket │
                └──────────┘     └─────────┘
                      │                │
                      └───HTTPS───────┘

Screenshots
1. S3 Bucket Policy

https://images/s3-bucket-policy.png
Bucket policy configured for public read access
2. S3 Upload Success

https://images/s3-upload-success.png
Files successfully uploaded to S3 bucket
3. S3 Website Live

https://images/s3-website-live.png
Application running on S3 website endpoint
4. CloudFront Distribution

https://images/cloudfront-distribution.png
CloudFront distribution deployed and active
5. CloudFront Live Website

https://images/cloudfront-live.png
Application running through CloudFront with HTTPS
Deployment Steps
Step 1: Create S3 Bucket

    Created bucket app-capt-album in us-east-1

    Disabled "Block all public access"

    Acknowledged public access settings

Step 2: Configure Static Website Hosting

    Enabled static website hosting

    Index document: index.html

    Error document: error.html

    Endpoint: http://app-capt-album.s3-website-us-east-1.amazonaws.com

Step 3: Apply Bucket Policy
json

{
    "Version": "2012-10-17",
    "Id": "PolicyForCloudFrontPrivateContent",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::app-capt-album/*"
        },
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::app-capt-album/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::950288991702:distribution/E3KCU5Q1F9TZQ6"
                }
            }
        }
    ]
}

Step 4: Upload Files

    Uploaded index.html (complete application)

    Uploaded error.html (custom 404 page)

Step 5: Create CloudFront Distribution

    Origin: app-capt-album.s3-website-us-east-1.amazonaws.com

    Protocol: HTTP Only

    Origin Access: Public

    Viewer protocol: Redirect HTTP to HTTPS

    Default root object: index.html

    Distribution ID: E3KCU5Q1F9TZQ6

    Domain: d20ynkvvolnojt.cloudfront.net

Step 6: Test Deployment

    S3 website: http://app-capt-album.s3-website-us-east-1.amazonaws.com

    CloudFront: https://d20ynkvvolnojt.cloudfront.net

    Camera access functional

    Signature pad functional

    All features working

Testing Instructions

    Select a Center: Choose from Abuja North, Lagos Tech, or Kano Skills

    Select a Skill: Choose from available skills

    Select a Student: Pick a student from the list

    Capture Photo: Click "Capture Photo" → Take photo → Save

    Capture Signature: Click "Capture Signature" → Draw signature → Save

    Search: Use Ctrl+F or click search to find students

    Download: Click "Download Captures" to save files

Clean Up Instructions

To avoid ongoing charges:
1. Disable CloudFront Distribution

    Go to CloudFront Console

    Select distribution E3KCU5Q1F9TZQ6

    Click "Disable"

    Wait for status to show "Disabled"

2. Delete CloudFront Distribution

    After disabled, select and click "Delete"

    Confirm deletion

3. Empty S3 Bucket

    Go to S3 Console → app-capt-album

    Click "Empty"

    Type "permanently delete"

    Click "Empty"

4. Delete S3 Bucket

    After emptying, click "Delete"

    Type app-capt-album

    Click "Delete bucket"

License

This project is created for educational purposes as part of a cloud deployment exercise.
Acknowledgments

    AWS Free Tier for deployment resources

    Font Awesome for icons

    Modern browser APIs for camera and canvas functionality