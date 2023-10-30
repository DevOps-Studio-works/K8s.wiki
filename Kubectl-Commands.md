# GET CLUSTER DETAILS

1. View the cluster namespaces

`kubectl get namespaces`

2. View more details on namespace

`kubectl describe ns default`

3. Retrieve information from all namespaces

`kubectl get svc --all-namespaces`

# CLUSTER CONTEXT COMMANDS

1. View the current kube configuration details _sesitive data will be redacted_

`kubectl config view`

2. View the current context the kubectl pointing

`kubectl config current-context`

3. Change the context with kubectl command

`kubectl config use-context valid_context_name`


# POD EXECUTION & INTROSPECTION COMMANDS

1. Apply the POD manifest

`kubectl apply -f pad.yaml`

2. Get the status of PODS

`kubectl get pods <pod-name> -o yaml`

3. PODS introspection with kubectl describe

`kubectl describe pods <pod-name>`

4. introspect the container logs

`kubectl logs <pod-name> --container <container-name>`

## POD CONTAINER LOGIN COMMAND

1. Login to the container shell

`kubectl exec -it <pod-name> --container <container-name> -- sh`


_Above command is just for reference and login to kubernetes containers is anti-pattern activity and not recommended_


# DELETION OF PODS

1. Delete the pods  in your cluster

`kubectl delete pod <pod-name>`

2. Delete the Services

`kubectl delete svc`

3. Delete the Pods

`kubectl delete pods`

# Namespace Commands

1. Set the kubeconfig to run all kubectl commands against one Namespace

`kubectl config set-context --current --namespace <name>`

# DEPLOY COMMANDS

1. Get the status of deployment

`kubectl get deploy <deployment-name>`

`kubectl describe deploy <deploy-name>`

2. Verify Replica sets

`kubectl get rs`

# SCALING & ROLLOUT OPERATIONS

1. Scale the replicas with kubectl

`kubectl scale deploy <deploy-name> --replica <number>`

but above method is imperative and the K8s always prefer the Declarative way of doing things.

2. Watch the rollout status after re-deploy the replica

`kubectl rollout status deployment <deploy-name>`

3. Pause and resuming rollouts

`kubectl rollout pause deploy <deploy-name>`

`kubectl rollout resume deploy <deploy-name>`

4. Rollout history 

`kubectl rollout history deployment <deploy-name>`

5. Make a roll back operation to previous version

`kubectl rollout undo deployment <deployname> --to-revision=1`

