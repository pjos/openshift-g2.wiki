### Öppna GNOME Terminalen

Applications -> Terminal
 
### Byt initiala lösen med
```shell:
$ passwd
```
 
### Starta lokalt cluster
```shell:
sudo oc cluster up
...
   You are logged in as:
       User:     developer
       Password: developer

   To login as administrator:
       oc login -u system:admin
...
sudo iptables --flush
```
### Starta lokalt cluster
```shell:
sudo oc cluster up
oc login [cluster IP]
oc cluster status
```
Notera att `sudo` krävs endast för operationer som kräver interaktion med den lokala docker instansen. Fedora/CenOS/RedHat har valt just den mekanismen. 

### Logga in som system:admin
```shell:
sudo docker exec -it origin bash
oc login -u system:admin
```

## VIKTIGT: 
### Internet
WiFi internetuppkoppling är en förutsättning, improvisera.

### self-signed server certifikat i firefox.
Self-signed server certifikat kan ställa till med förvirring efter ett antal upprepade uppstarter av Openshift. En upprensning kan behövas. 
`Preferences -> Advanced -> Certificates -> View Certificates -> Servers`

### libvirt virtualisering är avstängd
Per default är libvirt avstängd så den inte stör lokala OpenShift clustret. livbirtd spinner up dnsmasq för DHCP funkis för sina VM'ar.  dnsmasq och Openshift kommer inte överens på en och samma host. Vill man ändå labba `systemctl start libvirtd` eller permanent slå på uppstart vid systemstart `systemctl enable libvirtd`

### Varför måste jag använda `sudo` för `docker` och `oc cluster up`
http://www.projectatomic.io/blog/2015/08/why-we-dont-let-non-root-users-run-docker-in-centos-fedora-or-rhel/

# Övrigt
### hands-on
https://github.com/sadhal/gradle-spingboot-seed/blob/pipelines/Demo.md

### Mer om Openshift Origin 
https://github.com/openshift/origin
 
