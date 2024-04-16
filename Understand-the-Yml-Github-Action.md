
## Key things to note:

1. The `CDK Synth` will generate the cloud formation template.

2. From cloud formation, you can check which events are getting called, there's an option over there to check it, sice rn 
I've given "MORE THAN REQUIRED" permission to the role[github role], we can do it later and change accordingly --> BETTER SECURITY.

3. Workflow:
- configure the aws credentials, simply means that let the user access the role, we have created with Github Identity Provider.
 > It's like giving creating role for github action, and also creating the user which can "ASSUME ROLE And TAG SESSION" for this role.

- install npm for aws cdk --> aws cdk requires it/

- install requirements --> install dependencies for our code from the requirements.txt :)

- CDK syth --> hey github action, create a cloud formation template for me.

- CDK bootstrap --> this is required for the new aws account. [account number and the region it takes to bootstrap.]

- CDK Deploy --> deploy's the code adn create the reources in AWS :)


```

# Controls when the action will run. 
name: Deploy AWS CDK
on:
  # push:
  #   branches: [ master ]
  #pull_request:
    #branches: [ main ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

jobs:
  aws_cdk:
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
       **# it's like saying this user, must assume the given role , and for that role this user is trusted, since we have added permission for this user in the role trust policy**
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
          role-to-assume: arn:aws:iam::533267413906:role/GithubRoleAdmin
          role-session-name: samplerolesession

      - name: install npm
        run: 'sudo apt update -y && sudo apt install nodejs npm -y'

      - name: Install AWS CDK
        run: 'sudo npm install -g aws-cdk' 

      - name: Install Requirements 
        run: 'pip3 install -r requirements.txt'
        working-directory: .

      - name: CDK Synth
        run: cdk synth
        working-directory: .
              
      - name: CDK bootstrap
        run: cdk bootstrap
        working-directory: .

      - name: CDK Deploy
        run: cdk deploy --require-approval never
        working-directory: .
        
      # - name: CDK Destroy
      #   run: cdk destroy --force
      #   working-directory: .


```