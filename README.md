# 📝 Teste Prático de NestJS: Gerenciamento de Pedidos e Controle de Concorrência

Este teste prático avalia a capacidade de construir uma API RESTful funcional com **NestJS**, focada em um caso de uso comum: **criação de pedidos** e **controle de concorrência** em alterações de status.

O objetivo principal é garantir que o status de um pedido não possa ser alterado simultaneamente por diferentes usuários para o mesmo novo status, prevenindo duplicações e estados inconsistentes.

---

## 🚀 Requisitos e Setup

1.  **Framework:** **NestJS** (TypeScript).
2.  **Banco de Dados:** SQLite ou PostgreSQL. Use um **ORM** como **TypeORM** ou **Prisma**.
3.  **Estrutura:** Crie uma aplicação modular com os módulos `Order` e `User` (o módulo `User` pode ser simplificado, apenas para fins de simulação de ID de usuário).
4.  **Autenticação/Autorização:** Não é necessário implementar o fluxo completo. Use um **cabeçalho HTTP** simples (`X-User-ID`) para simular o usuário que realiza a operação.
5.  Não deve ser usado nenhum assistente de IA para autocomplete

---

## 🎯 Tarefas

### 1. Criação da Estrutura Básica

Crie os modelos (entidades) e módulos necessários:

-   **Modelo `User` (Simulado):**

    -   `id` (UUID ou Integer)

-   **Modelo `Order` (Pedido):**

    -   `id` (UUID ou Integer)
    -   `itemDescription` (String, e.g., "Notebook Pro")
    -   `quantity` (Number)
    -   `currentStatus` (String, e.g., 'PENDING', 'PROCESSING', 'SHIPPED', 'DELIVERED', 'CANCELLED')
    -   `createdAt` (Date)
    -   `updatedAt` (Date)

-   **Service & Controller:** Implemente o CRUD básico para pedidos (`POST /orders` para criar e `GET /orders/:id` para buscar).

### 2. Implementação do Controle de Status (Ponto Principal)

Crie um endpoint para alterar o status de um pedido.

-   **Endpoint:** `PATCH /orders/:id/status`
-   **Corpo da Requisição:**
    ```json
    {
        "newStatus": "PROCESSING"
    }
    ```
-   **Header Simulado:**
    ```
    X-User-ID: 1
    ```

#### Regra de Concorrência (Prevenção de Duplicidade de Status):

A API deve garantir que:

1.  Apenas um usuário por vez possa alterar o status de um pedido para um **novo** valor.
2.  Se dois usuários (`User A` e `User B`) tentarem alterar o status do `Pedido 123` de `PENDING` para `PROCESSING` **quase simultaneamente**:
    -   A primeira requisição (e.g., de `User A`) deve **prosseguir** e atualizar o status para `PROCESSING`.
    -   A segunda requisição (e.g., de `User B`) deve ser **rejeitada** com um erro (`409 Conflict` ou `400 Bad Request`), informando que o status já foi alterado ou que o registro já foi atualizado por outro usuário.

---

## ✅ Critérios de Avaliação

| Critério                     | Descrição                                                                                | Peso       |
| :--------------------------- | :--------------------------------------------------------------------------------------- | :--------- |
| **Estrutura NestJS**         | Uso correto de módulos, _controllers_, _services_, **injeção de dependência** e _pipes_. | Alto       |
| **Modelagem de Dados**       | Adequação dos modelos e uso de **DTOS** para requisições.                                | Médio      |
| **Controle de Concorrência** | Implementação robusta e correta da regra de bloqueio para a alteração de status.         | **Máximo** |
| **Tratamento de Erros**      | Uso de **Exceções HTTP** apropriadas (e.g., `NotFoundException`, `ConflictException`).   | Médio      |
| **Qualidade do Código**      | Código limpo, legível, com tipagem forte e boas práticas de TypeScript.                  | Alto       |

---

## 🧪 Teste de Validação (Simulação)

Descreva como você faria o teste de concorrência. Se possível, inclua um _script_ simples que simule duas requisições `PATCH` quase simultâneas para o mesmo pedido.

**Exemplo de Simulação de Concorrência:**

1.  Crie um `Pedido 1` com status `PENDING`.

    1.1. Dispare as seguintes requisições **ao mesmo tempo**:

    -   **Requisição 1:** `PATCH /orders/1/status` (Header: `X-User-ID: 1`, Body: `{"newStatus": "PROCESSING"}`)
    -   **Requisição 2:** `PATCH /orders/1/status` (Header: `X-User-ID: 2`, Body: `{"newStatus": "PROCESSING"}`)

    1.2. **Resultado Esperado:**
    -   Uma requisição retorna **`200 OK`** e o status do pedido é `PROCESSING`.
    -   A outra requisição retorna **`4xx (e.g., 409 Conflict)`** com uma mensagem de erro clara, e o status do pedido permanece em `PROCESSING`.

1.  Crie um `Pedido 2` com status `PENDING`.

    1.1. Dispare as seguintes requisições **ao mesmo tempo**:

    -   **Requisição 1:** `PATCH /orders/1/status` (Header: `X-User-ID: 1`, Body: `{"newStatus": "PROCESSING"}`)
    -   **Requisição 2:** `PATCH /orders/1/status` (Header: `X-User-ID: 2`, Body: `{"newStatus": "PENDING"}`)

    1.2. **Resultado Esperado:**
    -   Uma requisição retorna **`200 OK`** e o status do pedido é `PROCESSING`.
    -   A outra requisição retorna **`4xx (e.g., 400 Bad request)`** com uma mensagem de erro clara, e o status do pedido permanece em `PROCESSING`.

---

## ⏰ Duração Sugerida

-   **Tempo Máximo:** 1 horas. (Nada feito após esse periodo será considerado)