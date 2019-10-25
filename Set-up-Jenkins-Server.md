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
* Then select the Jenkins plugins you want and install  (I at least install the Github plugin)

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
    * Remark: my build currently fails on beershop-api with error:  Fatal error compiling: invalid target release: 11
    * I'm trying to set the JAVA_HOME environment variable in ec2 instance, by adding file /etc/profile.d/jdk_home.sh  
`export JAVA_HOME="my java 11 path"`  
`export PATH=$JAVA_HOME/bin:$PATH`  
    * When i run mvn -version in my shell, it correctly indicates that java 11 is used, but in the jenkins build it still uses java 8  :(  

# TODO
* We should add all the Jenkins configuration and build files  in an S3 bucket and mount the bucket in the instance, so that we don't lose these files when the instance is terminated.
** Where are these files located?  
* When everything is set up correctly, we should create a new image of the instance so that we can easily create a new Jenkins server from that image.