# Biblioteca REST API (Node.js + Express)

API simples de gerenciamento de biblioteca com autenticação JWT, catálogo de livros e empréstimos.

## 🧩 Visão geral

- Cadastro e login de usuários (`/auth/register`, `/auth/login`)
- Gerenciamento de livros (`/api/books`) com CRUD completo
- Empréstimo e devolução de livros (`/api/loans`)
- Middleware de autenticação JWT (`/middlewares/auth-middleware.js`)
- Tratamento de erros personalizado (`/middlewares/error-middleware.js`)
- Dados mantidos em memória (arrays em `src/models/*`)

## 🚀 Tecnologias

- Node.js
- Express
- jsonwebtoken
- bcrypt
- uuid
- dotenv

## ⚙️ Instalação

```bash
git clone <repo-url>
cd projeto-final
npm install
```

Crie `.env` a partir do `.env.example` com pelo menos:

```
PORT=3000
JWT_KEY=supersecretkey
```

## ▶️ Executando

```bash
npm start
```

A API será executada em `http://localhost:3000`.

## 📚 Endpoints

### Auth
- `POST /auth/register` - cria usuário
  - body: `{ name, email, password }`
- `POST /auth/login` - emite token
  - body: `{ email, password }`
- `GET /auth/test` - validação JWT (header `Authorization: Bearer <token>`)

### Livros
- `GET /api/books` - lista livros (id + title)
- `GET /api/books/:id` - detalhes do livro
- `POST /api/books` - novo livro
  - body: `{ title, author, quantityAvailable }`
- `PUT /api/books/:id` - atualiza livro parcialmente
- `DELETE /api/books/:id` - remove livro

### Empréstimos
- `GET /api/loans` - lista empréstimos
- `GET /api/loans/:id` - empréstimo por id
- `POST /api/loans` - cria empréstimo (requer JWT)
  - body: `{ bookId }`
- `POST /api/loans/:id/return` - devolve empréstimo

## 🛠️ Arquitetura do código

- `src/index.js` - ponto de entrada
- `src/routes` - rotas de API e autenticação
- `src/controllers` - regras de negócio
- `src/models` - camada de dados (em memória)
- `src/middlewares` - autenticação e gerenciamento de erros

## 🧪 Teste manual com cURL

1. Registrar usuário:

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Teste","email":"teste@ex.com","password":"123456"}'
```

2. Login:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"teste@ex.com","password":"123456"}'
```

3. Criar empréstimo (token da resposta de login):

```bash
curl -X POST http://localhost:3000/api/loans \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"bookId":"1"}'
```

## 📝 Observações

- Persistência não é permanente (reinício reinicia dados em memória).
- Ideal para POC ou aprendizado de auth + CRUD.
- Pode ser estendido com banco de dados (MongoDB/SQL) e testes.
