# Creating a Docker Image for Cimon

You can build and deploy Docker images to use with Cimon.
    <ol>
    <li>Create your own Docker image. For more information, go to [Docker Docs](https://docs.docker.com/engine/userguide/dockerimages/). </li>
    <li>Push the image to a Docker Hub.</li>
    <li>In the **Services** section, under the **from** entry, enter the Docker image you would like to use in the build.</li>
    <li>The Docker image will be pulled form the Hub before the build starts.</li>
    </ol>
