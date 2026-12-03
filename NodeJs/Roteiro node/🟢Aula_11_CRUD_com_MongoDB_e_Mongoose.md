# Aula 11: CRUD com MongoDB e Mongoose
Status: Não iniciada
# 🚀 Aula 11 — CRUD com MongoDB e Mongoose

# 1. O que vamos fazer nesta aula? 🧠
Até agora, seu CRUD

```javascript
let produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120,
    categoria: "Informática",
    estoque: 10
  }
];
```

A diferença é que agora essas rotas vão buscar e salvar dados no MongoDB.

# 5. Atualizando o service de produtos ⚙️
Agora vamos trocar o array pelo model Product.

Abrir o productService.js

Apagar o array antigo

Substituir por

```javascript
const Product = require("../models/Product");

async function listarProdutos() {
  const produtos = await Product.find();

  return produtos;
}

async function buscarProdutoPorId(id) {
  const produto = await Product.findById(id);

  return produto;
}

async function criarProduto(dados) {
  const novoProduto = await Product.create(dados);

  return novoProduto;
}

async function atualizarProduto(id, dados) {
  const produtoAtualizado = await Product.findByIdAndUpdate(id, dados, {
    new: true
  });

  return produtoAtualizado;
}

async function deletarProduto(id) {
  const produtoDeletado = await Product.findByIdAndDelete(id);

  return produtoDeletado;
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

O new: true faz o Mongoose retornar o produto já atualizado.

# 8. Atualizando o controller 🎮
Como estamos pegando os dados de um banco, agora precisamos esperar um pouco eles serem retornados ou enviados, para isso usaremos  async/await.

```javascript
const mongoose = require("mongoose");
const productService = require("../services/productService");

function isValidObjectId(id) {
  return mongoose.Types.ObjectId.isValid(id); // validando se o id atende ao formato criado pelo mongo db.
}

async function listarProdutos(req, res, next) {
  try {
    const produtos = await productService.listarProdutos();

    res.json(produtos);
  } catch (error) {
    next(error);
  }
}

async function buscarProdutoPorId(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const produto = await productService.buscarProdutoPorId(id);

    if (!produto) {
      return res.status(404).json({
        erro: "Produto não encontrado."
      });
    }

    res.json(produto);
  } catch (error) {
    next(error);
  }
}

async function criarProduto(req, res, next) {
  try {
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

    const novoProduto = await productService.criarProduto({
      nome,
      preco,
      categoria,
      estoque
    });

    res.status(201).json(novoProduto);
  } catch (error) {
    next(error);
  }
}

async function atualizarProduto(req, res, next) {
  try {
    const { id } = req.params;
    const { nome, preco, categoria, estoque } = req.body;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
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

    const produtoAtualizado = await productService.atualizarProduto(id, {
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
  } catch (error) {
    next(error);
  }
}

async function deletarProduto(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const produtoDeletado = await productService.deletarProduto(id);

    if (!produtoDeletado) {
      return res.status(404).json({
        erro: "Produto não encontrado."
      });
    }

    res.json({
      mensagem: "Produto deletado com sucesso."
    });
  } catch (error) {
    next(error);
  }
}

module.exports = {
  listarProdutos,
  buscarProdutoPorId,
  criarProduto,
  atualizarProduto,
  deletarProduto
};
```

# Testando no Postman 🧪
## 1. Criar produto
Vamos usar o método Post  na  rota  /produtos ,  com o header admin true

Corpo da requisição

```json
{
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática",
  "estoque": 10
}
2. Listar produtos
```

Vamos usar o método get  na  rota  /produtos
## 3. Buscar produto por ID
Vamos usar o método get /produtos/id_produto
## 4. Atualizar produto por ID
Vamos usar o método put  http://localhost:3000/produtos/ID_DO_PRODUTO

Body JSON:

```json
{
  "nome": "Mouse Gamer Pro",
  "preco": 150,
  "categoria": "Informática",
  "estoque": 20
}
5. Deletar produto por ID
```

Método DELETE

Resposta esperada: *Produto deletado com sucesso*

# 12. Testando erros comuns ❌
Id inexistente  get
produto não encontrado - Coloque um id que não existe no banco.
Campo obrigatorio faltando - no corpo da requisiçao Post

# 17. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ trocar array por MongoDB

✅ usar Product.find()

✅ usar Product.findById()

✅ usar Product.create()

✅ usar Product.findByIdAndUpdate()

✅ usar Product.findByIdAndDelete()

✅ usar async/await no service e controller

✅ validar ID do MongoDB

✅ tratar produto não encontrado

✅ testar CRUD no Postman

# 🧪 Exercícios
## Exercício 1 — CRUD de alunos com MongoDB 🎓
Crie o CRUD de alunos usando MongoDB.

Use o model Student.

Rotas:

```text
GET /alunos
GET /alunos/:id
POST /alunos
PUT /alunos/:id
DELETE /alunos/:id
```

Campos:

```text
nome
email
curso
ativo
```

Regras:

todos os campos são obrigatórios
ID inválido deve retornar 400
aluno não encontrado deve retornar 404

## Exercício 2 — CRUD de pedidos com MongoDB 🛒
Crie o CRUD de pedidos usando MongoDB.

Use o model Order.

Rotas:

```text
GET /pedidos
GET /pedidos/:id
POST /pedidos
PUT /pedidos/:id
DELETE /pedidos/:id
```

Campos:

```text
cliente
produto
quantidade
total
status
```

Regras:

quantidade deve ser maior que zero
total deve ser maior que zero
pedido não encontrado deve retornar 404
ID inválido deve retornar 400

## Exercício 3 — Melhorar validações de produto ✅
No CRUD de produtos, melhore as validações:

nome deve ter pelo menos 3 caracteres
preco deve ser maior que zero
categoria é obrigatória
estoque não pode ser negativo

Exemplo:

```json
{
  "erro": "O nome deve ter pelo menos 3 caracteres."
}
```
