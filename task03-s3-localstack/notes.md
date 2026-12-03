# Task 1: Set Up LocalStack and Create a Secure S3 Bucket

## 1. Objective

The objective was to create a local AWS simulation environment using Docker and LocalStack, create an S3 bucket, upload three sample files, and configure security settings to prevent unauthorized public access.

The task included installing Docker, starting LocalStack, configuring AWS CLI, creating an S3 bucket, uploading files, applying a bucket policy, enabling Block Public Access, and verifying security configurations.

---

## 2. Install Docker and Start LocalStack

Downloaded and installed Docker Desktop from the official website: https://www.docker.com/

Verified the installation in PowerShell:

```powershell
docker --version
```
<img width="817" height="68" alt="image" src="https://github.com/user-attachments/assets/e9394874-c1fe-4021-bcd1-76fbb87dfe50" />


Started LocalStack using Docker:

```powershell
docker run -d --name localstack -p 127.0.0.1:4566:4566 -e LOCALSTACK_AUTH_TOKEN=$env:LOCALSTACK_AUTH_TOKEN localstack/localstack
```

**Command details:**
- `-d`: Runs the container in the background.
- `--name`: Names the container `localstack`.
- `-p`: Maps port 4566 to localhost.
- `-e`: Passes the LocalStack authentication token.
- `localstack/localstack`: Specifies the official Docker image.

The authentication token was previously stored in the `LOCALSTACK_AUTH_TOKEN` PowerShell environment variable.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3d990013-e1e4-4078-9d82-ecd2e5bc55a6" />


### Verify LocalStack Health

```powershell
curl.exe http://localhost:4566/_localstack/health
```

This endpoint displays the status of LocalStack services and confirms whether they are running.

---

<img width="841" height="279" alt="image" src="https://github.com/user-attachments/assets/ef7c2f35-7c6b-4ded-b4e9-c0f94381ed4e" />


## 3. Configure AWS CLI Credentials

Configured dummy credentials for local testing because real AWS credentials are not required for LocalStack.

```powershell
$env:AWS_ACCESS_KEY_ID = "test"
$env:AWS_SECRET_ACCESS_KEY = "test"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

These variables configure the access key, secret key, and default AWS region.

---

## 4. Create an S3 Bucket and Upload Files

Created an S3 bucket named `bright-future-school-docs`:

```powershell
aws s3api create-bucket `
  --bucket bright-future-school-docs `
  --endpoint-url http://localhost:4566
```

The `--endpoint-url` option directs AWS CLI requests to LocalStack instead of real AWS.

<img width="838" height="131" alt="image" src="https://github.com/user-attachments/assets/92a26fcf-4b50-4afb-9c21-2011a9e8818b" />


Uploaded three sample text files:

```powershell
aws s3 cp file1.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
aws s3 cp file2.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
aws s3 cp file3.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
```

All three files were successfully uploaded.

---

<img width="748" height="130" alt="image" src="https://github.com/user-attachments/assets/ed4202a3-2eb5-4504-99a1-6fb05bc05e64" />


## 5. Create a Bucket Policy

Created `docs/policy.json` to deny public read and write access to bucket objects.

---

<img width="824" height="209" alt="image" src="https://github.com/user-attachments/assets/42017f80-43b0-4d8a-b29d-aa0aa208a138" />


## 6. Enable S3 Block Public Access

Enabled all four Block Public Access settings:

```powershell
aws s3api put-public-access-block `
  --bucket bright-future-school-docs `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" `
  --endpoint-url http://localhost:4566
```

**Settings explained:**

| Setting | Purpose |
|---|---|
| `BlockPublicAcls` | Blocks public ACLs. |
| `IgnorePublicAcls` | Ignores existing public ACLs. |
| `BlockPublicPolicy` | Blocks public bucket policies. |
| `RestrictPublicBuckets` | Restricts access to publicly configured buckets. |

Verified the settings:

```powershell
aws s3api get-public-access-block `
  --bucket bright-future-school-docs `
  --endpoint-url http://localhost:4566
