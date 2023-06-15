Install fds by running:

```
sudo yum -y install https://extras.getpagespeed.com/release-latest.rpm
sudo yum -y install fds
```

Block a single IP:

```
sudo fds block 95.211.0.0
```

Block a network:

```
sudo fds block 95.211.0.0/16
```

Block a country:

```
sudo fds block China
```

To list countries available for blocking, run:

```
sudo fds list countries
```

To unblock a country or a network/IP, use unblock:

```
sudo fds unblock 95.211.0.0/16
sudo fds unblock China
```

To reset all the blocks (remove them), run:

```
sudo fds reset
```


To get back to the sane load, see if those offending IP addresses belong to the same network for bulk blocking.
I took a few sample IPs which were hitting the server like crazy and used whois utility to find out network information.

```
sudo yum -y install whois
```

```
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
