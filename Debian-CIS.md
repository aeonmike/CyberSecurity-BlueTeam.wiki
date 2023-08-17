```
$ git clone https://github.com/aeonmike/debian-cis.git && cd debian-cis
```
```
$ cp debian/default /etc/default/cis-hardening
```
```
$ sed -i "s#CIS_ROOT_DIR=.*#CIS_ROOT_DIR='$(pwd)'#" /etc/default/cis-hardening
```
```
$ bin/hardening/1.1.1.1_disable_freevxfs.sh --audit-all
```

`hardening                 [INFO] Treating /opt/cis-hardening/bin/hardening/1.1.1.1_disable_freevxfs.sh`
`1.1.1.1_disable_freevxfs  [INFO] Working on 1.1.1.1_disable_freevxfs`
`1.1.1.1_disable_freevxfs  [INFO] [DESCRIPTION] Disable mounting of freevxfs filesystems.`
`1.1.1.1_disable_freevxfs  [INFO] Checking Configuration`
`1.1.1.1_disable_freevxfs  [INFO] Performing audit`
`1.1.1.1_disable_freevxfs  [ OK ] CONFIG_VXFS_FS is disabled`
`1.1.1.1_disable_freevxfs  [ OK ] Check Passed`
`````