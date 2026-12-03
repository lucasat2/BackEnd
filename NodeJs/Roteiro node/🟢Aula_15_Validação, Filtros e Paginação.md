## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai melhorar sua API para deixá-la mais parecida com um projeto profissional.

Ao final, você vai saber:

✅ validar dados com mais clareza

✅ usar Zod para validação

✅ criar mensagens de erro melhores

✅ filtrar produtos por categoria

✅ buscar produto por nome

✅ criar paginação

✅ limitar resultados da API

# 1. Por que melhorar a API? 🧠
[!info] Até agora, sua API já consegue:

cadastrar usuário
fazer login
proteger rotas
criar produtos
listar produtos
atualizar produtos
deletar produtos

Mas ainda falta uma coisa importante: deixar a API mais profissional.

Em uma API real, você não pode simplesmente devolver tudo sem controle.

Exemplo ruim:

```text
GET /produtos
```

[!info] Retorna todos os produtos do banco de uma vez.

Se o banco tiver 10 mil produtos, isso pode deixar a API lenta.

Por isso usamos:

```text
paginação
filtros
busca
validação
```

# 2. O que vamos construir? 🛒
Vamos melhorar a rota:

```text
GET /produtos
```

Para aceitar:

```text
GET /produtos?page=1&limit=10&categoria=Informática&search=mouse
```

[!info] Essa rota vai permitir:

escolher a página
limitar quantidade de resultados
filtrar por categoria
buscar por nome

# 3. Instalando o Zod 📦
O Zod é uma biblioteca de validação.

Instale no terminal:

```bash
npm install zod
```

Vamos usar Zod para validar dados enviados para a API.

# 4. Criando pasta de validações 🗂️
Dentro de src, crie a pasta:

```text
validations
```

Dentro dela, crie o arquivo:

```text
productValidation.js
```

Estrutura:

```text
src/
  validations/
    productValidation.js
```

# 5. Criando validação de produto ✅
No arquivo:

```text
src/validations/productValidation.js
```

adicione:

```javascript
const { z } = require("zod");

const productSchema = z.object({
  nome: z
    .string()
    .min(3, "O nome deve ter pelo menos 3 caracteres."),

  preco: z
    .number()
    .positive("O preço deve ser maior que zero."),

  categoria: z
    .string()
    .min(1, "A categoria é obrigatória."),

  estoque: z
    .number()
    .min(0, "O estoque não pode ser negativo.")
});

module.exports = {
  productSchema
};
```

# 6. Entendendo a validação 🧠
Aqui você define que nome precisa ser texto:

```text
z.string()
```

E precisa ter pelo menos 3 caracteres:

```text
.min(3, "O nome deve ter pelo menos 3 caracteres.")
```

Aqui você define que preco precisa ser número positivo:

```text
z.number().positive("O preço deve ser maior que zero.")
```

Aqui você define que estoque não pode ser negativo:

```text
z.number().min(0, "O estoque não pode ser negativo.")
```

# 7. Usando Zod no controller 🎮
Abra:

```text
src/controllers/productController.js
```

Importe o schema:

```javascript
const { productSchema } = require("../validations/productValidation");
```

Agora, na função criarProduto, troque as validações manuais por:

```javascript
const resultado = productSchema.safeParse(req.body);

if (!resultado.success) {
  return res.status(400).json({
    erro: resultado.error.errors[0].message
  });
}
```

Depois use os dados validados:

```javascript
const novoProduto = await productService.criarProduto(resultado.data);
```

# 8. Controller atualizado — criar produto ➕
A função criarProduto fica assim:

```javascript
async function criarProduto(req, res, next) {
  try {
    const resultado = productSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const novoProduto = await productService.criarProduto(resultado.data);

    res.status(201).json(novoProduto);
  } catch (error) {
    next(error);
  }
}
```

# 9. Atualizando produto com Zod ✏️
Na função atualizarProduto, também use o Zod.

