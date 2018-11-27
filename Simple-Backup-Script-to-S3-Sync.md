`#!/bin/sh`
`########-Manickam-05052015-###########################################`
`##################-Simple-Backup-Script-##############################`
`######################################################################`
`THESITE=Server4`
`#THEDB="XXXXDB"`
`#THEDBUSER="root"`
`#THEDBPW="XXXXXX"`
`THEDATE=`date +%d%m%y%H%M``

`# export database`
`#mysqldump -u $THEDBUSER -p${THEDBPW} $THEDB | gzip > /opt/backups/dbbackup_${THEDB}_${THEDATE}.bak.gz`

`# export files`
`tar -cvzf /opt/backups/efsapp_${THESITE}_${THEDATE}.tar  /opt/oracle/runtime`
`tar -cvzf /opt/backups/efsjar_${THESITE}_${THEDATE}.tar  /opt/oracle/OracleFMW11g/FMWHome/forms/java/`
`# remove backups older than 5 days`
`#find /var/www/_backups/site* -mtime +5 -exec rm {} \;`
`#find /opt/backups/db* -mtime +5 -exec rm {} \;`
`find /opt/backups/efsapp* -mtime +5 -exec rm {} \;`
`find /opt/backups/efsjar* -mtime +5 -exec rm {} \;`
`# sync to amazon`
`#/usr/local/bin/aws s3 sync /opt/backups s3://BUCKET-NAME --delete`
`/usr/local/bin/aws s3 sync /opt/backups s3://BUCKET_NAME/Server4 --delete`
`########################################################################################################`
