# Aula 17: Github
# 🚀 Aula 17 — GitHub, README, Postman e Deploy
## 🎯 Objetivo da aula
Nesta aula, você vai preparar sua API para virar um projeto de portfólio.

Ao final, você vai saber:

✅ organizar o projeto para GitHub

✅ criar .gitignore

✅ criar .env.example

✅ escrever um README profissional

✅ criar uma collection no Postman

✅ testar a API antes do deploy

✅ fazer deploy em uma plataforma online

✅ configurar variáveis de ambiente em produção

# 1. Por que essa aula importa? 💼
Saber programar a API é só uma parte do processo.

Para o mercado, você também precisa saber mostrar seu projeto.

Um projeto bom precisa ter:

```text
Código organizado
README claro
Rotas documentadas
Variáveis de ambiente protegidas
API publicada online
Link no GitHub
```

Isso mostra que você sabe trabalhar como desenvolvedor, não apenas escrever código.

# 2. O que vamos preparar? 🧱
Nesta aula, vamos preparar:

```text
GitHub
README
.env.example
Postman Collection
Deploy
Testes finais
```

No final, você terá:

```text
Link do repositório
Link da API online
Documentação básica
Collection de testes
```

# 3. Conferindo a estrutura do projeto 🗂️
Seu projeto deve estar parecido com isso:

```text
api-nodejs/
  src/
    config/
      database.js
    controllers/
      authController.js
      orderController.js
      productController.js
      userController.js
    middlewares/
      adminMiddleware.js
      authMiddleware.js
      errorMiddleware.js
      loggerMiddleware.js
    models/
      Order.js
      Product.js
      User.js
    routes/
      authRoutes.js
      orderRoutes.js
      productRoutes.js
      profileRoutes.js
      userRoutes.js
    services/
      orderService.js
      productService.js
      userService.js
    validations/
      orderValidation.js
      productValidation.js
    server.js
  .env
  .gitignore
  package.json
  package-lock.json
```

Se sua estrutura estiver diferente, tudo bem.

O mais importante é estar organizada.

# 4. Conferindo o .gitignore 🚫
O arquivo .gitignore serve para impedir que arquivos desnecessários ou sensíveis sejam enviados para o GitHub.

Na raiz do projeto, crie ou confira o arquivo:

```text
.gitignore
```

Adicione:

```bash
node_modules
.env
```

Você não deve subir:

```bash
node_modules = pasta pesada com dependências
.env = arquivo com senhas e chaves secretas
```

# 5. Criando o .env.example 🔑
O arquivo .env não vai para o GitHub.

Mas outro programador precisa saber quais variáveis o projeto usa.

Por isso, criamos:

```text
.env.example
```

Na raiz do projeto, crie esse arquivo:

```text
PORT=3000
MONGO_URL=coloque_sua_string_do_mongodb
JWT_SECRET=coloque_sua_chave_secreta
```

Esse arquivo pode ir para o GitHub porque não tem dados reais.

Ele serve como modelo.

# 6. Conferindo o package.json 📦
Abra o arquivo:

```text
package.json
```

Confira se existe o script:

```text
"scripts": {
  "dev": "node src/server.js",
  "start": "node src/server.js"
}
```

O script start é importante para o deploy.

Muitas plataformas usam:

```bash
npm start
```

para iniciar o servidor.

# 7. Código importante no server.js ⚙️
No deploy, a porta não deve ser fixa.

Confira se você está usando:

```javascript
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

Isso permite que a plataforma de deploy escolha a porta automaticamente.

Se você deixar apenas:

```javascript
app.listen(3000);
```

pode dar erro no deploy.

# 8. Testando tudo localmente antes do deploy 🧪
Antes de subir o projeto, teste as principais rotas.

Rode:

```bash
npm run dev
```

Teste:

```text
POST /usuarios
POST /login
GET /perfil
GET /produtos
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
POST /pedidos
GET /meus-pedidos
PATCH /pedidos/:id/status
```

Se algo não funciona localmente, provavelmente também não vai funcionar online.

# 9. Criando repositório no GitHub 🐙
Acesse o GitHub e crie um novo repositório.

Sugestão de nome:

```text
api-store-nodejs
```

Descrição:

```text
API REST de loja online com Node.js, Express, MongoDB, JWT e autenticação.
```

Deixe o repositório público se você quiser usar como portfólio.

# 10. Iniciando o Git no projeto 🧬
No terminal, dentro da pasta do projeto, rode:

```bash
git init
```

Depois adicione os arquivos:

```bash
git add .
```

Crie o primeiro commit:

```bash
git commit -m "primeira versão da api"
```

Agora conecte ao repositório do GitHub:

```bash
git remote add origin LINK_DO_REPOSITORIO
```

Exemplo:

```bash
git remote add origin https://github.com/seuusuario/api-store-nodejs.git
```

Envie o projeto:

```bash
git branch -M main
git push -u origin main
```

# 11. Erro comum: subir .env sem querer ⚠️
Antes de dar git push, confira se o .env não foi enviado.

Use:

```bash
git status
```

Se aparecer .env, pare e confira o .gitignore.

Se você já subiu o .env para o GitHub, troque imediatamente:

```text
senha do banco
JWT_SECRET
qualquer chave sensível
```

Nunca deixe senha real em repositório público.

# 12. Criando README profissional 📄
O README é a vitrine do seu projeto.

Ele precisa explicar:

```javascript
O que é o projeto
Quais tecnologias usa
Quais funcionalidades tem
Como rodar localmente
Quais rotas existem
Como configurar variáveis de ambiente
Link do deploy
```

Um bom README ajuda recrutadores e outros devs a entenderem seu projeto.

# 13. Modelo de README ✅
Crie o arquivo:

```text
README.md
```

Adicione:

```bash
# API Store Node.js

