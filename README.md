# API REST de gestão de tarefas
App simples com CRUD para gestão de tarefas através de pedidos (requests).

## Funcionalidades
- cria tarefas
- mostra tarefas
- altera tarefas
- elimina tarefas

## Tecnologias usadas
Node.js, Express, JavaScript

## Pré-requisitos
Node v24.22.1
As dependências (Express) são instaladas no passo seguinte

## Como correr
```
1. git clone https://github.com/Tommy13122004/node_e_express.git
2. cd <nome-da-pasta-do-projeto>
3. npm install
4. node index.js
```
A API fica disponiíel no endereço http://localhost:3000/tarefas

## Que rotas tem

### GET /

Devolve uma mensagem de boas-vindas

**Respostas:**
- 200: "Olá, servidor"

### GET /tarefas

Mostra as tarefas existentes

**Respostas:**
- 200: { "titulo": "tarefa 1" }

### GET /tarefas/:id

Devolve a tarefa com o id indicado

**Respostas:**
- 200: { "titulo": "tarefa 1" }
- 400: O id tem de ser um número
- 404: Tarefa não encontrada

### POST /tarefas

Cria a tarefa
Nota: O pedido tem de ser JSON com um campo "titulo".
ex: { "titulo": "tarefa 1" }

**Respostas:**
- 201: { "titulo": "tarefa 1" }
- 400: Pedido mal feito

### DELETE /tarefas/:id

Elimina a tarefa pelo id

**Respostas:**

- 204
- 400: O id tem de ser um número
- 404: Tarefa não encontrada

### PUT /tarefas/:id

Altera o titulo da tarefa

Nota: O pedido tem de ser JSON com um campo "titulo".
ex: { "titulo": "tarefa 1" }

- 200: { "titulo": "tarefa 1" }
- 400: Pedido mal feito
- 404: Tarefa não encontrada

## Limitações

Os dados ficam em memória e perdem-se quando o servidor reinicia.