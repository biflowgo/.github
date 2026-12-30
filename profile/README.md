# biflowgo · Laboratorio DevOps

Plataforma de despliegue de una API backend en Kubernetes sobre DigitalOcean,
aplicando IaC para el aprovisionamiento de infraestructura, manifiestos de k8s por ambiente y despliegue continuo.

## Arquitectura

```mermaid
flowchart LR
  dev[Desarrollador] -->|push| be[backend]
  be -->|build y push de imagen| hub[(Docker Hub)]
  infra[infra<br/>Terraform] -->|crea| doks[Clúster DOKS<br/>DigitalOcean]
  k8s[k8s-manifests<br/>Kustomize] -->|kubectl apply -k| doks
  hub -->|pull de imagen| doks
  user[Usuario] -->|HTTPS| lb[Load Balancer] --> ing[NGINX Ingress] --> svc[Service] --> pods[Pods backend]
```

## Repositorios

| Repo | Qué contiene | Tecnologías |
|---|---|---|
| [infra](https://github.com/biflowgo/infra) | Clúster Kubernetes administrado y red en DigitalOcean | Terraform |
| [k8s-manifests](https://github.com/biflowgo/k8s-manifests) | Manifiestos de la aplicación, con overlays por ambiente (local y cloud) | Kubernetes, Kustomize, NGINX Ingress |
| [backend](https://github.com/biflowgo/backend) | API REST y su imagen de contenedor | TypeScript, Node.js, Docker |

## Estado y roadmap

- [x] Clúster local con Minikube
- [x] Clúster en DigitalOcean con Terraform
- [x] Despliegue con Kustomize (base + overlays)
- [ ] Versionamiento semántico y pipeline de CI en GitHub Actions
- [ ] GitOps con ArgoCD
- [ ] HTTPS con cert-manager
- [ ] Monitoreo con Prometheus y Grafana
