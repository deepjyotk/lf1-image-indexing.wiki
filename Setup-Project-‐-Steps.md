# Setting up Github Action workflow with AWS



## Steps

### 1. Install CDK
Start by installing the AWS Cloud Development Kit (CDK) to enable defining cloud infrastructures in code.

### 2. Clone an Empty GitHub Repository
Clone the necessary GitHub repository where the CDK application will be initialized.

### 3. Initialize CDK Application
Run the following command to initialize a new CDK application with Python as the programming language:

> cdk init app --language python


### 4. Configure OpenID Connect (OIDC)
Follow the guide on [configuring OpenID Connect with AWS](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services). OIDC allows GitHub Actions workflows to securely access AWS resources without storing long-lived AWS credentials as GitHub secrets.

### 5. Create the GitHub Role
Create an IAM role (`GitHubRole`) in AWS. Attach policies to this role specifying which AWS services GitHub Actions can access.

### 6. Set Permissions for GitHub User Role
Create another IAM role (`GithubUserRole`) that has permissions to perform the following actions on the `GitHubRole` resource:
- `AssumeRole`
- `TagSession`

### 7. Define Trusted Relationships
In the trust relationships for `GitHubRole`, specify `GithubUser` as a trusted entity allowed to assume the role and tag sessions.

### 8. Configuration of AWS Credentials in GitHub
Configure AWS credentials in GitHub using the acquired third-party access key and secret access key:
- **Access Key**: `xxxxxx`
- **Secret Access Key**: `xxx`

### Summary
This workflow integrates GitHub Actions with AWS using OIDC for a secure, seamless deployment process without the need to manage sensitive AWS credentials directly in GitHub.






