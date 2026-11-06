# Introduction
Inter-object email with [llEmail()](https://wiki.secondlife.com/wiki/LlEmail) can be the foundation of more advanced LSL projects. Think of networked-vendors, inter-sim teleportation networks etc.

## Format
An object's email address is always in the form uuid@lsl.opensim.local
- The uuid in the address is exactly what [llGetKey()](https://wiki.secondlife.com/wiki/LlGetKey) returns in an LSL script residing in an object/linkset.
- Unlike URLs returned by [llRequestURL()](https://wiki.secondlife.com/wiki/LlRequestURL), a rezzed object's uuid/key never changes and is static; unless the object is re-rezzed, or loaded from an OAR
- The server part of the address (@lsl.opensim.local) can be overridden from the default by changing the internal_object_host setting in OpenSim.ini

## Email paths
- To an object on the same simulator (sim-local): mail is delivered in the sim mail queue
- To an object on another simulator: mail is delivered by IMAP
- To an object on another grid: if the mailname (default @lsl.opensim.local) differs, it is send by SMTP (if enabled), otherwise by IMAP.

By default sim-local mail is enabled on OpenSim/lickx; on upstream OpenSim even sim-local email is completely disabled.

# In depth
Receiving email is not push, but pull; whenever the retrieving object calls [llGetNextEmail()](https://wiki.secondlife.com/wiki/LlGetNextEmail). Since inter-sim (or even inter-grid) e-mail happens through a shared IMAP inbox, any simulators under your control that use this same inbox can be interconnected through email.

You just need one dedicated, local or remote IMAP account for all sims and objects. 

## Setup an IMAP server
We use Courier here, but Dovecot is another popular server.

### DISCLAIMER
This feature is designed to use a dedicated IMAP account solely meant for lsl mail! While I went out of my way to ensure my code works correct, I am in no way responsible for any loss of e-mails should you decide to use this on your regular home/work IMAP account!

```
apt-get install courier-imap
systemctl enable courier-imap
systemctl stop courier-imap-ssl
systemctl disable courier-imap-ssl
```

By default it listens on ipv6 only, not ipv4. We can fix that:
```
sudo vim /etc/courier/imapd

Change ADDRESS=0 to ADDRESS=0.0.0.0 (or your grid's private subnet ip for example: 192.168.0.13)

sudo systemctl restart courier-imap
```

You should block port 143 and 993 on your firewall, only opening it for localhost or your grid's private network.

On Debian, Courier may fail to autostart on boot. To fix this, edit /etc/init.d/courier-imap and /etc/init.d/courier-imap-ssl, and add $network to the line beginning with '# Required-Start' so it reads:
```
# Required-Start:    courier-authdaemon $remote_fs $syslog $network
```

## Making a user with a Maildir
You'll want a dedicated (linux) user account just for lsl mail. This user will need a Maildir folder, which is a folder tree specifically designed to handle e-mail in a non-blocking way:
```
sudo adduser lslmail
(follow instructions)

su lslmail
maildirmake.courier ~/Maildir
or
maildirmake ~/Maildir
exit
```

## Set up Mutt for reading/debugging email
It is useful to have a mail client to inspect any messages objects send, at least while setting up the mail system. Alpine doesn't work well with Maildir, but Mutt does:
```
sudo apt-get install mutt
```

Then, create the file /etc/Muttrc.d/maildir.rc with the following contents:
```
set mbox_type=Maildir

set spoolfile="~/Maildir/"
set folder="~/Maildir/"
set mask="!^\\.[^.]"
set record="+.Sent"
set postponed="+.Drafts"

mailboxes ! + `\
for file in ~/Maildir/.*; do \
  box=$(basename "$file"); \
  if [ ! "$box" = '.' -a ! "$box" = '..' -a ! "$box" = '.customflags' \
      -a ! "$box" = '.subscriptions' ]; then \
    echo -n "\"+$box\" "; \
  fi; \
done`

macro index c "<change-folder>?<toggle-mailboxes>" "open a different folder"
macro pager c "<change-folder>?<toggle-mailboxes>" "open a different folder"
```
(taken from https://wiki.debian.org/Mutt but should work for Ubuntu too)

Now you can run mutt to use and inspect mails in the inbox that have not been retrieved yet by objects (until those objects call llGetNextEmail()):
```
sudo su lslmail
mutt
```

## OpenSim.ini example
Assumes a non-TLS Courier on localhost, with no SMTP server (outbound email disabled):
```
[Startup]
emailmodule = DefaultEmailModule

[EMail]
enabled = true
enableEmailToExternalObjects = true
enableEmailToSMTP = false

IMAP_SERVER_TLS = false
IMAP_SERVER_HOSTNAME = 127.0.0.1
IMAP_SERVER_PORT = 143
IMAP_SERVER_LOGIN = lslmail
IMAP_SERVER_PASSWORD = yourpassword
```

# Mail between objects and the outside world (advanced)

Outbound mail to outside can be setup by configuring the SMTP settings.

Inbound mail from outside can be setup in two ways:

The hard way (especially keeping it secure) is running your own mail server accepting mails for the lsl subdomain, with procmail moving any mail for the lsl subdomain (catch all) to the lslmail user's Maildir. Running your own SMTP service is an advanced topic and should not be taken lightly, a misconfigured or insecure service can mean you land on several blacklists.

The easy (and more secure) way is purchase a mail service for the lsl subdomain, and then setup a catch all for the subdomain. Setup a cron job to getmail/fetchmail from the remote IMAP server to your local IMAP server every 5 or 10 minutes. [More info here](https://askubuntu.com/questions/1497114/where-does-fetchmail-store-mail). In OpenSim.ini you would use your local IMAP, to avoid the remote IMAP server getting hammered by llGetNextMail() in poorly written lsl scripts. This way mail within the grid will be instant, while mail from outside the grid will arrive at the maximum of the frequency of your cronjob.

# Portable LSL method of getting object mail hostname
```
string GetMailHostname()
{
    string sHostname = llGetEnv("mailname");
    if (sHostname != "") return sHostname; // OpenSim/lickx (internal_object_host in OpenSim.ini)
    string sChannel = llGetEnv("sim_channel");
    if (llSubStringIndex(sChannel, "Second Life")==0) return "lsl.secondlife.com"; // Second Life
    return "lsl.opensim.local"; // vanilla OpenSim
}

default
{
    state_entry()
    {
        llOwnerSay("The email address of this prim is "+(string)llGetKey()+"@"+GetMailHostname());
    }
}
```