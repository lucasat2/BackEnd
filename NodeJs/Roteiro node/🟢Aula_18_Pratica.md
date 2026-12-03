# 🚀 Aula 18 — Projeto de Portfólio: API Store
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai finalizar o projeto principal do curso: uma API completa de loja online.

Ao final, você vai saber:

✅ revisar a API completa

✅ organizar os arquivos finais

✅ testar os fluxos principais

✅ preparar o projeto para entrevista

✅ criar uma entrega profissional

✅ explicar seu projeto como dev júnior

✅ identificar melhorias futuras

# 1. O que você construiu até aqui? 🧱
Durante o curso, você saiu do zero e construiu uma API backend com Node.js.

Sua API já tem:

cadastro de usuários
login com JWT
senha criptografada
rotas protegidas
permissão de admin
CRUD de produtos
MongoDB
validação com Zod
filtros
paginação
criação de pedidos
cálculo de total no backend
controle simples de estoque
deploy
README
collection no Postman

Isso já é um projeto real para portfólio.

# 2. Projeto final: API Store 🛒
O projeto final será uma API de loja online.

Nome sugerido:

```text
API Store Node.js
```

Descrição:

```text
API REST para loja online com autenticação, produtos, pedidos, permissões e banco de dados MongoDB.
```

Tecnologias usadas:

```text
Node.js
Express
MongoDB
Mongoose
JWT
Bcrypt
Zod
Dotenv
Postman
GitHub
Deploy
```

# 3. Funcionalidades obrigatórias ✅
Seu projeto final precisa ter:
## Usuários 👤
cadastro de usuário
login
senha criptografada
usuário comum
usuário admin
## Autenticação 🔐
login com JWT
middleware de autenticação
rota protegida /perfil
bloqueio sem token
bloqueio com token inválido
## Produtos 📦
criar produto
listar produtos
buscar produto por ID
atualizar produto
deletar produto
filtro por categoria
busca por nome
paginação
permissão de admin para criar, editar e deletar
## Pedidos 🛒
criar pedido com usuário logado
calcular total no backend
buscar preço real no banco
impedir pedido sem estoque
reduzir estoque após pedido
listar pedidos do usuário logado
buscar pedido por ID
admin atualizar status do pedido
## Projeto profissional 💼
README completo
.env.example
.gitignore
GitHub organizado
API publicada online
collection no Postman

# 4. Estrutura final do projeto 🗂️
A estrutura recomendada é:

```text
api-store-nodejs/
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
  .env.example
  .gitignore
  README.md
  package.json
  package-lock.json
```

Se seu projeto estiver parecido com isso, já está bem organizado.

# 5. Checklist antes da entrega 📌
Antes de considerar o projeto finalizado, confira:

```text
✅ O servidor roda localmente
✅ O MongoDB conecta corretamente
✅ O cadastro funciona
✅ O login retorna token
✅ A rota /perfil exige token
✅ Cliente não consegue criar produto
✅ Admin consegue criar produto
✅ Produtos são salvos no MongoDB
✅ Filtro de produtos funciona
✅ Paginação funciona
✅ Pedido calcula total no backend
✅ Pedido reduz estoque
✅ Cliente vê apenas seus pedidos
✅ Admin altera status do pedido
✅ README está completo
✅ API está online
✅ Collection do Postman foi criada
```

Esse checklist evita entregar projeto quebrado.

# 6. Fluxo principal para testar no Postman 🧪
Agora você vai testar o fluxo real da aplicação.
## Passo 1 — Criar usuário cliente
Rota:

```text
POST /usuarios
```

Body:

```json
{
  "nome": "Ana Cliente",
  "email": "cliente@email.com",
  "senha": "123456",
  "tipo": "cliente"
}
```

Resultado esperado:

```json
{
  "id": "ID_DO_USUARIO",
  "nome": "Ana Cliente",
  "email": "cliente@email.com",
  "tipo": "cliente"
}
```

