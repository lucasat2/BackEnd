# Aula 5: Rotas e Métodos HTTP
Status: Não iniciada
# 🚀 Aula 5 — Rotas e Métodos HTTP
## 🎯 Objetivo da aula
Nesta aula, você vai entender como uma API recebe diferentes tipos de requisições.

Ao final, você vai saber usar:

✅ GET

✅ POST

✅ PUT

✅ PATCH

✅ DELETE

✅ req.params

✅ req.query

✅ req.body

✅ status codes básicos

# 1. O que são rotas? 🔗
Rotas são os caminhos da sua API.

Exemplo:

```text
/produtos
/alunos
/pedidos
/login
```

Cada rota representa uma ação no sistema.

Exemplo em uma loja online:

```text
GET /produtos
```

Significa:

```text
Buscar todos os produtos.
```

Já esta rota:

```text
POST /produtos
```

Significa:

```text
Cadastrar um novo produto.
```

# 2. Métodos HTTP 📦
Os métodos HTTP dizem o que você quer fazer com os dados.

Os principais são:

CRUD

create, read, update, delete

# 3. Criando a base do projeto ⚙️
Use o projeto da aula anterior.

Seu arquivo src/server.js deve começar assim:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

A linha abaixo é muito importante:

```javascript
app.use(express.json());
```

Ela permite que sua API receba dados em formato JSON no corpo da requisição.

# 4. Criando uma lista de produtos 🛒
Antes das rotas, crie um array simulando um banco de dados:

```javascript
const produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120,
    categoria: "Informática"
  },
  {
    id: 2,
    nome: "Teclado Mecânico",
    preco: 250,
    categoria: "Informática"
  },
  {
    id: 3,
    nome: "Cadeira Gamer",
    preco: 900,
    categoria: "Móveis"
  }
];
```

Por enquanto, esse array será nosso “banco de dados temporário”.

# 5. GET — Listar dados 🔍
O método GET é usado para buscar informações.
## Exemplo: listar produtos
```javascript
app.get("/produtos", (req, res) => {
  res.json(produtos);
});
```

Teste no navegador ou Postman:

```text
http://localhost:3000/produtos
```

Resposta esperada:

```json
[
  {
    "id": 1,
    "nome": "Mouse Gamer",
    "preco": 120,
    "categoria": "Informática"
  }
]
```

# 6. GET com params — Buscar por ID 🎯
Às vezes você não quer listar tudo.

Você quer buscar um item específico.

Exemplo:

```text
GET /produtos/2
```

Isso significa:

```text
Buscar o produto com ID 2.
```

Crie a rota:

```javascript
app.get("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  res.json(produto);
});
```

Teste:

```text
http://localhost:3000/produtos/2
```

Resposta esperada:

```json
{
  "id": 2,
  "nome": "Teclado Mecânico",
  "preco": 250,
  "categoria": "Informática"
}
```

# 7. O que é req.params? 🧠
req.params pega valores que vêm na URL da rota.

Nesta rota:

```javascript
app.get("/produtos/:id", ...)
```

O :id é um parâmetro.

Se você acessa:

```text
/produtos/3
```

Então:

```text
req.params.id
```

vai valer:

```text
3
```

Como ele vem em formato de texto, usamos:

```text
Number(req.params.id)
```

para transformar em número.

# 8. GET com query — Filtros na URL 🔎
req.query pega filtros enviados depois do ?.

Exemplo:

```text
GET /produtos?categoria=Informática
```

Isso significa:

```text
Buscar produtos da categoria Informática.
```

Crie esta rota:

```javascript
app.get("/buscar-produtos", (req, res) => {
  const {categoria} = req.query;

  if (!categoria) {
    return res.json(produtos);
  }

  const produtosFiltrados = produtos.filter(
    (produto) => produto.categoria === categoria
  );

  res.json(produtosFiltrados);
});
```

Teste:

```text
http://localhost:3000/buscar-produtos?categoria=Informática
```

Resposta esperada:

```json
[
  {
    "id": 1,
    "nome": "Mouse Gamer",
    "preco": 120,
    "categoria": "Informática"
  },
  {
    "id": 2,
    "nome": "Teclado Mecânico",
    "preco": 250,
    "categoria": "Informática"
  }
]
```

# 9. Diferença entre params e query ⚖️
Use params quando o dado faz parte da rota principal.

Exemplo:

```text
/produtos/1
```

Use query quando o dado é um filtro ou busca.

Exemplo:

```text
/produtos?categoria=Informática
/produtos?search=mouse
/produtos?page=1
```

Resumo:

```text
params = identificar um recurso específico
query = filtrar, buscar ou paginar dados
```

# 10. POST — Criar dados ➕
O método POST é usado para cadastrar uma nova informação.

Exemplo:

```text
POST /produtos
```

Significa:

```text
Criar um novo produto.
```

Crie a rota:

```javascript
app.post("/produtos", (req, res) => {
  const { nome, preco, categoria } = req.body;

  if (!nome || !preco || !categoria) {
    return res.status(400).json({
      erro: "Nome, preço e categoria são obrigatórios."
    });
  }

	  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria
  };

  produtos.push(novoProduto);

  res.status(201).json(novoProduto);
});
```

# 11. O que é req.body? 📥
req.body pega os dados enviados no corpo da requisição.

No Postman, você deve enviar um JSON assim:

```json
{
  "nome": "Headset Gamer",
  "preco": 180,
  "categoria": "Informática"
}
```

A API recebe esses dados aqui:

```javascript
const { nome, preco, categoria } = req.body;
```

# 12. PUT — Atualizar dados ✏️
O método PUT é usado para atualizar um item.

