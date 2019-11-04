
```
ssh -Y clio2@clio2.lco.cl
(same password as old obs@clio1)
cd /home/clio2/CLIO/bin
su
(Amali knows the password by heart)
[Connect the INDI drivers:]
indiserver -m 200 -v -l /opt/local/INDI/logs/IS clio_camera clio_sensors clio_motors clio_power &
[Run the website:]
/usr/local/sbin/lighttpd -f $INDIHOME/config/lighttpd.conf
[Run Firefox:]
firefox&
[Type in to the URL bar:]
localhost:8080
[user: clio]
```
