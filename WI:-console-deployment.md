# About serverless-owncloud 
OwnCloud is an open-source project to host and sync files, and is used as an open alternative to services like Dropbox. This wiki will serve as a guide on "How to deploy Owncloud on AWS using the concept of serverless to reudce the costs".

# Prepare the environment
* Create a VPC with at least two (02) private subnets with an Internet connection provided by a NAT Gateway

* Create two security groups:
  - One for the Lambda: allowing HTTP traffic from any source
  - One for the EFS: allowing NFS connections from the IP range of the VPC

* Create an IAM role for the Lambda with the following policies
  - AWSLambdaBasicExecutionRole
  - AWSLambdaVPCAccessExecutionRole 
  - AmazonElasticFileSystemClientFullAccess

# Create the EFS
* Navigate to EFS Service in the AWS Console and create a new file system
  - In the Network Access, select the VPC, the two subnets and the security group you created earlier
  - Add additional policies if needed

* Create the EFS's access point
  - Select the file system you created earlier
  - Specify the path of the root directory for your file system (default to /)
  - Configure the user that will be used for every connection to the EFS (Ex: UID: 1001, gID: 1001)
  - Specify the permissions and ownership of your root directory (Ex: Owner: 1001, gOwner: 1001, Permissions: 770)