```javascript
async function atualizarProduto(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const resultado = productSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const produtoAtualizado = await productService.atualizarProduto(
      id,
      resultado.data
    );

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
```

# 10. Criando filtros na listagem 🔍
Agora vamos melhorar:

```text
GET /produtos
```

Para aceitar filtros pela URL.

Exemplo:

```text
GET /produtos?categoria=Informática
```

ou:

```text
GET /produtos?search=mouse
```

Esses valores vêm em:

```text
req.query
```

# 11. Atualizando o service de listagem ⚙️
Abra:

```text
src/services/productService.js
```

Atualize a função listarProdutos: [[A15-listar produtos]]

```javascript
async function listarProdutos(filtros) {
  const { categoria, search, page = 1, limit = 10 } = filtros;[[]]

  const query = {};

  if (categoria) {
    query.categoria = categoria;
  }

  if (search) {
    query.nome = { $regex: search, $options: "i" };
  }

  const skip = (Number(page) - 1) * Number(limit);

  const produtos = await Product.find(query)
    .skip(skip)
    .limit(Number(limit));

  const total = await Product.countDocuments(query);

  return {
    data: produtos,
    page: Number(page),
    limit: Number(limit),
    total
  };
}
```

# 12. Entendendo a query 🧠
Começamos com uma busca vazia:

```javascript
const query = {};
```

Se tiver categoria:

```text
query.categoria = categoria;
```

Se tiver busca por nome:

```text
query.nome = { $regex: search, $options: "i" };
```

O $regex permite buscar parte de um texto.

Exemplo:

```text
search=mouse
```

Pode encontrar:

```text
Mouse Gamer
Mouse Sem Fio
Mousepad Gamer
```

O $options: "i" ignora maiúsculas e minúsculas.

# 13. Entendendo paginação 📄
Paginação serve para não retornar todos os dados de uma vez.

Exemplo:

```text
GET /produtos?page=1&limit=10
```

Significa:

```text
Me mostre a página 1 com 10 produtos.
```

Esta linha calcula quantos produtos pular:

```javascript
const skip = (Number(page) - 1) * Number(limit);
```

Exemplo:

```text
page=1, limit=10 → pula 0 produtos
page=2, limit=10 → pula 10 produtos
page=3, limit=10 → pula 20 produtos
```

# 14. Atualizando o controller de listagem 🎮
No arquivo:

```text
src/controllers/productController.js
```

Atualize a função listarProdutos:

```javascript
async function listarProdutos(req, res, next) {
  try {
    const { categoria, search, page, limit } = req.query;

    const resultado = await productService.listarProdutos({
      categoria,
      search,
      page,
      limit
    });

    res.json(resultado);
  } catch (error) {
    next(error);
  }
}
```

Agora a rota /produtos aceita filtros e paginação.

# 15. Testando no Postman 🧪
## Listar com paginação
```text
GET http://localhost:3000/produtos?page=1&limit=10
```

Resposta esperada:

```json
{
  "data": [],
  "page": 1,
  "limit": 10,
  "total": 0
}
```

## Filtrar por categoria
```text
GET http://localhost:3000/produtos?categoria=Informática
```

## Buscar por nome
```text
GET http://localhost:3000/produtos?search=mouse
```

## Combinar filtros
```text
GET http://localhost:3000/produtos?page=1&limit=5&categoria=Informática&search=mouse
```

Essa é uma rota bem próxima do que aparece em APIs reais.

# 16. Validando page e limit ⚠️
Agora vamos evitar valores ruins como:

```text
page=0
limit=-5
```

No controller, antes de chamar o service, adicione:

```text
if (page && Number(page) < 1) {
  return res.status(400).json({
    erro: "A página deve ser maior ou igual a 1."
  });
}

if (limit && Number(limit) < 1) {
  return res.status(400).json({
    erro: "O limite deve ser maior ou igual a 1."
  });
}

if (limit && Number(limit) > 100) {
  return res.status(400).json({
    erro: "O limite máximo permitido é 100."
  });
}
```

