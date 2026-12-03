# Aula 7: Organização de um Projeto
Status: Não iniciada
# 🚀 Aula 7 — Organização Profissional do Projeto
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai aprender a organizar uma API Node.js de forma mais profissional.

Ao final, você vai saber:

✅ por que não deixar tudo no server.js

✅ separar rotas, controllers e services

✅ criar uma estrutura de pastas simples

✅ deixar o código mais fácil de manter

✅ preparar o projeto para crescer

# 1. O problema de deixar tudo no server.js ⚠️
Nas aulas anteriores, colocamos tudo dentro do arquivo server.js.

Isso funcionou porque o projeto ainda era pequeno.

Mas, em um projeto real, isso vira bagunça rápido.

Imagine um sistema com:

produtos
alunos
pedidos
usuários
login
pagamentos
certificados

Se tudo ficar no mesmo arquivo, o código fica difícil de:

ler
corrigir
testar
reaproveitar
trabalhar em equipe

Por isso, no mercado, você precisa separar responsabilidades.

# 2. O que significa separar responsabilidades? 🧠
Separar responsabilidades significa que cada parte do projeto tem uma função clara.

Nesta aula, vamos usar três camadas simples:

```text
routes = define os caminhos da API
controllers = recebe requisição e envia resposta
services = concentra a regra de negócio
```

# 3. Diferença entre routes, controllers e services 🧩
## Routes
As rotas definem os caminhos da API.

Exemplo:

```text
GET /produtos
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
```

A rota não deve ter muita lógica.

Ela só conecta o caminho ao controller.

## Controllers
O controller recebe a requisição e envia a resposta.

Ele lida com:

req
res
status code
resposta JSON

Exemplo:

```javascript
function listarProdutos(req, res) {
  const produtos = productService.listarProdutos();

  res.json(produtos);
}
```

## Services
O service guarda a regra de negócio.

Ele faz coisas como:

listar produtos
buscar produto por ID
criar produto
validar informações
atualizar produto
deletar produto

Exemplo:

```javascript
function listarProdutos() {
  return produtos;
}
```

# 4. Estrutura que você vai criar 🗂️
Agora vamos organizar o projeto assim:

```text
api-nodejs/
  src/
    server.js
    routes/
      productRoutes.js
    controllers/
      productController.js
    services/
      productService.js
```

Essa estrutura é simples, mas já parece muito mais profissional.

# 5. Criando as pastas 📁
Dentro da pasta src, crie:

```text
routes
controllers
services
```

Depois crie os arquivos:

```text
src/routes/productRoutes.js
src/controllers/productController.js
src/services/productService.js
```

A estrutura final deve ficar assim:

```text
src/
  server.js
  routes/
    productRoutes.js
  controllers/
    productController.js
  services/
    productService.js
```

# 6. Criando o service de produtos ⚙️
O service será responsável pela lista de produtos e pelas regras do CRUD.

No arquivo:

```text
src/services/productService.js
```

adicione:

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

function listarProdutos() {
  return produtos;
}

function buscarProdutoPorId(id) {
  return produtos.find((produto) => produto.id === id);
}

function criarProduto(dados) {
  const { nome, preco, categoria, estoque } = dados;

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria,
    estoque
  };

  produtos.push(novoProduto);

  return novoProduto;
}

function atualizarProduto(id, dados) {
  const produto = buscarProdutoPorId(id);

  if (!produto) {
    return null;
  }

  produto.nome = dados.nome;
  produto.preco = dados.preco;
  produto.categoria = dados.categoria;
  produto.estoque = dados.estoque;

  return produto;
}

