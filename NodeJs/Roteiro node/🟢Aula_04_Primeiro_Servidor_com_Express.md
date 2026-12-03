# Aula 4: Primeiro Servidor com Express
Status: Não iniciada
# 🚀 Aula 4 — Criando o primeiro servidor com Express
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai criar sua primeira API com Node.js e Express.

Ao final, você vai saber:

✅ o que é Express

✅ criar um projeto Node.js

✅ instalar dependências

✅ entender o package.json

✅ criar um servidor

✅ criar sua primeira rota

✅ testar a API no navegador ou Postman

# 1. O que é Express? ⚙️
Express é uma biblioteca do Node.js usada para criar APIs e servidores web.

Com Node.js puro, até dá para criar um servidor, mas o código fica mais trabalhoso.

Com Express, fica mais simples criar rotas como:

```text
GET /produtos
POST /usuarios
PUT /produtos/:id
DELETE /produtos/:id
```

Essas rotas serão usadas para criar sistemas reais, como:

loja online
plataforma de cursos
sistema de alunos
sistema de pedidos
sistema de login

# 2. O que você vai construir nesta aula? 🧱
Você vai criar uma API simples com uma rota inicial.

Quando alguém acessar:

```text
GET /
```

A API vai responder:

```json
{
  "message": "API funcionando"
}
```

Parece simples, mas esse é o primeiro passo para criar qualquer backend com Node.js.

# 3. Criando a pasta do projeto 📁
Crie uma pasta chamada:

```text
api-nodejs
```

Entre nessa pasta pelo terminal:

```bash
cd api-nodejs
```

Agora abra essa pasta no VS Code.

Se você já estiver no terminal dentro da pasta, pode usar:

```text
code .
```

# 4. Iniciando um projeto Node.js 📦
Dentro da pasta do projeto, execute:

```bash
npm init -y
```

Esse comando cria o arquivo:

```text
package.json
```

O package.json guarda as informações do projeto, como:

nome do projeto
versão
scripts
dependências instaladas

## Exemplo de package.json
Depois do comando, você verá algo parecido com isso:

```json
{
  "name": "api-nodejs",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

Por enquanto, o mais importante é entender:

```text
package.json = arquivo de configuração do projeto Node.js
```

# 5. Instalando o Express 🟢
Agora instale o Express:

```bash
npm install express
```

Depois disso, o Express será adicionado ao projeto.

Você também verá uma pasta chamada:

```bash
node_modules
```

Essa pasta guarda os pacotes instalados.

⚠️ Você não precisa editar a pasta node_modules.

# 6. Criando a estrutura do projeto 🗂️
Crie uma pasta chamada:

```text
src
```

Dentro dela, crie um arquivo chamado:

```text
server.js
```

A estrutura ficará assim:

```bash
api-nodejs/
  node_modules/
  src/
    server.js
  package.json
  package-lock.json
```

# 7. Criando o primeiro servidor 🚀
Dentro do arquivo src/server.js, escreva:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.json({ message: "API funcionando" });
});

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

Agora vamos entender cada parte.

# 8. Entendendo o código 🧠
## Importando o Express
```javascript
const express = require("express");
```

Aqui você está trazendo o Express para dentro do projeto.

## Criando a aplicação
```javascript
const app = express();
```

Aqui você cria a aplicação Express.

A variável app será usada para criar rotas e configurar o servidor.

## Criando uma rota
```javascript
app.get("/", (req, res) => {
  res.json({ message: "API funcionando" });
});
```

Aqui você criou uma rota do tipo GET.

Essa rota responde quando alguém acessa:

```text
/
```

O res.json() envia uma resposta em formato JSON.

## Iniciando o servidor
```javascript
app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

Aqui você está dizendo que o servidor vai rodar na porta 3000.

Quando o servidor iniciar, aparecerá no terminal:

```text
Servidor rodando na porta 3000
```

# 9. Rodando o servidor ▶️
No terminal, execute:

```bash
node src/server.js
```

Se tudo deu certo, você verá:

```text
Servidor rodando na porta 3000
```

Agora abra o navegador e acesse:

```text
http://localhost:3000
```

Você deve ver:

```json
{
  "message": "API funcionando"
}
```

🎉 Pronto. Você criou sua primeira API com Express.

# 10. O que é localhost? 🌐
localhost significa que o servidor está rodando no seu próprio computador.

Quando você acessa:

```text
http://localhost:3000
```

Você está acessando o servidor que acabou de criar.

A porta 3000 é como uma “entrada” para o servidor.

# 11. Melhorando o script do projeto ⚙️
Em vez de rodar sempre:

```bash
node src/server.js
```

Você pode criar um script no package.json.

Abra o package.json e altere a parte de scripts para:

```text
"scripts": {
  "dev": "node src/server.js"
}
```

