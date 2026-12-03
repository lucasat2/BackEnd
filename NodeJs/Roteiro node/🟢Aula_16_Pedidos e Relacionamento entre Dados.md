## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai criar a parte de pedidos da API.

Ao final, você vai saber:

✅ criar model de pedido

✅ relacionar pedido com usuário logado

✅ relacionar pedido com produtos

✅ calcular total no backend

✅ evitar confiar no preço enviado pelo frontend

✅ listar pedidos do usuário logado

✅ criar status do pedido

✅ proteger rotas de pedidos com JWT

# 1. O que vamos construir? 🛒
Até agora, sua API já tem:

cadastro de usuário
login
autenticação com JWT
produtos
filtros
paginação
permissão de admin

Agora vamos criar pedidos.

A ideia é:

```text
Usuário logado escolhe produtos
        ↓
API busca os produtos no banco
        ↓
API calcula o total
        ↓
API cria o pedido
        ↓
Pedido fica ligado ao usuário logado
```

# 2. Por que pedido precisa de relacionamento? 🔗
Um pedido não existe sozinho.

Ele precisa estar ligado a:

```text
Usuário
Produtos
```

Exemplo:

```text
Ana fez um pedido
Pedido contém Mouse Gamer e Teclado Mecânico
Total do pedido: R$370
Status: Pendente
```

No banco, isso significa que o pedido precisa guardar:

quem fez o pedido
quais produtos foram comprados
quantidade de cada produto
total calculado
status do pedido

# 3. Regra importante de mercado ⚠️
[!warning] Nunca confie no preço enviado pelo frontend.

Errado:

```json
{
  "produto": "Mouse Gamer",
  "quantidade": 2,
  "preco": 10
}
```

Se a API aceitar esse preço, qualquer pessoa poderia alterar o valor no Postman e comprar um produto de R$120 por R$10.

O correto é:

```text
Frontend envia apenas produtoId e quantidade
Backend busca o preço real no banco
Backend calcula o total
```

Essa é uma regra essencial de backend.

# 4. Formato da requisição 📥
O usuário vai enviar algo assim:

```json
{
  "itens": [
    {
      "produtoId": "ID_DO_PRODUTO",
      "quantidade": 2
    },
    {
      "produtoId": "ID_DO_OUTRO_PRODUTO",
      "quantidade": 1
    }
  ]
}
```

Repare:

```text
O usuário não envia preço.
O usuário não envia total.
O backend calcula tudo.
```

# 5. Criando o model de pedido 🧱
Dentro de:

```text
src/models
```

Crie o arquivo:

```text
Order.js
```

Adicione:

```javascript
const mongoose = require("mongoose");

const orderSchema = new mongoose.Schema(
  {
    usuario: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    },
    itens: [
      {
        produto: {
          type: mongoose.Schema.Types.ObjectId,
          ref: "Product",
          required: true
        },
        nome: {
          type: String,
          required: true
        },
        preco: {
          type: Number,
          required: true
        },
        quantidade: {
          type: Number,
          required: true
        },
        subtotal: {
          type: Number,
          required: true
        }
      }
    ],
    total: {
      type: Number,
      required: true
    },
    status: {
      type: String,
      enum: ["pendente", "pago", "enviado", "cancelado"],
      default: "pendente"
    }
  },
  {
    timestamps: true
  }
);

const Order = mongoose.model("Order", orderSchema);

module.exports = Order;
```

# 6. Entendendo o model 🧠
## Usuário do pedido
```javascript
usuario: {
  type: mongoose.Schema.Types.ObjectId,
  ref: "User",
  required: true
}
```

Isso indica que o pedido pertence a um usuário.

O ref: "User" mostra que esse ID vem da collection de usuários.

## Produtos do pedido
```javascript
produto: {
  type: mongoose.Schema.Types.ObjectId,
  ref: "Product",
  required: true
}
```

Cada item do pedido aponta para um produto.

## Por que salvar nome e preço no pedido?
Você poderia pensar:

