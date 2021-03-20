## [Main](.) / [Return](kubernetes)

echoserver 실행
```sh
kubectl run echoserver --image="k8s.gcr.io/echoserver:1.10" --port=8080
kubectl expose pod echoserver --type=NodePort
kubectl get pods
```

[gron](https://github.com/tomnomnom/gron)으로 JSON구조 파악해서 JSONPath에 인자로 전달할 값을 찾기
```sh
kubectl get pods [podname] -o json | gron
```