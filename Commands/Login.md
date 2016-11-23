This command uses your AWS profile to log into ECR.

### Prerequisites

Make sure your AWS profile is set with the environment variable `AWS_PROFILE`.

### Usage
```
autocompose login
```

### Example

A successful login should look like this. 

```
user@computer:~$ autocompose login
Getting authorization data from AWS...
Logging into ECR Registry "https://<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com"...
Saving Docker login to "/home/user/.docker/config.json"...
Login Succeeded. You can can push to and pull from "https://<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com".
user@computer:~$ 
```

where `<aws-account-id>` will be replaced with the AWS account id of your AWS account.

After logging in, you will be able to push and pull from your ECR Docker registry.
Many autocompose commands require logging in first. It is recommended that you log in before using autocompose.

Once you have logged in, you can use the following command to see the list of available Docker repositories:
```
user@computer:~$ aws --region us-east-1 ecr describe-repositories | jq .repositories[].repositoryName
"somecoolapp"
"anotherapp"
"supermanservice"
```

Note that this command requires both the AWS cli and the `jq` command.