# 🌡️ AlgaSensors

Plataforma para **gerenciar sensores e monitorar temperaturas** em um só lugar, construída com microsserviços em Java e Spring Boot.

## 📑 Sumário

- [💼 O negócio](#-o-negócio)
- [🧩 Como funciona](#-como-funciona)
- [✅ Pré-requisitos](#-pré-requisitos)
- [📥 Como baixar](#-como-baixar)
- [🐳 Infraestrutura com Docker](#-infraestrutura-com-docker)
- [🚀 Como iniciar](#-como-iniciar)
- [📘 Documentação](#-documentação)

## 💼 O negócio

A AlgaSensors monitora a temperatura de ambientes com sensores de diversas tecnologias. Conforme a empresa cresceu, surgiram dificuldades que esta plataforma busca resolver:

| Antes | Com a plataforma |
|---|---|
| Cada sensor era configurado individualmente | 📡 Cadastro e controle de todos os sensores em um só lugar |
| O sistema ficava mais lento a cada novo sensor | ⚙️ Recebimento das leituras separado, que pode crescer de forma independente |
| Só era possível ver a temperatura atual | 📈 Histórico de temperaturas de cada sensor |
| Ninguém era avisado de temperaturas fora do limite | 🔔 Alertas ao atingir a temperatura máxima ou mínima (por enquanto, registrados no log) |

## 🧩 Como funciona

1. O sensor é **cadastrado** e **ativado**.
2. Ele passa a **enviar temperaturas** para a plataforma.
3. Cada leitura entra no **histórico** e atualiza a última temperatura do sensor.
4. Se a temperatura atingir um limite definido, a plataforma gera um **alerta**.

```mermaid
flowchart LR
    U([Usuário]) -->|Cadastra e ativa sensores| DM[📡 Device Management]
    S([Sensores]) -->|Enviam temperaturas| TP[⚙️ Temperature Processing]
    DM -->|Ativa o monitoramento| TM[📈 Temperature Monitoring]
    TP -->|RabbitMQ| TM
    U -->|Consulta histórico e define alertas| TM
```

Cada serviço tem o seu próprio repositório, com um README detalhado:

| Serviço | O que faz | Endereço local |
|---|---|---|
| 📡 [Device Management](https://github.com/cadugr/ems-algasensors-device-management) | Cadastra, ativa e desativa os sensores | `http://localhost:8080` |
| ⚙️ [Temperature Processing](https://github.com/cadugr/ems-algasensors-temperature-processing) | Recebe as temperaturas dos sensores | `http://localhost:8081` |
| 📈 [Temperature Monitoring](https://github.com/cadugr/ems-algasensors-temperature-monitoring) | Guarda o histórico e verifica os alertas | `http://localhost:8082` |

## ✅ Pré-requisitos

- **Git**
- **JDK 21**
- **Docker** com Docker Compose

## 📥 Como baixar

Este repositório reúne os três serviços como submodules do Git. Um único comando baixa tudo.

**Com chave SSH cadastrada no GitHub:**

```bash
git clone --recurse-submodules git@github.com:cadugr/algasensors-platform.git
```

**Sem chave SSH:**

```bash
git -c url."https://github.com/".insteadOf="git@github.com:" clone --recurse-submodules https://github.com/cadugr/algasensors-platform.git
```

Depois, entre na pasta do projeto:

```bash
cd algasensors-platform
```

> 💡 Já clonou e as pastas em `microservices` estão vazias? Execute `git submodule update --init` (requer a chave SSH).

## 🐳 Infraestrutura com Docker

O [`docker-compose.yml`](docker-compose.yml) reúne toda a infraestrutura:

| Serviço no Compose | O que é | Necessário? | Painel |
|---|---|---|---|
| `algasensors-rabbitmq` | 🐇 RabbitMQ, que leva as temperaturas de um serviço ao outro | **Sim** | `http://localhost:15672` |
| `sonarqube` | 🔍 SonarQube, para analisar a qualidade do código | Opcional | `http://localhost:9000` |

O RabbitMQ usa as portas `5672` (serviços) e `15672` (painel). O usuário e a senha do painel estão no próprio `docker-compose.yml` e servem só para desenvolvimento.

O banco de dados não precisa de Docker: cada serviço que grava dados usa o H2, que roda junto com ele.

## 🚀 Como iniciar

**1. Inicie o RabbitMQ**, na raiz do projeto:

```bash
docker compose up -d algasensors-rabbitmq
```

> 💡 Para iniciar também o SonarQube, execute `docker compose up -d`, sem o nome do serviço.

**2. Inicie os serviços**, cada um em um terminal, a partir da raiz do projeto e **nesta ordem**:

```bash
cd microservices/temperature-processing && ./gradlew bootRun
```

```bash
cd microservices/temperature-monitoring && ./gradlew bootRun
```

```bash
cd microservices/device-management && ./gradlew bootRun
```

Espere cada serviço terminar de iniciar antes de passar ao próximo. No Windows, use `gradlew.bat` no lugar de `./gradlew`.

> 💡 A ordem importa quando o RabbitMQ é novo: o Temperature Processing cria nele um recurso de que o Temperature Monitoring precisa.

**3. Para encerrar**, use `Ctrl+C` em cada terminal e pare os containers:

```bash
docker compose stop
```

> ⚠️ Prefira `stop` a `docker compose down`: com `down`, as filas e as mensagens pendentes são perdidas.

**SonarQube (opcional):**

```bash
docker compose up -d sonarqube
```

## 📘 Documentação

- 📐 [Design Doc e diagrama da arquitetura](docs), com as decisões do projeto
- 📡 [README do Device Management](https://github.com/cadugr/ems-algasensors-device-management#readme)
- ⚙️ [README do Temperature Processing](https://github.com/cadugr/ems-algasensors-temperature-processing#readme)
- 📈 [README do Temperature Monitoring](https://github.com/cadugr/ems-algasensors-temperature-monitoring#readme)
