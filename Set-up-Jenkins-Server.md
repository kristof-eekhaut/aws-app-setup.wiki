# Reference Documentation  
* https://d1.awsstatic.com/Projects/P5505030/aws-project_Jenkins-build-server.pdf  
* https://d0.awsstatic.com/whitepapers/DevOps/Jenkins_on_AWS.pdf  

# Create Security Group  
First create a new Security Group with the following inbound rules:
* SSH (22) from own IP
* HTTP (80) from Anywhere
* Custom TCP port:  8080 from Anywhere

# Create EC2 Instance
* Image: Amazon Linux 2 AMI
* Make sure you enable Auto-assign Public IP
* Add startup script:  https://github.com/kristof-eekhaut/aws-app-setup/blob/master/Jenkins_host.sh
* Add above created Security Group

# First login
* To log in to Jenkins, go to:  http://<public-ip-of-ec2-instance>:8080  
  * The first time you need to provide the initialAdminPassword  
  * To get the initialAdminPassword, SSH into the EC2 instance and run:  cat /var/lib/jenkins/secrets/initialAdminPassword  
  * This will print the password and then you can use this to log in to Jenkins  
* Then select the Jenkins plugins you want and install  
* 

# TODO
* We should add all the Jenkins configuration and build files  in an S3 bucket and mount the bucket in the instance, so that we don't lose these files when the instance is terminated.
** Where are these files located?  
* When everything is set up correctly, we should create a new image of the instance so that we can easily create a new Jenkins server from that image.