API REST de loja online desenvolvida com Node.js, Express, MongoDB e JWT.

## 🚀 Tecnologias usadas

- Node.js
- Express
- MongoDB
- Mongoose
- JWT
- Bcrypt
- Zod
- Dotenv
- Postman

## 📌 Funcionalidades

- Cadastro de usuários
- Login com JWT
- Autenticação de rotas
- Permissão de admin
- CRUD de produtos
- Filtros e paginação de produtos
- Criação de pedidos
- Listagem de pedidos do usuário logado
- Atualização de status do pedido por admin
- Validação de dados com Zod

## 🧱 Como rodar o projeto

### 1. Clone o repositório

```bash
git clone LINK_DO_REPOSITORIO
```

### 2. Entre na pasta

```bash
cd api-store-nodejs
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Crie o arquivo `.env`

Use o arquivo `.env.example` como base:

```
PORT=3000
MONGO_URL=sua_string_do_mongodb
JWT_SECRET=sua_chave_secreta
```

### 5. Rode o projeto

```bash
npm run dev
```

## 🔐 Rotas de autenticação

### Cadastro

```
POST /usuarios
```

Body:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456"
}
```

### Login

```
POST /login
```

Body:

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

## 📦 Rotas de produtos

```
GET /produtos
GET /produtos/:id
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
```

Rotas de criação, atualização e remoção exigem token de admin.

## 🛒 Rotas de pedidos

```
POST /pedidos
GET /meus-pedidos
GET /pedidos/:id
PATCH /pedidos/:id/status
```

## 🔑 Autenticação

Para acessar rotas protegidas, envie o token no header:

```
Authorization: Bearer SEU_TOKEN
```

## 🌐 Deploy

Link da API online:

```
COLOQUE_AQUI_O_LINK_DO_DEPLOY
```

## 👨‍💻 Autor

