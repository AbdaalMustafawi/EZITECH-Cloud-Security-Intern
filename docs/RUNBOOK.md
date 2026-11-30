# Azure Monitor Alert for Public Blob Access Attempts


## 1. Objective

Create an Azure Monitor alert rule to detect anonymous requests attempting to access blob files in an Azure Storage Account. Configure an email notification through an Action Group and document the testing and troubleshooting process.

## 2. Create an Action Group

Before creating the alert rule, I created an Action Group in Azure Monitor.

**Action Group Configuration:**

- **Subscription:** Azure for Students
- **Resource Group:** `ezitech-cloud-intern`
- **Action Group Name:** `PublicBlobAccessActionGroup`
- **Action Type:** Email
- **Email Address:** karbozayb208@gmail.com

The Action Group is responsible for sending email notifications whenever the alert rule is triggered.


<img width="929" height="563" alt="image" src="https://github.com/user-attachments/assets/513320bd-a35b-408c-a07d-5f3d2f5b20e4" />


## 3. Write a Kusto Query (KQL)

Kusto Query Language (KQL) query to identify anonymous blob requests returning an HTTP 404 status code.

**Initial Query:**

```kusto
StorageBlobLogs
| where StatusCode == 403
| where AuthenticationType == "Anonymous"
```

**Query Explanation:**

- `StorageBlobLogs`: Retrieves blob storage request logs.
- `StatusCode == 403`: Filters requests returning HTTP 403.
- `AuthenticationType == "Anonymous"`: Filters requests made without authentication.


## 4. Create an Azure Monitor Alert Rule

After preparing the KQL query and Action Group, I created an Azure Monitor alert rule.

**Alert Rule Configuration:**

- **Alert Rule Name:** `PublicBlobAccessAttempt`
- **Signal Type:** Log Search
- **Condition:** KQL query
- **Initial Status Code:** 403
- **Threshold:** 1
- **Action Group:** `PublicBlobAccessActionGroup`
- **Resource Group:** `ezitech-cloud-intern`

<img width="1088" height="337" alt="image" src="https://github.com/user-attachments/assets/85dc0b7d-6e41-4b37-9ff1-74602b540627" />

### Alert is configured to send an email to a test address I control

<img width="1164" height="550" alt="image" src="https://github.com/user-attachments/assets/a795f0b5-d6af-4374-aef8-2e26008c5685" />

### CLI Confirmation Output

<img width="1294" height="207" alt="image" src="https://github.com/user-attachments/assets/ffb7dee6-6f24-469e-b0e4-9475f42393e1" />



## 5. Final Testing and Email Verification

#### The first request returned HTTP 404 because the blob request did not reach an existing blob.(while my public IP address was unblocked) Azure returned 404 (Not Found) instead of 403 (Forbidden)

To verify that the Azure Monitor alert rule was working correctly, I performed the following tests:

*Sent an anonymous request to the blob while my public IP address was blocked in the Storage Account firewall.

### Command Used to Test the Alert Rule

The following `curl` command was used to send an anonymous request to the blob:

```bash
curl -i "https://ezitechdeliverylogs2026.blob.core.windows.net/delivery-logs/delivery_logs.csv"
```

### Expected Result

- **HTTP Status Code:** 403 Forbidden
- **Authentication Type:** Anonymous
- **Alert Status:** Triggered
- **Notification:** Email successfully received through the configured Action Group.

This confirmed that Azure Monitor successfully detected unauthorized anonymous blob access attempts and generated an email notification.(email commited in alert.md)

### CLI Output
<img width="1237" height="234" alt="image" src="https://github.com/user-attachments/assets/bd8bc95d-e18c-4b85-a596-a1cb6465e1ef" />



## 6. Investigation and Verification 

I performed an investigation to verify the configuration and understand the source of the HTTP 403 response.

I checked the following:

1. **Container Public Access:** Verified the container's public access configuration in Azure. It was set to **Private**, meaning anonymous public access to the container was disabled.
2. **Source IP Address:** Checked the IP address involved in the denied request. It was my own public IP address because I was conducting the alert rule testing.

<img width="836" height="415" alt="image" src="https://github.com/user-attachments/assets/ee96c950-a3ba-449e-9e17-2fae73eae036" />



