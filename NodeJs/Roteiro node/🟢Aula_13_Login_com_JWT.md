# 🚀 Aula 13 — Login com JWT
Status: Não iniciada
# Revisão da aula anterior📌
[!abstract] Na ultima aula , criamos um model para cadastrar usuários na API

✅ criar model de usuário

✅ criar rota POST /usuarios

✅ validar nome, email e senha

✅ impedir email duplicado

✅ criptografar senha com bcrypt

✅ salvar usuário no MongoDB

✅ não retornar senha na resposta

✅ testar cadastro no Postman

# 1. O que vamos construir? 🔐
Vamos criar agora a rota de login com post / login

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

A api nos responderá com um token de acesso temporário, como se fosse uma pulseira de evento.

# 2. Como funciona o login? 🧠
O fluxo do login é assim:

```text
1. Usuário envia email e senha
2. API busca o usuário pelo email
3. API verifica se a senha está correta
4. Se estiver correto, a API gera um token
5. O usuário usa esse token para acessar rotas protegidas
3. Vamos usar uma biblioteca chamada JWT
```

Json Web Token

Na prática, é um token usado para identificar um usuário logado.

# 4. Instalando o jsonwebtoken 📦
No terminal, instale: npm install jsonwebtoken

Essa biblioteca será usada para gerar e validar tokens JWT.

# 5. Configurando o JWT_SECRET 🔑
no arquivo .env vamos adicionar uma nova linha

```text
JWT_SECRET=sua_chave_secreta_aqui
```

O jwt secret é quem irá assinar nosso token, dizer que ele é valido, que foi criado pela nossa Api. Pense em um cartório.

Não enviamos o nosso arquivo .env para o github por questão de segurança.

Se alguém tentar criar um token falso sem conhecer o JWT_SECRET, a API não deve aceitar.

# 8. Criando o controller de autenticação 🎮
Crie o arquivo authController.js

```javascript
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const userService = require("../services/userService");

async function login(req, res, next) {

  try {
    const { email, senha } = req.body; // Recebendo email e senha

    if (!email || !senha) {
      return res.status(400).json({
        erro: "Email e senha são obrigatórios."
      });
    }

    const usuario = await userService.buscarUsuarioPorEmail(email);

    if (!usuario) {
      return res.status(401).json({
        erro: "Email ou senha inválidos."
      });
    }

    const senhaCorreta = await bcrypt.compare(senha, usuario.senha);

    if (!senhaCorreta) {
      return res.status(401).json({
        erro: "Email ou senha inválidos."
      });
    }

    const token = jwt.sign(
      {
        id: usuario._id,
        nome: usuario.nome,
        email: usuario.email,
        tipo: usuario.tipo
      },
      process.env.JWT_SECRET,
      {
        expiresIn: "1d"
      }
    );

    res.json({
      mensagem: "Login realizado com sucesso.",
      token
    });
  } catch (error) {
    next(error);
  }
}

module.exports = {
  login
};
```

Explicação:

Nesta etapa, conferimos se o usuário realmente preencheu os dois campos. Se ele esqueceu de digitar o e-mail ou a senha, o sistema avisa na hora que esses dados são obrigatórios e não avança.

```text
// Validando campos obrigatórios
if (!email || !senha) {
  return res.status(400).json({
    erro: "Email e senha são obrigatórios."
  });
}
```

Explicação:

Agora o sistema vai até o banco de dados procurar se existe alguém cadastrado com o e-mail digitado."

```javascript
// Buscando usuário pelo email
const usuario = await userService.buscarUsuarioPorEmail(email);
```

Explicação:

"Se o e-mail não for encontrado, o sistema avisa que as informações estão incorretas. Dizemos apenas que 'e-mail ou senha estão inválidos' para proteger o sistema, evitando informar a um estranho se aquele e-mail existe ou não no cadastro."

```text
return res.status(401).json({
  erro: "Email ou senha inválidos."
});
```

# 10. Comparando senha com bcrypt 🔐
Explicação:

"Para conferir com segurança, usamos uma ferramenta própria chamada bcrypt. Ela verifica se o texto que o usuário digitou agora bate com a senha codificada guardada no banco. Se for igual, ela confirma; se for diferente, ela avisa que está errada."

```javascript
const senhaCorreta = await bcrypt.compare(senha, usuario.senha);
11. Gerando o token JWT 🎫
```

Explicação:

Com e-mail e senha validados, o sistema cria um crachá digital para o usuário, chamado token. É esse código que ele vai apresentar para provar quem é nas próximas páginas:

```javascript
const token = jwt.sign(
  {
    id: usuario._id,
    nome: usuario.nome,
    email: usuario.email,
    tipo: usuario.tipo
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "1d"
  }
);
```

### 12. O que é o payload?
Explicação:

"Payload é o nome dado aos dados que vão guardados dentro desse crachá. Eles servem apenas para o sistema saber quem está usando a conta no momento:"

```text
{
  id: usuario._id,
  nome: usuario.nome,
  email: usuario.email,
  tipo: usuario.tipo
}
```

# 13. Expiração do token ⏰
Aqui definimos que o token expira em 1 dia:

```json
{
  expiresIn: "1d"
}
```

Isso significa que, depois desse tempo, o usuário precisa fazer login novamente.

Outros exemplos:

```text
expiresIn: "1h"
expiresIn: "7d"
expiresIn: "30d"
14. Criando as rotas de autenticação 🔗
```

src/routes/authRoutes.js

```javascript
const express = require("express");

const authController = require("../controllers/authController");

const router = express.Router();

router.post("/login", authController.login);

module.exports = router;
```