function deletarProduto(id) {
  const produtoExiste = produtos.some((produto) => produto.id === id);

  if (!produtoExiste) {
    return false;
  }

  produtos = produtos.filter((produto) => produto.id !== id);

  return true;
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

# 7. Entendendo o service 🧠
O service não usa req nem res.

Ele não sabe se os dados vieram de uma rota, de um formulário ou de outro lugar.

Ele só cuida da regra.

Exemplo:

```javascript
function buscarProdutoPorId(id) {
  return produtos.find((produto) => produto.id === id);
}
```

Essa função recebe um ID e retorna o produto.

Simples e direto.

# 8. Criando o controller de produtos 🎮
Agora vamos criar o controller.

No arquivo:

```text
src/controllers/productController.js
```

adicione:

```javascript
const productService = require("../services/productService");

function listarProdutos(req, res) {
  const produtos = productService.listarProdutos();

  res.json(produtos);
}

function buscarProdutoPorId(req, res) {
  const id = Number(req.params.id);

  const produto = productService.buscarProdutoPorId(id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produto);
}

function criarProduto(req, res) {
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

  const novoProduto = productService.criarProduto({
    nome,
    preco,
    categoria,
    estoque
  });

  res.status(201).json(novoProduto);
}

function atualizarProduto(req, res) {
  const id = Number(req.params.id);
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

  const produtoAtualizado = productService.atualizarProduto(id, {
    nome,
    preco,
    categoria,
    estoque
  });

  if (!produtoAtualizado) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produtoAtualizado);
}

function deletarProduto(req, res) {
  const id = Number(req.params.id);

  const deletado = productService.deletarProduto(id);

  if (!deletado) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json({
    mensagem: "Produto deletado com sucesso."
  });
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

# 9. Entendendo o controller 🧠
O controller conversa com o Express.

Ele usa:

```text
req
res
```

Exemplo:

```javascript
const id = Number(req.params.id);
```

Aqui ele pega o ID da URL.

Depois chama o service:

```javascript
const produto = productService.buscarProdutoPorId(id);
```

E devolve a resposta:

```text
res.json(produto);
```

Resumo:

```text
controller = recebe a requisição, chama o service e devolve a resposta
```

# 10. Criando as rotas de produtos 🔗
Agora vamos criar as rotas.

No arquivo:

```text
src/routes/productRoutes.js
```

adicione:

```javascript
const express = require("express");

const productController = require("../controllers/productController");

const router = express.Router();

router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post("/produtos", productController.criarProduto);

router.put("/produtos/:id", productController.atualizarProduto);

router.delete("/produtos/:id", productController.deletarProduto);

module.exports = router;
```

# 11. Entendendo as rotas 🧠
Antes, a rota ficava assim:

```javascript
app.get("/produtos", (req, res) => {
  res.json(produtos);
});
```

Agora ela fica assim:

```javascript
router.get("/produtos", productController.listarProdutos);
```

Fica mais limpo.

A rota apenas diz:

```text
Quando alguém acessar GET /produtos, execute listarProdutos.
```

# 12. Atualizando o server.js 🚀
Agora o server.js vai ficar muito mais simples.

No arquivo:

```text
src/server.js
```

adicione:

```javascript
const express = require("express");

const productRoutes = require("./routes/productRoutes");

const app = express();

app.use(express.json());

app.use(productRoutes);

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

Pronto.

Agora o server.js só cuida de:

criar o app
configurar JSON
carregar rotas
iniciar servidor

# 13. Rodando o projeto ▶️
No terminal, rode:

```bash
npm run dev
```

Ou, se você ainda não criou o script:

```bash
node src/server.js
```

Agora teste as rotas:

```text
GET http://localhost:3000/produtos
GET http://localhost:3000/produtos/1
POST http://localhost:3000/produtos
PUT http://localhost:3000/produtos/1
DELETE http://localhost:3000/produtos/1
```

# 14. Testando criação de produto 🧪
No Postman, use:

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

# 15. Testando atualização de produto ✏️
No Postman, use:

```text
PUT http://localhost:3000/produtos/1
```

Body JSON:

```json
{
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 20
}
```

Resposta esperada:

```json
{
  "id": 1,
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 20
}
```

# 16. Testando erro de produto não encontrado ❌
Teste:

```text
GET http://localhost:3000/produtos/99
```

Resposta esperada:

```json
{
  "erro": "Produto não encontrado."
}
```

Esse tratamento é importante porque, em um projeto real, o usuário pode tentar acessar dados que não existem.

# 17. Vantagens dessa organização 💼
Separar o projeto em camadas deixa o código:

✅ mais organizado

✅ mais fácil de entender

✅ mais fácil de corrigir

✅ mais fácil de expandir

✅ mais próximo do mercado

✅ melhor para trabalhar em equipe

Se amanhã você quiser criar alunos, pedidos ou usuários, basta criar:

```text
studentRoutes.js
studentController.js
studentService.js
```

ou:

```text
orderRoutes.js
orderController.js
orderService.js
```

# 18. Código final da aula ✅
## src/server.js
```javascript
const express = require("express");

const productRoutes = require("./routes/productRoutes");

const app = express();

app.use(express.json());

app.use(productRoutes);

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

## src/routes/productRoutes.js
```javascript
const express = require("express");

const productController = require("../controllers/productController");

const router = express.Router();

router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post("/produtos", productController.criarProduto);

router.put("/produtos/:id", productController.atualizarProduto);

router.delete("/produtos/:id", productController.deletarProduto);

module.exports = router;
```

## src/controllers/productController.js
```javascript
const productService = require("../services/productService");

function listarProdutos(req, res) {
  const produtos = productService.listarProdutos();

  res.json(produtos);
}

function buscarProdutoPorId(req, res) {
  const id = Number(req.params.id);

  const produto = productService.buscarProdutoPorId(id);

  if (!produto) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produto);
}

