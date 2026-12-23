# AWS Learning Log

My path from IT & Automation to Cloud/DevOps engineer. One section per week: what I built, what I learned, what broke.

## Week 1: IAM foundations and first EC2 instance

### What I built
- Secured a new AWS account: root MFA, no root access keys, budget alerts, admin IAM user with MFA
- IAM groups (Admins, Developers, ReadOnly, BucketReaders) and a test user to check permissions
- A custom IAM policy giving read-only access to one S3 bucket
- An Ubuntu EC2 instance reached over SSH, with SSH open only to my IP
- Linux users, groups and a shared team folder using setgid
- An IAM role that lets the instance read S3 with no access keys stored on it

### Key concepts (in my own words)
- Root user vs IAM user:
- Users, groups and policies:
- Policy JSON (Effect, Action, Resource):
- Bucket ARN vs object ARN (`bucket` vs `bucket/*`):
- Implicit deny vs explicit deny:
- Linux permissions (rwx, 750, setgid):
- Instance role, trust policy vs permissions policy:
- Why iam:PassRole exists:

### Problems I hit and how I fixed them
- `hostname contains invalid characters` in SSH: I had left the `< >` placeholder brackets around the IP
- `syntax error near unexpected token (`: file names with spaces and brackets must be quoted in Bash
- AccessDenied on PutObject: expected, since the policy allows reading only

### Policy I wrote
(see s3-read-one-bucket.json)
