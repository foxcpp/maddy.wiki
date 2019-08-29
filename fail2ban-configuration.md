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
Make sure maddy does have the write access to the log directory.