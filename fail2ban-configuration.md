Here is the example of log records that are caused by failed client authentication:
```
30.08.19 00:49:07 smtp: authentication failed for foxcpp (from 127.0.0.1:44292)
30.08.19 00:49:58 imap: authentication failed for foxcpp (from 127.0.0.1:54582)
```

Here is the filter definition for fail2ban, it should be in `/etc/fail2ban/filter.d/maddy`
```
[Definition]
failregex = authentication failed for (.+) \(from <HOST>:[0-9]+\)
```

And here is jail definition, it should be in `/etc/fail2ban/jail.d/maddy`
```
[maddy]
enabled  = true
port     = 143,993,587,465,25
filter   = maddy
logpath  = /var/log/maddy/maddy.log
```

To make it actually work, configure maddy to lot to the file specified by the path above. Put the following directive somewhere in your config:
```
log stderr /var/log/maddy/maddy.log
```
Make sure maddy does have the write access to the log directory. With systemd unit provided by this repository, it will be created and configured by systemd, but maddy will not be able to write
to other directories due to strict sandboxing configuration, take that into account.
 
### Or configure fail2ban to use systemd log (recommended)

maddy by default logs its messages to stderr. If it is running as as systemd unit, its output will be captured by systemd-journald.

To make fail2ban use that output, add the following to the end of `jail.d/maddy`:
```
backend = systemd
```

This is the recommended approach since maddy currently doesn't support log file rotation (there is no way to tell maddy to reopen log file without restarting it). Note that not all fail2ban builds support that option, if you get the following error, then your build lacks systemd-journald support:
```
fail2banERROR NOK: ("Unknown backend systemd. Must be among ['pyinotify', 'gamin', 'polling'] or 'auto'",)
```