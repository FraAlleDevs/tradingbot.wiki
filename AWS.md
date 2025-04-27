# AWS Setup Guide

## AWS Services Used

This project uses the following AWS services:

- **AWS Lambda** - Runs the trading bot code
- **DynamoDB** - Stores trading signals and history
- **Secrets Manager** - Securely stores Binance API credentials
- **CloudWatch** - Monitors and logs bot execution
- **S3** - Stores Lambda deployment packages
- **IAM** - Manages permissions
- **EventBridge** - Schedules Lambda execution

## AWS Access Setup

### SSO Configuration

1. Access the AWS environment via: `https://sherrill.awsapps.com/start`
2. Multi-Factor Authentication (MFA) is required

### AWS CLI Profile Configuration

Add the following profile to your `~/.aws/config` file:

```
[profile tradingbot-dev]
region = eu-central-1
output = json
sso_start_url = https://sherrill.awsapps.com/start
sso_region = eu-central-1
sso_account_id = 366080762567
sso_role_name = SystemAdministrator
```

### Setting Default Region

Ensure your AWS CLI uses `eu-central-1` as the default region:

1. **Within your profile** (already done in the above configuration)
2. **Environment variable** (alternative method):
   ```bash
   export AWS_DEFAULT_REGION=eu-central-1
   ```
3. **AWS CLI configuration command** (alternative method):
   ```bash
   aws configure set default.region eu-central-1
   ```

### Authenticating via CLI

To use your AWS credentials in the terminal for local development:

```bash
aws sso login --profile tradingbot-dev
```

This command will open a browser window for authentication. Once authenticated, the terminal session will access AWS resources with the permissions defined in the SystemAdministrator role.