function criarProduto(req, res) {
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

  const novoProduto = productService.criarProduto({
    nome,
    preco,
    categoria,
    estoque
  });

  res.status(201).json(novoProduto);
}

function atualizarProduto(req, res) {
  const id = Number(req.params.id);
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

  const produtoAtualizado = productService.atualizarProduto(id, {
    nome,
    preco,
    categoria,
    estoque
  });

  if (!produtoAtualizado) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json(produtoAtualizado);
}

function deletarProduto(req, res) {
  const id = Number(req.params.id);

  const deletado = productService.deletarProduto(id);

  if (!deletado) {
    return res.status(404).json({
      erro: "Produto não encontrado."
    });
  }

  res.json({
    mensagem: "Produto deletado com sucesso."
  });
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

## src/services/productService.js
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

function listarProdutos() {
  return produtos;
}

function buscarProdutoPorId(id) {
  return produtos.find((produto) => produto.id === id);
}

function criarProduto(dados) {
  const { nome, preco, categoria, estoque } = dados;

  const novoProduto = {
    id: produtos.length + 1,
    nome,
    preco,
    categoria,
    estoque
  };

  produtos.push(novoProduto);

  return novoProduto;
}

function atualizarProduto(id, dados) {
  const produto = buscarProdutoPorId(id);

  if (!produto) {
    return null;
  }

  produto.nome = dados.nome;
  produto.preco = dados.preco;
  produto.categoria = dados.categoria;
  produto.estoque = dados.estoque;

  return produto;
}

function deletarProduto(id) {
  const produtoExiste = produtos.some((produto) => produto.id === id);

  if (!produtoExiste) {
    return false;
  }

  produtos = produtos.filter((produto) => produto.id !== id);

  return true;
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

# 19. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ projetos reais não devem deixar tudo no server.js

✅ routes definem os caminhos da API

✅ controllers recebem requisições e enviam respostas

✅ services guardam regras de negócio

✅ separar responsabilidades deixa o código mais profissional

✅ essa organização facilita manutenção e crescimento do projeto

# 🧪 Exercícios
## Exercício 1 — Organizar CRUD de alunos 🎓
Crie a estrutura:

```text
src/
  routes/
    studentRoutes.js
  controllers/
    studentController.js
  services/
    studentService.js
```

Crie as rotas:

```text
GET /alunos
GET /alunos/:id
POST /alunos
PUT /alunos/:id
DELETE /alunos/:id
```

Use este array no service:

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

## Exercício 2 — Criar CRUD de pedidos 🛒
Crie a estrutura:

```text
src/
  routes/
    orderRoutes.js
  controllers/
    orderController.js
  services/
    orderService.js
```

Use este array:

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

## Exercício 3 — Melhorar validações ✅
No controller de produtos, melhore as validações:

nome deve ter pelo menos 3 caracteres
preco deve ser maior que zero
categoria é obrigatória
estoque não pode ser negativo

Exemplo de erro:

```json
{
  "erro": "O nome deve ter pelo menos 3 caracteres."
}
```