```text
Se já temos produtoId, por que salvar nome e preço?
```

Porque o produto pode mudar depois.

Exemplo:

Hoje:

```text
Mouse Gamer custa R$120
```

Amanhã:

```text
Mouse Gamer passa para R$150
```

O pedido antigo precisa continuar mostrando o preço da época da compra.

Por isso salvamos:

```text
nome
preco
quantidade
subtotal
```

dentro do pedido.

# 7. Criando validação de pedido ✅
Dentro de:

```text
src/validations
```

Crie o arquivo:

```text
orderValidation.js
```

Adicione:

```javascript
const { z } = require("zod");

const orderSchema = z.object({
  itens: z
    .array(
      z.object({
        produtoId: z.string().min(1, "O produto é obrigatório."),
        quantidade: z
          .number()
          .int("A quantidade deve ser um número inteiro.")
          .positive("A quantidade deve ser maior que zero.")
      })
    )
    .min(1, "O pedido precisa ter pelo menos um item.")
});

module.exports = {
  orderSchema
};
```

# 8. Criando o service de pedidos ⚙️
Dentro de:

```text
src/services
```

Crie o arquivo:

```text
orderService.js
```

Adicione:

```javascript
const Order = require("../models/Order");
const Product = require("../models/Product");

async function criarPedido(usuarioId, itensRecebidos) {
  const itensDoPedido = [];
  let total = 0;

  for (const item of itensRecebidos) {
    const produto = await Product.findById(item.produtoId);

    if (!produto) {
      throw new Error("Produto não encontrado.");
    }

    if (produto.estoque < item.quantidade) {
      throw new Error(`Estoque insuficiente para o produto: ${produto.nome}`);
    }

    const subtotal = produto.preco * item.quantidade;

    itensDoPedido.push({
      produto: produto._id,
      nome: produto.nome,
      preco: produto.preco,
      quantidade: item.quantidade,
      subtotal
    });

    total += subtotal;
  }

  const pedido = await Order.create({
    usuario: usuarioId,
    itens: itensDoPedido,
    total,
    status: "pendente"
  });

  return pedido;
}

async function listarPedidosDoUsuario(usuarioId) {
  const pedidos = await Order.find({ usuario: usuarioId }).sort({
    createdAt: -1
  });

  return pedidos;
}

async function buscarPedidoPorId(pedidoId, usuarioId, tipoUsuario) {
  const filtro = {
    _id: pedidoId
  };

  if (tipoUsuario !== "admin") {
    filtro.usuario = usuarioId;
  }

  const pedido = await Order.findOne(filtro);

  return pedido;
}

async function atualizarStatusPedido(pedidoId, status) {
  const pedidoAtualizado = await Order.findByIdAndUpdate(
    pedidoId,
    { status },
    { new: true }
  );

  return pedidoAtualizado;
}

module.exports = {
  criarPedido,
  listarPedidosDoUsuario,
  buscarPedidoPorId,
  atualizarStatusPedido
};
```

# 9. Entendendo o service 🧠
A função criarPedido recebe:

```text
usuarioId
itensRecebidos
```

O usuarioId vem do token:

```text
req.user.id
```

Os itens vêm do body:

```text
req.body.itens
```

Depois, para cada item:

```javascript
const produto = await Product.findById(item.produtoId);
```

A API busca o produto real no banco.

# 10. Calculando o total no backend 🧮
Esta linha calcula o subtotal:

```javascript
const subtotal = produto.preco * item.quantidade;
```

Depois somamos no total:

```text
total += subtotal;
```

Exemplo:

```text
Mouse Gamer: R$120 x 2 = R$240
Teclado Mecânico: R$250 x 1 = R$250

Total = R$490
```

O usuário não decide o total.

A API decide.

# 11. Criando o controller de pedidos 🎮
Dentro de:

```text
src/controllers
```

Crie o arquivo:

```text
orderController.js
```

Adicione:

