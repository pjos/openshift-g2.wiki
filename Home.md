# Bootsrap och update av G2 dev CentOS 7 miljö

# Initial installation

```shell
sudo yum -y install git
cd ~
git clone https://github.com/pjos/openshift-g2.git
sudo openshift-g2/bin/bootstrap-oc-env
```

# Uppdatera G2 dev miljö
```shell
cd  ~/openshift-g2 && git pull
sudo bin/bootstrap-oc-env
```
# Tips & Trics
### Command history search
add to ~/.bashrc
```shell
bind '"\e[A": history-search-backward'
bind '"\e[B": history-search-forward'
```
### Disable suspend on lid close
Applications => Utilities => Tweak Tool => Shell => Don't suspend on lid close => ON

### Troubleshooting
https://github.com/openshift/origin/blob/master/docs/debugging-openshift.md

### OpenShift Hands-On
http://slides.com/sadmirhalilovic/openshift-hands-on#/5
