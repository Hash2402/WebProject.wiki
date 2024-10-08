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


## Step 4: Launch an AWS EC2 Instance
1. Go to the AWS EC2 dashboard and click **Launch Instance**.
2. Select an **Amazon Machine Image (AMI)** (e.g., Ubuntu 20.04).
3. Choose **t2.micro** for the instance type (Free tier eligible).
4. Configure **security groups** to allow SSH, HTTP, and HTTPS.
5. Create or select a **key pair** and download it.
6. Use AWS connect to connect the EC2. 

## Step 5: Install Docker on EC2

1. **Update the package lists:**
    ```bash
    sudo apt update
    ```

2. **Install Docker:**
    ```bash
    sudo apt install docker.io
    ```

3. **Start Docker service:**
    ```bash
    sudo systemctl start docker
    ```

4. **Enable Docker to start on boot:**
    ```bash
    sudo systemctl enable docker
    ```

## Step 6: Install Apache2 on EC2

1. **Update package lists** to ensure you have the latest versions:
    ```bash
    sudo apt update
    ```

2. **Install Apache2** using the following command:
    ```bash
    sudo apt install apache2 -y
    ```

3. **Start Apache2 service**:
    ```bash
    sudo systemctl start apache2
    ```

4. **Enable Apache2 to start on boot**:
    ```bash
    sudo systemctl enable apache2
    ```

After these steps, Apache2 will be installed and running on your EC2 instance. 
Verify this bt visiting the EC2 instance's public IP address in your browser.



## Step 7: Deploy Docker Container on EC2

1. **Pull your Docker image** from DockerHub:
    ```bash
    sudo docker pull harsh546/visionaryml:latest
    ```

2. **Run the Docker container** and expose it on port 5000:
    ```bash
    sudo docker run -d -p 5000:5000 harsh546/visionaryml:latest
    ```

3. **Verify the running container**:
    ```bash
    sudo docker ps
    ```

Screenshot:
<img width="1552" alt="Screenshot 2024-10-07 at 6 03 47 PM" src="https://github.com/user-attachments/assets/a03dcada-a48b-40bc-9a3c-ec840b20f59b">

Once the container is running, you can access your application by visiting `http://your-ec2-ip:5000` in your browser.


Screenshot:
<img width="1552" alt="Screenshot 2024-10-07 at 6 04 14 PM" src="https://github.com/user-attachments/assets/d5f66e19-d7ab-4eb5-9901-75f3ad8522c4">
