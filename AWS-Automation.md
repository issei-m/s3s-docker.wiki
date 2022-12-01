```yaml
AWSTemplateFormatVersion: "2010-09-09"

Description: Resources to automate s3s run to sync your Splatoon 3 battle results with stat.ink

Parameters:
  ConfigSecretArn:
    Description: The ARN of an SSM parameter (SecureString) to store the contents of s3s config.txt.
    Type: String
  PublicSubnetId:
    Description: The id of the public subnet where you want to run the task on.
    Type: String
  SecurityGroupId:
    Description: The id of the security group you want to attach with the task. (basically all out-bound allowed)
    Type: String

Resources:
  ECSTaskExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: s3s-ecs-task-execution-role
      Path: /
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - ecs-tasks.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
  ECSTaskExecutionPolicy:
    Type: AWS::IAM::Policy
    Properties:
      PolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Action:
              - ssm:GetParameters
            Resource:
              - !Sub ${ConfigSecretArn}
      PolicyName: s3s-task-execution-policy
      Roles:
        - !Ref ECSTaskExecutionRole

  RegularlyS3STaskExecutionEventRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: s3s-regularly-s3s-task-execution-event-role
      Path: /
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - events.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonEC2ContainerServiceEventsRole

  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /s3s
      RetentionInDays: 7

  ECSCluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: s3s-cluster

  S3STask:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: s3s
      RequiresCompatibilities: [FARGATE]
      ExecutionRoleArn: !Ref ECSTaskExecutionRole
      Cpu: 256
      Memory: 512
      NetworkMode: awsvpc
      ContainerDefinitions:
        - Name: s3s
          Image: isseim/s3s:latest
          Secrets:
            - Name: S3S_CONFIG
              ValueFrom: !Sub ${ConfigSecretArn}
          Command:
            - -r
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: /s3s
              awslogs-region: !Ref AWS::Region
              awslogs-create-group: "true"
              awslogs-stream-prefix: s3s

  RegularlyS3STaskExecutionRule:
    Type: AWS::Events::Rule
    Properties:
      Name: regularly-s3s-task-execution
      ScheduleExpression: cron(0 */3 * * ? *) # UTC
      State: ENABLED
      Targets:
        - Id: regularly-s3s-task-execution
          Arn: !GetAtt ECSCluster.Arn
          RoleArn: !GetAtt RegularlyS3STaskExecutionEventRole.Arn
          EcsParameters:
            TaskDefinitionArn: !Ref S3STask
            TaskCount: 1
            LaunchType: FARGATE
            NetworkConfiguration:
              AwsVpcConfiguration:
                AssignPublicIp: ENABLED
                Subnets:
                  - !Sub ${PublicSubnetId}
                SecurityGroups:
                  - !Sub ${SecurityGroupId}

```

```
 aws cloudformation deploy \                                               
  --stack-name "s3s-automation" \
  --capabilities CAPABILITY_NAMED_IAM \
  --template-file ./automation_cfn_template.yaml \
  --parameter-overrides \
    ConfigSecretArn="arn:aws:ssm:ap-northeast-1:000011112222:parameter/s3s/config/main" \
    PublicSubnetId="subnet-abcd1234" \
    SecurityGroupId="sg-abcd1234"
```