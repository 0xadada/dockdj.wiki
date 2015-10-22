These configuration changes are required to run containers from Elastic Beanstalk.

## Policies

These policies grant permissions that our roles will utilize. Create these in the Amazon IAM policy editor.

This policy allows Elastic Beanstalk to run tasks on Amazon Elastic Container Service.

Name: BeanstalkECSAccess

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "ecs:StartTask",
                    "ecs:StopTask",
                    "ecs:RegisterContainerInstance",
                    "ecs:DeregisterContainerInstance",
                    "ecs:DescribeContainerInstances",
                    "ecs:DiscoverPollEndpoint",
                    "ecs:Submit*",
                    "ecs:Poll",
                    "ecs:CreateCluster",
                    "ecs:DeleteCluster",
                    "ecs:RegisterTaskDefinition"
                ],
                "Resource": [
                    "*"
                ]
            },
            {
                "Effect": "Allow",
                "Action": "s3:PutObject",
                "Resource": "arn:aws:s3:::elasticbeanstalk-*/resources/environments/logs/*"
            }
        ]
    }

## Roles

These roles need to be created in the IAM Role console to grant Elastic Beanstalk certain permissions.

## aws-elasticbeanstalk-ec2-role

This role is used by Elastic Beanstalk to use other Amazon AWS resources. Attach the following policies to this role:

Managed policies:
* BeanstalkECSAccess (Created above)
* AmazonS3ReadOnlyAccess (Provided by Amazon)

## aws-elasticbeanstalk-service-role

This role is used by Elastic Beanstalk to run various services on Amazon AWS.

Managed policies:
* AmazonS3ReadOnlyAccess

Inline policies:
Name: oneClick_aws-elasticbeanstalk-service-role_1443017321729 

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "elasticloadbalancing:DescribeInstanceHealth",
            "ec2:DescribeInstances",
            "ec2:DescribeInstanceStatus",
            "ec2:GetConsoleOutput",
            "ec2:AssociateAddress",
            "ec2:DescribeAddresses",
            "ec2:DescribeSecurityGroups",
            "sqs:GetQueueAttributes",
            "sqs:GetQueueUrl",
            "autoscaling:DescribeAutoScalingGroups",
            "autoscaling:DescribeAutoScalingInstances",
            "autoscaling:DescribeScalingActivities",
            "autoscaling:DescribeNotificationConfigurations"
          ],
          "Resource": [
            "*"
          ]
        }
      ]
    }