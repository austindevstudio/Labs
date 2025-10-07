
# AWS S3, Bash, and AWS CLI Lab

## Overview

This project demonstrates the use of AWS S3, Bash scripting, and the AWS CLI to automate file uploads, check S3 bucket configurations, and generate reports. It is designed as a hands-on lab to showcase practical skills with these technologies.

## Features

- Automates the upload of files from a local directory to an S3 bucket.
- Checks if the S3 bucket is public or private.
- Generates a detailed report of uploaded files, including their sizes.
- Verifies that uploaded files exist in the S3 bucket.

## Prerequisites

Before starting, ensure you have the following:

1. **AWS CLI** installed and configured with your credentials and region.
2. An **S3 bucket** created or the ability to create one.
3. **Bash shell** available (Linux, macOS, or WSL on Windows).
4. Basic knowledge of Bash scripting and AWS services.

## Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/aws-s3-bash-lab.git
   cd aws-s3-bash-lab
   ```

2. **Set up the environment**:
   - Create a local directory called `files-to-backup` and add sample files:
     ```bash
     mkdir files-to-backup
     echo "Sample content for File 1" > files-to-backup/file1.txt
     echo "Sample content for File 2" > files-to-backup/file2.txt
     ```

3. **Update the script**:
   - Open `s3_backup.sh` and modify the `BUCKET_NAME` variable to match your S3 bucket name.

4. **Make the script executable**:
   ```bash
   chmod +x s3_backup.sh
   ```

5. **Run the script**:
   ```bash
   ./s3_backup.sh
   ```

6. **Check the output**:
   - A report will be generated in `upload_report.txt`.
   - Verify the uploaded files in the S3 bucket using the AWS CLI or AWS Management Console.

## Files

- `s3_backup.sh`: Bash script to automate file uploads, generate reports, and check S3 bucket security.
- `upload_report.txt`: Report generated after running the script, containing details of uploaded files and S3 bucket status.

## Learning Objectives

- Gain hands-on experience with AWS S3 and the AWS CLI.
- Understand how to automate tasks using Bash scripting.
- Learn to verify and validate S3 bucket configurations for security.

## Clean-Up

After completing the lab, you can clean up by deleting the files and bucket:

```bash
aws s3 rm s3://<your-bucket-name> --recursive
aws s3 rb s3://<your-bucket-name>
rm -rf files-to-backup upload_report.txt
```

## Contributing

If you'd like to contribute to this project, feel free to fork the repository and submit a pull request.
