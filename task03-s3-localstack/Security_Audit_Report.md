# Security Audit Report – Bright Future School S3 Bucket

## 1. Introduction

This report documents the security audit of the `bright-future-school-docs` S3 bucket running on LocalStack.

The purpose of this audit was to review the bucket's public access settings, bucket policy, and IAM user permissions to ensure that access is properly restricted.

## 2. Public Access Block Configuration

First, we checked the public access block settings of the S3 bucket using the following command:

```
aws --endpoint-url=http://localhost:4566 s3api get-public-access-block --bucket bright-future-school-docs --profile admin
```

**Findings:**

The command returned all four public access block settings as `true`.

This means that all four public access restrictions were enabled, helping prevent unintended public access to the bucket.

**Security Status:** Public access block was properly configured.

## 3. Bucket Policy Review

Secondly, we checked whether a bucket policy was attached and reviewed its contents using the following command:

```
aws --endpoint-url=http://localhost:4566 s3api get-bucket-policy --bucket bright-future-school-docs --profile admin
```

**Initial Finding:**

We found that the bucket policy contained a Deny statement that denied access to everyone except my own user.

As a result, the two IAM users, `teacher` and `admin`, were also affected by this restriction.

**Remediation:**

To address this issue, I updated the bucket policy to allow the intended users to access the bucket while denying access to everyone else.

The updated policy includes the following approved users:

-   My own IAM user.
    
-   `teacher` IAM user.
    
-   `admin` IAM user.
    

The updated bucket policy is saved in the following file:

`docs/policy.json`

This ensures that access is restricted to the approved users rather than unintentionally blocking the intended IAM users.

## 4. IAM Policy Review

Thirdly, we reviewed the IAM policies assigned to the `teacher` and `admin` users to understand their permissions.

### 4.1 Teacher IAM Policy

We retrieved the policy version of the `TeacherReadOnlyPolicy` using the following command:

```
aws --endpoint-url=http://localhost:4566 iam get-policy-version --policy-arn "arn:aws:iam::000000000000:policy/TeacherReadOnlyPolicy" --version-id v1 --profile admin
```

**Purpose:**

This command retrieves the specified version of the teacher's IAM policy so that its permissions can be reviewed.

The teacher policy is intended to provide read-only access to the S3 bucket and its objects.

### 4.2 Admin IAM Policy

Next, we retrieved the policy version of the `AdminReadWritePolicy` using the following command:

```
aws --endpoint-url=http://localhost:4566 iam get-policy-version --policy-arn "arn:aws:iam::000000000000:policy/AdminReadWritePolicy" --version-id v1 --profile admin
```

**Purpose:**

This command retrieves the specified version of the admin IAM policy so that its permissions can be reviewed.

The admin policy is intended to provide read and write permissions for managing the S3 bucket and its objects.

## 5. Conclusion

During this security audit, we reviewed the following security configurations:

1.  **Public Access Block:** All four public access block settings were enabled.
    
2.  **Bucket Policy:** An issue was identified in the original policy that unintentionally denied access to the approved IAM users. The policy was updated to include the intended users.
    
3.  **Teacher IAM Policy:** The `TeacherReadOnlyPolicy` was retrieved for permission review.
    
4.  **Admin IAM Policy:** The `AdminReadWritePolicy` was retrieved for permission review.
    

These checks and the bucket policy update helped improve the access-control configuration of the Bright Future School S3 bucket.

