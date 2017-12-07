Assume you have a fully working repository. If not sure, please read [Setup Your Project](https://github.com/wolfbeacon/wolfbeacon-ops/wiki/Setup-Your-Project).

First sign-in to AWS console as root or admin IAM user.

Go to Elastic Container Services page, and create a new repository, take a note of the repository link.

Go to [CodeBuild page](https://us-west-2.console.aws.amazon.com/codebuild/home?region=us-west-2#/projects), and create a new project. Type a sensible project name, for example: `wolfbeacon-apidoc-gen`.

Choose GitHub as your source provider, choose your repository, if you want to add webhooks, add it.

Choose buildspec.yml as your build spec file. No cache, no artifacts. Make sure the service role have push access to ECR.

Expand advanced pane, and add the following env variables: AWS_ACCOUNT_ID, AWS_DEFAULT_REGION, IMAGE_REPO_NAME, IMAGE_TAG.

Save the build.

Now we have to setup elasticbeanstalk. First create a new application, upload a Dockerrun.aws.json file.

```
{
    "AWSEBDockerrunVersion": "1",
    "Image": {
        "Name": "193850768193.dkr.ecr.us-west-2.amazonaws.com/wolfbeacon-ops",
        "Update": "true"
    },
    "Ports": [
        {
        "ContainerPort": "3000"
        }
    ],
    "Logging": "/var/log/nginx"
}
```

Configure settings according to needs, and deploy.