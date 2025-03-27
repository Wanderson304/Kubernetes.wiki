**Pods**

[Doc Pods](https://kubernetes.io/docs/concepts/workloads/pods/) <br>
[Doc Visualizando Pods e Nós](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/) <br>
[Doc Gerenciamento de recursos em Pods e contêineres](https://kubernetes.io/pt-br/docs/concepts/configuration/manage-resources-containers/) <br>
[Doc Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) - [[Balancear a crianção de pod entre os Nó do Cluster]] <br>

[Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) <br>
[Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) <br>
[Primeiros passos com Kubernetes na prática! Pods, Deployments e Services](https://www.youtube.com/watch?v=xXUhepb5Ccc&list=PLyScRVRVdr6X9ulCNbVAsaggKBabNjELi&index=6) - [[TOP]] <br>
[Kubernetes - Gerenciando Recursos dos Pods](https://www.youtube.com/watch?v=sJgp20_GKIs&list=PLyScRVRVdr6X9ulCNbVAsaggKBabNjELi&index=5) <br>
[Kubernetes - Controlando distribuição dos Pods](https://www.youtube.com/watch?v=QqCx0qWHmuQ&list=PLyScRVRVdr6X9ulCNbVAsaggKBabNjELi&index=6) - [[Balancear a crianção de pod entre os Nó do Cluster]]<br>

**Comandos**

Editar um pode
- kubectl edit svc nome_do_pod

Exibir detalhes de um pod
- kubectl describe nome_do_pod

Exibir pod, serviços e endpoints no formato de tabela 
-  kubectl get po,svc,ep --show-labels

Localizar um pode usando um Label/Etiqueta <br>
[[Podemos usar mais de um label na consulta]]
- kubectl get pods -L label, label

Exibir URL dos serviços (Se aplica a Minikube) <br>
[[Quando criamos expose, é gerado uma url de acesso]] 
- minikube service list






