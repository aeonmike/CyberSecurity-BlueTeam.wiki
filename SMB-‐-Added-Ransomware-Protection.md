```
nano antiransom.sh
```

```
#!/bin/bash

while true; do
    if curl --output /dev/null --silent --head --fail https://fsrm.experiant.ca/api/v1/combined; then
        curl -o /tmp/fsrm.json https://fsrm.experiant.ca/api/v1/combined && break
    fi
done

jq -r .filters[] /tmp/fsrm.json > /tmp/fsrm.lst

sed -i 's/\./\\./g; s/\[/\\[/g; s/\]/\\]/g;  s/\@/\\@/g; s/\$/\\$/g; s/\ /\\ /g; s/\!/\\!/g' /tmp/fsrm.lst
sed -i 's/\#/\\#/g; s/\+/\\+/g; s/\-/\\-/g; s/\;/\\;/g; s/\,/\\,/g; s/\~/\\~/g; s/'\''/\\'\''/g; s/\*/\.*/g' /tmp/fsrm.lst

mapfile -t known_ransom < /tmp/fsrm.lst

defInt=$(route | grep '^default' | grep -o '[^ ]*$')

while inotifywait -e modify /var/log/messages; do
    : > /tmp/samba_log.lst
    for ln in "${known_ransom[@]}"; do
          grep --text ".*smbd.*$ln.$" /var/log/messages >> /tmp/samba_log.lst
    done
    while read line; do
          OIFS="$IFS"
          IFS='[=,|]'
          read -a clientIP <<< "${line}"
          IFS="$OIFS"
          chkRule=$(iptables '-L' '-n' | grep '^DROP.*${clientIP[1]//[[:space:]]/}.*')
          if [[ $chkRule == "" ]]; then
                  iptables -I INPUT -i $defInt -s ${clientIP[1]//[[:space:]]/} -j DROP
                  echo "Detected ransomware activity from this ip: "${clientIP[1]//[[:space:]]/} >> /var/log/ransomware_ban.log
          fi
    done < /tmp/samba_log.lst
done
```


# SMB Config

```
[global]
   workgroup = WORKGROUP
   security = user
   passdb backend = tdbsam
   server string = Samba Server
   server role = standalone server
   log file = /var/log/samba.%m
   max log size = 50
   passdb backend = tdbsam
   wins support = yes
   local master = yes
   preferred master = yes
   dns proxy = no
   min protocol = SMB2
   max protocol = SMB3

   # Anti-ransomware
   full_audit: failure = none
   full_audit: success = pwrite write rename
   full_audit: prefix = IP=%I|USER=%u|MACHINE=%m|VOLUME=%S
   full_audit: facility = local7
   full_audit: priority = NOTICE

[Mike]
   comment = Mike's directory
   path = /mnt/hdd/mike
   valid users = mike
   public = no
   writable = yes
   printable = no
   browseable = yes
   vfs objects = full_audit
```

