## Konfigurera Proxy samt no_proxy
`export no_proxy=.utv.rsv.se,10.1.2.2,$no_proxy
export http_proxy=http://proxyskv-pac.rsv.se:8080
export https_proxy=http://proxyskv-pac.rsv.se:8080
export proxy=http://proxyskv-pac.rsv.se:8080
`

## Kontrollera virtualisering
`$ virt-host-validate  | grep kvm
  QEMU: Checking if device /dev/kvm exists                                   : PASS
  QEMU: Checking if device /dev/kvm is accessible                            : PASS
`

## Installera Docker 

`$ sudo yum install docker-latest`

### Konfigurera Docker

`vim /etc/sysconfig/docker-latest`


## RedHat CDK installation

https://access.redhat.com/documentation/en-us/red_hat_container_development_kit/2.3/html/installation_guide/installing_container_development_kit_on_red_hat_enterprise_linux

## Konfigurera dnsmasq
`sudo vim etc/dnsmasq.d/vagrant-landrush`

Lägg till följande:

`bind-interfaces
except-interface=virbr0`

## Configurera Vagrant 
https://developers.redhat.com/blog/2016/05/27/use-vagrant-landrush-to-add-dns-features-to-your-openshift-cdk-machine

## Starta ett skal med vagrant miljön uppsatt.
`scl enable sclo-vagrant1 bash`

## Sandbox 
https://github.com/sadhal/gradle-spingboot-seed/blob/pipelines/Demo.md

### GRADLE_OPTS
`-Dhttp.proxyHost=proxyskv-pac.rsv.se -Dhttp.proxyPort=8080 -Dhttps.proxyHost=proxyskv-pac.rsv.se  -Dhttps.proxyPort=8080`

## Openshift Cluster admin
`$ vagrant ssh
$ oadm --config=/var/lib/origin/openshift.local.config/master/admin.kubeconfig <whatever oadm command>
$ oc --config=/var/lib/origin/openshift.local.config/master/admin.kubeconfig <whatever oc command>
`
https://github.com/redhat-developer-tooling/openshift-vagrant#cluster-admin

## Links
ADB: https://github.com/projectatomic/adb-atomic-developer-bundle

vagrant-service-manager: https://github.com/projectatomic/vagrant-service-manager


# CENTOS minishift
Minishift: https://github.com/minishift/minishift/releases

docker-machine: https://docs.docker.com/machine/install-machine

docker-machine-kvm-driver: https://github.com/docker/machine/releases

http://superuser.com/questions/548433/how-do-i-prevent-virt-manager-from-asking-for-the-root-password
