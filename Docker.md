# Concepts and Terms

### Container  
you don't need to rely on what's installed on the host.  
unit for distributing and testing your application.  
Docker uses a client-server architecture.  
The Docker client and daemon communicate using a REST API, 
over UNIX sockets or a network interface.  
A container is a runnable instance of an image.  
You can connect a container to one or more networks, 
attach storage to it, or even create a new image based on its current state.  

### Image  
An image is a read-only template with instructions for creating a Docker container.  
You might create your own images or 
you might only use those created by others and published in a registry.  
To build your own image, you create a Dockerfile with a simple syntax 
for defining the steps needed to create the image and run it.  
Each instruction in a Dockerfile creates a layer in the image.  
When you change the Dockerfile and rebuild the image, 
only those layers which have changed are rebuilt.  
