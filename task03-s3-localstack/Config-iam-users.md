# Task 2: Configure IAM Users with Least Privilege Access

## 1. Objective

The objective of this task was to configure IAM users in LocalStack and apply the principle of **Least Privilege Access** by assigning different S3 permissions to two users: `teacher` and `admin`.

The following activities were performed:

1. Enable IAM enforcement in LocalStack.
2. Create two IAM users: `teacher` and `admin`.
3. Create JSON policies with specific S3 permissions for each user.
4. Attach the respective IAM policies to the users.
5. Generate access keys for both IAM users.
6. Test their permissions by attempting to upload files to an S3 bucket.

## 2. Enable IAM Enforcement in LocalStack

### Important Note

Before starting the configuration process, I had already completed all the required steps except enabling IAM enforcement in LocalStack.

**Before recreating the container**, I used the LocalStack CLI to restore the previous container's important configurations, including environment variables and access key settings.

IAM enforcement is disabled by default in LocalStack. Therefore, I needed to recreate the LocalStack container with the `ENFORCE_IAM=1` environment variable enabled.

I used the following PowerShell command:

```powershell
docker run -d --name localstack `
  -p 127.0.0.1:4566:4566 `
  -v "${volumeName}:/var/lib/localstack" `
  -e "LOCALSTACK_AUTH_TOKEN=$env:LOCALSTACK_AUTH_TOKEN" `
  -e "ENFORCE_IAM=1" `
  -e "PERSISTENCE=1" `
  $imageId
```

**Explanation:**

- `-d`: Runs the container in detached mode.
- `--name localstack`: Assigns the container the name `localstack`.
- `-p 127.0.0.1:4566:4566`: Maps the LocalStack port to localhost.
- `-v`: Mounts the existing persistent volume.
- `LOCALSTACK_AUTH_TOKEN`: Supplies the LocalStack authentication token.
- `ENFORCE_IAM=1`: Enables IAM policy enforcement.
- `PERSISTENCE=1`: Enables LocalStack persistence.
- `$imageId`: Uses the previously identified Docker image.



## 3. Create IAM Users

After enabling IAM enforcement, I created two IAM users using the AWS CLI.

**Create the teacher user:**

```powershell
aws --endpoint-url=http://localhost:4566 iam create-user --user-name teacher
```

**Create the admin user:**

```powershell
aws --endpoint-url=http://localhost:4566 iam create-user --user-name admin
```

Both users were successfully created in the LocalStack IAM environment.

<img width="841" height="273" alt="image" src="https://github.com/user-attachments/assets/544feb89-6d0f-4374-8ddf-89fd68da4660" />


## 4. Create IAM Policies

I created separate JSON policy files for both users to implement least privilege access.

### 4.1 Teacher Policy

The teacher user requires read-only access to the S3 bucket.

The `teacher-policy.json` file allows the following permissions:

- `s3:ListBucket`: Allows the user to list the contents of the bucket.
- `s3:GetObject`: Allows the user to download or read objects from the bucket.

The policy does not grant permission to upload, modify, or delete objects.

<img width="845" height="295" alt="image" src="https://github.com/user-attachments/assets/fd479ce4-52da-44c7-8ff7-eaa9dab62ead" />

### 4.2 Admin Policy

The admin user requires read and write access to the S3 bucket.

The `admin-policy.json` file allows the following permissions:

- `s3:ListBucket`: Allows the user to list the bucket contents.
- `s3:GetObject`: Allows the user to read or download objects.
- `s3:PutObject`: Allows the user to upload objects to the bucket.

This policy provides the admin user with the required S3 read and write permissions.

<img width="845" height="308" alt="image" src="https://github.com/user-attachments/assets/b19a2a2c-c2cd-4abf-9cda-e35f6a67ba04" />

## 5. Create IAM Policies in LocalStack

After creating both JSON policy files, I used the AWS CLI to create the IAM policies in LocalStack. The policy files(admin-policy.json & teacher-policy.json) are present in task03-s3-localstack folder.

**Create the teacher policy:**

```powershell
aws --endpoint-url=http://localhost:4566 iam create-policy --policy-name TeacherReadOnlyPolicy --policy-document file://teacher-policy.json
```
<img width="838" height="241" alt="image" src="https://github.com/user-attachments/assets/a4fa1056-7999-4470-820d-916947d09799" />

**Create the admin policy:**

