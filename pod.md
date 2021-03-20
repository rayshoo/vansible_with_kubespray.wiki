## ## [Main](.) / [Return](kubernetes)

## [Return](kubernetes)

# pod
echoserver 실행
```sh
kubectl run echoserver --image="k8s.gcr.io/echoserver:1.10" --port=8080
kubectl expose pod echoserver --type=NodePort
kubectl get pods
```