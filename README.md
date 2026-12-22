# Microservices Demo no Kubernetes

Este repositório reúne um manifesto da aplicação de referência **Online Boutique** para estudar microsserviços no Kubernetes.

## Executar

```bash
kubectl apply -f k8s/online-boutique.yaml
kubectl get deployments,services
kubectl get pods
```

O arquivo [online-boutique.yaml](k8s/online-boutique.yaml) é gerado pelo projeto de origem e contém vários serviços, contas de serviço, probes e limites de recursos. Para alterar versões ou componentes, atualize a fonte do manifesto e revise o resultado antes de substituir o arquivo gerado.

## Verificar e remover

```bash
kubectl get pods
kubectl get services
kubectl delete -f k8s/online-boutique.yaml
```

A implantação pode consumir recursos consideráveis em um cluster local. Confira capacidade disponível e a origem das imagens antes de aplicar o manifesto.