```powershell
aws --endpoint-url=http://localhost:4566 iam create-policy --policy-name AdminReadWritePolicy --policy-document file://admin-policy.json
```
<img width="842" height="261" alt="image" src="https://github.com/user-attachments/assets/2929ced3-3f91-47e5-86bb-90d25fca74ab" />

## 6. Attach Policies to IAM Users

After creating the policies, I attached each policy to its respective IAM user.

**Attach the read-only policy to the teacher:**

```powershell
aws --endpoint-url=http://localhost:4566 iam attach-user-policy --user-name teacher --policy-arn arn:aws:iam::000000000000:policy/TeacherReadOnlyPolicy
```
<img width="832" height="158" alt="image" src="https://github.com/user-attachments/assets/e04b438d-635e-47f5-b5d4-7472af9d21a7" />

**Attach the read/write policy to the admin:**

```powershell
aws --endpoint-url=http://localhost:4566 iam attach-user-policy --user-name admin --policy-arn arn:aws:iam::000000000000:policy/AdminReadWritePolicy
```
<img width="834" height="177" alt="image" src="https://github.com/user-attachments/assets/24c514d5-ba2d-428f-92a7-31079718bf8b" />

As a result:

- The `teacher` user received read-only S3 permissions.
- The `admin` user received read and write S3 permissions.

## 7. Generate Access Keys

After attaching the policies, I generated access keys for both IAM users.

These credentials were used to authenticate AWS CLI commands through their respective profiles:

- `teacher`
- `admin`

The profiles allowed me to test the permissions of each IAM user separately.

## 8. Test IAM Permissions

Finally, I tested both IAM users to verify that the assigned permissions were working correctly.

The S3 bucket used for testing was:

`bright-future-school-docs`

### 8.1 Test Teacher Write Access (Expected: Denied)

I attempted to upload a file to the S3 bucket using the teacher profile.

```powershell
aws --endpoint-url=http://localhost:4566 --profile teacher s3 cp .\teacher-test.txt s3://bright-future-school-docs/teacher-denied-test.txt > .\logs\teacher-write-denied.log 2>&1
```

**Explanation:**

- `--profile teacher`: Authenticates the request using the teacher's credentials.
- `s3 cp`: Copies a local file to the S3 bucket.
- `teacher-test.txt`: The local source file.
- `teacher-denied-test.txt`: The destination object name in the bucket.
- `> .\logs\teacher-write-denied.log 2>&1`: Saves both standard output and error output in the log file.

**Result:** Access was denied. The teacher user could not upload the file.

#### *The result is commited in teacher-write-denied.log in task03-s3-localstack folder 

#### Link to Result file:

https://github.com/AbdaalMustafawi/EZITECH-Cloud-Security-Intern/blob/main/task03-s3-localstack/teacher-write-denied.log

### 8.2 Test Admin Write Access (Expected: Success)

Next, I attempted to upload a file using the admin profile.

```powershell
aws --endpoint-url=http://localhost:4566 --profile admin s3 cp .\admin-test.txt s3://bright-future-school-docs/admin-test.txt
```

**Explanation:**

- `--profile admin`: Authenticates the request using the admin's credentials.
- `s3 cp`: Copies the local file to the S3 bucket.
- `admin-test.txt`: The local source file.
- `admin-test.txt`: The destination object name in the bucket.

**Result:** The admin user successfully uploaded the file to the S3 bucket.

<img width="842" height="74" alt="image" src="https://github.com/user-attachments/assets/bc7981a6-e4c4-4283-bdc4-044702148680" />

## 9. Final Results

Both IAM users were tested successfully, and their permissions behaved according to their assigned policies.

| Permission | Teacher | Admin |
|---|---|---|
| ListBucket | Allowed | Allowed |
| GetObject | Allowed | Allowed |
| PutObject | Denied | Allowed |

### Final Observations

**Teacher User:**
- Successfully listed the S3 bucket.
- Successfully accessed and downloaded objects.
- Was denied permission when attempting to upload an object.

**Admin User:**
- Successfully listed the S3 bucket.
- Successfully accessed and downloaded objects.
- Successfully uploaded objects to the S3 bucket.

## 10. Conclusion

This task successfully demonstrated how to configure IAM users and enforce least privilege access in LocalStack.

Two separate IAM users were created with different permission levels. The teacher received read-only access, while the admin received read and write access.

By enabling IAM enforcement and testing both users with separate AWS CLI profiles, I verified that users could perform only the actions permitted by their assigned IAM policies.

This configuration demonstrates the importance of the **Principle of Least Privilege**, which ensures that every user receives only the permissions necessary to perform their assigned responsibilities.
