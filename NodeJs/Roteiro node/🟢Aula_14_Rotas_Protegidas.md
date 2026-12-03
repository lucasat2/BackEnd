# Aula 14: Rotas Protegidas
Status: Não iniciada

Aula 14 res
# 🚀 Aula 14 — Rotas Protegidas e Permissão de Usuário
# Na aula anterior vimos que… 📌
✅ login usa email e senha

✅ a API deve buscar o usuário pelo email

✅ senha criptografada não pode ser comparada com ===

✅ bcrypt.compare() compara senha digitada com senha criptografada

✅ JWT gera um token de autenticação

✅ JWT_SECRET deve ficar no .env

✅ o token não deve conter senha

✅ erro de login deve usar status 401

✅ login correto retorna um token
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai aprender a proteger rotas usando JWT.

Ao final, você vai saber:

✅ criar middleware de autenticação

✅ ler token no header da requisição

✅ validar token JWT

✅ liberar acesso para usuário logado

✅ bloquear acesso sem token

✅ criar rota /perfil

✅ proteger rotas de produtos

✅ criar permissão básica para admin

# 1. O que é uma rota protegida? 🔐
Rota protegida é uma rota que só pode ser acessada por usuários logados.

```text
GET /perfil
```

Exemplo:

Essa rota não deve funcionar para qualquer pessoa.

Ela deve funcionar apenas se o usuário enviar um token válido.

Fluxo:

```text
Usuário faz login
        ↓
Recebe um token
        ↓
Envia esse token em uma rota protegida
        ↓
API verifica o token
        ↓
Se estiver correto, libera acesso
```

# 2. O que já temos até agora? ✅
Na aula anterior, você criou o login.

Quando o usuário faz login corretamente, a API retorna um token:

```json
{
  "mensagem": "Login realizado com sucesso.",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI..."
}
```

Agora vamos usar esse token para proteger rotas.

# 3. Como enviar o token? 🎫
O token deve ser enviado no header da requisição.

No Postman, você vai usar:

```text
Authorization: Bearer SEU_TOKEN_AQUI
```

Exemplo:

```text
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI...
```

A palavra Bearer significa que você está enviando um token de autenticação.

# 4. Criando o middleware de autenticação 🛡️
Dentro da pasta:

```text
src/middlewares
```

Crie o arquivo:

```text
authMiddleware.js
```

Adicione:

```javascript
const jwt = require("jsonwebtoken");

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader) {
    return res.status(401).json({
      erro: "Token não enviado."
    });
  }

  const partes = authHeader.split(" ");

  if (partes.length !== 2) {
    return res.status(401).json({
      erro: "Token inválido."
    });
  }

  const [tipo, token] = partes;

  if (tipo !== "Bearer") {
    return res.status(401).json({
      erro: "Formato do token inválido."
    });
  }

  try {
    const usuario = jwt.verify(token, process.env.JWT_SECRET);

    req.user = usuario;

    next();
  } catch (error) {
    return res.status(401).json({
      erro: "Token inválido ou expirado."
    });
  }
}

module.exports = authMiddleware;
```

# 5. Entendendo o middleware 🧠
## Pegando o header
```javascript
const authHeader = req.headers.authorization;
```

Aqui buscamos o token enviado no header Authorization.

## Verificando se o token foi enviado
```text
if (!authHeader) {
  return res.status(401).json({
    erro: "Token não enviado."
  });
}
```

Se o usuário não enviar token, a API bloqueia.

## Separando Bearer e token
O header vem assim:

```text
Bearer eyJhbGciOiJIUzI1NiIsInR5cCI...
```

Então usamos:

```javascript
const partes = authHeader.split(" ");
```

Isso separa em duas partes:

```text
Bearer
token
```

## Validando formato
```text
if (tipo !== "Bearer") {
  return res.status(401).json({
    erro: "Formato do token inválido."
  });
}
```

Se não vier no formato correto, a API bloqueia.

## Validando o token
```javascript
const usuario = jwt.verify(token, process.env.JWT_SECRET);
```

Aqui a API verifica se o token é verdadeiro e se foi criado usando o JWT_SECRET.

Se o token for válido, ele retorna os dados do usuário.

## Salvando o usuário na requisição
```text
req.user = usuario;
```

Agora qualquer rota protegida consegue acessar os dados do usuário logado usando:

