# Aula 6: CRUD em memória com Node JS e Express
Status: Não iniciada
# 🚀 Aula 6 — CRUD em Memória com Node.js e Express
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai criar um CRUD completo usando Express e um array como banco de dados temporário.

Ao final, você vai saber:

✅ o que é CRUD

✅ criar dados com POST

✅ listar dados com GET

✅ buscar dados por ID

✅ atualizar dados com PUT

✅ deletar dados com DELETE

✅ validar campos obrigatórios

✅ retornar erros corretamente

# 1. O que é CRUD? 🧱
CRUD é a base da maioria dos sistemas.

CRUD significa:

Exemplo em uma loja:

```text
Criar produto
Listar produtos
Buscar produto por ID
Atualizar produto
Deletar produto
```

Esse tipo de funcionalidade aparece muito em testes práticos para vagas júnior.

# 2. O que você vai construir? 🛒
Você vai criar uma API de produtos com estas rotas:

```text
GET /produtos
GET /produtos/:id
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
```

Por enquanto, os dados ficarão salvos em um array.

Isso significa que, quando o servidor reiniciar, os dados voltam ao estado inicial.

Mais para frente, vamos trocar esse array por banco de dados.

# 3. Preparando o projeto ⚙️
Use o mesmo projeto das aulas anteriores.

No arquivo src/server.js, comece com:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

A linha abaixo permite que sua API receba JSON:

```javascript
app.use(express.json());
```

# 4. Criando o banco temporário 📦
Acima das rotas, crie um array de produtos:

```javascript
let produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120,
    categoria: "Informática",
    estoque: 10
  },
  {
    id: 2,
    nome: "Teclado Mecânico",
    preco: 250,
    categoria: "Informática",
    estoque: 5
  },
  {
    id: 3,
    nome: "Cadeira Gamer",
    preco: 900,
    categoria: "Móveis",
    estoque: 2
  }
];
```

Usamos let porque a lista será alterada durante o CRUD.

# 5. READ — Listar todos os produtos 🔍
A primeira rota será para listar todos os produtos.

```javascript
app.get("/produtos", (req, res) => {
  res.json(produtos);
});
```

Teste no navegador ou Postman:

```text
GET http://localhost:3000/produtos
```

Resposta esperada:

```json
[
  {
    "id": 1,
    "nome": "Mouse Gamer",
    "preco": 120,
    "categoria": "Informática",
    "estoque": 10
  }
]
```

# 6. READ — Buscar produto por ID 🎯
Agora vamos buscar um produto específico.

```javascript
app.get("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produto);
});
```

Teste:

```text
GET http://localhost:3000/produtos/1
```

Se existir, retorna o produto.

Se não existir:

```json
{
  "erro": "Produto não encontrado."
}
```

# 7. CREATE — Criar novo produto ➕
Agora vamos criar um produto.

```javascript
app.post("/produtos", (req, res) => {
  const { nome, preco, categoria, estoque } = req.body;

  if (!nome || !preco || !categoria || estoque === undefined) {
    return res.status(400).json({
      erro: "Nome, preço, categoria e estoque são obrigatórios."
    });
  }

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria,
    estoque
  };

  produtos.push(novoProduto);

  res.status(201).json(novoProduto);
});
```

No Postman, envie:

```text
POST http://localhost:3000/produtos
```

Body JSON:

```json
{
  "nome": "Headset Gamer",
  "preco": 180,
  "categoria": "Informática",
  "estoque": 8
}
```

Resposta esperada:

```json
{
  "id": 4,
  "nome": "Headset Gamer",
  "preco": 180,
  "categoria": "Informática",
  "estoque": 8
}
```

# 8. Por que usamos estoque === undefined? 🧠
No JavaScript, o número 0 pode ser entendido como falso.

Se você fizer assim:

```text
if (!estoque) {
  // erro
}
```

Um produto com estoque 0 cairia no erro, mesmo sendo um valor válido.

