# Plano Mensal Abrangente — Rumo a Staff/Arquiteto de IA Aplicada

## Visão Geral
Este plano cobre 6 meses e integra:
- Cloud (AWS)
- Kubernetes (base universal para OCP, AKA, EKS)
- IA aplicada (LLMs, RAG, MLOps)
- Arquitetura moderna
- Backend (Java)
- Laboratório prático
- Certificações
- Aplicação no trabalho
- Resiliência como competência transversal
- GitHub Actions como pipeline padrão
- Docker Compose para múltiplos serviços

---

# MÊS 1 — Fundamentos de Cloud + Backend

## Estudo Crítico
- AWS: VPC, IAM, EC2, S3, Lambda, RDS
- Padrões de resiliência e custo
- Java moderno (records, sealed, streams, concurrency)
- Padrões de resiliência: retry, timeout, circuit breaker, bulkhead

## Laboratório
- Criar microserviço Java
- Dockerfile otimizado
- Subir imagem em registry
- Criar ambiente local com **Minikube**
- Deploy básico (Deployment + Service + Ingress)
- Criar ambiente multi-serviço usando **Docker Compose**

## GitHub Actions
- Pipeline simples: build + testes + lint

## Certificação
- Preparação para AWS Solutions Architect Associate
- Simulados semanais

## Aplicação no Trabalho
- Criar ADR simples sobre arquitetura atual
- Identificar oportunidades de cloud no time

---

# MÊS 2 — Kubernetes como Base Universal

## Estudo Crítico
- Deployments
- Services
- Ingress
- ConfigMaps e Secrets
- Liveness/Readiness
- Autoscaling (HPA)
- Resiliência em Kubernetes: probes, limits/requests, pod disruption budgets

## Laboratório
- Deploy completo do microserviço no Minikube
- Configurações externas
- Simular falhas simples (matar pods, remover configs)
- Criar ambientes dev/staging/prod
- Subir múltiplos serviços com **Docker Compose** para testes locais

## GitHub Actions
- Pipeline com build + testes + docker build + push

## Certificação
- Finalizar AWS SAA
- Base para CKAD (opcional)

## Aplicação no Trabalho
- Criar ADR sobre configuração externa
- Propor melhoria usando K8s

---

# MÊS 3 — IA Aplicada (LLMs, RAG, Avaliação)

## Estudo Crítico
- LLMs
- RAG
- Embeddings
- Avaliação (RAGAS, métricas)
- Prompt engineering avançado
- Resiliência em IA: fallback de modelos, limites de tokens, timeouts

## Laboratório
- Criar endpoint chamando LLM
- Criar mini-RAG local
- Logs de prompts
- Métricas de latência
- Deploy em Kubernetes
- Subir stack local com **Docker Compose** (API + vetor store + UI)

## GitHub Actions
- Pipeline com testes + build + deploy em ambiente de staging

## Certificação
- Início da preparação para AWS GenAI Professional

## Aplicação no Trabalho
- Criar ADR sobre uso de LLMs
- Propor uso de IA em fluxo interno

---

# MÊS 4 — MLOps + Observabilidade

## Estudo Crítico
- MLOps
- Pipelines
- Orquestração (Airflow, Step Functions)
- Observabilidade de IA
- Monitoramento de deriva
- Resiliência em pipelines: retries, checkpoints, idempotência

## Laboratório
- Instalar Prometheus, Grafana, Loki, Tempo
- Criar dashboards
- Criar métricas customizadas
- Criar alertas
- Simular incidentes de IA
- Subir stack de observabilidade com **Docker Compose**

## GitHub Actions
- Pipeline com testes + build + deploy + smoke tests

## Certificação
- Avançar na AWS GenAI Professional

## Aplicação no Trabalho
- Criar ADR sobre observabilidade
- Propor monitoramento para serviço real

---

# MÊS 5 — Arquitetura Moderna (nível Staff)

## Estudo Crítico
- Sistemas distribuídos
- Event-driven architecture
- DDD aplicado a IA
- Design de APIs
- ADRs avançados
- Resiliência arquitetural: event sourcing, CQRS, backpressure, DLQs

## Laboratório
- Criar arquitetura event-driven
- Criar API gateway
- Criar anti-corruption layer
- Documentação arquitetural completa
- Subir ambiente completo com **Docker Compose** (API + broker + serviços)

## GitHub Actions
- Pipeline com testes + build + deploy + análise estática

## Certificação
- Finalizar preparação para AWS GenAI Professional

## Aplicação no Trabalho
- Apresentar solução arquitetural em guilda
- Criar ADR real para o time

---

# MÊS 6 — Consolidação + Projeto Final

## Estudo Crítico
- Revisão integrada
- Pontos fracos
- Revisão de certificações

## Laboratório (Projeto Final)
Criar um sistema completo:
- microserviço Java
- deploy em Kubernetes (Minikube)
- CI/CD com GitHub Actions
- observabilidade
- incidentes simulados
- integração com IA
- integração com AWS
- documentação (ADRs)
- apresentação executiva
- stack completa com **Docker Compose**

## Certificação
- Realizar AWS GenAI Professional
- (Opcional) CKAD
- (Opcional) Java 1z0-829

## Aplicação no Trabalho
- Apresentar projeto final internamente
- Criar plano de evolução técnica com gestor

---

# Resultado Final
Ao final dos 6 meses, você será:
- forte em cloud
- forte em Kubernetes
- forte em backend
- forte em IA aplicada
- forte em arquitetura
- forte em entrega real
- forte em observabilidade
- forte em incidentes
- forte em resiliência
- forte em CI/CD com GitHub Actions

Um Staff/Arquiteto completo, integrado e preparado.
