## Configuring our Server to be ready to accept new Images pushed to Docker Hub

Currently, all of our config files seem to be working from here: 
`/var/www/bahmni_config`

We will leave that directory as-is and resolve everything using symbolic links like so:

`openelis -> /var/www/bahmni_config_release/openelis`

`openmrs -> /var/www/bahmni_config_release/openmrs`

All of the latest changes will reside in '/var/www/bahmni_config_release' and they will be 

