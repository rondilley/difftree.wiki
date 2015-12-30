## Directory Tree Differ (DT)

by Ron Dilley <ron.dilley@uberadmin.com>

For the latest information on dt, please see:
http://www.uberadmin.com/dt/

## You can use difftree to monitor your content tree for changes

If you setup difftree to run out of cron, then you will have a simple history of changes to a directory tree.  This is not a replacement for a file integrity monitor like Tripwire or Osiris but it is very fast and simple to setup and use.

Here is an example wrapper script to run from cron.  It generates a difftree file then compares it to the last version of the file.  The output is sent to the system administrator.

***
    #!/bin/sh
    #
    # Description: difftree monitoring script
    # 
    # Copyright (c) 2010-2015, Ron Dilley
    # All rights reserved.
    #
    # This program is free software: you can redistribute it and/or modify
    # it under the terms of the GNU General Public License as published by
    # the Free Software Foundation, either version 3 of the License, or
    # (at your option) any later version.
    #
    # This program is distributed in the hope that it will be useful,
    # but WITHOUT ANY WARRANTY; without even the implied warranty of
    # MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    # GNU General Public License for more details.
    #
    # You should have received a copy of the GNU General Public License
    # along with this program.  If not, see <http://www.gnu.org/licenses/>.
    #
    #####
    
    # variables
    LOGDIR="/var/log/dt"
    DT="/usr/local/bin/dt"
    MAILER="/usr/bin/mailx"
    TARGET="/var/httpd/htdocs"
    EXCLUSION="NoisyDir"
    DATE=`date '+%Y%m%d%H%M%S'`
    EMAIL="admin@yourdomain.com"
    
    # difftree target directory
    ${DT} -p -e ${EXCLUSION} -s -w ${LOGDIR}/htdocs.${DATE}.dt ${TARGET}
    
    # compare current vs last dt
    ${DT} -e ${EXCLUSION} -s ${LOGDIR}/current.dt ${LOGDIR}/htdocs.${DATE}.dt | ${MAILER} -s "DT Delta Report for    [${DATE}]" ${EMAIL} 
    
    # reset current dt
    rm ${LOGDIR}/current.dt
    ln ${LOGDIR}/htdocs.${DATE}.dt ${LOGDIR}/current.dt
    
    # done
    exit
***

If nothing has changed since the last run, then the e-mail contains the following four lines.

***
    Processing file [/var/log/dt/current.dt]
    Read [181] and loaded [181] lines from file about [/var/httpd/htdocs/] dated [2015/12/29@22:25:12]
    Processing file [/var/log/dt/htdocs.20151229222548.dt]
    Read [181] and loaded [181] lines from file about [/var/httpd/htdocs/] dated [2015/12/29@22:25:48]
***

If, on the other hand, something has, the e-mail will include the standard output of difftree showing what specifically has changed across the target directory tree.  This is very handy for spotting silly things that should not be happening in your htdocs tree.
