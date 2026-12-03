# Aula 12: Cadastro de Usuário
Status: Não iniciada
## 17. Resumo da aula 📌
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
# 🚀 Aula 12 — Cadastro de Usuário com Senha Segura
Agora nossa API terá usuários.

Vamos criar a rota /usuarios e iremos cadastrar os usuarios nela

Ela vai receber:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456"
}
```

E vai salvar o usuário no MongoDB com a senha criptografada.

```json
{
  "email": "ana@email.com",
  "senha": "$2b$10$aD9xk..."  // forma correta
}
```

Para isso ser possível , vamos instalar uma bibliteca do node chamada bcrypt

***npm install bcrypt***

# 1. Criando o model de usuário 🧱
Dentro da pasta src/models - Criar o arquivo User.js

```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  nome: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  senha: {
    type: String,
    required: true
  },
  tipo: {
    type: String,
    default: "cliente"
  }
});

const User = mongoose.model("User", userSchema);

module.exports = User;
2. Criando o service de usuário ⚙️
```

Dentro de src/services/userService.js

```javascript
const User = require("../models/User");

async function buscarUsuarioPorEmail(email) {
  const usuario = await User.findOne({ email }); // evitar duplicado

  return usuario;
}

async function criarUsuario(dados) {
  const novoUsuario = await User.create(dados);

  return novoUsuario;
}

module.exports = {
  buscarUsuarioPorEmail,
  criarUsuario
};
3. Criando o controller de usuário 🎮
```

Dentro de src/controllers/userController.js

```javascript
const bcrypt = require("bcrypt");
const userService = require("../services/userService");

async function criarUsuario(req, res, next) {
  try {
    const { nome, email, senha } = req.body;

    if (!nome || !email || !senha) {
      return res.status(400).json({
        erro: "Nome, email e senha são obrigatórios."
      });
    }

    if (senha.length < 6) {
      return res.status(400).json({
        erro: "A senha deve ter pelo menos 6 caracteres."
      });
    }

    const usuarioExistente = await userService.buscarUsuarioPorEmail(email);

    if (usuarioExistente) {
      return res.status(400).json({
        erro: "Este email já está cadastrado."
      });
    }

    const senhaCriptografada = await bcrypt.hash(senha, 10); // O número 10 é o nível de segurança usado pelo bcrypt.

    const novoUsuario = await userService.criarUsuario({
      nome,
      email,
      senha: senhaCriptografada
    });

    res.status(201).json({
      id: novoUsuario._id,
      nome: novoUsuario.nome,
      email: novoUsuario.email,
      tipo: novoUsuario.tipo
      //NAO RETORNAR A SENHA DO USUARIO AQUI POR QUESTÃO DE SEGURANÇA
    });
  } catch (error) {
    next(error);
  }
}

module.exports = {
  criarUsuario
};
```

# 4. Criando as rotas de usuário 🔗
src/routes/userRoutes.js

```javascript
const express = require("express");

const userController = require("../controllers/userController");

const router = express.Router();

router.post("/usuarios", userController.criarUsuario);

module.exports = router;
5. Registrando a rota no server.js 🚀
```

src/server.js

Importar a rota de usuário

```javascript
const userRoutes = require("./routes/userRoutes");
```

Mandar o app usar essa rota

Codigo Final

```javascript
require("dotenv").config();

const express = require("express");

const connectDatabase = require("./config/database");
const productRoutes = require("./routes/productRoutes");
const userRoutes = require("./routes/userRoutes");
const logger = require("./middlewares/loggerMiddleware");
const errorHandler = require("./middlewares/errorMiddleware");

const app = express();

connectDatabase();

app.use(express.json());
app.use(logger);

app.use(productRoutes);
app.use(userRoutes);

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

# 6. Testando no Postman
/usuarios

Body JSON:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456"
}
```

Mandar faltando dados

```json
{
  "nome": "Ana",
  "email": "ana@email.com"
}
```

Testar senha curta

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123"
}
```

Testar e-mail duplicado

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456"
}
```

Conferir no MongoDb

# 🧪 Exercícios
## Exercício 1 — Melhorar validação de email 📧
No cadastro de usuário, crie uma validação simples:

o email precisa conter @

Se não tiver, retorne:

```json
{
  "erro": "Email inválido."
}
```

## Exercício 2 — Criar campo telefone 📱
Adicione o campo telefone no model de usuário.

Regras:

telefone deve ser obrigatório
o cadastro deve receber telefone no body
a resposta deve retornar o telefone

Exemplo de body:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456",
  "telefone": "11999999999"
}
```

## Exercício 3 — Criar usuário admin 👑
Permita receber o campo tipo no cadastro.

Regras:

se não enviar tipo, usar "cliente"
se enviar "admin", salvar como admin
se enviar qualquer outro valor, retornar erro

Valores permitidos:

```text
cliente
admin
```

Exemplo de erro:

```json
{
  "erro": "Tipo de usuário inválido."
}
```
