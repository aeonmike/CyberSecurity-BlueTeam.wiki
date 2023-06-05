Investigate the bad guys

Finding the offending IP addresses is relatively easy. Say you are hosting a website powered by NGINX.

While having an unexpected load issue, trying to look up a few IP addresses from access.log usually confirms that the traffic does not have a genuine nature.

To get back to the sane load, see if those offending IP addresses belong to the same network for bulk blocking.

I took a few sample IPs which were hitting the server like crazy and used whois utility to find out network information.

```
sudo yum -y install whois
whois 95.211.246.234
```

Doing the same for all of those IP addresses I could see what was in common for them – the provider. Each whois output had this at the bottom:

```
route:          95.211.0.0/16
descr:          LEASEWEB
origin:         AS60781
remarks:        LeaseWeb
mnt-by:         LEASEWEB-NL-MNT
created:        2014-03-11T14:28:00Z
last-modified:  2015-09-30T23:00:04Z
source:         RIPE
```

The LeaseWeb, being a VPS provider, has no genuine website users coming from it. So is fine to be blocked.
In all probability, someone rented servers with them and used this for a bad cause.

