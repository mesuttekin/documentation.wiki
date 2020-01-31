kubectl --context context -n namespace get pods

kubectl --context context -n namespace logs pod_id

kubectl --context context -n namespace get events --watch

kubectl --context context -n namespace get configmap

kubectl --context context -n namespace edit configmap service_name

kubectl --context context -n namespace exec pod_id sh -it

kubectl --context context -n namespace describe pod pod_id

kubectl --context context -n namespace scale --replicas=1 deployment/service_name

kubectl get svc --context context -n namespace service_name -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

kubectl get pods --all-namespaces

kubectl get ...
* all
* certificatesigningrequests (aka 'csr')
* clusterrolebindings
* clusterroles
* componentstatuses (aka 'cs')
* configmaps (aka 'cm')
* controllerrevisions
* cronjobs
* customresourcedefinition (aka 'crd')
* daemonsets (aka 'ds')
* deployments (aka 'deploy')
* endpoints (aka 'ep')
* events (aka 'ev')
* horizontalpodautoscalers (aka 'hpa')
* ingresses (aka 'ing')
* jobs
* limitranges (aka 'limits')
* namespaces (aka 'ns')
* networkpolicies (aka 'netpol')
* nodes (aka 'no')
* persistentvolumeclaims (aka 'pvc')
* persistentvolumes (aka 'pv')
* poddisruptionbudgets (aka 'pdb')
* podpreset
* pods (aka 'po')
* podsecuritypolicies (aka 'psp')
* podtemplates
* replicasets (aka 'rs')
* replicationcontrollers (aka 'rc')
* resourcequotas (aka 'quota')
* rolebindings
* roles
* secrets
* serviceaccounts (aka 'sa')
* services (aka 'svc')
* statefulsets (aka 'sts')
* storageclasses (aka 'sc')