## Passo 2 — Criar usuário admin
Rota:

```text
POST /usuarios
```

Body:

```json
{
  "nome": "Admin",
  "email": "admin@email.com",
  "senha": "123456",
  "tipo": "admin"
}
```

Resultado esperado:

```json
{
  "id": "ID_DO_ADMIN",
  "nome": "Admin",
  "email": "admin@email.com",
  "tipo": "admin"
}
```

## Passo 3 — Fazer login como admin
Rota:

```text
POST /login
```

Body:

```json
{
  "email": "admin@email.com",
  "senha": "123456"
}
```

Copie o token retornado.

Você vai usar esse token para criar produtos.

## Passo 4 — Criar produto como admin
Rota:

```text
POST /produtos
```

Header:

```text
Authorization: Bearer TOKEN_DO_ADMIN
```

Body:

```json
{
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática",
  "estoque": 10
}
```

Resultado esperado:

```json
{
  "_id": "ID_DO_PRODUTO",
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática",
  "estoque": 10
}
```

## Passo 5 — Listar produtos
Rota:

```text
GET /produtos
```

Teste também com filtros:

```text
GET /produtos?search=mouse
GET /produtos?categoria=Informática
GET /produtos?page=1&limit=10
```

## Passo 6 — Fazer login como cliente
Rota:

```text
POST /login
```

Body:

```json
{
  "email": "cliente@email.com",
  "senha": "123456"
}
```

Copie o token do cliente.

## Passo 7 — Criar pedido como cliente
Rota:

```text
POST /pedidos
```

Header:

