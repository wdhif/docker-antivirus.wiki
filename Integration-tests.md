Integration tests needs a CentOS image in a CI for Atomic.
Since there is no CI that support CentOS I tried to use Docker. The idea was to mount the docker socket of the host inside a centos image with docker-antivirus, clamav and atomic, and to use the host docker deamon for atomic mount and docker pull.  That didn't worked.

```
# atomic mount busybox /tmp/docker-antivirus/test
Failed to create thin device: device-mapper: reload ioctl on docker-253:7-131507-32433d63d88b4af36cad579b3b67484ff820f370fe7849a9eed2648a15a0f013 failed: No such device  
Command failed
```

I'll stop working on this at the moment