```

---

<img width="728" height="157" alt="image" src="https://github.com/user-attachments/assets/734bec69-dcf2-4467-bad6-4c3159be707e" />


## 7. Test Public Access Restrictions

### Test 1: Initial Public Access Test

Attempted to access `file1.txt` through its HTTP URL:

```powershell
curl.exe -i http://localhost:4566/bright-future-school-docs/file1.txt
```

- **Expected:** HTTP 403 Forbidden.
- **Actual:** HTTP 200 OK.

### Test 2: Repeat Public Access Test

After enabling Block Public Access, repeated the same request:

```powershell
curl.exe -i http://localhost:4566/bright-future-school-docs/file1.txt
```

- **Expected:** HTTP 403 Forbidden.
- **Actual:** HTTP 200 OK.

<img width="740" height="195" alt="image" src="https://github.com/user-attachments/assets/e0d0ce74-f693-4411-84c5-ce49b0111036" />


#### I also tested downloading the object through AWS CLI (*Currently I Deny any public access including me by modifing the policy.json and change the policy back to deny everyone except me after runing the below test):

```powershell
aws s3 cp s3://bright-future-school-docs/file1.txt . --endpoint-url http://localhost:4566
```


The file downloaded successfully and displayed its contents. As I Deny any public access including me by modifing the 
policy.json


<img width="825" height="34" alt="image" src="https://github.com/user-attachments/assets/8aa5802e-ae2b-4f84-85ef-9683233ab040" />


### Important Note:

LocalStack just does not enforce the deny on the read and upload path, so curl and the CLI both still return the file. That is a known simulator gap.

So I prove the bucket is not public by checking two things the simulator does enforce: the bucket ACL is private, and the bucket policy is attached.

And I also reported the unexpected HTTP 200 responses and policy behaviour to my mentor.

---

## 8. Verify Bucket ACL and Attached Policy

Following my mentor's guidance, I checked whether the bucket ACL was private and whether the bucket policy was attached.

**Check Bucket ACL:**

```powershell
aws s3api get-bucket-acl `
  --bucket bright-future-school-docs `
  --endpoint-url http://localhost:4566
```

**Result:** The ACL was private, with permissions restricted to the bucket owner.

<img width="819" height="259" alt="image" src="https://github.com/user-attachments/assets/ff9a049e-ed59-46b2-95b5-6c2ec6ebb433" />

**Check Attached Bucket Policy:**

```powershell
aws s3api get-bucket-policy `
  --bucket bright-future-school-docs `
  --endpoint-url http://localhost:4566
```

**Result:** The command successfully returned the policy, confirming that it was attached to the intended bucket.

---

<img width="819" height="126" alt="image" src="https://github.com/user-attachments/assets/2ce27af5-592f-4ebc-b18a-48eebe3068c3" />


## 9. Final Findings and Troubleshooting

| Security Check | Result |
|---|---|
| Docker installation | Successful |
| LocalStack startup and health check | Successful |
| AWS CLI configuration | Successful |
| S3 bucket creation | Successful |
| Three sample file uploads | Successful |
| Bucket policy attachment | Confirmed |
| Block Public Access | Enabled and verified |
| Bucket ACL | Private |
| Anonymous HTTP access test | HTTP 200 instead of expected 403 |
| Authenticated AWS CLI download | Successful |

**Important findings:**

- The initial bucket policy denied access to everyone, including the owner.
- Both public HTTP tests returned HTTP 200 instead of the expected HTTP 403.
- The AWS CLI download succeeded because it used configured credentials; this did not establish that anonymous access was permitted.
- The bucket ACL was private, and the bucket policy was successfully attached.
- The unexpected HTTP 200 behaviour was reported to my mentor for further investigation of LocalStack's access enforcement and endpoint behaviour.

---

## 10. Conclusion

Successfully installed Docker, configured LocalStack and AWS CLI, created an S3 bucket, and uploaded three sample files.

Applied a bucket policy, enabled all four Block Public Access settings, and verified the private bucket ACL and attached policy.

However, anonymous HTTP requests continued returning HTTP 200 instead of the expected HTTP 403. The issue and findings were documented and reported to my mentor for further investigation.

This task provided practical experience with Docker, LocalStack, AWS CLI, S3 bucket security, bucket policies, ACLs, and public access restrictions.
