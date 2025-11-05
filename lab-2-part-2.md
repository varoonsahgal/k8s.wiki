Now, we have an Apache server running locally...

But the question now is how would we serve up our very own html files in the apache web
server?  After all, that's the whole point of having a web server — to handle requests to your own files!

Well, we can use a Dockerfile for that!  That would allow us to add our own files to the Apache server, and then create our very own Docker image which would represent our customized application.

Let’s now create our own Dockerfile using the httpd/Apache image we just pulled as a base image.

Remember: A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image.  So, the point of a Dockerfile is to help us create an image for our specific application

## Lab 2 Part 2 Steps

Let’s take these steps:

1. Create a folder locally which you can call `k8sdocker`, and then create a file named `Dockerfile` — note that there should be no extension for this file.  As long as Docker desktop is up and running, the docker daemon will be able to read that file.

2. Inside the Dockerfile, inherit from the base Apache image we just pulled — simply put `FROM httpd:latest` as the first line in the Dockerfile.  That line tells Docker to use Apache as our base image, what we will essentially build on top of.

3. Inside the `k8sdocker` folder, add a file named test.html so that we can give Apache something to actually serve up instead of the “it works!” text. The test.html would be our “application code” in a real application.

4. Put this as the second line in the Dockerfile — this line:

```js
COPY ./test.html /usr/local/apache2/htdocs/
```

> Note: there is no need for the the public_html folder as mentioned in the docs here: [[Apache Docker Docs](https://hub.docker.com/_/httpd)](https://hub.docker.com/_/httpd)

5. Now, build it! Use the `docker build` command:

```js
docker build -t <imagename:tag> <directory>
```

6. What happens when you leave out the tag?  Try it!
7. Now that you’ve built the image — run it with:

```js
docker run -p [host_port]:[container_port] [docker_image]
```

Try exposing it on a different port — the instructions say 8080, but try 3500 or something else. If you visit localhost:3500/test.html you should see your page!

8. Let’s now see how to bring up a bash shell so we can see what’s going on inside the container:

```js
docker run -it myfirstimage /bin/bash 
```

or (if bash doesn't come with the image):

```js
docker run -it myfirstimage /bin/sh 
```

Often, you will want to step inside your container to see what’s going on. This is how you would do that!

9. Finally, go inside the `/usr/local/apache2/htdocs` directory and you should see the test.html file that you just copied over!