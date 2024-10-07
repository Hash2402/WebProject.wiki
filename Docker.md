# Docker Container
## Step 1: Create the Dockerfile
* Navigate to your project directory where your Python application (app.py) and other files are stored.

* Create a Dockerfile:
In the root of your project folder, create a file named Dockerfile and add the following content:

> FROM python:3.9-slim

> WORKDIR /app

> COPY requirements.txt .

> RUN pip install --no-cache-dir -r requirements.txt

> COPY . .

> EXPOSE 5000

> CMD ["python","app.py"]

***

Explanation:

1. The _**FROM**_ python:3.9-slim line uses a lightweight Python 3.9 image as the base image.
2. The _**WORKDIR /app**_ command sets the working directory inside the container to /app.
3. The _**COPY requirements.txt .**_ command copies your requirements.txt file into the container.
4. The _**RUN pip install --no-cache-dir -r requirements.txt**_ installs the required Python packages.
5. The _**COPY . .**_ command copies the rest of your application files into the container.
6. The _**EXPOSE 5000**_ makes the application accessible on port 5000.
7. The  _**CMD ["python","app.py"]**_ command runs your Python application when the container starts.

Screenshot:
![screenshot of the Dockerfile created in your project directory.](https://github.com/Hash2402/WebProject/blob/master/wiki/Screenshot%202024-10-06%20213028.png)



## Step 2: Build the Docker Image
* Open your terminal.

* Run the command to build the Docker image:
> docker build -t your-image-name .
* Replace your-image-name with a suitable name for your Docker image.

* Verify the Image:
After the build completes, check if the image was created successfully by running:
> docker images

Screenshot:
![screenshot showing the terminal command and output of the image being built successfully.](https://github.com/Hash2402/WebProject/blob/master/wiki/Screenshot%202024-10-06%20213208.png)

## Step 3: Push the Docker Image to a Registry


Push to DockerHub:
* Tag your image for DockerHub:
> docker tag your-image-name:latest your-dockerhub-username/your-repo-name:latest

* Log in to DockerHub:
> docker login

* Push the image to DockerHub:
> docker push your-dockerhub-username/your-repo-name:latest


Screenshot:
![screenshots showing the DockerHub/ECR console and commands.](https://github.com/Hash2402/WebProject/blob/master/wiki/Screenshot%202024-10-06%20213919.png)

## Step 4: Deploy the Docker Container on EC2
* SSH into your EC2 instance:
Use the command:
> ssh -i "your-key.pem" ubuntu@your-ec2-ip
* Replace your-key.pem with your key file path and your-ec2-ip with your EC2 instance's IP.

* Install Docker on EC2:
If Docker isn't installed on your EC2 instance, install it with the following commands:
> sudo apt update
> sudo apt install docker.io
> sudo systemctl start docker
> sudo systemctl enable docker

* Pull your Docker image:
Pull your Docker image from DockerHub or AWS ECR using:
> docker pull your-dockerhub-username/your-repo-name:latest

* Run the Docker container:
Start the container and expose it on port 5000:
> docker run -d -p 5000:5000 your-dockerhub-username/your-repo-name:latest

* Access the Deployed Website:
Visit the EC2 instance's public IP address (port 5000) in your browser to access your deployed website.

Screenshot:
Add a screenshot showing your website running on the EC2 instance.