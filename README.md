1- Clone this Pthon code in the machine
# git clone repo link

2- Create this  Dockerfile
# vi Dockerfile

FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir django==3.2
EXPOSE 8000
CMD ["sh", "-c", "python manage.py migrate && python manage.py runserver 0.0.0.0:8000"]


3- Install Docker in your machine
# apt-get install docker.io

4- Build the docker image from a Dockerfile
# docker build -t todoappimage .

5- Create,Run the Docker container and expose the port
# docker run -p 8000:8000 -d dodoappimage

6- The Python applicaion is deployed in the docker container

7- Can access the application with the help of below url
http://4.240.89.129:8000

8- After this automate the deployment process with the help of jenkins

9- Install the jenkins in machine
# apt-get install jenkins

10- Create the job and add the github credentials in it

11- configure the job and ADD the below command in Execure shell

#docker build -t todoappimage .
#docker run -p 8000:8000 -d todoappimage