Por isso usamos:

```text
estoque === undefined
```

Assim, o estoque pode ser 0, mas não pode ficar sem ser enviado.

# 9. Validação simples de preço e estoque ✅
Vamos melhorar a rota de criação.

Preço não pode ser menor ou igual a zero.

Estoque não pode ser negativo.

```javascript
app.post("/produtos", (req, res) => {
  const { nome, preco, categoria, estoque } = req.body;

  if (!nome || !preco || !categoria || estoque === undefined) {
    return res.status(400).json({
      erro: "Nome, preço, categoria e estoque são obrigatórios."
    });
  }

  if (preco <= 0) {
    return res.status(400).json({
      erro: "O preço deve ser maior que zero."
    });
  }

  if (estoque < 0) {
    return res.status(400).json({
      erro: "O estoque não pode ser negativo."
    });
  }

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria,
    estoque
  };

  produtos.push(novoProduto);

  res.status(201).json(novoProduto);
});
```

Esse tipo de validação é muito comum no mercado.

# 10. UPDATE — Atualizar produto ✏️
Agora vamos atualizar um produto existente.

```javascript
app.put("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);
  const { nome, preco, categoria, estoque } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  if (!nome || !preco || !categoria || estoque === undefined) {
    return res.status(400).json({
      erro: "Nome, preço, categoria e estoque são obrigatórios."
    });
  }

  if (preco <= 0) {
    return res.status(400).json({
      erro: "O preço deve ser maior que zero."
    });
  }

  if (estoque < 0) {
    return res.status(400).json({
      erro: "O estoque não pode ser negativo."
    });
  }

  produto.nome = nome;
  produto.preco = preco;
  produto.categoria = categoria;
  produto.estoque = estoque;

  res.json(produto);
});
```

Teste:

```text
PUT http://localhost:3000/produtos/1
```

Body JSON:

```json
{
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 15
}
```

Resposta esperada:

```json
{
  "id": 1,
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 15
}
```

# 11. DELETE — Deletar produto 🗑️
Agora vamos deletar um produto.

```javascript
app.delete("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produtoExiste = produtos.some((item) => item.id === id);

  if (!produtoExiste) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  produtos = produtos.filter((item) => item.id !== id);

  res.json({
    mensagem: "Produto deletado com sucesso."
  });
});
```

Teste:

```sql
DELETE http://localhost:3000/produtos/1
```

Resposta esperada:

```json
{
  "mensagem": "Produto deletado com sucesso."
}
```

# 12. Diferença entre find, some e filter 🔎
Você usou três métodos importantes nesta aula.
## find
Busca um item específico.

```javascript
const produto = produtos.find((item) => item.id === id);
```

Use quando você precisa retornar ou alterar um item.

## some
Verifica se algum item existe.

```javascript
const produtoExiste = produtos.some((item) => item.id === id);
```

Use quando você só precisa saber se existe ou não.

## filter
Cria uma nova lista filtrada.

```text
produtos = produtos.filter((item) => item.id !== id);
```

Use quando você quer remover ou filtrar itens.

