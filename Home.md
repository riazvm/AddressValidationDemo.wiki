Welcome to the AddressValidationDemo wiki!

**Steps to Run the Demo**

_**Install and Run Docker Tool Box**_
https://docs.docker.com/engine/installation/mac/

* 1. Download Source From GitHub
* 2. Open Project in Eclipse (Please do make sure that maven is installed)
* 3. Perform a Maven Clean
* 4. Perform a Maven Install
* 5. Run Docker Toolkit
* 6. Navigate to the project folder
* 7. Create a docker image for project using the following command
*        docker build -f DockerFile -t addvalidateddemo .
* 8. Run the following command to make sure that the docker image is available and created
*        docker images
* 9. You should see addvalidateddemo
* 10. Find the ip of your docker vm using the following command
*        docker-machine ls
* 11. Copy the welcome.html in the project to another location on your machine
* 12. Edit the html and replace 192.168.99.100 with the ip of your docker vm
* 13. Run you docker image using the following command
*         docker run -p 8100:8100 addvalidateddemo

* 14. Now you are set to invoke your microservice from  the html interface




