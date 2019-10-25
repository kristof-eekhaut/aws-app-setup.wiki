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