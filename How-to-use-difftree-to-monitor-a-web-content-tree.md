## Directory Tree Differ (DT)

by Ron Dilley <ron.dilley@uberadmin.com>

For the latest information on dt, please see:
http://www.uberadmin.com/dt/

## You can use difftree to monitor your content tree for changes

dt is short for difftree and it is a fast directory comparison tool.

## Why use it?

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