# 13. Código completo da aula ✅
```javascript
const express = require("express");

const app = express();

app.use(express.json());

let produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120,
    categoria: "Informática",
    estoque: 10
  },
  {
    id: 2,
    nome: "Teclado Mecânico",
    preco: 250,
    categoria: "Informática",
    estoque: 5
  },
  {
    id: 3,
    nome: "Cadeira Gamer",
    preco: 900,
    categoria: "Móveis",
    estoque: 2
  }
];

app.get("/produtos", (req, res) => {
  res.json(produtos);
});

app.get("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produto);
});

app.post("/produtos", (req, res) => {
  const { nome, preco, categoria, estoque } = req.body;

  if (!nome || !preco || !categoria || estoque === undefined) {
    return res.status(400).json({
      erro: "Nome, preço, categoria e estoque são obrigatórios."
    });
  }

  if (preco <= 0) {
    return res.status(400).json({
      erro: "O preço deve ser maior que zero."
    });
  }

  if (estoque < 0) {
    return res.status(400).json({
      erro: "O estoque não pode ser negativo."
    });
  }

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria,
    estoque
  };

  produtos.push(novoProduto);

  res.status(201).json(novoProduto);
});

app.put("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);
  const { nome, preco, categoria, estoque } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  if (!nome || !preco || !categoria || estoque === undefined) {
    return res.status(400).json({
      erro: "Nome, preço, categoria e estoque são obrigatórios."
    });
  }

  if (preco <= 0) {
    return res.status(400).json({
      erro: "O preço deve ser maior que zero."
    });
  }

  if (estoque < 0) {
    return res.status(400).json({
      erro: "O estoque não pode ser negativo."
    });
  }

  produto.nome = nome;
  produto.preco = preco;
  produto.categoria = categoria;
  produto.estoque = estoque;

  res.json(produto);
});

app.delete("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produtoExiste = produtos.some((item) => item.id === id);

  if (!produtoExiste) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  produtos = produtos.filter((item) => item.id !== id);

  res.json({
    mensagem: "Produto deletado com sucesso."
  });
});

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

# 14. Como testar no Postman 🧪
Teste as rotas nesta ordem:
## 1. Listar produtos
```text
GET http://localhost:3000/produtos
```

## 2. Buscar produto por ID
```text
GET http://localhost:3000/produtos/1
```

## 3. Criar produto
```text
POST http://localhost:3000/produtos
```

Body:

```json
{
  "nome": "Headset Gamer",
  "preco": 180,
  "categoria": "Informática",
  "estoque": 8
}
```

## 4. Atualizar produto
```text
PUT http://localhost:3000/produtos/1
```

Body:

```json
{
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 15
}
```

## 5. Deletar produto
```sql
DELETE http://localhost:3000/produtos/1
```

# 15. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ CRUD é criar, listar, atualizar e deletar

✅ GET /produtos lista dados

✅ GET /produtos/:id busca por ID

✅ POST /produtos cria dados

✅ PUT /produtos/:id atualiza dados

✅ DELETE /produtos/:id deleta dados

✅ validações evitam dados inválidos

✅ status 400 indica erro nos dados enviados

✅ status 404 indica item não encontrado

✅ status 201 indica criação com sucesso

# 🧪 Exercícios
## Exercício 1 — CRUD de alunos 🎓
Crie um array de alunos:

```javascript
let alunos = [
  {
    id: 1,
    nome: "Ana",
    email: "ana@email.com",
    curso: "Node.js",
    ativo: true
  }
];
```

Crie as rotas:

```text
GET /alunos
GET /alunos/:id
POST /alunos
PUT /alunos/:id
DELETE /alunos/:id
```

Campos obrigatórios no cadastro:

```text
nome
email
curso
ativo
```

## Exercício 2 — Validação de aluno ✅
Na rota POST /alunos, crie estas validações:

nome é obrigatório
email é obrigatório
curso é obrigatório
ativo não pode ficar vazio
se faltar algum campo, retornar status 400

Exemplo de erro:

```json
{
  "erro": "Nome, email, curso e ativo são obrigatórios."
}
```

## Exercício 3 — CRUD de pedidos 🛒
Crie um array de pedidos:

```javascript
let pedidos = [
  {
    id: 1,
    cliente: "Carlos",
    produto: "Mouse Gamer",
    quantidade: 2,
    total: 240,
    status: "Pago"
  }
];
```

Crie as rotas:

```text
GET /pedidos
GET /pedidos/:id
POST /pedidos
PUT /pedidos/:id
DELETE /pedidos/:id
```

Validações:

cliente é obrigatório
produto é obrigatório
quantidade deve ser maior que zero
total deve ser maior que zero
status é obrigatório