```javascript
const mongoose = require("mongoose");
const orderService = require("../services/orderService");
const { orderSchema } = require("../validations/orderValidation");

function isValidObjectId(id) {
  return mongoose.Types.ObjectId.isValid(id);
}

async function criarPedido(req, res, next) {
  try {
    const resultado = orderSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const pedido = await orderService.criarPedido(
      req.user.id,
      resultado.data.itens
    );

    res.status(201).json(pedido);
  } catch (error) {
    if (
      error.message === "Produto não encontrado." ||
      error.message.includes("Estoque insuficiente")
    ) {
      return res.status(400).json({
        erro: error.message
      });
    }

    next(error);
  }
}

async function listarMeusPedidos(req, res, next) {
  try {
    const pedidos = await orderService.listarPedidosDoUsuario(req.user.id);

    res.json(pedidos);
  } catch (error) {
    next(error);
  }
}

async function buscarPedidoPorId(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const pedido = await orderService.buscarPedidoPorId(
      id,
      req.user.id,
      req.user.tipo
    );

    if (!pedido) {
      return res.status(404).json({
        erro: "Pedido não encontrado."
      });
    }

    res.json(pedido);
  } catch (error) {
    next(error);
  }
}

async function atualizarStatusPedido(req, res, next) {
  try {
    const { id } = req.params;
    const { status } = req.body;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const statusPermitidos = ["pendente", "pago", "enviado", "cancelado"];

    if (!statusPermitidos.includes(status)) {
      return res.status(400).json({
        erro: "Status inválido."
      });
    }

    const pedidoAtualizado = await orderService.atualizarStatusPedido(
      id,
      status
    );

    if (!pedidoAtualizado) {
      return res.status(404).json({
        erro: "Pedido não encontrado."
      });
    }

    res.json(pedidoAtualizado);
  } catch (error) {
    next(error);
  }
}

module.exports = {
  criarPedido,
  listarMeusPedidos,
  buscarPedidoPorId,
  atualizarStatusPedido
};
```

# 12. Entendendo o controller 🧠
## Criar pedido
```javascript
const pedido = await orderService.criarPedido(
  req.user.id,
  resultado.data.itens
);
```

Aqui usamos o ID do usuário logado.

Ou seja:

```text
O usuário não informa de quem é o pedido.
A API sabe pelo token.
```

Isso evita que alguém crie pedido no nome de outra pessoa.

## Listar meus pedidos
```javascript
const pedidos = await orderService.listarPedidosDoUsuario(req.user.id);
```

Essa rota só lista pedidos do usuário logado.

## Admin e cliente
Na busca por ID:

```text
req.user.tipo
```

Se o usuário for admin, ele pode ver qualquer pedido.

Se for cliente, só pode ver os próprios pedidos.

# 13. Criando as rotas de pedido 🔗
Dentro de:

```text
src/routes
```

Crie o arquivo:

```text
orderRoutes.js
```

Adicione:

```javascript
const express = require("express");

const orderController = require("../controllers/orderController");
const authMiddleware = require("../middlewares/authMiddleware");
const adminMiddleware = require("../middlewares/adminMiddleware");

const router = express.Router();

router.post("/pedidos", authMiddleware, orderController.criarPedido);

router.get("/meus-pedidos", authMiddleware, orderController.listarMeusPedidos);

router.get("/pedidos/:id", authMiddleware, orderController.buscarPedidoPorId);

router.patch(
  "/pedidos/:id/status",
  authMiddleware,
  adminMiddleware,
  orderController.atualizarStatusPedido
);

module.exports = router;
```

# 14. Registrando rotas no server.js 🚀
Abra:

```text
src/server.js
```

Importe:

```javascript
const orderRoutes = require("./routes/orderRoutes");
```

Registre:

```javascript
app.use(orderRoutes);
```

Exemplo:

```javascript
app.use(productRoutes);
app.use(userRoutes);
app.use(authRoutes);
app.use(profileRoutes);
app.use(orderRoutes);
```

# 15. Rotas criadas nesta aula 📌
Você criou:

