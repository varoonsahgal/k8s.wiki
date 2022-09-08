Now, we have an Apache server running locally

 But the question now is how would we serve up our very own html files in the apache web
server?  After all, that's the whole point of having a web server - to handle requests to your own files!
 
Well, we can use a Dockerfile for that!  That would allow us to add our own files to the Apache server, and then create our very own Docker image which would represent our customized application.

Let’s now create our own Dockerfile using the httpd/Apache image we just pulled as a base image. 

Remember: A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image.  So, the point of a Dockerfile is to help us create an image for our specific application