Desenvolvido como projeto de estudo para prática de backend com Node.js.
```

# 14. Criando collection no Postman 🧪
No Postman, crie uma collection chamada:

```text
API Store Node.js
```

Adicione as principais requisições:

```text
Cadastrar usuário
Login
Ver perfil
Listar produtos
Buscar produto por ID
Criar produto
Atualizar produto
Deletar produto
Criar pedido
Listar meus pedidos
Atualizar status do pedido
```

# 15. Usando variável de ambiente no Postman 🔧
No Postman, você pode criar uma variável:

```text
base_url
```

Valor local:

```text
http://localhost:3000
```

Depois, nas rotas, use:

```text
{{base_url}}/produtos
{{base_url}}/login
{{base_url}}/pedidos
```

Quando fizer deploy, basta trocar o valor de base_url para o link online.

# 16. Salvando token no Postman 🎫
Depois do login, copie o token.

Nas rotas protegidas, vá em Headers e adicione:

```text
Authorization: Bearer SEU_TOKEN
```

Ou use a aba Authorization:

```text
Type: Bearer Token
Token: SEU_TOKEN
```

Isso facilita os testes.

# 17. Exportando collection 📤
Depois de criar a collection:

Clique nos três pontinhos da collection
Clique em Export
Escolha o formato Collection v2.1
Salve o arquivo
-
Sugestão de nome:

```text
api-store-nodejs.postman_collection.json
```

Você pode colocar esse arquivo no repositório ou deixar um link no README.

# 18. Preparando para deploy 🌐
Antes do deploy, confira:

```text
.env não está no GitHub
.env.example existe
package.json tem script start
server.js usa process.env.PORT
MongoDB Atlas permite conexão externa
MONGO_URL está correta
JWT_SECRET está definido
```

Checklist rápido:

```text
✅ npm start funciona localmente
✅ npm install instala tudo
✅ API conecta no MongoDB
✅ rotas principais funcionam
```

# 19. Opção de deploy: Render 🚀
Uma opção simples para publicar API Node.js é o Render.

Fluxo geral:

```javascript
1. Criar conta no Render
2. Criar New Web Service
3. Conectar ao GitHub
4. Escolher o repositório
5. Configurar build e start
6. Adicionar variáveis de ambiente
7. Publicar
```

# 20. Configurações comuns no Render ⚙️
Use configurações parecidas com:

```text
Build Command: npm install
Start Command: npm start
```

Em Environment Variables, adicione:

```text
MONGO_URL=sua_string_do_mongodb
JWT_SECRET=sua_chave_secreta
```

Você não precisa colocar PORT manualmente na maioria dos casos, porque a plataforma define isso.

# 21. Ajustando MongoDB Atlas para deploy 🍃
Se o deploy não conectar no MongoDB, confira o acesso de IP no Atlas.

Durante o estudo, você pode liberar:

```text
0.0.0.0/0
```

Isso permite que o Render acesse seu banco.

Em um projeto real de produção, o ideal é restringir o acesso.

# 22. Testando a API online 🧪
Depois do deploy, você receberá um link parecido com:

```text
https://api-store-nodejs.onrender.com
```

Teste:

```text
GET https://api-store-nodejs.onrender.com/produtos
```

Se funcionar, atualize sua variável base_url no Postman.

Antes:

```text
http://localhost:3000
```

Depois:

```text
https://api-store-nodejs.onrender.com
```

Agora teste todas as rotas principais online.

# 23. Erros comuns no deploy ❌
## Erro 1 — Falta de npm start
Se aparecer erro ao iniciar, confira se o package.json tem:

```text
"start": "node src/server.js"
```

## Erro 2 — .env não existe no deploy
No deploy, o arquivo .env local não vai junto.

Você precisa cadastrar as variáveis no painel da plataforma:

```text
MONGO_URL
JWT_SECRET
```

## Erro 3 — MongoDB não conecta
Confira:

```text
string de conexão
senha do banco
usuário do banco
IP liberado no Atlas
nome do banco
```

## Erro 4 — Porta fixa
Errado:

```javascript
app.listen(3000);
```

Certo:

```javascript
const PORT = process.env.PORT || 3000;
app.listen(PORT);
```

# 24. O que colocar no LinkedIn depois? 💼
Quando o projeto estiver online, você pode publicar algo assim:

```text
Concluí uma API REST de loja online usando Node.js, Express, MongoDB e JWT.

O projeto possui cadastro de usuários, login, autenticação, permissão de admin, CRUD de produtos, filtros, paginação e criação de pedidos com cálculo automático de total.

Tecnologias: Node.js, Express, MongoDB, Mongoose, JWT, Bcrypt, Zod e Postman.

GitHub: LINK
API online: LINK
```

Esse tipo de publicação mostra prática real.

# 25. O que recrutadores observam nesse projeto? 👀
Um recrutador ou dev avaliando seu projeto pode observar:

```text
Organização das pastas
README claro
Uso de autenticação
Validações
Tratamento de erro
Rotas funcionando
Deploy online
Uso correto do GitHub
```

Projeto sem README parece abandonado.

Projeto com README bom passa muito mais profissionalismo.

# 26. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ GitHub é parte do portfólio

✅ .gitignore evita subir arquivos sensíveis

✅ .env.example documenta variáveis necessárias

✅ README explica o projeto

✅ Postman ajuda a testar e documentar rotas

✅ deploy publica sua API online

✅ variáveis de ambiente precisam ser configuradas na plataforma

✅ npm start é importante para produção

✅ projeto publicado passa mais credibilidade

# 🧪 Exercícios
## Exercício 1 — Criar README do projeto 📄
Crie um README.md com:

```javascript
nome do projeto
descrição
tecnologias usadas
funcionalidades
como rodar localmente
variáveis de ambiente
rotas principais
link do deploy
```

Use uma linguagem clara, como se outro programador fosse rodar seu projeto.

## Exercício 2 — Criar collection no Postman 🧪
Crie uma collection chamada:

```text
API Store Node.js
```

Inclua pelo menos estas rotas:

```text
POST /usuarios
POST /login
GET /perfil
GET /produtos
POST /produtos
PUT /produtos/:id
DELETE /produtos/:id
POST /pedidos
GET /meus-pedidos
PATCH /pedidos/:id/status
```

Depois exporte a collection.

## Exercício 3 — Fazer deploy da API 🌐
Publique sua API em uma plataforma de deploy.

Depois teste:

```text
GET /produtos
POST /usuarios
POST /login
GET /perfil
```

Entrega esperada:

```text
link do GitHub
link da API online
print da API funcionando
collection do Postman
```
