* Docker is a tool that allows you to package an application or service together with all of its dependencies into a standardized unit known as a Docker image.
* Everything that the application needs to run is included Eg. the code, runtime, system libraries etc. is included in the docker image.
* After the successful installation of the docker in your machine, Create a docker file.
* A Dockerfile is a way to describe a docker image that contains all the commands that you would need to install the programs and libraries.
Dockerfile starts with a basic image, in this case, we're using ruby:2.7.2-alpine and write the code to install all dependencies of the application to run successfully.

![Screenshot (368)](https://user-images.githubusercontent.com/41795172/109630989-63d13600-7afa-11eb-91c1-073b9d676a18.png)

**i) Build and Run a Docker image**
After creating Dockerfile build a Docker image for photosite rail application using the commands
-Creating and running, pushing image
docker build -t aravindsaivytla/photoshare:1.0 .
![Screenshot (357)](https://user-images.githubusercontent.com/41795172/109632693-2d94b600-7afc-11eb-9647-b06882143743.png)
docker run aravindsaivytla/photoshare:1.0
![Screenshot (358)](https://user-images.githubusercontent.com/41795172/109632869-59b03700-7afc-11eb-8567-1f5ad7b949d4.png)
Running
![Screenshot (359)](https://user-images.githubusercontent.com/41795172/109632871-5a48cd80-7afc-11eb-88ba-5d079e4a4ac7.png)

docker push aravindsaivytla/photoshare:1.0
![Screenshot (361)](https://user-images.githubusercontent.com/41795172/109633392-e4913180-7afc-11eb-83dd-ee66627a48b0.png)

-Build and run the image

docker-compose build

![dc2](https://user-images.githubusercontent.com/41795172/109634990-b7458300-7afe-11eb-9e6d-7fedeb0388be.png)

docker-compose run web rails db:create db:migrate

![dc3](https://user-images.githubusercontent.com/41795172/109634994-b7de1980-7afe-11eb-9e73-54eef56cd523.png)

docker-compose up

![dc1](https://user-images.githubusercontent.com/41795172/109634997-b876b000-7afe-11eb-9074-06f4912d3cbf.png)

![dc4](https://user-images.githubusercontent.com/41795172/109635399-2ae79000-7aff-11eb-8285-6db9ead923e6.png)

**ii) Docker running in Docker Desktop**

By giving the above commands new folder is created in Docker desktop and it will be running.

![docker hub desktop](https://user-images.githubusercontent.com/41795172/109637057-23c18180-7b01-11eb-84b7-965e12714a91.png)

**iii)By this our project will be running in a local machine using Docker as shown below.**

![local host](https://user-images.githubusercontent.com/41795172/109637063-245a1800-7b01-11eb-9186-a8abbb6ac1fb.png)

