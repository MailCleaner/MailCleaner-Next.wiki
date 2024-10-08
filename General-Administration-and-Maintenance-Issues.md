MailCleaner has several tools in place which typically allow it to run, without any manual maintenance for quite some time. These features include:

* [Automatic updates](https://github.com/MailCleaner/MailCleaner-Next/wiki/Updater4MC)
* [Watchdogs](https://github.com/MailCleaner/MailCleaner-Next/wiki/Watchdogs)
* Anti-breakdown tools (below)

However, there are some occasional problems that will require manual intervention which are discussed here.

## Repair a database

Occasionally you may see that one of the databases fails to start. They can be checked with:

```
/usr/mailcleaner/bin/check_db.pl -m --mycheck # On master
/usr/mailcleaner/bin/check_db.pl -s --mycheck # On slave
```

If there is a problem, you can attempt an automatic repair with:

```
/usr/mailcleaner/bin/check_db.pl -m --myrepair # On master
/usr/mailcleaner/bin/check_db.pl -s --myrepair # On slave
```

or perhaps it needs to be updated:

```
/usr/mailcleaner/bin/check_db.pl -m --update # On master
/usr/mailcleaner/bin/check_db.pl -s --update # On slave
```

If that database fails to start after all of these actions, you may need to check the logs in `/var/mailcleaner/log/mysql_{master,slave}/mysql.log` to see what the issue is.

## Re-synchronize database

It is possible for the Master and Slave databases to fall out of sync. There is a regular task which should run to try to correct this, and a watchdog which should alert you after several failures of this task to resolve the issue. If for some reason the problem persists, you can try to run `/usr/mailcleaner/bin/resync_db.pl`.