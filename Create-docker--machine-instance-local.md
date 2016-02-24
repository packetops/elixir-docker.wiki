# Create the docker-machine instance called 'local'

### Caveats

The AUFS storage driver works very badly. In fact running a JVM will deadlock the container,
see this [GitHub issue](https://github.com/docker/docker/issues/18502#issuecomment-176687474) for more information.

AUFS happens to be the default storage-driver - in order to have a properly functioning storage system for a developer workstation we will need to specify that docker-machine use the `devicemapper` storage driver instead.

We can do so when creating the VM by using the following arguments.

```shell
docker-machine create \
    -d vmwarefusion \
    --engine-storage-driver=devicemapper \
    local
```

In the example above, we also specified the Virtual Machine driver ( `-d vmwarefusion`  ).

When you run that command for the first time (or when you execute `docker-machine upgrade`) docker-machine will:
* download boot2docker.iso from GitHub
* spin up a new Virtual Machine
* install boot2docker onto that machine
* generate CA, private and public TLS credentials
  * install those TLS credential to `~/.docker/machines/local`
  * install those credentials onto the boot2docker VM

Occasionally, if you are behind a firewall and a lot of people are using GitHub API services at the same time -
Github will throttle your usage.

If this happens you will also need to generate a github-api-token and provide it as a CLI flag, e.g:

```shell
docker-machine \
    --debug \
    --github-api-token=mytokenhere \
    create \
    --driver virtualbox \
    local
```