```text
req.user
```

# 6. Criando a rota de perfil 👤
Dentro da pasta:

```text
src/routes
```

Crie o arquivo:

```text
profileRoutes.js
```

Adicione:

```javascript
const express = require("express");

const authMiddleware = require("../middlewares/authMiddleware");

const router = express.Router();

router.get("/perfil", authMiddleware, (req, res) => {
  res.json({
    mensagem: "Perfil acessado com sucesso.",
    usuario: req.user
  });
});

module.exports = router;
```

Essa rota só funciona se o usuário enviar um token válido.

# 7. Registrando a rota no server.js 🚀
Abra o arquivo:

```text
src/server.js
```

Importe:

```javascript
const profileRoutes = require("./routes/profileRoutes");
```

Depois registre:

```javascript
app.use(profileRoutes);
```

Seu server.js deve ficar parecido com:

```javascript
require("dotenv").config();

const express = require("express");

const connectDatabase = require("./config/database");
const productRoutes = require("./routes/productRoutes");
const userRoutes = require("./routes/userRoutes");
const authRoutes = require("./routes/authRoutes");
const profileRoutes = require("./routes/profileRoutes");
const logger = require("./middlewares/loggerMiddleware");
const errorHandler = require("./middlewares/errorMiddleware");

const app = express();

connectDatabase();

app.use(express.json());
app.use(logger);

app.use(productRoutes);
app.use(userRoutes);
app.use(authRoutes);
app.use(profileRoutes);

app.use((req, res) => {
  res.status(404).json({
    erro: "Rota não encontrada."
  });
});

app.use(errorHandler);

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

# 8. Testando a rota sem token ❌
No Postman, teste:

```text
GET http://localhost:3000/perfil
```

Sem enviar token.

Resposta esperada:

```json
{
  "erro": "Token não enviado."
}
```

Status esperado:

```text
401 Unauthorized
```

# 9. Testando a rota com token ✅
Primeiro faça login:

```text
POST http://localhost:3000/login
```

Body:

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

Copie o token retornado.

Agora acesse:

```text
GET http://localhost:3000/perfil
```

No Postman, vá em Headers e adicione:

```text
Authorization: Bearer SEU_TOKEN_AQUI
```

Resposta esperada:

```json
{
  "mensagem": "Perfil acessado com sucesso.",
  "usuario": {
    "id": "665f1f7a3c9f4b0012a8e999",
    "nome": "Ana",
    "email": "ana@email.com",
    "tipo": "cliente",
    "iat": 1717510000,
    "exp": 1717596400
  }
}
```

# 10. O que são iat e exp? ⏰
No token JWT, podem aparecer dois campos:

```text
iat
exp
iat
```

Significa:

```text
issued at
```

Ou seja, quando o token foi criado.
## exp
Significa:

```text
expiration
```

Ou seja, quando o token expira.

Você não precisa manipular isso agora. O JWT faz essa verificação automaticamente.

# 11. Protegendo rotas de produtos 📦
Agora vamos proteger algumas rotas de produtos.

A ideia será:

```text
Qualquer pessoa pode listar produtos
Apenas usuário logado pode criar, atualizar e deletar produtos
```

Abra:

```text
src/routes/productRoutes.js
```

Importe o middleware:

```javascript
const authMiddleware = require("../middlewares/authMiddleware");
```

Depois ajuste as rotas:

```javascript
router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post("/produtos", authMiddleware, productController.criarProduto);

router.put("/produtos/:id", authMiddleware, productController.atualizarProduto);

router.delete("/produtos/:id", authMiddleware, productController.deletarProduto);
```

Agora criar, atualizar e deletar produtos exige token.

# 12. Código atualizado de productRoutes.js ✅
```javascript
const express = require("express");

const productController = require("../controllers/productController");
const authMiddleware = require("../middlewares/authMiddleware");

const router = express.Router();

router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post("/produtos", authMiddleware, productController.criarProduto);

router.put("/produtos/:id", authMiddleware, productController.atualizarProduto);

router.delete("/produtos/:id", authMiddleware, productController.deletarProduto);

