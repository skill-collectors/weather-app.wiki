
Before we can create our workflow we need to set up a user in our AWS account that will be allowed to deploy our static website to our S3 bucket. 
To do that, we first need to login to our AWS account and navigate to the IAM console.

![AWS ](https://blog.kylegalbraith.com/static/42f81bc9b3f7cf4c81dcf454bc7da389/97ab4/iam-console.png)

IAM Console

Once there we need to create a new user that will have programmatic access to our AWS account. We want to restrict this user to only have S3 access to our account, so we will select the `AmazonS3FullAccess` permission policy. See the GIF below for the step by step guide.

![AWS Create user](https://blog.kylegalbraith.com/create-user-e1a1bff51e9248fba42b9f054febe6f9.gif)

On the last page after creating our new user we see the programmatic access keys for them, the `access_key` and `secret_access_key`. 
Copy those to a file somewhere as we are going to add them to GitHub next.

Setting up our GitHub Action Secrets
To deploy to our AWS S3 bucket from our GitHub Action we first need to configure two new secrets in our repository. 
These secrets are for our `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

Navigate to the Settings section of the GitHub repository and locate the Secrets section on the left-hand side. 
Once there we are going to add a new secret for AWS_ACCESS_KEY_ID and paste in the access_key we got in our IAM step. 
Then we are going to add another secret for AWS_SECRET_ACCESS_KEY and paste in our secret_access_key. In the end, we should have two new secrets in our GitHub repository.

We have our GitHub Secrets configured and our IAM user has access to upload content to our S3 bucket. Now we can configure our Actions to continuously deploy to our bucket on Git pushes.

_Setting up Continous Deployment via GitHub Actions_

GitHub Actions uses a concept of a workflow to determine what jobs and steps within those jobs to run. To set this up we are first going to create a new directory in our repository that GitHub Actions will watch to know which steps to execute.

From the root of your repository run the following commands:

```
$ mkdir .github/workflows/
$ touch .github/workflows/main.yml

```

Inside the main.yml file we will add the following:

```
name: CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v1
    - name: Configure AWS Credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-west-2
    - name: Build static site
      run: yarn install && npm run-script build
    - name: Deploy static site to S3 bucket
      run: aws s3 sync ./dist/ s3://<your-website-bucket> --delete
```

Here we see three steps defined in our build job. 

The first one is an AWS provided action that takes our secrets that we configured and sets up our AWS CLI credentials using them. 
Then we build the site before uploading it to S3. 
Our final step is then running aws s3 sync via the AWS CLI to sync our dist folder to our S3 bucket. 

We use the `--delete` flag in the CLI call to delete any files that are in the S3 bucket but not in our dist folder.
Now if we commit this new workflow file we should then be able to see in the Actions section of our GitHub repository that the job runs to completion.

We now have continuous deployment configured for our static website repository living on GitHub but deploying to our S3 bucket.

