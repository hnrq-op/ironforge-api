<div align="center">

<img src="./docs/images/logo.png" alt="IronForge Logo" width="180">

# 🔥 IronForge API Ecosystem

### Plataforma Cloud-Native de microsserviços para e-commerce de suplementos esportivos

Desenvolvido com **Java 21, Spring Boot, Spring Cloud Gateway, Keycloak, Apache Kafka, PostgreSQL, MinIO, Terraform, Ansible, AKS, KEDA, Prometheus e Grafana**.

![Java](https://img.shields.io/badge/Java-21%20LTS-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-KRaft-231F20?logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-OAuth2%20%2F%20OIDC-4D4D4D?logo=keycloak&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-S3%20Storage-C72E49?logo=minio&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-AKS%20%7C%20ACR%20%7C%20VNet-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Configuration-EE0000?logo=ansible&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Helm%20%7C%20KEDA-326CE5?logo=kubernetes&logoColor=white)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Grafana-E6522C?logo=prometheus&logoColor=white)
![CI/CD](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD%20%26%20Trivy-2088FF?logo=githubactions&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-2ea44f)

**Code. Learn. Build. Repeat.** 🚀

</div>

---

## 📚 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Objetivos e escopo](#-objetivos-e-escopo)
- [Funcionalidades](#-funcionalidades)
- [Arquitetura e decisões de engenharia](#-arquitetura-e-decisões-de-engenharia)
- [Microsserviços](#-microsserviços)
- [Fluxo completo do pedido](#-fluxo-completo-do-pedido)
- [Comunicação e eventos Kafka](#-comunicação-e-eventos-kafka)
- [Endpoints principais e Swagger](#-endpoints-principais-e-swagger)
- [Segurança](#-segurança)
- [CI/CD e DevSecOps](#-cicd-e-devsecops)
- [Tecnologias utilizadas](#-tecnologias-utilizadas)
- [Infraestrutura, portas e roteamento](#-infraestrutura-portas-e-roteamento)
- [Como executar](#-como-executar)
- [Testes automatizados](#-testes-automatizados)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Evidências de execução em nuvem](#-evidências-de-execução-em-nuvem)
- [Limitações conhecidas](#-limitações-conhecidas)
- [Autor](#-autor)

---

## 💡 Sobre o projeto

O **IronForge API Ecosystem** é uma plataforma backend distribuída organizada em microsserviços que modelam o domínio completo de um e-commerce de suplementos esportivos.

O sistema gerencia clientes, endereços, catálogo de produtos, estoque, orquestração de pedidos, geração de notas fiscais em PDF e expedição logística. As operações síncronas utilizam APIs REST protegidas na borda por um **API Gateway reativo**, enquanto as etapas assíncronas são desacopladas por eventos no **Apache Kafka**.

Inicialmente concebido para execução containerizada local, o ecossistema foi evoluído para uma arquitetura **Cloud-Native completa na Microsoft Azure**, aplicando práticas reais de engenharia de software, FinOps e DevOps:

- **Arquitetura de microsserviços** com API Gateway reativo (`Spring Cloud Gateway`) e documentação **Swagger UI agregada**.
- **Integração síncrona e assíncrona** com `Spring Cloud OpenFeign` e `Apache Kafka` (modo KRaft) aplicando o padrão *Tolerant Reader*.
- **Segurança centralizada** com `Keycloak`, `OAuth2 Resource Server`, `Client Credentials` (M2M) e validação JWT ponta a ponta.
- **Persistência relacional e object storage** com `Spring Data JPA`, `PostgreSQL`, `JasperReports` (PDF) e `MinIO` (S3-compatible).
- **Infraestrutura como Código e Automação** com `Terraform` (VNet, NSG, ACR, AKS e VM Linux) e `Ansible` (roles modulares e templates Jinja2).
- **Orquestração, FinOps e Escala** no `AKS` com `Helm` (chart único reutilizável) e `KEDA` (*Scale-to-Zero* orientado ao *consumer lag* do Kafka).
- **Observabilidade e DevSecOps** com `Spring Boot Actuator`, `Prometheus`, `Grafana` e esteiras no `GitHub Actions` com varredura estática de vulnerabilidades via `Trivy`.

> **Estado do projeto:** concluído e validado ponta a ponta na Microsoft Azure. Os fluxos externos de pagamento e transportadora são simulados via webhooks demonstrativos e não representam integrações comerciais reais.

---

## 🎯 Objetivos e escopo

O objetivo do projeto é demonstrar na prática como serviços independentes colaboram em um fluxo de negócio distribuído, mantendo baixo acoplamento por mensageria, segurança centralizada, automação reprodutível de infraestrutura e monitoramento em tempo real.

### O que o sistema faz

- Expõe um ponto único de entrada via **`ironforge-gateway`**, com validação JWT na borda, rastreamento distribuído (`X-Correlation-Id`), medição de latência e **Swagger UI centralizado** (`/swagger-ui.html`).
- Gerencia clientes, endereços e catálogo paginado de produtos com controle de acesso baseado em papéis (`ADMIN`, `CLIENTE`, `SERVICO`).
- Cria pedidos validando dados cadastrais e disponibilidade de produtos via **OpenFeign** (autenticado via OAuth2 `client_credentials`) e gera uma chave de pagamento UUID.
- Processa callbacks demonstrativos de pagamento, atualizando o status do pedido (`PAGO` ou `ERRO_PAGAMENTO`) e publicando eventos no **Kafka**.
- Escala automaticamente o worker **`ironforge-faturamento`** de `0` para até `3` réplicas via **KEDA** ao detectar mensagens acumuladas no tópico `ironforge.pedidos.pedido-pago`.
- Gera uma DANFE demonstrativa em PDF com **JasperReports** (com garantia de idempotência por pedido) e armazena o documento no bucket `ironforge-faturas` do **MinIO**.
- Cria registros de entrega no **`ironforge-logistica`** a partir do evento `pedido-faturado` e conclui o ciclo do pedido após o callback da transportadora (`pedido-enviado`).
- Provisiona e configura toda a infraestrutura na Azure de forma automatizada com **Terraform**, **Ansible**, **Helm** e **GitHub Actions**.

### O que não faz

- Não processa transações financeiras reais nem se conecta a adquirentes ou gateways de pagamento externos.
- Não valida criptograficamente o valor do cabeçalho `apiKey` nos webhooks de callback (o cabeçalho representa o contrato externo de integração; a validação de autenticidade ocorre pela combinação do ID e da chave única gerada no banco).
- Não possui integração com APIs reais de transportadoras.
- Não realiza baixa automática de estoque no momento da criação do pedido.

---

## ✨ Funcionalidades

| Área | Funcionalidades |
| :--- | :--- |
| **API Gateway** | Roteamento reativo (WebFlux), CORS global, validação JWT na borda, filtro global de `X-Correlation-Id` / latência e Swagger UI agregado. |
| **Clientes** | Cadastro, consulta, atualização, inativação e exclusão de clientes; operações de autoatendimento do próprio perfil (`/clientes/me`). |
| **Endereços** | Cadastro, consulta, atualização e exclusão de endereços vinculados a clientes (`/enderecos` e `/enderecos/me`). |
| **Produtos** | Cadastro, consulta, atualização, exclusão e listagem paginada de produtos ativos com filtro opcional por categoria. |
| **Estoque** | Gerenciamento dos registros de estoque por produto. |
| **Pedidos** | Criação, cálculo automático de subtotais/total, consulta detalhada, atualização e solicitação de nova tentativa de pagamento. |
| **Pagamento demonstrativo** | Geração de chave UUID local e atualização do resultado (`PAGO` / `ERRO_PAGAMENTO`) por callback. |
| **Faturamento** | Consumo de `pedido-pago`, prevenção de duplicidade, geração de PDF com JasperReports e upload no MinIO. |
| **Logística** | Criação de entrega ao receber `pedido-faturado`, atualização via callback da transportadora e publicação de `pedido-enviado`. |
| **Segurança** | Autenticação OAuth2/OIDC com Keycloak, autorização RBAC (`@PreAuthorize`) e autenticação M2M (`client_credentials`). |
| **Cloud, CI/CD & Observabilidade** | Provisionamento via Terraform, setup via Ansible, deploy paralelo ACR/AKS via GitHub Actions, autoscaling KEDA e dashboards Grafana. |

---

## 🏗️ Arquitetura e decisões de engenharia

### 1. Fluxo Lógico de Comunicação e Dados

```mermaid
flowchart LR
    CLIENTE["Cliente / Swagger UI"]
    INGRESS["NGINX Ingress<br/>(nip.io)"]
    GW["ironforge-gateway<br/>Spring Cloud Gateway + JWT"]
    KC["Keycloak<br/>OAuth2 / OIDC"]

    C["ironforge-clientes"]
    P["ironforge-produtos"]
    O["ironforge-pedidos"]
    F["ironforge-faturamento<br/>(KEDA 0..3)"]
    L["ironforge-logistica<br/>(KEDA 1..3)"]

    K[("Apache Kafka<br/>(KRaft)")]
    M[("MinIO<br/>(S3 Storage)")]
    DB[("PostgreSQL<br/>(5 bancos isolados)")]

    CLIENTE --> INGRESS --> GW
    GW --> C
    GW --> P
    GW --> O
    GW --> L
    INGRESS -. "/realms" .-> KC
    INGRESS -. "/ironforge-faturas" .-> M

    O <-->|"REST / OpenFeign"| C
    O <-->|"REST / OpenFeign"| P

    O -->|"pedido-pago"| K
    K --> F
    F --> M
    F -->|"pedido-faturado"| K
    K --> L
    L -->|"pedido-enviado"| K

    C --- DB
    P --- DB
    O --- DB
    F --- DB
    L --- DB

    KC -. "Tokens e JWK" .-> GW
    KC -. "Tokens e JWK" .-> C
    KC -. "Tokens e JWK" .-> P
    KC -. "Tokens e JWK" .-> O
    KC -. "Tokens e JWK" .-> F
    KC -. "Tokens e JWK" .-> L
```

### 2. Topologia Híbrida na Azure (FinOps & Separação Stateless/Stateful)

Para unir resiliência de produção com eficiência financeira (**FinOps**) na Microsoft Azure, a topologia dentro da **Azure VNet (`10.0.0.0/16`)** foi dividida em duas camadas que se comunicam exclusivamente por IP privado:

```text
                       [ Internet / Cliente / Swagger UI ]
                                        │
                                        ▼
                    ┌───────────────────────────────────────┐
                    │   NGINX Ingress Controller (nip.io)   │
                    └───────────────────┬───────────────────┘
                                        │
┌───────────────────────────────────────┼───────────────────────────────────────┐
│ AZURE VNET (10.0.0.0/16)              ▼                                       │
│                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ CLUSTER AKS — Camada Stateless (Kubernetes + Helm)                      │  │
│  │                                                                         │  │
│  │  • ironforge-gateway (única entrada HTTP + Swagger UI agregado)         │  │
│  │  • clientes, produtos, pedidos (Pods ativos com probes Actuator)        │  │
│  │  • faturamento (0..3) e logistica (1..3) escalados via KEDA             │  │
│  │  • Prometheus + Grafana raspando /actuator/prometheus (ServiceMonitor)  │  │
│  └─────────────────────────────────┬───────────────────────────────────────┘  │
│                                    │ Tráfego Privado (VNet / vm-bridge)       │
│                                    ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────────┐  │
│  │ VM LINUX DE SUPORTE — Camada Stateful (10.0.1.4 via Ansible)            │  │
│  │                                                                         │  │
│  │  • PostgreSQL (5 bancos isolados)   • Apache Kafka (Modo KRaft)         │  │
│  │  • Keycloak (Auth Provider OIDC)    • MinIO (Object Storage de PDFs)    │  │
│  └─────────────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────────┘
```

- **Por que dividir entre AKS e VM Linux?** Provisionar PostgreSQL, Kafka, Keycloak e MinIO como serviços gerenciados individuais na Azure elevaria significativamente o custo operacional. Concentrar os serviços *stateful* em uma única VM Linux configurada pelo **Ansible** e manter no **AKS** apenas os microsserviços *stateless*, KEDA e monitoramento reduz custos e define uma divisão real de responsabilidades: o **Terraform** provisiona toda a infraestrutura de nuvem, enquanto o **Ansible** configura o sistema operacional, firewall e containers da VM.

### 3. Decisões Técnicas e Troubleshooting Real em Nuvem

- **JVM Right-Sizing e FinOps no AKS:** Para operar todo o ecossistema em um nó enxuto (`Standard_D2ls_v6`), os containers Java foram ajustados com `-XX:+UseSerialGC`, `-XX:MaxRAMPercentage=55.0`, `-XX:MaxMetaspaceSize=160m` e `-Djava.awt.headless=true` (necessário para renderização de PDFs com JasperReports no Alpine Linux), além de `startupProbes` calibrados (`300s`) e estratégia de deployment `Recreate` para evitar picos simultâneos de RAM e eventos de `OOMKilled`.
- **Event-Driven Autoscaling com KEDA (*Scale-to-Zero*):** O `ironforge-faturamento` opera com `minReplicaCount: 0` quando não há mensagens pendentes. Assim que um pedido é pago e publicado no tópico `ironforge.pedidos.pedido-pago`, o KEDA detecta o *consumer lag* e escala automaticamente os Pods (`0` $\rightarrow$ `3`) para processar o faturamento e gerar a DANFE em PDF.
- **Alinhamento de Identidade OIDC (Domínio Público vs. VNet Privada):** Para permitir autenticação externa pelo Swagger UI (`http://api.<INGRESS_IP>.nip.io`) enquanto os microsserviços validam chaves JWK internamente pela VNet (`10.0.1.4:8080`), o Keycloak foi configurado com `KC_HOSTNAME` público e `KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true`, garantindo consistência no claim `iss` dos tokens JWT em chamadas externas e internas.
- **Rastreabilidade e Contratos Padronizados:** O Gateway injeta `X-Correlation-Id` em todas as requisições, utiliza `forward-headers-strategy` para manter as URLs do Swagger consistentes atrás do proxy reverso e todos os serviços padronizam respostas de erro via `GlobalExceptionHandler` e desserialização Kafka tolerante a falhas (*Tolerant Reader*).

---

## 🧩 Microsserviços

### 1. `ironforge-gateway`
Porta de entrada única do ecossistema, implementada com **Spring Cloud Gateway (WebFlux)**.
- Roteia requisições para `/clientes/**`, `/produtos/**`, `/pedidos/**` e `/logistica/**`.
- Atua como *OAuth2 Resource Server* na borda, validando tokens JWT e convertendo *roles* do Keycloak em autoridades Spring Security.
- Injeta o header **`X-Correlation-Id`** e registra a latência das chamadas via filtro global.
- Agrega as definições OpenAPI dos microsserviços em uma interface única (`/swagger-ui.html`).

### 2. `ironforge-clientes`
Gerencia os dados cadastrais dos clientes e seus endereços (`PostgreSQL: ironforge_clientes`).
- Cadastro, consulta e atualização do perfil do usuário autenticado (`/clientes/me` e `/enderecos/me`).
- Operações administrativas e consultas internas por ID, Keycloak ID, CPF ou e-mail (`/clientes`, `/enderecos`).

### 3. `ironforge-produtos`
Gerencia o catálogo de suplementos esportivos e registros de estoque (`PostgreSQL: ironforge_produtos`).
- CRUD administrativo de produtos e controle de estoque.
- Listagem paginada de produtos ativos com filtro opcional por categoria (`/produtos`).

### 4. `ironforge-pedidos`
Orquestra a criação e o ciclo de vida dos pedidos (`PostgreSQL: ironforge_pedidos`).
- Consulta dados do cliente e dos produtos via **Spring Cloud OpenFeign** (autenticado com OAuth2 `client_credentials`).
- Calcula subtotais e valor total, persiste o pedido e gera uma chave UUID de pagamento.
- Processa o webhook `POST /pedidos/callback-pagamentos`, atualiza o status para `PAGO` ou `ERRO_PAGAMENTO` e publica `pedido-pago` no Kafka.
- Consome eventos de faturamento e envio para manter o pedido sincronizado.

### 5. `ironforge-faturamento`
Worker assíncrono responsável pela emissão de comprovantes (`PostgreSQL: ironforge_faturamento` + `MinIO`).
- Consome `ironforge.pedidos.pedido-pago` com garantia de idempotência (evita gerar documento duplicado quando já existe uma nota registrada para o mesmo pedido).
- Gera a DANFE demonstrativa em PDF utilizando **JasperReports**.
- Armazena o arquivo no bucket `ironforge-faturas` do **MinIO** e publica `pedido-faturado` no Kafka.

### 6. `ironforge-logistica`
Gerencia a expedição e o rastreamento das entregas (`PostgreSQL: ironforge_logistica`).
- Consome `ironforge.pedidos.pedido-faturado` e cria a entrega com status inicial `AGUARDANDO_TRANSPORTADORA` e chave logística única.
- Recebe atualizações via `POST /logistica/callback-logistica`, registra código de rastreio e transportadora e publica `pedido-enviado` quando o status muda para `ENVIADO`.

### 7. `ironforge-infra`
Módulo de infraestrutura como código e automação contendo o ambiente local (`docker-compose.yaml`), provisionamento na Azure (`terraform/`), configuração da VM (`ansible/`) e manifestos Kubernetes (`k8s/`).

---

## 🔄 Fluxo completo do pedido

1. **Autenticação:** O usuário autentica no **Keycloak** (via botão *Authorize* no Swagger UI ou fluxo OAuth2) e recebe um token JWT com os papéis (`CLIENTE` ou `ADMIN`).
2. **Criação do pedido:** O cliente envia `POST /pedidos` pelo Gateway. O serviço de pedidos valida cliente e produtos via **OpenFeign**, calcula subtotais e valor total, persiste o pedido como `REALIZADO` e retorna a `chavePagamento`.
3. **Confirmação de pagamento:** O webhook `POST /pedidos/callback-pagamentos` recebe o `id`, a `chavePagamento` e o resultado. Com aprovação (`status: true`), o pedido passa para `PAGO` e o evento `pedido-pago` é publicado no Kafka (em caso de falha, passa para `ERRO_PAGAMENTO` sem publicar evento).
4. **Escala e faturamento:** O **KEDA** detecta a mensagem no tópico `ironforge.pedidos.pedido-pago` e escala `ironforge-faturamento` de `0` para `1` Pod. O worker gera a DANFE em PDF no **MinIO**, grava os metadados no banco e publica `pedido-faturado`.
5. **Expedição e entrega:** O `ironforge-logistica` consome `pedido-faturado`, cria o registro de envio e aguarda o callback `POST /logistica/callback-logistica`. Ao mudar para `ENVIADO`, publica `pedido-enviado` para atualização final do pedido.

---

## 📨 Comunicação e eventos Kafka

| Tópico | Produtor | Consumidor | Finalidade |
| :--- | :--- | :--- | :--- |
| `ironforge.pedidos.pedido-pago` | `ironforge-pedidos` | `ironforge-faturamento` | Disparar o faturamento e a geração do PDF após pagamento confirmado. |
| `ironforge.pedidos.pedido-faturado` | `ironforge-faturamento` | `ironforge-logistica` | Solicitar a criação da ordem de entrega após emissão da fatura. |
| `ironforge.pedidos.pedido-enviado` | `ironforge-logistica` | `ironforge-pedidos` | Notificar o despacho da mercadoria e atualizar os dados de rastreio do pedido. |

Os eventos são serializados em JSON com Jackson e os consumidores implementam desserialização tolerante a falhas (*Tolerant Reader*), além de verificação de idempotência no faturamento.

---

## 🌐 Endpoints principais e Swagger

Toda a API pode ser explorada e testada interativamente pelo **Swagger UI centralizado** no Gateway (`/swagger-ui.html`), já configurado com autenticação **Bearer JWT** e header **`apiKey`**.

### Clientes — `/clientes`

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/clientes/me` | `CLIENTE` | Cadastra o perfil do usuário autenticado. |
| `GET` | `/clientes/me` | `CLIENTE` | Consulta o próprio perfil. |
| `PUT` | `/clientes/me` | `CLIENTE` | Atualiza o próprio perfil. |
| `POST` | `/clientes` | `ADMIN` | Cadastra um cliente administrativamente. |
| `PUT` | `/clientes/{id}` | `ADMIN` | Atualiza um cliente. |
| `PATCH` | `/clientes/{id}/inativar` | `ADMIN` | Inativa um cliente. |
| `DELETE` | `/clientes/{id}` | `ADMIN` | Exclui fisicamente um cliente. |
| `GET` | `/clientes/{id}` | `ADMIN`, `SERVICO` | Consulta cliente por ID. |
| `GET` | `/clientes/keycloak/{keycloakId}` | `ADMIN`, `SERVICO` | Consulta pelo identificador do Keycloak. |
| `GET` | `/clientes/cpf/{cpf}` | `ADMIN`, `SERVICO` | Consulta por CPF. |
| `GET` | `/clientes/email/{email}` | `ADMIN`, `SERVICO` | Consulta por e-mail. |

### Endereços — `/enderecos`

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/enderecos/me` | `CLIENTE` | Cadastra o endereço do próprio usuário. |
| `GET` | `/enderecos/me` | `CLIENTE` | Consulta o próprio endereço. |
| `PUT` | `/enderecos/me` | `CLIENTE` | Atualiza o próprio endereço. |
| `POST` | `/enderecos/cliente/{clienteId}` | `ADMIN` | Cadastra endereço para um cliente. |
| `PUT` | `/enderecos/{id}` | `ADMIN` | Atualiza um endereço. |
| `DELETE` | `/enderecos/{id}` | `ADMIN` | Exclui um endereço. |
| `GET` | `/enderecos/{id}` | `ADMIN`, `SERVICO` | Consulta endereço por ID. |
| `GET` | `/enderecos/cliente/{clienteId}` | `ADMIN`, `SERVICO` | Consulta endereço pelo cliente. |

### Produtos — `/produtos`

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/produtos` | `ADMIN` | Cadastra um produto. |
| `PUT` | `/produtos/{id}` | `ADMIN` | Atualiza um produto. |
| `DELETE` | `/produtos/{id}` | `ADMIN` | Exclui um produto. |
| `GET` | `/produtos/{id}` | Autenticado | Consulta produto por ID. |
| `GET` | `/produtos` | Autenticado | Lista produtos ativos com paginação (`page=0`, `size=10`) e filtro opcional por categoria. |

### Pedidos — `/pedidos`

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos` | `CLIENTE` | Cria um pedido. |
| `PUT` | `/pedidos/{id}` | `CLIENTE`, `ADMIN` | Atualiza um pedido. |
| `GET` | `/pedidos/{id}` | `CLIENTE`, `ADMIN`, `SERVICO` | Consulta um pedido. |
| `GET` | `/pedidos/{id}/detalhes` | `CLIENTE`, `ADMIN`, `SERVICO` | Consulta o pedido com dados completos. |
| `POST` | `/pedidos/{id}/solicitar-novo-pagamento` | `CLIENTE`, `ADMIN` | Solicita uma nova tentativa de pagamento. |
| `POST` | `/pedidos/callback-pagamentos` | Público (`apiKey`) | Recebe o callback demonstrativo do pagamento. |

### Logística — `/logistica`

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/logistica/callback-logistica` | Público (`apiKey`) | Atualiza uma entrega a partir do callback demonstrativo da transportadora. |

> Consulte os DTOs de request correspondentes (como `RecebimentoCallbackPagamentoDTO` e `RecebimentoCallbackLogisticaDTO`) ou os schemas diretamente no Swagger UI antes de enviar requisições.

---

## 🔐 Segurança

- **OAuth2 / OIDC com Keycloak (`ironforge-realm`):** O Gateway e os microsserviços atuam como *OAuth2 Resource Servers*, validando assinaturas JWT via JWK Set URI e convertendo *roles* do realm em autoridades Spring Security (`@PreAuthorize`).
  - **`ADMIN`:** operações administrativas (gestão de clientes, endereços e produtos).
  - **`CLIENTE`:** operações de autoatendimento (`/me`) e criação/acompanhamento de pedidos.
  - **`SERVICO`:** acesso interno entre microsserviços.
- **Comunicação Interna (M2M):** O `ironforge-pedidos` utiliza o fluxo OAuth2 `client_credentials` para obter tokens de serviço (`SERVICO`) e autenticar chamadas OpenFeign para `clientes` e `produtos`.
- **Segurança de Rede na Nuvem:** O NSG da Azure e o firewall UFW da VM restringem o acesso às portas do PostgreSQL (`5432`), Kafka (`9092`), Keycloak (`8080`) e MinIO (`9000`) exclusivamente ao tráfego interno da VNet (`10.0.0.0/16`).

---

## 🔄 CI/CD e DevSecOps

O repositório conta com duas esteiras automatizadas no **GitHub Actions**:

1. **Integração Contínua (`.github/workflows/ci.yml`):**
   - Executada em pushes e pull requests.
   - Roda a suíte de testes automatizados (`mvn test`) em todos os módulos com dependências externas isoladas.
   - Realiza o build multi-stage das imagens Docker (`eclipse-temurin:21-jre-alpine`) e executa análise estática de vulnerabilidades com **Trivy**, bloqueando falhas críticas (`CRITICAL`) e orientando atualizações preventivas de segurança (como `tomcat-embed-core` e `bcprov-jdk18on`).
2. **Entrega Contínua (`.github/workflows/deploy-aks.yml`):**
   - Autentica na Azure, constrói e publica as 6 imagens Docker em paralelo no **Azure Container Registry (ACR)**.
   - Injeta o IP público do Ingress nos manifestos e executa `helm upgrade --install` no **AKS**, aplicando também as regras de Ingress, KEDA `ScaledObjects` e `ServiceMonitor` do Prometheus.

---

## 🧰 Tecnologias utilizadas

| Camada | Tecnologias |
| :--- | :--- |
| **Linguagem & Framework** | Java 21 LTS, Spring Boot 3, Spring Web, Spring WebFlux (Spring Cloud Gateway) |
| **Segurança** | Spring Security, OAuth2 Resource Server / Client, JWT, Keycloak |
| **Integração & Mensageria** | Spring Cloud OpenFeign, Apache Kafka (KRaft), Jackson |
| **Persistência & Storage** | Spring Data JPA, Hibernate, PostgreSQL, H2 Database, MinIO, JasperReports |
| **Qualidade & Documentação** | JUnit 5, Mockito, MockMvc, WebTestClient, MapStruct, Jakarta Validation, Springdoc OpenAPI (Swagger) |
| **Cloud & IaC** | Microsoft Azure (AKS, ACR, VNet, NSG, Storage), Terraform, Ansible |
| **Orquestração & Escala** | Docker, Kubernetes, Helm, NGINX Ingress Controller, KEDA |
| **Observabilidade & CI/CD** | Spring Boot Actuator, Micrometer, Prometheus, Grafana, GitHub Actions, Trivy |

---

## 🐳 Infraestrutura, portas e roteamento

### Ambiente Local (`docker-compose.yaml`)

| Componente | Endereço / Porta Local | Observação |
| :--- | :--- | :--- |
| `ironforge-gateway` | `http://localhost:8000` | Ponto único de entrada e Swagger UI (`/swagger-ui.html`) |
| `ironforge-produtos` | `8081` | Rede interna Docker |
| `ironforge-clientes` | `8082` | Rede interna Docker |
| `ironforge-pedidos` | `8083` | Rede interna Docker |
| `ironforge-faturamento` | `8084` | Rede interna Docker |
| `ironforge-logistica` | `8085` | Rede interna Docker |
| Keycloak | `http://localhost:8088` | Realm `ironforge-realm` importado automaticamente |
| Kafka | `localhost:29092` | Broker em modo KRaft |
| MinIO API / Console | `http://localhost:9000` / `:9001` | Bucket `ironforge-faturas` |
| PostgreSQL | `localhost:5432` | Bancos `ironforge_clientes`, `produtos`, `pedidos`, `faturamento`, `logistica` |

### Ambiente Cloud na Azure (AKS + VM `10.0.1.4`)

| Rota / Endereço | Destino | Finalidade |
| :--- | :--- | :--- |
| `http://api.<INGRESS_IP>.nip.io/` | `ironforge-gateway` (AKS) | APIs REST dos microsserviços e `/swagger-ui.html` |
| `http://api.<INGRESS_IP>.nip.io/realms` | Keycloak (`10.0.1.4:8080` via `vm-bridge`) | Autenticação OAuth2/OIDC do Swagger UI |
| `http://api.<INGRESS_IP>.nip.io/ironforge-faturas` | MinIO (`10.0.1.4:9000` via `vm-bridge`) | Acesso público aos PDFs das notas fiscais geradas |
| `http://grafana.<INGRESS_IP>.nip.io` | Grafana (AKS) | Dashboards de métricas de Pods, JVM e cluster |

---

## 🚀 Como executar

### Pré-requisitos

- **Execução Local:** Docker, Docker Compose v2 e JDK 21 (opcional para rodar testes fora de containers).
- **Execução na Azure:** Azure CLI (`az`), Terraform, Ansible (`sshpass`), `kubectl` e `helm`.

### Opção 1: Ambiente Local com Docker Compose

1. Crie o arquivo de variáveis de ambiente a partir do template:
   ```bash
   cp ironforge-infra/.env.example ironforge-infra/.env
   ```
2. Suba a infraestrutura de apoio e os 6 microsserviços:
   ```bash
   docker compose -f ironforge-infra/docker-compose.yaml up -d --build
   ```
3. Acesse o Swagger UI centralizado em `http://localhost:8000/swagger-ui.html`, clique em **Authorize** para autenticar via Keycloak e execute o fluxo completo de pedido.

### Opção 2: Provisionamento Completo na Azure (Terraform + Ansible + AKS)

1. **Provisionar recursos na Azure:**
   ```bash
   cd ironforge-infra/terraform
   terraform init
   terraform apply -auto-approve
   ```
2. **Configurar a VM de suporte via Ansible:**
   ```bash
   cd ../ansible
   ansible-playbook setup-infra.yml
   ```
3. **Instalar Ingress, KEDA e Prometheus/Grafana no AKS:**
   ```bash
   az aks get-credentials --resource-group ironforge-rg --name ironforge-aks
   helm install ingress-nginx ingress-nginx/ingress-nginx --namespace ingress-nginx --create-namespace
   helm install keda kedacore/keda --namespace keda --create-namespace
   helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -f ../k8s/monitoring/values-monitoring.yaml
   ```
4. **Implantar os microsserviços:** Execute o workflow **`Build & Deploy IronForge (ACR + AKS)`** no GitHub Actions informando o IP público atribuído ao `ingress-nginx-controller`.
5. **Destruir recursos após os testes (FinOps):**
   ```bash
   cd ../terraform
   terraform destroy -auto-approve
   ```

---

## 🧪 Testes automatizados

Todos os 6 módulos possuem suítes de testes isoladas de dependências externas via perfil `test` e banco H2 em memória:

```bash
mvn test
```

- **Repositórios:** testes de persistência JPA com H2 e scripts SQL.
- **Serviços:** testes unitários de regras de negócio com JUnit 5 e Mockito.
- **Controllers e Gateway:** testes de endpoints, filtros de correlação e regras de segurança com MockMvc e WebTestClient.
- **Mensageria:** validação de produtores, consumidores e serialização de eventos Kafka.

---

## 📁 Estrutura do repositório

```text
ironforge-api/
├── .github/
│   └── workflows/
│       ├── ci.yml                         # Testes Maven, build Docker e scan Trivy
│       └── deploy-aks.yml                 # Build paralelo no ACR e deploy Helm no AKS
├── docs/
│   └── images/                            # Logo, diagramas e evidências de execução
├── ironforge-gateway/                     # API Gateway reativo + Swagger UI agregado
├── ironforge-clientes/                    # Microsserviço de clientes e endereços
├── ironforge-produtos/                    # Microsserviço de catálogo e estoque
├── ironforge-pedidos/                     # Microsserviço orquestrador de pedidos
├── ironforge-faturamento/                 # Worker assíncrono de faturamento (PDF + MinIO)
├── ironforge-logistica/                   # Microsserviço de expedição e rastreio
└── ironforge-infra/
    ├── .env.example                       # Template de variáveis de ambiente
    ├── docker-compose.yaml                # Orquestração completa para ambiente local
    ├── terraform/                         # Provisionamento Azure (VNet, NSG, VM, ACR, AKS)
    │   ├── main.tf
    │   ├── outputs.tf
    │   ├── provider.tf
    │   ├── variables.tf
    │   └── versions.tf
    ├── ansible/                           # Automação da VM Linux de apoio
    │   ├── ansible.cfg
    │   ├── setup-infra.yml
    │   ├── group_vars/all.yml
    │   ├── inventory/
    │   └── roles/
    │       ├── common/                    # Hardening SSH e firewall UFW
    │       ├── docker/                    # Instalação Docker Engine e Compose v2
    │       └── platform/                  # PostgreSQL, Kafka KRaft, Keycloak e MinIO (Jinja2)
    └── k8s/
        ├── charts/ironforge-microservice/ # Helm Chart genérico + values por serviço
        ├── ingress/                       # NGINX Ingress (nip.io) e ponte interna (vm-bridge)
        ├── keda/                          # ScaledObjects monitorando consumer lag do Kafka
        └── monitoring/                    # ServiceMonitor e values do kube-prometheus-stack
```

---

## 🖼️ Evidências de execução em nuvem

### 1. Cluster AKS, NGINX Ingress (`nip.io`) e KEDA
![Cluster AKS e KEDA](./docs/images/01-aks-cluster-keda.jpeg)

### 2. Swagger UI Agregado no Gateway Autenticado via Keycloak (OAuth2 / JWT)
![Swagger UI Agregado e Keycloak](./docs/images/02-swagger-keycloak-auth.jpeg)

### 3. Escalonamento Orientado a Eventos (Kafka + KEDA)
**Estado inicial em repouso (`ironforge-faturamento` com 0 réplicas — *Scale-to-Zero*):**
![KEDA Scale to Zero](./docs/images/03-keda-scale-to-zero.jpeg)

**Evento `pedido-pago` no Kafka disparando provisionamento automático do Pod:**
![KEDA Kafka Autoscaling](./docs/images/04-keda-kafka-autoscaling.jpeg)

### 4. Nota Fiscal (DANFE) em PDF Gerada pelo JasperReports e Servida pelo MinIO
![DANFE PDF no MinIO](./docs/images/05-minio-danfe-pdf.jpeg)

### 5. Observabilidade de CPU e Memória no Grafana (AKS)
![Grafana Observability](./docs/images/06-grafana-observability.jpeg)

### 6. Esteira de CI/CD Paralela no GitHub Actions (ACR + AKS)
![GitHub Actions CI/CD](./docs/images/07-github-actions-cicd.jpeg)

### 7. Arquitetura do IronForge
![Arquitetura do IronForge](./docs/images/arquitetura.jpeg)

---

## ⚠️ Limitações conhecidas

O IronForge foi desenvolvido como projeto de portfólio e estudo, mantendo alguns comportamentos intencionalmente demonstrativos:

- **Pagamento e logística simulados:** as chaves de pagamento e logística são geradas localmente; não há integração com adquirentes financeiros ou transportadoras reais.
- **Cabeçalho `apiKey` demonstrativo:** os endpoints de webhook exigem o header `apiKey` para representar o contrato de integração externa, mas a validação de autenticidade ocorre pela combinação do ID e da chave única armazenada no banco.
- **Controle de estoque:** não ocorre baixa automática de estoque vinculada à criação do pedido.
- **Documento de faturamento:** a DANFE em PDF gerada pelo JasperReports possui finalidade demonstrativa e não equivale a uma NF-e fiscal autorizada pela SEFAZ.

---

## 👨‍💻 Autor

**Henrique Oliveira Pires**

Graduando em Tecnologia em Sistemas para Internet no Instituto Federal Goiano (IF Goiano), com foco em desenvolvimento backend com **Java e Spring Boot**, arquitetura de microsserviços, mensageria orientada a eventos, segurança de aplicações e infraestrutura Cloud-Native.

---

<div align="center">

Se o projeto foi útil para seus estudos, considere deixar uma ⭐ no repositório.

**Code. Learn. Build. Repeat.** 🚀

</div>