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



# ImageInquiryUI Setup

## Deploying Flask App on AWS EC2 Instance

This guide provides detailed steps for deploying a Flask application on an Amazon EC2 instance, using Gunicorn as the WSGI server and Nginx as the web server.

## Prerequisites

- An AWS EC2 instance running.
- SSH access to your instance.
- Git installed on the instance.

## Steps

### 1. Connect to Your EC2 Instance
Use SSH to connect to your instance:
```
ssh -i "your-key.pem" ec2-user@ec2-xx-xxx-xxx-xxx.compute-1.amazonaws.com
```

### 2. Clone Your Repository
Clone your Flask app repository into the EC2 instance:
```
git clone https://github.com/yourusername/yourrepository.git
```

### 3. Set Up a Virtual Environment
Create and activate a virtual environment:
```
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
Install all required Python packages:
```
pip install -r requirements.txt
```

### 5. Configure Environment Variables
Set the `FLASK_APP` environment variable:
```
export FLASK_APP=app.py
```

### 6. Start Flask Application
To run your Flask application:
```
flask run
```

### 7. Set Up Gunicorn
Install Gunicorn and run your Flask app as a WSGI application:
```
pip install gunicorn
gunicorn -b 0.0.0.0:8000 init:app
```

### 8. Create Systemd Service for Gunicorn
Create a systemd service file to manage your application with Gunicorn:
```
sudo nano /etc/systemd/system/ImageInquiryUI.service
```

Paste the following configuration:

```ini
[Unit]
Description=Gunicorn instance to serve ImageInquiryUI
After=network.target

[Service]
User=ec2-user
Group=www-data
WorkingDirectory=/home/ec2-user/ImageInquiryUI
ExecStart=/home/ec2-user/ImageInquiryUI/venv/bin/gunicorn -b localhost:8000 init:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Reload the systemd daemon and start your service:
```
sudo systemctl daemon-reload
sudo systemctl start ImageInquiryUI
sudo systemctl enable ImageInquiryUI
```

### 9. Install and Configure Nginx
Install Nginx and configure it to proxy requests to Gunicorn:
```
sudo yum install nginx
sudo systemctl start nginx
sudo systemctl enable nginx
sudo nano /etc/nginx/nginx.conf
```

Refer to the official Flask documentation to properly configure Nginx with Flask:
[Configuring Nginx](https://flask.palletsprojects.com/en/2.3.x/deploying/nginx/)

## Conclusion

By following these steps, your Flask application should now be successfully running on an EC2 instance, served by Gunicorn, and managed by Nginx as the web server. This setup ensures that your application is robust and ready for production environments.




# 3. **Setting up the environment Variable - Github**

## 1. Step 1
<img width="1699" alt="image" src="https://github.com/deepjyotk/lf1-image-indexing/assets/45242325/ee6b576c-4ab6-45e9-a7be-064ea21cbc78">

## 2. Step 2 - adding in yml file
<img width="583" alt="image" src="https://github.com/deepjyotk/lf1-image-indexing/assets/45242325/1475590d-22e3-4484-bde1-f486187487ff">


## 3. Step 3 - Import OS and access in Python

<img width="646" alt="image" src="https://github.com/deepjyotk/lf1-image-indexing/assets/45242325/904e9fe9-cfba-4a16-81b7-923f24519503">




