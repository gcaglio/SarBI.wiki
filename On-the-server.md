1) download sarbi
2) upload it on a linux/unix hosts with SH shell and SAR tool installed (this is a wrapper for SAR, you cannot go far without it)
edit the LOCALE variable used inside the script (actually the default is itIT, you may change it in enEN or anything else)
run the sarbi.sh like sar , with all your command line parameters like the following example.

**EXAMPLE** this will collect disk access statistics for 60 times, with 1 second pause between each other (substantially monitor disk usage for a minute):

`./sarbiv10.sh -d 1 60 > /tmp/sarbi.diskaccess.csv`