```text
POST /pedidos
GET /meus-pedidos
GET /pedidos/:id
PATCH /pedidos/:id/status
Quem pode acessar?
```

```text
POST /pedidos → usuário logado
GET /meus-pedidos → usuário logado
GET /pedidos/:id → dono do pedido ou admin
PATCH /pedidos/:id/status → apenas admin
```

# 16. Testando criação de pedido no Postman 🧪
Primeiro, faça login e copie o token.

Depois use:

```text
POST http://localhost:3000/pedidos
```

Header:

```text
Authorization: Bearer SEU_TOKEN
```

Body:

```json
{
  "itens": [
    {
      "produtoId": "ID_DO_PRODUTO",
      "quantidade": 2
    }
  ]
}
```

Resposta esperada:

```json
{
  "_id": "ID_DO_PEDIDO",
  "usuario": "ID_DO_USUARIO",
  "itens": [
    {
      "produto": "ID_DO_PRODUTO",
      "nome": "Mouse Gamer",
      "preco": 120,
      "quantidade": 2,
      "subtotal": 240
    }
  ],
  "total": 240,
  "status": "pendente"
}
```

# 17. Testando listagem dos seus pedidos 📦
Use:

```text
GET http://localhost:3000/meus-pedidos
```

Header:

```text
Authorization: Bearer SEU_TOKEN
```

Resposta esperada:

```json
[
  {
    "_id": "ID_DO_PEDIDO",
    "usuario": "ID_DO_USUARIO",
    "itens": [],
    "total": 240,
    "status": "pendente"
  }
]
```

# 18. Testando busca por ID 🔎
Use:

```text
GET http://localhost:3000/pedidos/ID_DO_PEDIDO
```

Header:

```text
Authorization: Bearer SEU_TOKEN
```

Se o pedido for seu, a API retorna o pedido.

Se não for seu e você não for admin:

```json
{
  "erro": "Pedido não encontrado."
}
```

Essa resposta evita expor pedidos de outros usuários.

# 19. Testando atualização de status 👑
Essa rota é apenas para admin.

Use:

```text
PATCH http://localhost:3000/pedidos/ID_DO_PEDIDO/status
```

Header:

```text
Authorization: Bearer TOKEN_DO_ADMIN
```

Body:

```json
{
  "status": "pago"
}
```

Resposta esperada:

```json
{
  "_id": "ID_DO_PEDIDO",
  "status": "pago"
}
```

# 20. Atualizando estoque depois do pedido 📉
Hoje, a API verifica se existe estoque, mas ainda não desconta o estoque.

Vamos melhorar isso.

No arquivo:

```text
src/services/orderService.js
```

Dentro do for, depois de montar o item do pedido, adicione:

```javascript
produto.estoque = produto.estoque - item.quantidade;
await produto.save();
```

A função criarPedido ficará assim no trecho principal:

```javascript
for (const item of itensRecebidos) {
  const produto = await Product.findById(item.produtoId);

  if (!produto) {
    throw new Error("Produto não encontrado.");
  }

  if (produto.estoque < item.quantidade) {
    throw new Error(`Estoque insuficiente para o produto: ${produto.nome}`);
  }

  const subtotal = produto.preco * item.quantidade;

  itensDoPedido.push({
    produto: produto._id,
    nome: produto.nome,
    preco: produto.preco,
    quantidade: item.quantidade,
    subtotal
  });

  total += subtotal;

  produto.estoque = produto.estoque - item.quantidade;
  await produto.save();
}
```

Agora, quando um pedido for criado, o estoque será reduzido.

# 21. Ponto de atenção ⚠️
[!warning] Esse controle de estoque funciona bem para estudo e projetos simples.

Em sistemas maiores, é preciso usar recursos mais avançados para evitar conflitos quando várias pessoas compram ao mesmo tempo.

Mas para seu primeiro projeto de backend, essa solução já é suficiente e mostra uma lógica importante de mercado.

