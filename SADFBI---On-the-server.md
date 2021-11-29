1) download the version 1.0 of sadfbi
2) upload it on a linux/unix hosts with SH shell and SAR tool installed (this is a wrapper for SAR, you cannot go far without it)
ensure that SAR command is collecting realtime data (usually in /var/log/sa folder)
run the sadfbiv10.sh like sadf_ using this syntax :

`sadfbi_v10.sh [sadf_metric_parameter] /path/to/output/folder`

_sadf_metric_parameter (optional) is the sadf parameter of the metric you want to extract. If you don't specify A metric, sadfbi will extract all the configured metrics for you._

**EXAMPLE** this will create a cpu.csv file in /var/tmp folder with only the metrics related to the cpu usage, with all the cpu data collected by the sar daemon :

`./sadfbi_v10.sh -P ALL /var/tmp`

**EXAMPLE** this will create one .csv file in /var/tmp folder for each configured metric, with all the data collected by the sar daemon for each single metric.

`./sadfbi_v10.sh /var/tmp`

These commands will output the usage

`./sadfbi_v10.sh`

`./sadfbi_v10.sh -h`

`./sadfbi_v10.sh --help`

`./sadfbi_v10.sh -?`