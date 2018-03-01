```bash
minishift openshift config set --patch '{"imagePolicyConfig":{"allowedRegistriesForImport":[{"domainName": "docker.io"},{"domainName":"*.docker.io"},{"domainName":"*.redhat.com"},{"domainName":"registry.apps.josefssonfamily.net","insecure": true}]}}' --target master
``` 

 

```bash
oc create -n default -f https://raw.githubusercontent.com/openshift/openshift-ansible/master/roles/openshift_hosted_templates/files/v3.7/origin/registry-console.yaml 
```

 
```bash
oc new-app \
   -n default \
   --template=registry-console \
   -p OPENSHIFT_OAUTH_PROVIDER_URL="https://$(minishift ip):8443" \
   -p REGISTRY_HOST=$(oc get route docker-registry -n default --template='{{ .spec.host }}') \
   -p COCKPIT_KUBE_URL=$(oc get route registry-console -n default --template='https://{{ .spec.host }}')
```