# 22. Código final — Model ✅
## src/models/Order.js
```javascript
const mongoose = require("mongoose");

const orderSchema = new mongoose.Schema(
  {
    usuario: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    },
    itens: [
      {
        produto: {
          type: mongoose.Schema.Types.ObjectId,
          ref: "Product",
          required: true
        },
        nome: {
          type: String,
          required: true
        },
        preco: {
          type: Number,
          required: true
        },
        quantidade: {
          type: Number,
          required: true
        },
        subtotal: {
          type: Number,
          required: true
        }
      }
    ],
    total: {
      type: Number,
      required: true
    },
    status: {
      type: String,
      enum: ["pendente", "pago", "enviado", "cancelado"],
      default: "pendente"
    }
  },
  {
    timestamps: true
  }
);

const Order = mongoose.model("Order", orderSchema);

module.exports = Order;
```

# 23. Código final — Validação ✅
## src/validations/orderValidation.js
```javascript
const { z } = require("zod");

const orderSchema = z.object({
  itens: z
    .array(
      z.object({
        produtoId: z.string().min(1, "O produto é obrigatório."),
        quantidade: z
          .number()
          .int("A quantidade deve ser um número inteiro.")
          .positive("A quantidade deve ser maior que zero.")
      })
    )
    .min(1, "O pedido precisa ter pelo menos um item.")
});

module.exports = {
  orderSchema
};
```

# 24. Código final — Service ✅
## src/services/orderService.js
```javascript
const Order = require("../models/Order");
const Product = require("../models/Product");

async function criarPedido(usuarioId, itensRecebidos) {
  const itensDoPedido = [];
  let total = 0;

  for (const item of itensRecebidos) {
    const produto = await Product.findById(item.produtoId);

    if (!produto) {
      throw new Error("Produto não encontrado.");
    }

    if (produto.estoque < item.quantidade) {
      throw new Error(`Estoque insuficiente para o produto: ${produto.nome}`);
    }

    const subtotal = produto.preco * item.quantidade;

    itensDoPedido.push({
      produto: produto._id,
      nome: produto.nome,
      preco: produto.preco,
      quantidade: item.quantidade,
      subtotal
    });

    total += subtotal;

    produto.estoque = produto.estoque - item.quantidade;
    await produto.save();
  }

  const pedido = await Order.create({
    usuario: usuarioId,
    itens: itensDoPedido,
    total,
    status: "pendente"
  });

  return pedido;
}

async function listarPedidosDoUsuario(usuarioId) {
  const pedidos = await Order.find({ usuario: usuarioId }).sort({
    createdAt: -1
  });

  return pedidos;
}

async function buscarPedidoPorId(pedidoId, usuarioId, tipoUsuario) {
  const filtro = {
    _id: pedidoId
  };

  if (tipoUsuario !== "admin") {
    filtro.usuario = usuarioId;
  }

  const pedido = await Order.findOne(filtro);

  return pedido;
}

async function atualizarStatusPedido(pedidoId, status) {
  const pedidoAtualizado = await Order.findByIdAndUpdate(
    pedidoId,
    { status },
    { new: true }
  );

  return pedidoAtualizado;
}

module.exports = {
  criarPedido,
  listarPedidosDoUsuario,
  buscarPedidoPorId,
  atualizarStatusPedido
};
```

