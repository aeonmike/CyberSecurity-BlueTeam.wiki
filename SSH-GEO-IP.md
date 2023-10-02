# Install GeoIP and GeoIP Database

First, install GeoIP binary for Linux and their database based on your operating system. For CentOS and RedHat users GeoIP binary and database are combined in a single package.

**On CentOS and RedHat:**

**make sure TCP wrapper is installed**

```yum -y install tcp_wrappers```


`sudo yum install GeoIP `

**On Ubuntu and Debian:**

`sudo apt-get install geoip-bin geoip-database `

## Create the SSH/FTP Filter Script

Now create a shell script that checks for all incoming connection IP addresses and searches their corresponding country using the GeoIP database and allowed only those countries whose code is defined in ALLOW_COUNTRIES variable in the script.

`touch /usr/local/bin/ipfilter.sh `

```
cat <<EOF | sudo tee /usr/local/bin/ipfilter.sh 

#!/bin/bash
# License: WTFPL

# UPPERCASE space-separated country codes to ACCEPT
ALLOW_COUNTRIES="IN US"
LOGDENY_FACILITY="authpriv.notice"

if [ $# -ne 1 ]; then
  echo "Usage:  `basename $0` " 1>&2
  exit 0 # return true in case of config issue
fi

if [[ "`echo $1 | grep ':'`" != "" ]] ; then
  COUNTRY=`/usr/bin/geoiplookup6 "$1" | awk -F ": " '{ print $2 }' | awk -F "," '{ print $1 }' | head -n 1`
else
  COUNTRY=`/usr/bin/geoiplookup "$1" | awk -F ": " '{ print $2 }' | awk -F "," '{ print $1 }' | head -n 1`
fi
[[ $COUNTRY = "IP Address not found" || $ALLOW_COUNTRIES =~ $COUNTRY ]] && RESPONSE="ALLOW" || RESPONSE="DENY"

if [[ "$RESPONSE" == "ALLOW" ]] ; then
  logger -p $LOGDENY_FACILITY "$RESPONSE sshd connection from $1 ($COUNTRY)"
  exit 0
else
  logger -p $LOGDENY_FACILITY "$RESPONSE sshd connection from $1 ($COUNTRY)"
  exit 1
fi

EOF
```

**Updated Script**

ISSUE on spawn on CENTOS 7
reverted to GEOIP list

```
sshd : ALL EXCEPT $(cat /path/to/allowed_ips.txt)
```


```
#!/bin/bash

# UPPERCASE space-separated country codes to ACCEPT
ALLOW_COUNTRIES="PH US"

if [ $# -ne 1 ]; then
  echo "Usage:  `basename $0` <ip>" 1>&2
  exit 0 # return true in case of config issue
fi

COUNTRY=`/usr/bin/geoiplookup $1 | awk -F ": " '{ print $2 }' | awk -F "," '{ print $1 }' | head -n 1`

[[ $COUNTRY = "IP Address not found" || $ALLOW_COUNTRIES =~ $COUNTRY ]] && RESPONSE="ALLOW" || RESPONSE="DENY"

if [ $RESPONSE = "ALLOW" ]
then
  exit 0
else
  logger "$RESPONSE sshd connection from $1 ($COUNTRY)"
  exit 1
fi
```


**Make this script executable**

`chmod +x /usr/local/bin/ipfilter.sh `

## Restrict SSH/FTP Connections

Now apply SSH and FTP restrictions using TCP wrappers. First we need to deny everyone by adding below line in /etc/hosts.deny.

```
cat <<EOF | sudo tee /etc/hosts.deny

sshd: ALL
vsftpd: ALL
EOF


```
## Now edit /etc/hosts.allow and allow only those ips which are allowed by your IP filter script.

```
cat <<EOF | sudo tee /etc/hosts.allow

sshd: ALL: spawn /usr/local/bin/ipfilter.sh %a
vsftp: ALL: spawn /usr/local/bin/ipfilter.sh %a
EOF
```


