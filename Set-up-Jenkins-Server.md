# Reference Documentation  
* https://d1.awsstatic.com/Projects/P5505030/aws-project_Jenkins-build-server.pdf  
* https://d0.awsstatic.com/whitepapers/DevOps/Jenkins_on_AWS.pdf 

# Create VPC for Jenkins
* IPv4 CIDR block:  10.0.0.0/16
* Create subnet in Jenkins VPC
  * IPv4 CIDR block:  10.0.0.0/24
* Create Internet Gateway
  * Attach Gateway to Jenkins VPC
* Edit Route Table for Jenkins VPC
  * Add route to Destination 0.0.0.0/0 and Target the new Internet Gateway

# Create Jenkins Master Node
## Create Security Group  
First create a new Security Group for the master node in the Jenkins VPC with the following inbound rules:
* SSH (22) from own IP
* HTTP (80) from Anywhere
* Custom TCP port:  8080 from Anywhere

## Create EC2 Instance
* Image: Amazon Linux 2 AMI
* When configuring instance details (Step 3)
  * Make sure you enable Auto-assign Public IP
  * Add IAM Role:  S3_Admin_Access
  * Under Network Interface set Private IP for eth0 to:  10.0.0.10  
  * Add bootstrap script:  https://github.com/kristof-eekhaut/aws-app-setup/blob/master/Jenkins_master.sh  
* Add Security Group for Jenkins Master Node
* Create instance
* Progress of the bootstrap script is logged in: /var/log/cloud-init-output.log   

## First login
* To log in to Jenkins, go to:  http://&lt;public-ip-of-ec2-instance&gt;:8080  
  * The first time you need to provide the initialAdminPassword  
  * To get the initialAdminPassword, SSH into the EC2 instance and run:  cat /var/lib/jenkins/secrets/initialAdminPassword  
  * This will print the password and then you can use this to log in to Jenkins  
* Then select the Jenkins plugins you want and install
  * Select Github plugin
  * Make sure SSH Slaves (under Distributed Builds) is selected

# Create Jenkins Agent Node
## Create Security Group  
Create a new Security Group for the agent node in the Jenkins VPC with the following inbound rules:
* SSH (22) from own IP
* SSH (22) from 10.0.0.0/24  (the Jenkins subnet)

## Create EC2 Instance
* Image: Amazon Linux 2 AMI
* When configuring instance details (Step 3)
  * Make sure you enable Auto-assign Public IP
  * Under Network Interface set Private IP for eth0 to:  10.0.0.11
  * Add bootstrap script:  https://github.com/kristof-eekhaut/aws-app-setup/blob/master/Jenkins_agent.sh
* Add Security Group for Jenkins Agent
* Create instance

## Add SSH authentication keys
* SSH into the master node   
  * Create an RSA key pair for ec2-user:  
    `cd ~/.ssh`  
    `ssh-keygen -t rsa`  
    `cat ~/.ssh/id_rsa.pub`  
  * Copy the output for id_rsa.pub
* SSH into the agent node
  * Append the data from id_rsa.put (copied from the master node) in ~/.ssh/authorized_keys
* Back to the master node:
  * Check that the connection works:  ssh ec2-user@10.0.0.11
    * If you can log in to the agent from the master, it works!
  * Copy the known_hosts file to /var/lib/jenkins/.ssh/   (Not sure why we have to do this. Is there a better way to configure this?)  
     `mkdir /var/lib/jenkins/.ssh`  
     `cp /home/ec2-user/.ssh/known_hosts /var/lib/jenkins/.ssh/`  

# Configure Jenkins
* Add Java 11 JDK:
  * Go to 'Manage Jenkins' > 'Global Tool Configuration'
  * Select 'Add JDK'
  * Deselect 'Install Automatically'
  * Set JAVA_HOME: /usr/lib/jvm/java-11-amazon-corretto.x86_64  (this is a jvm installed on the agent)
* Disable build executors on Master Node
  * Go to 'Manage Jenkins' > 'Manage Nodes'
  * Click the dropdown next to Master > 'Configure'
  * Set # of executors to 0
* Add Build Agent
  * Go to 'Manage Jenkins' > 'Manage Nodes' > 'New Node'
  * Give the node a name and select Permanent Agent
  * Complete configuration:
    * Remote Root Directory: /home/ec2-user/jenkins
    * Launch Method: Launch slave agents on Unix
machines via SSH 
      * Host: 10.0.0.11
      * Add new credentials
        * Kind: SSH Username with private key
        * Username: ec2-user
        * For Private Key select Enter directly and copy the content of ~/.ssh/id_rsa from the Jenkins Master node
  * After saving, click the Agent in the 'Nodes' menu and then click 'Launch Agent'
  * Now remove the RSA key files (id_rsa and id_rsa.pub) on the Master node

# Test build with Jenkins
* Add 'New item'
* Add 'Freestyle Project'
  * Select 'Discard Old builds' -> Set 'Max # of builds to keep'
    * I set it to 1 for my tests, else it will keep all the data from all the builds I'm trying)
  * Under 'Source Code Management' select 'Git' and add a repo
    * I'm currently trying to build my beershop:  https://github.com/kristof-eekhaut/Beershop-Monolith
  * Under 'Build' add build step for 'Top-level maven targets and set goals: clean install
  * Save
* Run 'Build Now'
  * You can then check the 'Console output'

# TODO
* We should add all the Jenkins configuration and build files  in an S3 bucket and mount the bucket in the instance, so that we don't lose these files when the instance is terminated.
  * Where are these files located?  
* When everything is set up correctly, we should create a new image of the instance so that we can easily create a new Jenkins server from that image.