Agora você pode rodar o projeto com:

```bash
npm run dev
```

Isso é mais comum em projetos reais.

# 12. Criando novas rotas 🔗
Agora vamos criar outras rotas.

No arquivo server.js, adicione:

```javascript
app.get("/produtos", (req, res) => {
  res.json([
    {
      id: 1,
      nome: "Mouse Gamer",
      preco: 120
    },
    {
      id: 2,
      nome: "Teclado Mecânico",
      preco: 250
    }
  ]);
});
```

Agora reinicie o servidor.

Pare o servidor com:

```text
Ctrl + C
```

Depois rode novamente:

```bash
npm run dev
```

Acesse no navegador:

```text
http://localhost:3000/produtos
```

Resposta esperada:

```json
[
  {
    "id": 1,
    "nome": "Mouse Gamer",
    "preco": 120
  },
  {
    "id": 2,
    "nome": "Teclado Mecânico",
    "preco": 250
  }
]
```

# 13. Exemplo contextualizado: plataforma de cursos 🎓
Agora imagine que você está criando uma API para uma plataforma de cursos.

Adicione esta rota:

```javascript
app.get("/cursos", (req, res) => {
  res.json([
    {
      id: 1,
      nome: "Node.js",
      cargaHoraria: 40
    },
    {
      id: 2,
      nome: "React",
      cargaHoraria: 30
    },
    {
      id: 3,
      nome: "Python",
      cargaHoraria: 50
    }
  ]);
});
```

Acesse:

```text
http://localhost:3000/cursos
```

Resposta esperada:

```json
[
  {
    "id": 1,
    "nome": "Node.js",
    "cargaHoraria": 40
  },
  {
    "id": 2,
    "nome": "React",
    "cargaHoraria": 30
  },
  {
    "id": 3,
    "nome": "Python",
    "cargaHoraria": 50
  }
]
```

Esse é o começo de uma API real.

# 14. Testando no Postman ou Insomnia 🧪
Além do navegador, você pode testar sua API no Postman ou Insomnia.

Faça assim:

Abra o Postman ou Insomnia
Escolha o método GET
Digite a URL:

```text
http://localhost:3000/produtos
```

Clique em enviar

Você deve receber a lista de produtos.

Depois teste:

```text
http://localhost:3000/cursos
```

# 15. Código completo da aula ✅
Seu arquivo src/server.js deve ficar assim:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.json({ message: "API funcionando" });
});

app.get("/produtos", (req, res) => {
  res.json([
    {
      id: 1,
      nome: "Mouse Gamer",
      preco: 120
    },
    {
      id: 2,
      nome: "Teclado Mecânico",
      preco: 250
    }
  ]);
});

app.get("/cursos", (req, res) => {
  res.json([
    {
      id: 1,
      nome: "Node.js",
      cargaHoraria: 40
    },
    {
      id: 2,
      nome: "React",
      cargaHoraria: 30
    },
    {
      id: 3,
      nome: "Python",
      cargaHoraria: 50
    }
  ]);
});

app.listen(3000, () => {
  console.log("Servidor rodando na porta 3000");
});
```

# 16. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ Express é uma biblioteca para criar APIs com Node.js

✅ npm init -y inicia um projeto Node.js

✅ npm install express instala o Express

✅ package.json guarda as configurações do projeto

✅ app.get() cria uma rota GET

✅ res.json() envia uma resposta em JSON

✅ app.listen() inicia o servidor

✅ localhost:3000 acessa sua API localmente

# 🧪 Exercícios
## Exercício 1 — Criar rota de status ⚙️
Crie uma rota:

```text
GET /status
```

Ela deve responder:

```json
{
  "status": "online",
  "message": "Servidor funcionando corretamente"
}
```

Teste no navegador ou Postman:

```text
http://localhost:3000/status
```

## Exercício 2 — Criar rota de alunos 🎓
Crie uma rota:

```text
GET /alunos
```

Ela deve retornar uma lista com 3 alunos.

Cada aluno deve ter:

```text
id
nome
email
curso
```

Exemplo:

```json
[
  {
    "id": 1,
    "nome": "Ana",
    "email": "ana@email.com",
    "curso": "Node.js"
  }
]
```

## Exercício 3 — Criar rota de pedidos 🛒
Crie uma rota:

```text
GET /pedidos
```

Ela deve retornar uma lista com 2 pedidos.

Cada pedido deve ter:

```text
id
cliente
produto
quantidade
total
status
```

Exemplo:

```json
[
  {
    "id": 1,
    "cliente": "Carlos",
    "produto": "Mouse Gamer",
    "quantidade": 2,
    "total": 240,
    "status": "Pago"
  }
]
```

Teste a rota no navegador ou Postman:

```text
http://localhost:3000/pedidos
```
