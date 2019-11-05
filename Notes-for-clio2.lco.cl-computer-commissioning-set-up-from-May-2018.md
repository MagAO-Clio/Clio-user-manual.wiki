# Notes from when we first set up and installed the new clio2.lco.cl computer

Clio wiki page:
* http://lbti.as.arizona.edu/wiki/doku.php?id=clio

Digi Ports:
* 1 - Power Pulizzi
* 2 - Motors
* 3 - LakeShore

Pulizzi Serial Configuration:
* 9600 Baud Rate
* 8 Data Bits
* Parity None
* 1 Stop Bits
* Flow Control: None

Parker Motors Serial Config:
* Flow Control: Software


Testing the Motors:
* Did relative move of +50,000 on all of them.
* 1-4 went clockwise.
* 5-6 went COUNTERclockwise.


2018/04/22 1:12am
Voltages on the PreAmp
* Pin A - 5.02
* Pin G - 0.502
* Pin H - 3.51
* Pin T - 3.99

* Pin T - bias2.vdd - 4.5 - Yes it worked



TO PUT COMMITS
```
cd /root/CLIO/web/
cp /opt/local/INDI/web/*.* .
svn commit -m "Your message about the commit"
cd /root/CLIO/config/
cp /opt/local/INDI/config/clio_*.conf .
svn commit -m "Your message about the commit"
```

```
svn add autostar_test.py
```

TO GET COMMITS
```
svn update
```
