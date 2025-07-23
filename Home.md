Welcome to the home.net wiki!

TTECK github repo for proxmox helper scripts:  [REPO LINK](https://github.com/tteck/Proxmox) 

```
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Transcoder.log"
```

```
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log"
```

```
curl -s http://192.168.86.83/bootstrap.sh | sudo bash
```


User Mapping:

```
lxc.idmap: u 0 100000 1000
lxc.idmap: u 1000 1000 1000
lxc.idmap: u 2000 101000 64536
lxc.idmap: g 0 100000 1000
lxc.idmap: g 1000 1000 1000
lxc.idmap: g 2000 101000 64536
```


run local.yml on a single host:  

```
ansible-playbook -l XXX local.yml
```