# Terraform EC2 Instance and AMI Creation

In this mini project, I will use Terraform to automate the creation of an EC2 instance on AWS and then create an Amazon Machine Image (AMI) from that instance.

# Objectives

- Learn how to write basic Terraform configuration files.
- Learn how to write Terraform script to automate creation of an EC2 instance on AWS.
- Learn how to use Terraform script to automate the creation of an AMI from an already created EC2 instance on AWS.

# Prerequisites

This project reqires an AWS Account and the AWS CLI configured to it locally. This setup will used by the Terraform script I am going to write. From my local command line interface, Terraforn will use the configured AWS CLI credential to communicate with the AWS Account when executing the script.

- Ensure I have an AWS Account created and functional. Guide [here](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html) to create a new AWS account.

- Ensure I have the AWS CLI installed and configured with the credentials of my AWS Account. Here is the [guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

- Ensure I have Terraform installed on my computer. [Guid here](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli).


# Project Tasks

# Task 1 - Confirm the Prerequisites

1. Login into my AWS Account to confirm it is functional.

![](./Images/1.%20ec2.png)

2. Run `aws --version` on my local terminal (Vscode) to confirm the AWS CLI is installed. And here's the output.

![](./Images/2.%20aws-version.png)

3. Run `aws configure list` to confirm the AWS CLI is configured. Here's the output.

![](./Images/3.%20aws-configure-lis.png)

4. Run `aws sts get-caller-identity` to verify that AWS CLI can successfully authenticate to my AWS Account. Here's the output.

![](./Images/4.%20aws-identity.png)

5. Run `terraform --version` to confirm Terrraform is installed. Here's the output.

I installed terraform in my Ubuntu/WSL through the `whoami` path and launched VScode from Ubuntu terminal using `code .` command.

![](./Images/5.%20terraform-version.png)


# Task 2 - Developing the Terraform Script to create EC2 Instance and AMI from it

1. Create a new directory for this Terraform project.

``` bash
mkdir terraform-ec2-ami

cd Terraform-ec2-ami
```

![](./Images/6.%20directory.png)


2. Inside the directory, I create a new Terraform configuration file which I name `main.tf`.

``` bash
vi main.tf
```

3. Then inside the file, I write the script to create an EC2 instance specifying instance type, ami, and tags. Extend this script to include the creation of an AMI from the created EC2 Instance. Below is the sample.

``` bash
provider "aws" {
  region = "us-east-1"  # Adjust this to match the region of your AWS account
}

resource "aws_instance" "my_ec2_spec" {
  ami           = "ami-02b3c03c6fadb6e2c"  # Specify a valid AMI ID for your selected region
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-created-EC2-Instance"
  }
}

resource "aws_ami_from_instance" "my_ec2_spec_ami" {
  name               = "my-ec2-ami"
  description        = "My AMI created from my EC2 Instance with Terraform script"
  source_instance_id = aws_instance.my_ec2_spec.id
}
```

![](./Images/7.%20main.tf.png)


# Script Explanation

This script create an EC2 instance and create an AMI from that instance.

## 1. Provider Block 

- `provider "aws"`: This tells Terraform to use AWS as the cloud provider.
- `region = "us-east-1"`: Specifies which AWS region to use.

## 2. EC2 Instance Creation
- `resource "aws_instance" "my_ec2_spec"`: Create an EC2 Instance
- `ami = "ami-02b3c03c6fadb6e2c"`: Specifies the Amazon Machine Image ID to use for the instance.
- `instance_type = "t2.micro"`: Defines the EC2 Instance type.
- `The tag`: Block adds a name tag to the instance for identification.


## 3. AMI Creation from the EC2 Instance

- `resource "aws_ami_from_instance" "my_ec2_spec_ami"`: Creates an AMI from the EC2 Instance.
- `name = "my-ec2-ami"`: Names the new AMI.
- `source_instance_id = aws_instance.my_ec2_spec.id`: Uses the EC2 Instance to create the AMI.


## Task 3 - Executing the Terraform Script

1. Initialize the Terraform project using

``` bash
terraform init
```

![](./Images/8.%20terraform-init.png)



2. Validate the correctness of the script using.

``` bash
terraform validate
```

![](./Images/9.%20config-valid.png)


3. Confirm the resource that will be created by the execution of this script using.

``` bash
terraform plan
```

![](./Images/10.%20terraform-plan.png)


4. Apply the Terraform configuration 


``` bash
terraform apply
```

![](./Images/11.%20apply.png)


## Task 4 - Confirm Resource

Then I confirm the creation of the EC2 Instance and its AMI in my AWS Account accoding to the specified details.

![](./Images/12.%20ec2.png)

Amazon Machine Image (AMIs)

![](./Images/13.%20AMI.png)


## Task 5 - Clean Up

- Execute command terraform destroy to clean up the resource created by the script.

``` bash
terraform destroy
```

![](./Images/14.%20terraform-destroy.png)












