## Committing a Container locally
Alternatively, we can package all of the changes done on a running container locally by like so:
* `docker save bahmni_base:22102019 | gzip > bahmni_base_22102019.tar.gz`
* The newly created tarball can be shared via USB stick and loaded with `docker load < bahmni_base_22102019.tar.gz`
* You should now see your newly loaded image when do `docker images`

