# Task 1: Set Up LocalStack and Create a Secure S3 Bucket

## 1. Install Docker and Start LocalStack

Installed Docker Desktop from the official website: https://www.docker.com/

Verified installation:

```powershell
docker --version
```

Started LocalStack using Docker:

```powershell
docker run -d --name localstack -p 127.0.0.1:4566:4566 -e LOCALSTACK_AUTH_TOKEN=$env:LOCALSTACK_AUTH_TOKEN localstack/localstack
```

Verified LocalStack health:

```powershell
curl.exe http://localhost:4566/_localstack/health
```

## 2. Configure AWS CLI

Configured dummy credentials for local testing:

```powershell
$env:AWS_ACCESS_KEY_ID = "test"
$env:AWS_SECRET_ACCESS_KEY = "test"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

## 3. Create S3 Bucket

Created a bucket named `bright-future-school-docs`:

```powershell
aws s3api create-bucket --bucket bright-future-school-docs --endpoint-url http://localhost:4566
```

Uploaded three sample text files:

```powershell
aws s3 cp file1.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
aws s3 cp file2.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
aws s3 cp file3.txt s3://bright-future-school-docs/ --endpoint-url http://localhost:4566
```

## 4. Configure Bucket Security

Created `docs/policy.json` to deny unauthorized public read and write access.

Enabled all four S3 Block Public Access settings:

```powershell
aws s3api put-public-access-block `
  --bucket bright-future-school-docs `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" `
  --endpoint-url http://localhost:4566
```

Verified the configuration:

```powershell
aws s3api get-public-access-block `
  --bucket bright-future-school-docs `
  --endpoint-url http://localhost:4566
```

## 5. Test Public Access

Attempted to access `file1.txt` through its public HTTP URL:

```powershell
curl.exe -i http://localhost:4566/bright-future-school-docs/file1.txt
```

**Expected:** HTTP 403 Forbidden.

**Actual:** HTTP 200 OK.

I repeated the test after enabling Block Public Access, but received HTTP 200 again.

I also tested downloading the file through AWS CLI:

```powershell
aws s3 cp s3://bright-future-school-docs/file1.txt . --endpoint-url http://localhost:4566
```

The download succeeded because AWS CLI used my configured credentials. This was an authenticated request, not an anonymous public access test.

I reported the unexpected behaviour to my mentor.

## 6. Verify Bucket ACL and Policy

Following my mentor's guidance, I verified the bucket ACL:

```powershell
aws s3api get-bucket-acl --bucket bright-future-school-docs --endpoint-url http://localhost:4566
```

**Result:** Bucket ACL was private, with permissions restricted to the owner.

Verified the attached bucket policy:

```powershell
aws s3api get-bucket-policy --bucket bright-future-school-docs --endpoint-url http://localhost:4566
```

**Result:** The bucket policy was successfully attached.

## 7. Final Findings

| Security Check | Result |
|---|---|
| Docker and LocalStack | Successful |
| S3 bucket creation | Successful |
| Three file uploads | Successful |
| Bucket policy attached | Verified |
| Block Public Access | Enabled |
| Bucket ACL | Private |
| Anonymous HTTP test | HTTP 200 (unexpected) |
| AWS CLI download | Successful (authenticated) |

## 8. Conclusion

Successfully configured Docker, LocalStack, and an S3 bucket with three sample files. Applied a bucket policy, enabled Block Public Access, and verified the private ACL and attached policy.

However, anonymous HTTP requests continued returning HTTP 200 instead of the expected HTTP 403. This behaviour was documented and reported to my mentor for further investigation.
