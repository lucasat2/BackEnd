# Aula 1: Introdução
Status: Não iniciada
# 🚀 Aula 1 — O que é Backend e onde o Node.js entra
## 🎯 Objetivo da aula
[!abstract] Ao final desta aula, o aluno vai entender:

✅ O que é backend

✅ O que é Node.js

✅ O que é uma API

✅ Como instalar o ambiente básico

✅ Como rodar o primeiro código com Node.js

# 1. O que é backend? ⚙️
Backend é a parte “por trás” de um sistema.

Quando você usa um app, você vê telas, botões e formulários. Isso é o frontend.

Mas quando você faz login, cadastra um produto ou finaliza uma compra, quem processa isso é o backend.
## Exemplo: app de delivery 🍔
O usuário vê:

restaurantes
carrinho
botão de pagar
status do pedido

O backend faz:

verifica login
busca restaurantes
calcula o total
salva o pedido
atualiza o status

Resumo:

```text
Frontend = parte visual
Backend = regras e processamento
Banco de dados = onde as informações ficam salvas
```

# 2. O que é uma API? 🔗
API é a forma de comunicação entre o frontend e o backend.

Exemplo:

O usuário clica em “ver produtos”.

O frontend pede:

```text
GET /produtos
```

O backend responde:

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

Depois o frontend mostra esses produtos na tela.

# 3. O que é Node.js? 🟢
Node.js permite usar JavaScript fora do navegador.

Com Node.js, podemos criar:

APIs
servidores
sistemas backend
automações
integrações com banco de dados

Antes:

```text
JavaScript rodava principalmente no navegador.
```

Agora, com Node.js:

```text
JavaScript também roda no servidor.
```

Exemplo:

```text
console.log("Olá, Node.js!");
```

# 4. Onde Node.js é usado no mercado? 💼
Node.js pode ser usado em:
## Loja online 🛒
cadastrar produtos
criar pedidos
controlar estoque
processar login
## Plataforma de cursos 🎓
cadastrar alunos
liberar aulas
registrar progresso
emitir certificados
## Sistema de RH 👥
cadastrar candidatos
listar currículos
atualizar status do processo seletivo

# 5. O que um backend júnior precisa saber? 🎯
Para entrar no mercado, o foco é aprender:

✅ criar APIs

✅ criar rotas

✅ receber dados

✅ validar informações

✅ criar CRUD

✅ conectar banco de dados

✅ criar login

✅ proteger rotas

✅ usar GitHub

✅ fazer deploy básico

# 6. O que é CRUD? 🧱
CRUD é a base de muitos sistemas.

Exemplo em uma loja:

```text
Criar produto: Mouse Gamer
Listar produtos cadastrados
Atualizar preço do Mouse Gamer
Deletar produto
```

# 7. Ferramentas da aula 🛠️
Instale:

Node.js
VS Code
Git
Postman ou Insomnia

Para verificar se o Node.js foi instalado:

```bash
node -v
```

Para verificar o npm:

```bash
npm -v
```

Se aparecer uma versão, está funcionando.

# 8. Primeiro código com Node.js 👨‍💻
## Passo 1 — Criar a pasta
Crie uma pasta:

```text
curso-nodejs
```

Dentro dela:

```text
aula-01
```

## Passo 2 — Abrir no VS Code
Abra a pasta aula-01 no VS Code.

## Passo 3 — Criar o arquivo
Crie o arquivo:

```text
index.js
```

## Passo 4 — Escrever o código
```text
console.log("Olá, Node.js!");
```

## Passo 5 — Rodar no terminal
No terminal, execute:

```bash
node index.js
```

Resultado esperado:

```text
Olá, Node.js!
```

🎉 Pronto! Você rodou seu primeiro código com Node.js.

# 9. Exemplo 1 — Cadastro de aluno 🎓
```javascript
const nomeAluno = "Mariana";
const curso = "Node.js";

console.log(`Bem-vinda, ${nomeAluno}! Você está estudando ${curso}.`);
```

Saída:

```text
Bem-vinda, Mariana! Você está estudando Node.js.
```

Aqui usamos variáveis e template string.

# 10. Exemplo 2 — Pedido de loja 🛒
```javascript
const produto = "Mouse Gamer";
const preco = 120;
const quantidade = 3;

const total = preco * quantidade;

console.log("Produto:", produto);
console.log("Preço:", preco);
console.log("Quantidade:", quantidade);
console.log("Total:", total);
```

Saída:

```text
Produto: Mouse Gamer
Preço: 120
Quantidade: 3
Total: 360
```

Esse tipo de cálculo é comum no backend.

# 11. Exemplo 3 — Regra de cadastro ✅
```javascript
const nome = "Carlos";
const idade = 17;

if (idade >= 18) {
  console.log(`${nome}, cadastro aprovado.`);
} else {
  console.log(`${nome}, cadastro negado.`);
}
```

Saída:

```text
Carlos, cadastro negado.
```

Isso é uma regra de negócio.

Exemplos de regras:

idade mínima
senha obrigatória
produto não pode ter preço negativo
pedido precisa ter pelo menos um item

# 12. Resumo da aula 📌
[!abstract] Você aprendeu:

✅ Backend processa as regras do sistema

✅ API conecta frontend e backend

✅ Node.js permite usar JavaScript no backend

✅ CRUD é criar, listar, atualizar e deletar

✅ console.log() mostra mensagens no terminal

✅ node index.js executa um arquivo JavaScript

# 🧪 Exercícios
## Exercício 1 — Primeira mensagem
Crie um arquivo:

```text
exercicio1.js
```

Mostre no terminal:

```text
Estou aprendendo Node.js para trabalhar com backend.
```

Execute:

```bash
node exercicio1.js
```

## Exercício 2 — Dados do aluno
Crie um arquivo:

```text
exercicio2.js
```

Crie as variáveis:

```javascript
const nome = "Ana";
const idade = 22;
const curso = "Node.js";
```

Mostre:

```text
Meu nome é Ana, tenho 22 anos e estou estudando Node.js.
```

## Exercício 3 — Pedido com frete grátis
Crie um arquivo:

```text
exercicio3.js
```

Crie:

```javascript
const produto = "Mouse Gamer";
const preco = 120;
const quantidade = 3;
```

Calcule o total.

Depois crie uma regra:

```text
Se o total for maior ou igual a 300, mostrar: Frete grátis.
Caso contrário, mostrar: Frete pago.
```

Exemplo esperado:

```text
Produto: Mouse Gamer
Total: 360
Frete grátis.
```
