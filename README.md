# inget-data-from-aws-s3-bucket-to-snowflake
# Citi Bike Data Pipeline: Snowflake & AWS S3 Integration

This repository documents the secure integration of **Snowflake** with **Amazon S3** to create an external stage for Citi Bike trip data.

## 🛡️ The Security Challenge: Cross-Account Handshake
Connecting Snowflake to S3 requires a "handshake" between two different cloud accounts. Instead of using insecure usernames and passwords (Access Keys), I implemented **IAM Role-based authentication**.

### Step 1: AWS IAM Role & Permission Setup
Before touching Snowflake, I had to configure the AWS environment:
1. **Created an IAM Role:** Named `aws-udemy-snowflake-role`.
2. **Assigned Permissions:** Attached a policy to the role allowing Snowflake to "List" and "Get" objects from the S3 bucket: `s3://udemy-snowflake-dbt`.
3. **Initial State:** At this point, the role existed, but it didn't "trust" Snowflake yet.

### Step 2: Creating the Storage Integration in Snowflake
I created a **Storage Integration Object**. This is a Snowflake-level object that stores the AWS Role ARN and defines which S3 locations are allowed.

```sql
CREATE STORAGE INTEGRATION s3_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::288761731475:role/aws-udemy-snowflake-role'
  ENABLED = TRUE
  STORAGE_ALLOWED_LOCATIONS = ('s3://udemy-snowflake-dbt');
