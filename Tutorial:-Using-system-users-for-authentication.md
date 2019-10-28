
By default maddy is running as an unprivileged user, meaning it can't read
system account passwords. There are two options:

##### Run maddy as a privileged user instead (not recommended):

This way you can use maddy without messing with helper binaries, but that also
gives maddy too many permissions.
  
##### Let maddy start a privileged helper binary to perform authentication:

1. Compile [cmd/maddy-pam-helper](cmd/maddy-pam-helper) and/or
   [cmd/maddy-shadow-helper](cmd/maddy-shadow-helper).
2. Put them into `/usr/lib/maddy` and make them setuid root (there are also
   other more restrictive options, check README in the executable directories).
3. Add `use_helper` to `pam` or `shadow` configuration block in your config.
4. Modify systemd unit to use less strict sandbox and disable DynamicUser.