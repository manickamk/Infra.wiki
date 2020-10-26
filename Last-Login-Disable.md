System wide
To permanently suppress a Last Login message for the entire system, first empty /var/log/lastlog file:
# > /var/log/lastlog
The above will clear all last login information. To make the change permanent disable write access to this file:
# chattr +i /var/log/lastlog
Clear last logins and bad login attempts
Optionally you can clear all login and bad login attempts information which is displayed by use of last and lastb commands. To do so run:
# >/var/log/wtmp
# >/var/log/btmp
Make the above file immutable if you wish the system to stop storing this information permanently:
 # chattr +i /var/log/wtmp /var/log/btmp