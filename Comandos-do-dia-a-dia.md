**Comandos do dia a dia**

[Kubernetes: confira os comandos mais usados](https://medium.com/programming-to-live/kubernetes-confira-os-comandos-mais-usados-abdc17f50364) <br>
[Comandos Básicos Kubernets](https://gist.github.com/gblbjj/8b2cd23f068d5d69ec00387a37ca5b89) <br>
[Comandos avançados para analisar pods](https://trainingportal.linuxfoundation.org/learn/course/introduction-to-kubernetes/kubernetes-building-blocks-1/kubernetes-building-blocks?page=14) <br>
[Comandos úteis e mais usados no Kubernetes](https://medium.com/totvsdevelopers/comandos-uteis-e-mais-usados-no-kubernetes-cc764f1a9450) - [[TOP]] <br>
[Comandos chaves do Kubernetes](https://www.linkedin.com/posts/urbano-neto_kubernetes-key-commands-map-this-is-not-activity-7312783633587560452-28_g?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) - [[TOP]] <br>
[Kubernetes Cheatsheet](https://www.linkedin.com/posts/ahmedalibutt_kubernetes-cheatsheet-activity-7311258279387578368-P0ld?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) - [[TOP]] <br>
[Delete Kubernetes Deployments With kubectl](https://www.warp.dev/terminus/delete-kubernetes-deployments-with-kubectl?gad_source=1&gad_campaignid=21610894043&gbraid=0AAAAAoTBvvrpOVuzgwDdRGfK_ob5hnTou&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09o0Di5bFG4HtM2x8DSboT0KFQ7T-hcJ6LYvhJu_hGm1wOrEjagv8egaAnvEEALw_wcB) <br>

**Comandos**

Criar um pod <br>
kubectl tun [nome] --[imagem_docker]

Exibir Pods criados <br>
kubectl get pods

Exibir status dos Pods em tempo real <br>
kubectl get pods --watch - [[Para sair do modo watch pressione Ctr + C]] <br>

Criar um pod, um deployment ou service a partir de um arquivo yml: <br>
kubectl apply -f seu_arquivo.yaml

Lista os pods <br>
kubectl get pods

Exibir informações de ip e versões dos pods <br>
kubectl get po -o wide





