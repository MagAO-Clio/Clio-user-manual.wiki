This is how to start up the Clio software on the old clio1.lco.cl computer at the start of the run:

`ssh -Y obs@clio1.lco.cl`
`tcltksucks`
`cd Programs ./clioGetUSB.sh [This will write the number of the USB port to the next file]`
`cat /tmp/tempport.txt [To check whether it wrote a number]`
`wish templog.tcl &`
`cd cat tempLogFiles/temp170201.txt [Today's date]`
`runclio`
