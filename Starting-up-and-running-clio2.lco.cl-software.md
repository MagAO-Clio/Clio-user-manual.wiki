# How to start it up:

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

# How to check logs and INDI drivers:
```
ps -aef | grep -i indi
cat /opt/local/INDI/logs/IS/2019-11-04.islog | grep motors
cat /opt/local/INDI/logs/clio_motors/clio_motors_20191104.log 
```

# How to STOP all INDI processes
```
touch /tmp/noindi
killall indiserver
```
Note: "killall" could rather be named "restartall" because it first kills all processes and second re-starts all processes. But if you have written that 0-kB file to "/tmp/" called "noindi" by doing "touch /tmp/noindi" then the indiserver won't restart. (It looks in there first).

# How to RESTART all INDI processes after stopping them with a noindi file
```
rm /tmp/noindi
killall indiserver
```

# Other things
## ds9
* To start ds9 from terminal:
```
ds9-2012 &
```
* If ds9 not displaying images:
```
Could not send FITS file to Ds9; Error: DS9:ds9 /tmp/.xpa/DS9_ds9.15963 (XPA$ERROR Unable to load fits  stdin (DS9:ds9 /tmp/.xpa/DS9_ds9.15963)
```

Delete that file in /tmp/.xpa/


Change config file:
```
~/CLIO/config/clio_camera.conf
```
Restart the camera driver:
```
killall clio_camera
```

Restart INDIserver:
```
killall indiserver
```

Restart webserver:
```
killall lighttpd
```

To just kill it and prevent restart:
```
touch /tmp/noindi
killall indiserver
```

To restart INDIserver:
	Then you have to delete that file.
```
rm /tmp/noindi
killall indiserver
```

To look at the INDI properties:
```
getINDI clio_sensors.*.*
```

Monitoring mode:
```
getINDI -m -t 0 clio_sensors.*.*
```
How to monitor just the temperatures:
```
getINDI -m -t 0 clio_sensors.sensor_status.value
```

Look at clio sensors data:
```
tnf -i clio_sensors
```

To edit file:
```
gedit /opt/local/INDI/config/clio_sensors.conf &
```
[Edit/Save/Close]
Then:
```
killall clio_sensors
```
Then:
	Refresh website

Look at the XML:
```
getINDI -vvv -m -t 0 clio_sensors.sensor_status.*
```

Look at INDI properties
```
getINDI clio_camera.settings.*
getINDI clio_camera.settings.data_prefix
```

Change INDI properties
```
setINDI clio_camera.settings.data_prefix=clio2_
```
