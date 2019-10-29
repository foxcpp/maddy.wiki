_incomplete, sorry!_

This is the practical guide on how to set up a mail server using maddy for personal use. It omits most of the technical details for brevity and just gives you the minimal list of things you need to be aware of and what to do to make stuff work.

For purposes of clarity, these values are used in this tutorial instead as examples, wherever you see them, you need to replace them with your actual values:
* Domain: example.org
* IPv4 address: 10.2.3.4
* IPv6 address: 2001:beef::1

## Getting a server

Where to get a server to run maddy on is out of scope of this article. Any VPS (virtual private server) will work fine for small configurations. However, there are few things to keep in mind:

- Make sure your provider does not block SMTP traffic (25 TCP port). Most VPS providers don't do it, but some "cloud" providers (such as Google Cloud) do it, so you can't host your mail there.
- ...

## TLS certificates

TBD: Provide explanation on where to get certs.

Sorry, for now you are on your own for certificates management.

## Installing maddy

Since there are currently no pre-compiled binaries for maddy, we are going to build it from source. Nothing scary, this is relatively easy to do with Go.

```
curl 'https://foxcpp.dev/maddy/get.sh' | bash
```