Below is a checklist of things that should be done and how to do them during rollout:

1. Disable server laptop lid to hibernate/shutdown when lid is closed. This is done to protect the laptop's monitor and keyboard from dust and potential damage.

    * edit the file `/etc/systemd/logind.conf` and change the line `#HandleLidSwitch=hibernate` to `HandleLidSwitch=ignore`. Don't forget to uncomment the line by removing `#`

2. Configure automated reporting to DHIS2 (Training Instance)
    
    * ...CONTENT LOADING....

3. Configure static IP address
    
    * ...CONTENT LOADING....

4. Changing the login name of eRegister

    ssh in to the server with `ssh openmrs@IPADDRESS` and then get into the running container with `sudo docker exec -it openmrseregister bash` then `vi /var/www/bahmniapps/i18n/home/locale_en.json` and then look for `LOGIN_PAGE_HEADER_TEXT` variable and change it accordingly.

5. Create usernames for all health facility staff

    * browse to IPADDRESS/openmrs and login
    * when logged in, go to Administration -> Manage Users -> Add User. Don't forget to search for the user's account before adding a new user account
    * check on appropriate roles

6. Enabled appropriate "locations" for login into the system

    *  ...CONTENT LOADING....
    * Creation of locations is managed centrally and your role just to enable/disable locations so that we mantain a identical schemas of the database across all health facilities in the country

7. Automated Backups
    
    *  ...CONTENT LOADING....

8. Blocking The Following Social Media Sites on the Wi-Fi router:

    * whatsapp.com
    * facebook.com
    * youtube.com
    * instagram.com
    * tiktok.com
    Browse to http://192.168.8.1 and login, then go to Settings -> Security -> Domain Name Filter, make sure the Blacklist radio button is selected, then Add the domains
    