Helpful gists

* https://gist.github.com/binarytemple/195153fc2dc4645a770c
* https://gist.github.com/binarytemple/5b70d0d4074c138ced5d

also on the docker-machine instance:

Get a list of IP addresses associated with the 'br-' prefixed adapters - the 'br-' prefixed adapter is basically the bridge that's associated with the docker private networks:

```
ip addr | sed -ne '/ br-/,/inet/{ /inet [1-9]/{s_[^1-9]*\([1-9][0-9]*\.[0-9][0-9]*\.[0-9][0-9]*\.[1-9][0-9]*\).*_\1_;p; }}'
```
Or.. get a list of IP addresses associated with docker instances:

```
docker ps | awk '!/^CONT/{print $1}' | xargs docker inspect | sed -n '/IPAddress": "[0-9]/{s_[^"I]"IPAddress": "\([^"]*\).*_\1_;s_[^0-9\.]__g
```