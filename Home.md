# Deploying to AWS Serverless Application Repository for Node.js version 8.11

1. Update from `Runtime: nodejs6.10` to `Runtime: nodejs8.10` in [template-sar.yml](https://github.com/stelligent/pipeline-dashboard/blob/master/template-sar.yml) and [template.yml](https://github.com/stelligent/pipeline-dashboard/blob/master/template.yml)
1. Modify the image `Image: aws/codebuild/nodejs:8.11.0` in [codebuild.yml)](https://github.com/stelligent/pipeline-dashboard/blob/master/codebuild.yml)
1. Create CloudFormation stack using [codebuild.yml)](https://github.com/stelligent/pipeline-dashboard/blob/master/codebuild.yml). This creates a new CodeBuild Project.
1. Start the [CodeBuild](https://console.aws.amazon.com/codesuite/codebuild/) project that you created via CloudFormation
1. Update `CodeUri` to use the new S3 location in [template-sar.yml](https://github.com/stelligent/pipeline-dashboard/blob/master/template-sar.yml) based on the most recent CodeBuild run. To find the S3 URI, go to the [S3 Console](https://console.aws.amazon.com/codesuite/s3/) and search for dashboard.
1. Click the **Copy the Badge URL** button from the CodeBuild project and paste in the [README](https://github.com/stelligent/pipeline-dashboard/blob/master/README.md)