module.exports = router;
```

# 13. Criando permissão de admin 👑
Agora vamos criar uma regra:

```text
Apenas admin pode criar, atualizar e deletar produtos.
```

Para isso, crie o arquivo:

```text
src/middlewares/adminMiddleware.js
```

Ou, se você já criou na aula anterior, substitua pelo código abaixo:

```javascript
function adminMiddleware(req, res, next) {
  if (!req.user) {
    return res.status(401).json({
      erro: "Usuário não autenticado."
    });
  }

  if (req.user.tipo !== "admin") {
    return res.status(403).json({
      erro: "Acesso negado. Apenas administradores podem acessar esta rota."
    });
  }

  next();
}

module.exports = adminMiddleware;
```

# 14. Entendendo a permissão 🧠
Aqui verificamos se existe usuário logado:

```text
if (!req.user) {
```

Depois verificamos se o tipo do usuário é admin:

```text
if (req.user.tipo !== "admin") {
```

Se não for admin, retornamos:

```text
403 Forbidden
```

Use:

```text
401 = não autenticado
403 = autenticado, mas sem permissão
```

# 15. Usando autenticação + admin nas rotas 🔐
Agora atualize:

```text
src/routes/productRoutes.js
```

Para usar os dois middlewares:

```javascript
const express = require("express");

const productController = require("../controllers/productController");
const authMiddleware = require("../middlewares/authMiddleware");
const adminMiddleware = require("../middlewares/adminMiddleware");

const router = express.Router();

router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post(
  "/produtos",
  authMiddleware,
  adminMiddleware,
  productController.criarProduto
);

router.put(
  "/produtos/:id",
  authMiddleware,
  adminMiddleware,
  productController.atualizarProduto
);

router.delete(
  "/produtos/:id",
  authMiddleware,
  adminMiddleware,
  productController.deletarProduto
);

module.exports = router;
```

A ordem importa:

```text
1. authMiddleware verifica se está logado
2. adminMiddleware verifica se é admin
3. controller executa a ação
```

# 16. Como testar como cliente ❌
Faça login com um usuário comum:

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

Depois tente criar produto:

```text
POST http://localhost:3000/produtos
```

Header:

```text
Authorization: Bearer TOKEN_DO_CLIENTE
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

Resposta esperada:

```json
{
  "erro": "Acesso negado. Apenas administradores podem acessar esta rota."
}
```

Status esperado:

```text
403 Forbidden
```

# 17. Como testar como admin ✅
Você precisa ter um usuário com:

```text
tipo: admin
```

Se na Aula 12 você fez o exercício de usuário admin, cadastre:

```json
{
  "nome": "Admin",
  "email": "admin@email.com",
  "senha": "123456",
  "tipo": "admin"
}
```

Faça login com esse usuário.

Depois use o token do admin para criar produto:

```text
POST http://localhost:3000/produtos
```

Header:

```text
Authorization: Bearer TOKEN_DO_ADMIN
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

Resposta esperada:

```json
{
  "_id": "665f1f7a3c9f4b0012a8e999",
  "nome": "Headset Gamer",
  "preco": 180,
  "categoria": "Informática",
  "estoque": 8
}
```

# 18. Ajuste importante no cadastro de admin ⚠️
Se o seu cadastro de usuário ainda não permite criar admin, atualize o controller.

No arquivo:

```text
src/controllers/userController.js
```

Na função criarUsuario, receba também o tipo:

```javascript
const { nome, email, senha, tipo } = req.body;
```

Depois defina:

```javascript
const tipoUsuario = tipo || "cliente";
```

Valide:

```text
if (tipoUsuario !== "cliente" && tipoUsuario !== "admin") {
  return res.status(400).json({
    erro: "Tipo de usuário inválido."
  });
}
```

E ao criar usuário:

```javascript
const novoUsuario = await userService.criarUsuario({
  nome,
  email,
  senha: senhaCriptografada,
  tipo: tipoUsuario
});
```

Assim você consegue cadastrar admin para testar.

# 19. Rota pública x rota protegida 🌍
Agora sua API tem dois tipos de rotas.
## Rotas públicas
Não precisam de token:

```text
POST /usuarios
POST /login
GET /produtos
GET /produtos/:id
Rotas protegidas
```

Precisam de token e permissão:

```text
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
GET /perfil
```

Essa separação existe em praticamente toda API real.

# 20. Código final da aula ✅
## src/middlewares/authMiddleware.js
```javascript
const jwt = require("jsonwebtoken");

function authMiddleware(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader) {
    return res.status(401).json({
      erro: "Token não enviado."
    });
  }

  const partes = authHeader.split(" ");

  if (partes.length !== 2) {
    return res.status(401).json({
      erro: "Token inválido."
    });
  }

  const [tipo, token] = partes;

  if (tipo !== "Bearer") {
    return res.status(401).json({
      erro: "Formato do token inválido."
    });
  }

  try {
    const usuario = jwt.verify(token, process.env.JWT_SECRET);

    req.user = usuario;

    next();
  } catch (error) {
    return res.status(401).json({
      erro: "Token inválido ou expirado."
    });
  }
}

module.exports = authMiddleware;
```

## src/middlewares/adminMiddleware.js
```javascript
function adminMiddleware(req, res, next) {
  if (!req.user) {
    return res.status(401).json({
      erro: "Usuário não autenticado."
    });
  }

  if (req.user.tipo !== "admin") {
    return res.status(403).json({
      erro: "Acesso negado. Apenas administradores podem acessar esta rota."
    });
  }

  next();
}

module.exports = adminMiddleware;
```

## src/routes/profileRoutes.js
```javascript
const express = require("express");

const authMiddleware = require("../middlewares/authMiddleware");

const router = express.Router();

router.get("/perfil", authMiddleware, (req, res) => {
  res.json({
    mensagem: "Perfil acessado com sucesso.",
    usuario: req.user
  });
});

module.exports = router;
```

## src/routes/productRoutes.js
```javascript
const express = require("express");

const productController = require("../controllers/productController");
const authMiddleware = require("../middlewares/authMiddleware");
const adminMiddleware = require("../middlewares/adminMiddleware");

const router = express.Router();

router.get("/produtos", productController.listarProdutos);

router.get("/produtos/:id", productController.buscarProdutoPorId);

router.post(
  "/produtos",
  authMiddleware,
  adminMiddleware,
  productController.criarProduto
);

router.put(
  "/produtos/:id",
  authMiddleware,
  adminMiddleware,
  productController.atualizarProduto
);

router.delete(
  "/produtos/:id",
  authMiddleware,
  adminMiddleware,
  productController.deletarProduto
);

module.exports = router;
```

## src/server.js
```javascript
require("dotenv").config();

const express = require("express");

const connectDatabase = require("./config/database");
const productRoutes = require("./routes/productRoutes");
const userRoutes = require("./routes/userRoutes");
const authRoutes = require("./routes/authRoutes");
const profileRoutes = require("./routes/profileRoutes");
const logger = require("./middlewares/loggerMiddleware");
const errorHandler = require("./middlewares/errorMiddleware");

const app = express();

connectDatabase();

app.use(express.json());
app.use(logger);

app.use(productRoutes);
app.use(userRoutes);
app.use(authRoutes);
app.use(profileRoutes);

app.use((req, res) => {
  res.status(404).json({
    erro: "Rota não encontrada."
  });
});

app.use(errorHandler);

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

# 21. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ rota protegida exige token

✅ token deve ser enviado no header Authorization

✅ formato correto é Bearer TOKEN

✅ jwt.verify() valida o token

✅ req.user guarda os dados do usuário logado

✅ 401 significa não autenticado

✅ 403 significa sem permissão

✅ middleware de admin bloqueia usuários comuns

✅ rotas públicas e protegidas são comuns em APIs reais

# 🧪 Exercícios
## Exercício 1 — Criar rota protegida de perfil 👤
Crie a rota:

```text
GET /perfil
```

Regras:

deve exigir token
se não enviar token, retornar 401
se enviar token válido, retornar os dados do usuário logado

Resposta esperada:

```json
{
  "mensagem": "Perfil acessado com sucesso.",
  "usuario": {
    "id": "id_do_usuario",
    "nome": "Ana",
    "email": "ana@email.com",
    "tipo": "cliente"
  }
}
```

## Exercício 2 — Proteger rotas de produtos 📦
Proteja as rotas:

```text
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
```

Regras:

sem token, retornar 401
com token inválido, retornar 401
com token válido, permitir seguir para a próxima etapa

## Exercício 3 — Criar permissão de admin 👑
Crie um middleware de admin.

Regras:

se o usuário não estiver logado, retornar 401
se o usuário estiver logado, mas não for admin, retornar 403
se for admin, permitir criar, atualizar e deletar produtos

Teste com:

```text
usuário tipo cliente
usuário tipo admin
```
