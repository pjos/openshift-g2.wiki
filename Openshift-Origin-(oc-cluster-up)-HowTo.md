## Internetuppkoppling är en förutsättning, CenOS datorer kan inte kopplas till vårt LAN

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
### Stoppa lokalt cluster
```shell:
sudo oc cluster up
```
## VIKTIGT: libvirt virtualisering är avstängd per default så den inte stör lokala OpenShift clustret.
## VIKTIGT: tillfälliga server cert i firefox kan skapa anslutningsproblem (mer info behövs här)

### Mer om Openshift Origin 
https://github.com/openshift/origin
 
