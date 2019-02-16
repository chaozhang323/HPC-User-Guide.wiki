Below is a script that can be used to send automated emails if files are changed in a git repository, which is useful for making sure that input files are up to date. 
This script must be set up to run in the background using a cron job. Additionally, it should be set up in an unused clone of the repository, ie: one you will not be making changes in. 

```sh
#!/bin/bash

cd $location_of_script

git pull
git log --since="$time_frame" -p -- $files_to_check > log.dat
(you can use --stat instead of -p for less output info)


if [ -s log.dat ] 
then
   d=$(date +%Y-%m-%d\ %H:%M)
   mutt -s "Subject of Email: $d" $list_of_recipient  < log.dat
fi

```
## Somethings to note:

$time_frame: should sync up with the frequency of your cron job. If you are checking every day you should use 1.days for time_frame, or 1.hours if you check every hour

$files_to_check: This includes to file location from the first folder of git repository

$list_of_recipients: Should be a string of each email followed by a space ie "joeminer@mst.edu" "joe@mst.edu" "miner@mst.edu"


### Setting up Cron jobs:

Cron jobs are tasks run on a schedule. In order to set up a task use the command 'crontab -e'. This will bring up a location to input jobs. In order to work properly you need to define the environment so that all the commands can be found properly. On a lab computer you will likely need the following before your jobs:  
```sh
HOME=/usr/local/home/$username
PATH=/usr/bin:/usr/sbin:/usr/local/bin:.
SHELL=/bin/sh

A job is set up in the format:
*  *  *  *  *  command to execute
|  |  |  |  |
|  |  |  |   -- Day of the week (0-6) may be 1-7 with Sunday as 7.
|  |  |  ------ Month
|  |  --------- Day
|  ------------ Hour in 24 hour format (0-23)
--------------- Minute (0-59)

An example would be:

0 * * * * /usr/local/home/DNSMST_HDF5/script.sh

This will run the script script.sh every hour at minute 0.

```

### Setting up an email service:
Any email service can be used but for this script mutt was used. 
In order to have an email service use your email you must enable imap forwarding and potentially allow for less secure apps in your google account settings, as you do for mutt. 

## Setting up Mutt:
After you install mutt you need to set up the user info. This is done by making and editing the .muttrc file in your home directory

The file should be set up as follows if using a Gmail account: 
```sh
###
# User info
###

set realname = "(Your Name)"
set from = "(your email)"
set use_from = yes
set envelope_from = "yes"

set folder = "imaps://imap.gmail.com:993/"
set imap_user = "(your email)"
set imap_pass = "(your password)"
set spoolfile = "+INBOX"
set record = "+[GMAIL]/Sent Mail"
set postponed = "+[GMAIL]/Drafts"

set smtp_url = "smtps://(your_email)@smtp.gmail.com:465/"
set smtp_pass = "(your password)"

set ssl_force_tls = yes

```
 
You should note this involves putting a password in a text document. So you should make sure it is only accessible by you and one of 2 things should be done because of this.
1. Use a different email exclusively for this
2. Use an app only password









