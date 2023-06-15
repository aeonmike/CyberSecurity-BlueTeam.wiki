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