# 15. Registrando a rota no server.js 🚀
Importe a rota no server e use a authRoutes.

```javascript
const authRoutes = require("./routes/authRoutes");
app.use(authRoutes);
```

Seu server.js deve ficar parecido com:

```javascript
require("dotenv").config();

const express = require("express");

const connectDatabase = require("./config/database");
const productRoutes = require("./routes/productRoutes");
const userRoutes = require("./routes/userRoutes");
const authRoutes = require("./routes/authRoutes");
const logger = require("./middlewares/loggerMiddleware");
const errorHandler = require("./middlewares/errorMiddleware");

const app = express();

connectDatabase();

app.use(express.json());
app.use(logger);

app.use(productRoutes);
app.use(userRoutes);
app.use(authRoutes);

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

# 16. Testando no Postman 🧪
Antes de testar login, você precisa ter um usuário cadastrado.

Use:

```text
POST http://localhost:3000/usuarios
```

Body:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456"
}
```

Depois teste o login:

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

Resposta esperada:

```json
{
  "mensagem": "Login realizado com sucesso.",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI..."
}
```

# 17. Testando senha errada ❌
Envie:

```json
{
  "email": "ana@email.com",
  "senha": "senhaerrada"
}
```

Resposta esperada:

```json
{
  "erro": "Email ou senha inválidos."
}
```

Status esperado:

```text
401 Unauthorized
```

# 18. Testando email inexistente ❌
Envie:

```json
{
  "email": "naoexiste@email.com",
  "senha": "123456"
}
```

Resposta esperada:

```json
{
  "erro": "Email ou senha inválidos."
}
```

Usar a mesma mensagem para email errado e senha errada é uma boa prática.

Assim, você não informa para alguém mal-intencionado se aquele email existe ou não.

# 19. Testando campos obrigatórios ❌
Envie:

```json
{
  "email": "ana@email.com"
}
```

Resposta esperada:

```json
{
  "erro": "Email e senha são obrigatórios."
}
```

Status esperado:

```text
400 Bad Request
```

# 20. Como visualizar o token? 🔎
O token JWT parece uma string grande:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Ele normalmente tem 3 partes separadas por ponto:

```text
header.payload.signature
```

Exemplo:

```text
xxxxx.yyyyy.zzzzz
```

Você não precisa decorar isso agora.

Para esta etapa, o mais importante é entender:

```text
Login correto gera token.
Token será usado para acessar rotas protegidas.
```

# 21. O que vem na próxima aula? 🔐
Na próxima aula, você vai criar rotas protegidas.

Hoje você gerou o token.

Na próxima aula, você vai aprender a enviar esse token para a API e verificar se o usuário pode acessar determinada rota.

Exemplo:

```text
GET /perfil
```

Essa rota só deve funcionar para quem estiver logado.

# 22. Código final da aula ✅
## .env
```text
PORT=3000
MONGO_URL=sua_string_de_conexao
JWT_SECRET=sua_chave_secreta
```

## src/controllers/authController.js
```javascript
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const userService = require("../services/userService");

async function login(req, res, next) {
  try {
    const { email, senha } = req.body;

    if (!email || !senha) {
      return res.status(400).json({
        erro: "Email e senha são obrigatórios."
      });
    }

    const usuario = await userService.buscarUsuarioPorEmail(email);

    if (!usuario) {
      return res.status(401).json({
        erro: "Email ou senha inválidos."
      });
    }

    const senhaCorreta = await bcrypt.compare(senha, usuario.senha);

    if (!senhaCorreta) {
      return res.status(401).json({
        erro: "Email ou senha inválidos."
      });
    }

    const token = jwt.sign(
      {
        id: usuario._id,
        nome: usuario.nome,
        email: usuario.email,
        tipo: usuario.tipo
      },
      process.env.JWT_SECRET,
      {
        expiresIn: "1d"
      }
    );

    res.json({
      mensagem: "Login realizado com sucesso.",
      token
    });
  } catch (error) {
    next(error);
  }
}

module.exports = {
  login
};
```

## src/routes/authRoutes.js
```javascript
const express = require("express");

const authController = require("../controllers/authController");

const router = express.Router();

router.post("/login", authController.login);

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
const logger = require("./middlewares/loggerMiddleware");
const errorHandler = require("./middlewares/errorMiddleware");

const app = express();

connectDatabase();

app.use(express.json());
app.use(logger);

app.use(productRoutes);
app.use(userRoutes);
app.use(authRoutes);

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

# 🧪 Exercícios
## Exercício 1 — Criar login de usuário 🔐
Crie a rota:

```text
POST /login
```

Ela deve receber:

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

Regras:

email é obrigatório
senha é obrigatória
se o usuário não existir, retornar 401
se a senha estiver errada, retornar 401
se estiver tudo certo, retornar token JWT

## Exercício 2 — Melhorar resposta do login 👤
Na resposta do login, além do token, retorne os dados básicos do usuário.

Exemplo:

```json
{
  "mensagem": "Login realizado com sucesso.",
  "token": "token_aqui",
  "usuario": {
    "id": "665f1f7a3c9f4b0012a8e999",
    "nome": "Ana",
    "email": "ana@email.com",
    "tipo": "cliente"
  }
}
```

Atenção:

```text
Não retorne a senha.
```

## Exercício 3 — Testar erros no Postman 🧪
Teste no Postman os seguintes cenários:

Login correto
Senha errada
Email inexistente
Sem email
Sem senha

Para cada caso, anote:

```text
URL usada
Body enviado
Status retornado
Resposta da API
```
