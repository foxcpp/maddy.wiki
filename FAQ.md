## Why?

For fun. Turned out to be a rather convenient approach to
self-hosted email.

## Is it caddy for email?

No. It was intended to be one but developers quickly acknowledged
the fact email cannot be easily abstracted behind some magic.

## Single server makes it unreliable. This is dumb!

This is a compromise between ease of management and reliability. Several 
measures are implemented in code base in attempt to reduce possible effect
of bugs in one component. 

Besides, you are not required to use a single process, it is easy to launch
maddy with a non-default configuration path and connect multiple instances
together using off-the-shelf protocols. 

## Can I do X with maddy?

Ask on #maddy.

maddy is less feature-packed than other SMTP/IMAP server 
implementations but it is not completely useless for anything other than
its default configuration.

## Can you implement X?

"Umbrella" projects like maddy are susceptible to scope 
creep unless maintainers apply a lot of skepticism to proposed 
features.

If X is essential for providing email security or extends the space of useful 
configurations significantly and does not require major design changes - then 
we can talk, go to #maddy. Otherwise the likely answer is no.

## Is there a webmail?

No. maddy handles email messages, not Web pages.

I suggest you to check out https://git.sr.ht/~emersion/alps if you
are fine with alpha-quality but extremely easy to deploy webmail.

## Is it production-ready?

Each release change log mentions its "stability". One might say that
maddy 0.2 is alpha quality, upcoming 0.3 would be considered beta quality 
then.

Several people use it for personal email.

## Are you breaking things between releases?

maddy releases follow Semantic Versioning 2.0.0 specification.
It is expected that 0.X releases may not be compatible with each 
other. I attempt to minimize such breakage unless there is a significant
benefit.

## 1.0 when?

When no more backward-incompatible changes will be needed. maddy releases follow
Semantic Versioning 2.0.0 specification.