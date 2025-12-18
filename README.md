# Fault Tolerance com Microsserviços

Simulação de um sistema distribuído de compra de passagens aéreas, estruturado em microsserviços, com o objetivo de demonstrar a aplicação prática de padrões de **Tolerância a Falhas** e **Resiliência**.

O projeto ilustra como um sistema pode se proteger contra falhas em serviços dependentes (Omissão, Latência, Erros Internos e Indisponibilidade Total) utilizando a biblioteca **Resilience4j**.

## 🚀 Tecnologias Utilizadas

* **Java 17+**
* **Spring Boot 3**
* **Resilience4j** (Circuit Breaker, Retry, Fallback)
* **Docker & Docker Compose**
* **k6** (Testes de Carga e Pico)

<div align="center">
  <img loading="lazy" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/spring/spring-original.svg" height="50" width="62"/>
  <img loading="lazy" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-plain.svg" height="50" width="62"/>
  <img loading="lazy" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" height="50" width="62"/>
</div>

## 🐳 Arquitetura e Containers

A solução é composta por 4 serviços que rodam em containers isolados:

### 1. IMDTravel (Porta 8084)
* **Função:** Orquestrador principal. Recebe as requisições do usuário e se comunica com os demais serviços.
* **Resiliência:** Implementa os padrões de proteção (lado do cliente). Possui a flag `ft` para ativar/desativar a tolerância a falhas.

### 2. AirlinesHub (Porta 8081)
* **Função:** Hub de companhias aéreas (consulta e venda).
* **Falhas Simuladas:**
    * **Omissão:** Timeouts aleatórios na busca de voos.
    * **Latência:** Atrasos severos (> 5 segundos) no endpoint de venda.

### 3. Exchange (Porta 8082)
* **Função:** Provedor de taxas de câmbio (Dólar -> Real).
* **Falhas Simuladas:** Erros internos (HTTP 500) intermitentes.

### 4. Fidelity (Porta 8083)
* **Função:** Sistema de pontuação/fidelidade.
* **Falhas Simuladas:** Indisponibilidade total (Crash/Down).

---

## 🛡️ Estratégias de Tolerância a Falhas

Quando o parâmetro `ft=true` é ativado, o `IMDTravel` aplica os seguintes padrões:

| Serviço Alvo | Falha Simulada | Padrão (Pattern) | Comportamento Resiliente |
| :--- | :--- | :--- | :--- |
| **AirlinesHub** (Busca) | Timeout / Omissão | **Retry** (Retentativa) | Realiza novas tentativas com intervalo antes de falhar definitivamente. |
| **Exchange** | Erro 500 (Internal) | **Fallback** (Cache) | Em caso de erro, utiliza a média das últimas 10 cotações armazenadas em memória. |
| **AirlinesHub** (Venda) | Latência Alta (>2s) | **Circuit Breaker** | Monitora o tempo de resposta. Se exceder o limite, "abre o circuito" e rejeita novas requisições imediatamente (**Fail Fast - 503**) para proteger recursos. |
| **Fidelity** | Serviço Fora do Ar | **Degradação Graciosa** | A venda não é cancelada. O sistema ignora a falha pontual do bônus ou a enfileira para processamento futuro. |

---

## ⚙️ Como Executar

### Pré-requisitos
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/)

### Passos

1.  Na raiz do projeto, construa as imagens e inicie os containers:
    ```bash
    docker compose up --build
    ```

2.  Aguarde até que todos os serviços estejam iniciados.

3.  Para encerrar a execução:
    ```bash
    docker compose down
    ```

---

## 🔌 API - Realizar Compra

**Endpoint:** `POST /imdtravel/buyTicket`

### Parâmetros
* `flight`: Código do voo.
* `day`: Data do voo (AAAA-MM-DD).
* `user`: Identificador do usuário.
* `ft`: **(Critical)** `true` para ativar tolerância a falhas, `false` para desativar.

### Exemplos de Requisição (cURL)

**1. Compra com Proteção (Resiliente):**
```bash
curl -X POST "http://localhost:8084/imdtravel/buyTicket?flight=TP-008&day=2025-11-10&user=dev&ft=true"
```

**1. Compra sem Proteção (Vulnerável):**
```bash
curl -X POST "http://localhost:8084/imdtravel/buyTicket?flight=TP-008&day=2025-11-10&user=dev&ft=false"
```

## 📊 Testes (k6)
O projeto utiliza o k6 para validar a eficácia das estratégias sob estresse.

### Executando um Teste de Pico
Certifique-se de ter o k6 instalado.

Navegue até a pasta dos scripts (ex: load-tests/ ou raiz):

```bash
k6 run teste-pico.js
```

O relatório dos testes pode ser gerado na pasta raiz após a execução.
