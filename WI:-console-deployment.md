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
![Fargate Screenshot](https://drive.google.com/file/d/1KSdIgCK-ze-HwmRbZXnHal-DMh8trrq5/view?usp=sharing)

# Deploy OwncloudServer
1. The first thing we need to do is to create a Task Definition, which is basically, a list of all the containers that we'll use with their configurations




