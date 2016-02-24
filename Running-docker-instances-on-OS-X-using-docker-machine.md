### Booting docker-machine

The process we are going to follow is that we boot (or access a running instance) of a docker-machine VM.
This tutorial presumes you have already created an docker-machine instance called local.

For the purposes of this tutorial it is not important whether the VM is running or stopped.

If you have not already created a `docker-machine` instance called `local` - please follow the instructions [here](./Create-docker--machine-instance-local)

We then run a docker image via the docker daemon on the docker-machine. Is that clear? Three layers of indirection (unless you run Linux).

### Discovering the environment

Lets see if we can retrieve a configuration from a running docker-machine instance..

```
[%]docker-machine env local
Error checking TLS connection: Host is not running
```

We received an error, the host is not running.. Lets do something to fix that.

### Starting the VM 

We issue the command to start a docker-machine instance called 'local'.

The final line of command output indicates that we need to perform an extra step in order to communicate from the host to the VM docker daemon process. 

```
[%]docker-machine start local
Starting "local"...
Machine "local" was started.
Waiting for SSH to be available...
Detecting the provisioner...
Started machines may have new IP addresses. You may need to re-run the `docker-machine env` command.
```

### Failing to retrieve the environment variables.

When we try to grab the correct environmental variables we receive an error message indicating that our PKI credentials are invalid, an operation needs to be performed upon the VM in order to generate the correct shared credentials.

```
[%]docker-machine env local
Error checking TLS connection: Error checking and/or regenerating the certs: There was an error validating certificates for host "192.168.103.138:2376": x509: certificate is valid for 192.168.103.137, not 192.168.103.138
You can attempt to regenerate them using 'docker-machine regenerate-certs [name]'.
Be advised that this will trigger a Docker daemon restart which will stop running containers.
```

Docker relies heavily upon Public Key Infrastructure - learning more could be a homework exercise for the more enthusiastic reader.

### Regenerating the shared credentials on host and VM

```
[%]docker-machine regenerate-certs local
Regenerate TLS machine certs?  Warning: this is irreversible. (y/n): y
Regenerating TLS certificates
Waiting for SSH to be available...
Detecting the provisioner...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
```

### Successfully retrieving the `docker-machine` environmental variables.

```
[%]docker-machine env local
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.103.138:2376"
export DOCKER_CERT_PATH="/Users/bryanhunt/.docker/machine/machines/local"
export DOCKER_MACHINE_NAME="local"
# Run this command to configure your shell:
# eval $(docker-machine env local)
```

### Evaluating the environment variables

We evaluate the output from `docker-machine env local` - doing so sets the appropriate environment variables so that docker has access to the correct endpoint information and credentials which are needed in order to communicate with the docker daemon running on a particular VM and execute docker instances.

```
[%]eval $(docker-machine env local)
```

### Verifying the environment is configured correctly

In order to verify that the environment is configured correctly lets run a docker command. 
The command will be forwarded to the docker daemon running within the docker-machine VM.
As a useful example, lets try listing docker instances running on the VM host.
We provide the `-a` flag in order to also list stopped instances.

```
[%]docker ps -a
CONTAINER ID        IMAGE                   COMMAND CREATED     STATUS                   PORTS NAMES
a806ece8493a        packetops/hello-world   "bash"  8 days ago  Exited (0) 8 days ago          gloomy_spence
```

We can see from the command output that an instance is available to stopped.

Your output may be completely different but regardless of whether that container is on your machine - the image (`packetops/hello-world`) has been published to a public docker repository (https://hub.docker.com/r/packetops/hello-world/).

Provided you have an Internet connection you can just run the following commands and the instance will be pulled down on demand without necessitating any further action on your part.

If you want finer grained control over this process (such as running your own repository server) see the docker documentation for [`docker pull`](https://docs.docker.com/engine/reference/commandline/pull/) and [running your own docker repository](https://docs.docker.com/docker-trusted-registry/overview/).


### Executing a docker image 

I am just re-executing my existing docker image. 
In the readers case, however - the image will most probably be retrieved from the public docker repository and cached locally. 

```
[%]docker run packetops/hello-world

Hello from Docker.
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker Hub account:
 https://hub.docker.com

For more examples and ideas, visit:
 https://docs.docker.com/userguide/
```

# Questions ?

* How do I shut down the docker-machine VM ? `docker-machine stop local`
* How do I create a new docker-machine instance ? `docker-machine create -d vmwarefusion local`