# Introduction
This guide will help through the deployment of an **OwnCloud (Oc)** server using Amazon S3 as primary object storage and **ONLYOFICE (OF)** as collaborative suite.

OwnCloud is an open-source platform for storing and sharing files and applications online.In this guide we'll deploy the official Docker image for [OwnCloud Server](https://hub.docker.com/r/owncloud/server/) on AWS using Amazon Elastic Container Service (ECS), then configure our container to use Amazon S3 as primary object storage and finally, integrate [ONLYOFFICE](https://www.onlyoffice.com/) as collaborative suite, which will allow us to manage specific files such as Documents, Spreadsheets and Forms and then store them on our S3 bucket.

# Prerequisites
Before you start, there's a couple of things that we'll use in this guide and that you should have on your local machine: 
- An AWS Account or IAM User with all the required permissions, we'll assume that you have Administrator Access
- AWS CLI installed and configured with the right access keys
- Docker

# Setup Amazon ECS Cluster
The first thing we need to do is to create the ECS Cluster which will run our Oc and OF tasks, for our infrastructure we'll use **AWS Fargate** which is serverless

![](https://github.com/hei-school/serverless-owncloud/blob/master/Screenshots/oc-container.png)

# Deploy OwncloudServer
1. The first thing we need to do is to create a Task Definition, which is basically, a list of all the containers that we'll use with their configurations
    - We need to define a Role and an Execution Role for our task, we'll keep it as **ecsTaskExecutionRole** and add all the required permissions later
    - Then we'll define our very first and most essential container which is **[owncloud/server:latest](https://hub.docker.com/r/owncloud/server/)**
    - The default port used by Oc is 8080 so we'll create a port mapping for this port

![](https://github.com/hei-school/serverless-owncloud/blob/master/Screenshots/task-role.png)

![](https://github.com/hei-school/serverless-owncloud/blob/master/Screenshots/oc-container.png)

2. Now that our task definition is created, we'll deploy it by creating a new service for our cluster, a service is basically a group of tasks running together
    - In the Networking panel, we'll select our VPC, subnets and Security Groups
    - Oc must have Internet Access so we should put it in public subnets and enable Public IP or in private subnets with a NAT Gateway




