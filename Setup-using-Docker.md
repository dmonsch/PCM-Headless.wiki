Setting up with the help of Docker is very straightforward.
There are only a few steps to be done:
1. (optional - see step 2) Download the Docker files from the repository and build the image with:<br>
`docker build -t davmonsch/pcm-headless-rest .`
2. Run the Docker image and replace $ARGUMENTS with your custom arguments (optional!) for the REST interface (see [Start options](https://github.com/dmonsch/PCM-Headless/wiki/Start-options)):<br>`docker run --name pcm-docker -p 8080:8080 davmonsch/pcm-headless-rest $ARGUMENTS`<br>**This also works when you have not executed step 1** (the docker image is online available on [Docker Hub](https://hub.docker.com/repository/docker/davmonsch/pcm-headless-rest).

After the image has been successfully booted you should see the web interface at [http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html). Then you can also switch to the use of the REST interface (see [Usage](https://github.com/dmonsch/PCM-Headless/wiki/Usage)).