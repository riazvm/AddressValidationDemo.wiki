Welcome to the AddressValidationDemo wiki!

![](https://github.com/riazvm/AddressValidationDemo/blob/master/addvalide.png)

**Steps to Run the Demo**

_**Install and Run Docker Tool Box**_

https://docs.docker.com/engine/installation/mac/

* Download Source From GitHub
* Open Project in Eclipse (Please do make sure that maven is installed)
* Perform a Maven Clean
* Perform a Maven Install
* Run Docker Toolkit
* Navigate to the project folder
* Create a docker image for project using the following command

*     docker build -f DockerFile -t addvalidateddemo .

* Run the following command to make sure that the docker image is available and created

*     docker images

* You should see addvalidateddemo
* Find the ip of your docker vm using the following command

*      docker-machine ls

* Copy the welcome.html in the project to another location on your machine
* Edit the html and replace 192.168.99.100 with the ip of your docker vm
* Run you docker image using the following command

*      docker run -p 8100:8100 addvalidateddemo

* Now you are set to invoke your microservice from  the html interface




