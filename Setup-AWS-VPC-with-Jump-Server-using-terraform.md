Ever tried to create your VPC on AWS with just click? Terraform is the key. However you will not be able to create a VPC without knowing how to write terraform.

Although writing terraform is not so difficult and its not rocket science, but still this project will give you a push. Below are the steps to make it work.

Note: there is no security risk in running this terraform file because its just a text file and does not contain installation of any unknown software in your VPC.

This script will create below infrastructure 

![](https://github.com/tanejavinay2000/aws_terraform/blob/master/vpc.png)

## Download Terraform and install it
This is fairly easy and simple process. You can download it from [here](http://terraform.io/). I am using windows however I did not install its windows version, infact I installed vagrant first and in one of the Unix virtual machine I installed terraform. Reason!!! nothing special just wanted to test vagrant as well.

## Copy terraform scripts to one folder
Create a folder where you want to setup your project, pull and copy these files from github in it. In same folder terraform will keep its state file to maintain your infra with changes in script.

## Modify variables
There is a file variables.tf this is where you put in your AWS connection details. Create a user in IAM and make it capable to access from command prompt. Use its access key and secret in variable access_key and secret_key.

You will also need to specify region where you want to create your infrastructure.
Mention your public ip in mylocalip variable, this will be used to secure your boxes so that only your IP can be used to connect. This IP will be mentioned in a security group created with name "jump_server". In case you do not have a static ip, and your public IP changes, you need to modify it here.

## Execute the scripts
Voila, you are done, just run the scripts now. Use below command to run
terraform apply

It will take a while to setup your VPC. 

If you make any change in scripts, you can apply the change using same command, it will calculate the difference and will make the changes to your infrastructure.

You can destroy infrastructure by command "terraform destroy"