Isso evita abusos e erros.

# 17. Controller final de produtos ✅
Seu controller deve ficar assim:

```javascript
const mongoose = require("mongoose");
const productService = require("../services/productService");
const { productSchema } = require("../validations/productValidation");

function isValidObjectId(id) {
  return mongoose.Types.ObjectId.isValid(id);
}

async function listarProdutos(req, res, next) {
  try {
    const { categoria, search, page, limit } = req.query;

    if (page && Number(page) < 1) {
      return res.status(400).json({
        erro: "A página deve ser maior ou igual a 1."
      });
    }

    if (limit && Number(limit) < 1) {
      return res.status(400).json({
        erro: "O limite deve ser maior ou igual a 1."
      });
    }

    if (limit && Number(limit) > 100) {
      return res.status(400).json({
        erro: "O limite máximo permitido é 100."
      });
    }

    const resultado = await productService.listarProdutos({
      categoria,
      search,
      page,
      limit
    });

    res.json(resultado);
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
    const resultado = productSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const novoProduto = await productService.criarProduto(resultado.data);

    res.status(201).json(novoProduto);
  } catch (error) {
    next(error);
  }
}

async function atualizarProduto(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const resultado = productSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const produtoAtualizado = await productService.atualizarProduto(
      id,
      resultado.data
    );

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

# 18. Service final de produtos ✅
Seu service deve ficar assim:

```javascript
const Product = require("../models/Product");

async function listarProdutos(filtros) {
  const { categoria, search, page = 1, limit = 10 } = filtros;

  const query = {};

  if (categoria) {
    query.categoria = categoria;
  }

  if (search) {
    query.nome = { $regex: search, $options: "i" };
  }

  const skip = (Number(page) - 1) * Number(limit);

  const produtos = await Product.find(query)
    .skip(skip)
    .limit(Number(limit));

  const total = await Product.countDocuments(query);

  return {
    data: produtos,
    page: Number(page),
    limit: Number(limit),
    total
  };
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

# 19. Validação final de produto ✅
Arquivo:

```text
src/validations/productValidation.js
```

```javascript
const { z } = require("zod");

const productSchema = z.object({
  nome: z
    .string()
    .min(3, "O nome deve ter pelo menos 3 caracteres."),

  preco: z
    .number()
    .positive("O preço deve ser maior que zero."),

  categoria: z
    .string()
    .min(1, "A categoria é obrigatória."),

  estoque: z
    .number()
    .min(0, "O estoque não pode ser negativo.")
});

module.exports = {
  productSchema
};
```

# 20. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ Zod valida dados enviados para API

✅ safeParse() valida sem quebrar o servidor

✅ filtros vêm de req.query

✅ categoria filtra produtos por categoria

✅ search busca produtos por nome

✅ $regex permite busca por texto

✅ skip() pula registros

✅ limit() limita resultados

✅ countDocuments() conta o total de registros

✅ paginação deixa a API mais leve e profissional

# 🧪 Exercícios
## Exercício 1 — Validação de aluno 🎓
Crie o arquivo:

```text
src/validations/studentValidation.js
```

Valide os campos:

```text
nome: obrigatório, mínimo 3 caracteres
email: obrigatório
curso: obrigatório
ativo: boolean obrigatório
```

Use Zod.

## Exercício 2 — Filtro de produtos 🛒
Melhore a listagem de produtos para aceitar o filtro:

```text
precoMax
```

Exemplo:

```text
GET /produtos?precoMax=200
```

Deve retornar apenas produtos com preço menor ou igual a 200.

Dica:

```text
query.preco = { $lte: Number(precoMax) };
```

## Exercício 3 — Paginação de alunos 📄
No CRUD de alunos com MongoDB, implemente paginação:

```text
GET /alunos?page=1&limit=10
```

A resposta deve seguir este formato:

```json
{
  "data": [],
  "page": 1,
  "limit": 10,
  "total": 0
}
```
