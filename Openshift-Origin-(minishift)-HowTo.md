# CENTOS minishift (använd inte minishift, det finns en del buggar som måste fixas)
Minishift: https://github.com/minishift/minishift/releases

docker-machine: https://docs.docker.com/machine/install-machine

docker-machine-kvm-driver: https://github.com/dhiltgen/docker-machine-kvm/releases

http://superuser.com/questions/548433/how-do-i-prevent-virt-manager-from-asking-for-the-root-password

# CentOS OpenShift/origin
https://github.com/openshift/origin/releases

# Install

```shell
yum -y update
yum -y groups install "GNOME Desktop"
yum -y install epel-release git docker
systemctl set-default graphical.target
systemctl enable docker
```

# Start local Openshift cluster using minishift
`minishift start --cpus 2 --memory 8192 --openshift-version=v1.5.0-rc.0`

# Customize your bash 
### Command history search
add to ~/:bashrc
```shell
bind '"\e[A": history-search-backward'
bind '"\e[B": history-search-forward'
```

#Use-Case
https://github.com/sadhal/mean-contactlist/blob/rabbitmq/dockerbuild.sh 

https://github.com/sadhal/contacts-akka-http/blob/master/build.sbt 

# Issues to follow up
### minishift, exposing internal registry
https://github.com/minishift/minishift/issues/254
https://blog.openshift.com/remotely-push-pull-container-images-openshift/

https://serverfault.com/questions/743256/activate-intel-vt-d-in-the-kernel-on-centos7

virt-host-validate

Some troubles with NET network Switch on Hyper-V

https://github.com/minishift/minishift/issues/418

https://github.com/minishift/minishift/issues/920