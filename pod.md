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

[yq](https://mikefarah.gitbook.io/yq/)로 출력 색깔로 보기
```sh
VERSION=v4.2.0
BINARY=yq_linux_amd64

wget https://github.com/mikefarah/yq/releases/download/${VERSION}/${BINARY}.tar.gz -O - |\
  tar xz && sudo mv ${BINARY} /usr/bin/yq

kubectl get nodes -o yaml | yq e
```