Exemplo:

```text
PUT /produtos/1
```

Significa:

```text
Atualizar o produto com ID 1.
```

Crie a rota:

```javascript
app.put("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);
  const { nome, preco, categoria } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  produto.nome = nome;
  produto.preco = preco;
  produto.categoria = categoria;

  res.json(produto);
});
```

No Postman, envie:

```json
{
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática"
}
```

# 13. PATCH — Atualizar parte do dado 🩹
O método PATCH é usado quando você quer alterar apenas uma parte do item.

Exemplo:

```text
PATCH /produtos/1/preco
```

Significa:

```text
Atualizar apenas o preço do produto.
```

Crie a rota:

```javascript
app.patch("/produtos/:id/preco", (req, res) => {
  const id = Number(req.params.id);
  const { preco } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  if (!preco) {
    return res.status(400).json({ erro: "Preço é obrigatório." });
  }

  produto.preco = preco;

  res.json(produto);
});
```

No Postman, envie:

```json
{
  "preco": 99
}
```

# 14. DELETE — Remover dados 🗑️
O método DELETE é usado para remover uma informação.

Exemplo:

```sql
DELETE /produtos/1
```

Significa:

```text
Deletar o produto com ID 1.
```

Crie a rota:

```javascript
app.delete("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const index = produtos.findIndex((item) => item.id === id);

  if (index === -1) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  produtos.splice(index, 1);

  res.json({ mensagem: "Produto deletado com sucesso." });
});
```

# 15. Status codes importantes 🚦
Status codes são códigos que indicam o resultado da requisição.

Os principais para começar:

Exemplos:

```text
res.status(201).json(novoProduto);
```

```text
res.status(404).json({ erro: "Produto não encontrado." });
```

```text
res.status(400).json({ erro: "Nome é obrigatório." });
```

# 16. Código completo da aula ✅
```javascript
const express = require("express");

const app = express();

app.use(express.json());

const produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120,
    categoria: "Informática"
  },
  {
    id: 2,
    nome: "Teclado Mecânico",
    preco: 250,
    categoria: "Informática"
  },
  {
    id: 3,
    nome: "Cadeira Gamer",
    preco: 900,
    categoria: "Móveis"
  }
];

app.get("/produtos", (req, res) => {
  res.json(produtos);
});

app.get("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  res.json(produto);
});

app.get("/buscar-produtos", (req, res) => {
  const { categoria } = req.query;

  if (!categoria) {
    return res.json(produtos);
  }

  const produtosFiltrados = produtos.filter(
    (produto) => produto.categoria === categoria
  );

  res.json(produtosFiltrados);
});

app.post("/produtos", (req, res) => {
  const { nome, preco, categoria } = req.body;

  if (!nome || !preco || !categoria) {
    return res.status(400).json({
      erro: "Nome, preço e categoria são obrigatórios."
    });
  }

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria
  };

  produtos.push(novoProduto);

  res.status(201).json(novoProduto);
});

app.put("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);
  const { nome, preco, categoria } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  produto.nome = nome;
  produto.preco = preco;
  produto.categoria = categoria;

  res.json(produto);
});

app.patch("/produtos/:id/preco", (req, res) => {
  const id = Number(req.params.id);
  const { preco } = req.body;

  const produto = produtos.find((item) => item.id === id);

  if (!produto) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  if (!preco) {
    return res.status(400).json({ erro: "Preço é obrigatório." });
  }

  produto.preco = preco;

  res.json(produto);
});

app.delete("/produtos/:id", (req, res) => {
  const id = Number(req.params.id);

  const index = produtos.findIndex((item) => item.id === id);

  if (index === -1) {
    return res.status(404).json({ erro: "Produto não encontrado." });
  }

  produtos.splice(index, 1);

  res.json({ mensagem: "Produto deletado com sucesso." });
});

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

# 17. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ GET busca dados

✅ POST cria dados

✅ PUT atualiza dados

✅ PATCH atualiza parte dos dados

✅ DELETE remove dados

✅ req.params pega dados da URL

✅ req.query pega filtros da URL

✅ req.body pega dados enviados no corpo da requisição

✅ status codes ajudam a comunicar o resultado da API

# 🧪 Exercícios
## Exercício 1 — Criar rota de alunos 🎓
Crie um array de alunos:

```javascript
const alunos = [
  { id: 1, nome: "Ana", email: "ana@email.com", curso: "Node.js" },
  { id: 2, nome: "Carlos", email: "carlos@email.com", curso: "React" },
  { id: 3, nome: "Mariana", email: "mariana@email.com", curso: "Python" }
];
```

Crie as rotas:

```text
GET /alunos
GET /alunos/:id
```

Regras:

se encontrar o aluno, retornar os dados
se não encontrar, retornar status 404

## Exercício 2 — Cadastrar aluno ➕
Crie a rota:

```text
POST /alunos
```

Ela deve receber:

```json
{
  "nome": "Lucas",
  "email": "lucas@email.com",
  "curso": "Node.js"
}
```

Regras:

nome, email e curso são obrigatórios
se faltar algum campo, retornar status 400
se estiver tudo certo, cadastrar o aluno e retornar status 201

## Exercício 3 — Atualizar e deletar aluno 🗑️
Crie as rotas:

```text
PUT /alunos/:id
DELETE /alunos/:id
```

Regras do PUT:

buscar aluno pelo ID
se não encontrar, retornar 404
se encontrar, atualizar nome, email e curso

Regras do DELETE:

buscar aluno pelo ID
se não encontrar, retornar 404
se encontrar, remover da lista
retornar mensagem de sucesso
