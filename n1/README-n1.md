# N1 --- Kubernetes Local POC com Arquitetura Básica

## Conceitos

-   **HA (High Availability)**: manter múltiplos pods redundantes e
    recriá-los caso falhem. No nível N1, isso é obtido configurando
    `replicas: 2` no Deployment, permitindo que duas instâncias do
    workload estejam sempre rodando.
-   **LB Interno (Load Balancing interno)**: distribuir o tráfego de
    rede entre os pods existentes de forma simples (camada 4 ---
    TCP/UDP). Isso é obtido usando o objeto `Service` (`ClusterIP`), que
    cria um IP virtual interno e divide as requisições entre os pods
    selecionados, normalmente em round‑robin.

------------------------------------------------------------------------

## 📁 Estrutura proposta do diretório

    poc-kind-k8s/
    └ n1/
      ├ 01-deployment.yaml
      ├ 02-service.yaml
      ├ 03-hpa.yaml
      └ README.md

------------------------------------------------------------------------

## 🧰 Pré‑requisitos

-   Docker rodando localmente

    ``` bash
    docker info
    # Se não der boa, inicia o Docker no Linux:
    systemctl start docker
    # No Windows/MINGW, garanta que o Docker Desktop ou serviço Docker esteja ativo
    ```

-   kubectl instalado e acessível (`kubectl` ou alias `k`)

-   kind instalado

------------------------------------------------------------------------

## 1. Criar cluster kind

``` bash
kind create cluster --name k8s-n1 --config=- <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF
```

------------------------------------------------------------------------

## 2. Isolar este cluster no terminal atual

``` bash
kind get kubeconfig --name k8s-n1 > ./kubeconfig-n1
export KUBECONFIG=./kubeconfig-n1
kubectl config current-context
# Esperado: kind-k8s-n1
```

------------------------------------------------------------------------

## 3. Instalar Metrics Server (API de métricas)

``` bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Ajustar comunicação com kubelet no kind

``` bash
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"},
  {"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-preferred-address-types=InternalIP"}
]'
```

### Validar se o Metrics Server ficou pronto

``` bash
kubectl get pods -n kube-system | grep metrics-server
# Esperado: 1/1 Running
```

------------------------------------------------------------------------

## 4. Subir workload dummy com HA e LB interno

``` bash
kubectl apply -f 01-deployment.yaml
kubectl apply -f 02-service.yaml
```

Validar estado:

``` bash
kubectl get deployment n1-app
kubectl get pods -l app=n1
kubectl get svc n1-svc
```

------------------------------------------------------------------------

## 5. Configurar HPA (auto‑scaling de pods por CPU)

``` bash
kubectl delete hpa n1-hpa -n default 2>/dev/null || true
kubectl apply -f 03-hpa.yaml
kubectl get hpa n1-hpa
```

------------------------------------------------------------------------

## 6. Testes práticos de observação do behavior do cluster

### 6.1 Ver capacidades da infra do cluster

``` bash
kubectl get nodes
kubectl top nodes
```

### 6.2 Ver consumo dos pods

``` bash
kubectl top pods
kubectl get pods -l app=n1
```

### 6.3 Monitorar saúde da aplicação (HA)

``` bash
kubectl get deployment n1-app
# Coluna READY deve mostrar 2/2 indicando duas réplicas disponíveis
```

### 6.4 Teste de carga TCP/HTTP (forçar HPA)

``` bash
kubectl run load --rm -it --image=busybox --   sh -c "while true; do wget -qO- http://n1-svc; sleep 1; done"
```

### 6.5 Janela 2: monitorar HPA mexendo nas réplicas

``` bash
kubectl get hpa n1-hpa -w
```

### 6.6 Janela 3: monitorar pods sendo criados/encerrados

``` bash
kubectl get pods -l app=n1 -w
```

### 6.7 Checar logs e eventos em caso de dúvidas

``` bash
kubectl logs -n kube-system -l app=metrics-server
kubectl get events --sort-by=.metadata.creationTimestamp
```

------------------------------------------------------------------------

## 🧠 Resumo super rápido de responsabilidades

  -----------------------------------------------------------------------
  Responsabilidade                    Objeto/Ferramenta
  ----------------------------------- -----------------------------------
  Subir infra local do cluster        kind (sobre Docker)

  Manter pods redundantes e recriar   Deployment → ReplicaSet (**HA**)
  em falha                            

  Distribuir tráfego interno do       Service (**LB L4 interno**)
  cluster entre pods                  

  Coletar uso de CPU/MEM              Metrics Server (alimenta
                                      `kubectl top` e **HPA**)

  Escalar pods automaticamente por    HPA (não obrigatório, mas parte do
  métrica                             N1)

  Escalar nodes/infra                 Não nativo no kind (simulação
                                      manual)
  -----------------------------------------------------------------------

------------------------------------------------------------------------

Pronto. N1 está configurado, isolado e observável no seu cluster local.