```text
Authorization: Bearer TOKEN_DO_CLIENTE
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

Resultado esperado:

```json
{
  "_id": "ID_DO_PEDIDO",
  "usuario": "ID_DO_CLIENTE",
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

## Passo 8 — Listar meus pedidos
Rota:

```text
GET /meus-pedidos
```

Header:

```text
Authorization: Bearer TOKEN_DO_CLIENTE
```

Resultado esperado:

```json
[
  {
    "_id": "ID_DO_PEDIDO",
    "usuario": "ID_DO_CLIENTE",
    "total": 240,
    "status": "pendente"
  }
]
```

## Passo 9 — Atualizar status como admin
Rota:

```text
PATCH /pedidos/ID_DO_PEDIDO/status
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

Resultado esperado:

```json
{
  "_id": "ID_DO_PEDIDO",
  "status": "pago"
}
```

# 7. Testes de erro obrigatórios ❌
Um projeto bom não testa só o caminho feliz.

Você também precisa testar erros.
## Cadastro sem senha
```json
{
  "nome": "Ana",
  "email": "ana@email.com"
}
```

Resposta esperada:

```json
{
  "erro": "Nome, email e senha são obrigatórios."
}
```

## Login com senha errada
```json
{
  "email": "cliente@email.com",
  "senha": "errada"
}
```

Resposta esperada:

```json
{
  "erro": "Email ou senha inválidos."
}
```

## Criar produto sem token
Rota:

```text
POST /produtos
```

Resposta esperada:

```json
{
  "erro": "Token não enviado."
}
```

## Criar produto como cliente
Header:

```text
Authorization: Bearer TOKEN_DO_CLIENTE
```

Resposta esperada:

```json
{
  "erro": "Acesso negado. Apenas administradores podem acessar esta rota."
}
```

## Buscar produto com ID inválido
Rota:

```text
GET /produtos/123
```

Resposta esperada:

```json
{
  "erro": "ID inválido."
}
```

## Criar pedido sem estoque
Body:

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

Resposta esperada:

```json
{
  "erro": "Estoque insuficiente para o produto: Mouse Gamer"
}
```

# 8. Entrega final do projeto 📦
A entrega final deve ter:

```text
1. Link do GitHub
2. Link da API online
3. README completo
4. Collection do Postman
5. Prints dos testes principais
6. Pequeno vídeo explicando a API
```

Esse conjunto já deixa o projeto bem mais forte para portfólio.

# 9. Como gravar um vídeo explicando o projeto 🎥
Grave um vídeo curto de 3 a 5 minutos.

Roteiro sugerido:

```text
1. Apresente o projeto
2. Mostre o README
3. Mostre a estrutura de pastas
4. Explique as tecnologias usadas
5. Faça login no Postman
6. Crie um produto como admin
7. Crie um pedido como cliente
8. Mostre o deploy funcionando
9. Finalize explicando o que aprendeu
```

Você não precisa parecer especialista.

Você precisa mostrar clareza.

# 10. Como explicar o projeto em entrevista 💬
Se perguntarem:

```text
“Me fala sobre esse projeto.”
```

Você pode responder:

```text
Eu desenvolvi uma API REST de loja online usando Node.js, Express e MongoDB.

O projeto tem cadastro de usuários, login com JWT, criptografia de senha com bcrypt, autenticação de rotas, permissão de admin, CRUD de produtos, filtros, paginação e criação de pedidos.

Nos pedidos, o backend busca o preço real do produto no banco, calcula o total automaticamente e reduz o estoque após a compra.

Também organizei o projeto em camadas, separando routes, controllers, services, models, middlewares e validations.
```

Essa resposta é simples, clara e profissional.

# 11. Como explicar as tecnologias 🧠
## Node.js
```text
Usei Node.js para criar o backend com JavaScript.
Express
```

```text
Usei Express para criar as rotas da API e controlar requisições e respostas.
MongoDB
```

```text
Usei MongoDB para salvar usuários, produtos e pedidos.
Mongoose
```

```text
Usei Mongoose para criar schemas, models e acessar o MongoDB pelo código.
JWT
```

```text
Usei JWT para autenticar usuários e proteger rotas.
Bcrypt
```

```text
Usei bcrypt para criptografar senhas antes de salvar no banco.
Zod
```

```text
Usei Zod para validar os dados enviados para a API.
```

# 12. Perguntas comuns em entrevista 🎯
## “Por que você não salvou a senha pura?”
Resposta:

```text
Porque isso seria inseguro. Usei bcrypt para salvar apenas a senha criptografada no banco.
```

## “Como você protegeu as rotas?”
Resposta:

```text
Criei um middleware de autenticação que lê o token no header Authorization, valida com JWT e salva os dados do usuário em req.user.
```

## “Como funciona a permissão de admin?”
Resposta:

```text
Depois que o usuário é autenticado, outro middleware verifica se req.user.tipo é admin. Se não for, a API retorna 403.
```

## “Por que o preço do pedido é calculado no backend?”
Resposta:

```text
Porque o frontend não é confiável para regras críticas. O usuário envia apenas o produto e a quantidade. A API busca o preço real no banco e calcula o total.
```

## “Como você organizou o projeto?”
Resposta:

```text
Separei o projeto em routes, controllers, services, models, middlewares e validations. Isso deixa o código mais limpo e fácil de manter.
```

# 13. Melhorias futuras para colocar no README 🚀
Você pode criar uma seção chamada:

```text
Melhorias futuras
```

Sugestões:

```text
- adicionar testes automatizados
- adicionar documentação com Swagger
- adicionar upload de imagem de produto
- adicionar recuperação de senha
- adicionar carrinho de compras
- adicionar integração com pagamento
- adicionar histórico detalhado de status
- adicionar Docker
- melhorar controle de estoque com transações
```

Isso mostra que você entende que o projeto pode evoluir.

# 14. O que evitar nesse projeto ⚠️
Evite entregar com:

```text
README vazio
API sem deploy
.env no GitHub
rotas quebradas
senha aparecendo na resposta
produto criado sem validação
pedido aceitando preço do frontend
código todo dentro do server.js
```

Esses erros passam uma imagem ruim.

Seu projeto não precisa ser gigante.

Mas precisa funcionar bem.

# 15. Publicação para LinkedIn 💼
Depois de finalizar, publique no LinkedIn.

Modelo:

```javascript
Finalizei minha API REST de loja online com Node.js 🚀

Neste projeto, desenvolvi um backend completo com:

✅ Cadastro de usuários
✅ Login com JWT
✅ Senhas criptografadas com bcrypt
✅ Permissão de admin
✅ CRUD de produtos
✅ Filtros e paginação
✅ Criação de pedidos
✅ Cálculo automático de total
✅ Controle de estoque
✅ MongoDB
✅ Deploy online

Esse projeto foi importante para praticar conceitos reais de backend, como autenticação, validação, relacionamento entre dados e organização em camadas.

GitHub: COLOQUE_O_LINK
API online: COLOQUE_O_LINK
```

# 16. O que esse projeto prova para o mercado? 📌
Esse projeto mostra que você sabe:

✅ criar uma API REST

✅ organizar um backend

✅ conectar com banco de dados

✅ criar autenticação

✅ proteger rotas

✅ criar permissão de usuário

✅ validar dados

✅ tratar erros

✅ criar relacionamento entre dados

✅ publicar API online

✅ documentar projeto no GitHub

Isso é muito melhor do que apenas dizer:

```text
Estou estudando Node.js.
```

Agora você pode dizer:

```javascript
Eu construí e publiquei uma API completa com Node.js.
```

# 17. Checklist final para portfólio ✅
Antes de divulgar, confira:

```text
✅ GitHub público
✅ README completo
✅ API online funcionando
✅ Collection do Postman pronta
✅ .env não está no GitHub
✅ .env.example está no GitHub
✅ Rotas principais testadas
✅ Cadastro funcionando
✅ Login funcionando
✅ Token funcionando
✅ Admin funcionando
✅ Pedido funcionando
✅ Estoque sendo reduzido
✅ Link publicado no LinkedIn
```

# 18. Conclusão da aula 🏁
Nesta aula, você finalizou o projeto principal do curso.

Você construiu uma API com recursos reais de mercado:

```text
Node.js
Express
MongoDB
JWT
Bcrypt
Zod
CRUD
Autenticação
Permissão
Pedidos
Deploy
GitHub
```

Esse projeto é suficiente para você começar a montar um portfólio backend júnior.

O próximo passo não é aprender mil ferramentas novas.

O próximo passo é melhorar esse projeto, criar mais um projeto parecido e começar a se candidatar para vagas com algo concreto para mostrar.

# 🧪 Exercícios
## Exercício 1 — Checklist técnico final ✅
Revise seu projeto e marque se está funcionando:

```text
[ ] POST /usuarios
[ ] POST /login
[ ] GET /perfil
[ ] GET /produtos
[ ] GET /produtos/:id
[ ] POST /produtos
[ ] PUT /produtos/:id
[ ] DELETE /produtos/:id
[ ] POST /pedidos
[ ] GET /meus-pedidos
[ ] GET /pedidos/:id
[ ] PATCH /pedidos/:id/status
```

Se alguma rota falhar, corrija antes de publicar.

## Exercício 2 — Gravar explicação do projeto 🎥
Grave um vídeo de 3 a 5 minutos explicando:

```text
1. O que é o projeto
2. Quais tecnologias usou
3. Como funciona o login
4. Como funciona a permissão de admin
5. Como funciona o pedido
6. Como rodar o projeto
7. Onde está o deploy
```

Esse vídeo pode ser usado como apoio no LinkedIn ou em processos seletivos.

## Exercício 3 — Publicar no LinkedIn 💼
Faça uma publicação apresentando o projeto.

Inclua:

```text
- nome do projeto
- tecnologias usadas
- principais funcionalidades
- o que você aprendeu
- link do GitHub
- link da API online
```

Objetivo: transformar o projeto em vitrine para recrutadores e outros devs.