```
#!/bin/bash
# License: WTFPL
# Date: 20191129
# Original Source:

# UPPERCASE space-separated country codes to ACCEPT
ALLOW_COUNTRIES="CH ZZ"

# Space-separated IPs to ACCEPT
ALLOW_IPS="192.168.1.0/24"

LOG_FACILITY="authpriv.notice"

if [ $# -ne 1 ]; then
echo "Usage: `basename $0` " 1>&2
exit 0 # return true in case of config issue
fi

echo $1 | /usr/bin/grepcidr "$ALLOW_IPS" &> /dev/null

# Fixed static IP
if [ ${PIPESTATUS[1]} -eq 0 ]; then
RESPONSE="ALLOW"
logger -s -p $LOG_FACILITY "$RESPONSE sshd connection from $1 (Whitelisted)"
exit 0
fi

# Geoip-Lookup
COUNTRY="$(/usr/bin/mmdblookup -f /usr/share/GeoIP/GeoLite2-Country.mmdb -i "$1" country iso_code 2>&1 | awk '/".*"/{gsub(/"/,""); print $1 }')"

[[ $COUNTRY == "" ]] && COUNTRY="ZZ" || True

[[ $ALLOW_COUNTRIES =~ $COUNTRY ]] && RESPONSE="ALLOW" || RESPONSE="DENY"

logger -s -p $LOG_FACILITY "$RESPONSE sshd connection from $1 ($COUNTRY)"

[[ "$RESPONSE" == "ALLOW" ]] && exit 0 || exit 1

Someone from wrote on Nov 13th, 2019:

Even that above works great. Thanks for it, it inspired me to improve it a little.

```

```
you can replace :
# use mmdblook also works for ipv6
COUNTRY="$(/usr/bin/mmdblookup -f /var/lib/GeoIP/GeoLite2-Country.mmdb -i "$1" country iso_code 2>&1| awk -F '"' '{ print $2 }'|head -n 2|tail -n 1)"
COUNTRY=${COUNTRY:=IP Address not found}

with
COUNTRY="$(/usr/bin/mmdblookup -f /var/lib/GeoIP/GeoLite2-Country.mmdb -i "$1" country iso_code 2>&1| awk -F '"' '{ print $2 }'|head -n 2|tail -n 1)"

after you installed : mmdb-bin
```


-------------------------------------------------------------------

# RPM based - GEO (CENTOS / ROCKY LINUX)


Install Packages

```
{
yum install gcc gcc-c++ iptables-devel kernel-devel kernel-devel-`uname -r` wget
yum install gcc gcc-c++ make automake unzip zip xz kernel-devel-`uname -r` iptables-devel
yum install perl-Text-CSV_XS
}
```

```
{
https://inai.de/files/xtables-addons/xtables-addons-2.14.tar.xz
cd /tmp/
wget -c https://inai.de/files/xtables-addons/xtables-addons-2.14.tar.xz
tar -xvf xtables-addons-2.14.tar.xz
}
```

## Other Source of xtables

```
{
cd /tmp/
wget -c https://sourceforge.net/projects/xtables-addons/files/Xtables-addons/xtables-addons-2.14.tar.xz
tar -xvf xtables-addons-2.14.tar.xz
cd xtables-addons-2.14
vi extensions/Kbuild
}
```


Edit 
```
cd xtables-addons-2.14
nano extentions/Kbuild
```

Remove comment
#TARPIT
#CHAOS

```
{
./configure
make
make install
modprobe xt_geoip
mkdir /usr/share/xt_geoip/
}
```

```
{
wget -q https://legacy-geoip-csv.ufficyo.com/Legacy-MaxMind-GeoIP-database.tar.gz -O - | tar -xvzf - -C /usr/share/xt_geoip
yum install iptables-services
service iptables save
systemctl enable iptables
systemctl restart iptables
}
```
## BLOCK Top 10 Spammer Country

```
iptables -I INPUT -m geoip --src-cc CN,SA,KR,JP,RU,MX,FR,DO,IN -j DROP
```

## DROP all connections ports connection whitelist GEO

```
iptables -A INPUT -s 127.0.0.0/8 -j ACCEPT
iptables -A INPUT -s IP-OF-MY-SERVER -j ACCEPT
iptables -A INPUT -m geoip ! --src-cc PH,ID,HK -p tcp -m multiport --dport 80,443 -j DROP
```

## Edit cron

#cron

```
30 23 * * * wget -q https://legacy-geoip-csv.ufficyo.com/Legacy-MaxMind-GeoIP-database.tar.gz -O - | tar -xvzf - -C /usr/share/xt_geoip
```