# 25. Código final — Controller ✅
## src/controllers/orderController.js
```javascript
const mongoose = require("mongoose");
const orderService = require("../services/orderService");
const { orderSchema } = require("../validations/orderValidation");

function isValidObjectId(id) {
  return mongoose.Types.ObjectId.isValid(id);
}

async function criarPedido(req, res, next) {
  try {
    const resultado = orderSchema.safeParse(req.body);

    if (!resultado.success) {
      return res.status(400).json({
        erro: resultado.error.errors[0].message
      });
    }

    const pedido = await orderService.criarPedido(
      req.user.id,
      resultado.data.itens
    );

    res.status(201).json(pedido);
  } catch (error) {
    if (
      error.message === "Produto não encontrado." ||
      error.message.includes("Estoque insuficiente")
    ) {
      return res.status(400).json({
        erro: error.message
      });
    }

    next(error);
  }
}

async function listarMeusPedidos(req, res, next) {
  try {
    const pedidos = await orderService.listarPedidosDoUsuario(req.user.id);

    res.json(pedidos);
  } catch (error) {
    next(error);
  }
}

async function buscarPedidoPorId(req, res, next) {
  try {
    const { id } = req.params;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const pedido = await orderService.buscarPedidoPorId(
      id,
      req.user.id,
      req.user.tipo
    );

    if (!pedido) {
      return res.status(404).json({
        erro: "Pedido não encontrado."
      });
    }

    res.json(pedido);
  } catch (error) {
    next(error);
  }
}

async function atualizarStatusPedido(req, res, next) {
  try {
    const { id } = req.params;
    const { status } = req.body;

    if (!isValidObjectId(id)) {
      return res.status(400).json({
        erro: "ID inválido."
      });
    }

    const statusPermitidos = ["pendente", "pago", "enviado", "cancelado"];

    if (!statusPermitidos.includes(status)) {
      return res.status(400).json({
        erro: "Status inválido."
      });
    }

    const pedidoAtualizado = await orderService.atualizarStatusPedido(
      id,
      status
    );

    if (!pedidoAtualizado) {
      return res.status(404).json({
        erro: "Pedido não encontrado."
      });
    }

    res.json(pedidoAtualizado);
  } catch (error) {
    next(error);
  }
}

module.exports = {
  criarPedido,
  listarMeusPedidos,
  buscarPedidoPorId,
  atualizarStatusPedido
};
```

# 26. Código final — Rotas ✅
## src/routes/orderRoutes.js
```javascript
const express = require("express");

const orderController = require("../controllers/orderController");
const authMiddleware = require("../middlewares/authMiddleware");
const adminMiddleware = require("../middlewares/adminMiddleware");

const router = express.Router();

router.post("/pedidos", authMiddleware, orderController.criarPedido);

router.get("/meus-pedidos", authMiddleware, orderController.listarMeusPedidos);

router.get("/pedidos/:id", authMiddleware, orderController.buscarPedidoPorId);

router.patch(
  "/pedidos/:id/status",
  authMiddleware,
  adminMiddleware,
  orderController.atualizarStatusPedido
);

module.exports = router;
```

# 27. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ pedido se relaciona com usuário e produto

✅ usuário do pedido vem do token

✅ produto do pedido vem do banco

✅ preço não deve vir do frontend

✅ total deve ser calculado no backend

✅ pedido precisa ter status

✅ cliente só deve ver seus próprios pedidos

✅ admin pode atualizar status do pedido

✅ estoque pode ser reduzido após criação do pedido

# 🧪 Exercícios
## Exercício 1 — Criar pedido com múltiplos produtos 🛒
Crie um pedido com pelo menos 2 produtos diferentes.

Exemplo:

```json
{
  "itens": [
    {
      "produtoId": "ID_DO_PRODUTO_1",
      "quantidade": 2
    },
    {
      "produtoId": "ID_DO_PRODUTO_2",
      "quantidade": 1
    }
  ]
}
```

Teste se o total foi calculado corretamente.

## Exercício 2 — Bloquear pedido sem estoque 📦
Tente criar um pedido com quantidade maior que o estoque disponível.

Exemplo:

```json
{
  "itens": [
    {
      "produtoId": "ID_DO_PRODUTO",
      "quantidade": 999
    }
  ]
}
```

A API deve retornar erro de estoque insuficiente.

## Exercício 3 — Testar permissões de pedido 🔐
Teste os cenários:

Criar pedido sem token
Criar pedido com token válido
Listar seus pedidos
Buscar pedido de outro usuário
Atualizar status com usuário cliente
Atualizar status com usuário admin

Anote:

```text
rota usada
token usado
body enviado
status retornado
resposta da API
```
