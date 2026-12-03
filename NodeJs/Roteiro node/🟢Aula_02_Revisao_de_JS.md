# Aula 2: Revisão de JS
Status: Não iniciada
# 🚀 Aula 2 — JavaScript essencial para Node.js
## 🎯 Objetivo da aula
[!abstract] Nesta aula, o aluno vai revisar o JavaScript que realmente importa para começar com Node.js.

Ao final, ele vai saber usar:

✅ const e let

✅ tipos de dados

✅ objetos

✅ arrays

✅ funções

✅ arrow functions

✅ map, filter e find

✅ condicionais

✅ template strings

# 1. Por que revisar JavaScript? 🧠
Node.js usa JavaScript.

Então, antes de criar APIs, rotas e banco de dados, o aluno precisa dominar a base da linguagem.

Mas aqui o foco não é aprender tudo de JavaScript.

O foco é aprender o que aparece no backend.

No mercado, você vai usar JavaScript para:

receber dados de usuários
validar informações
calcular valores
buscar dados em listas
montar respostas
organizar regras de negócio

# 2. Variáveis: const e let 📦
Variáveis servem para guardar informações.

Em JavaScript moderno, usamos principalmente:

```javascript
const
let
```

## const
Use const quando o valor não vai ser trocado.

```javascript
const nome = "Ana";
const curso = "Node.js";

console.log(nome);
console.log(curso);
```

## let
Use let quando o valor pode mudar.

```javascript
let idade = 20;

idade = 21;

console.log(idade);
```

## Exemplo contextualizado 🎓
Imagine um sistema de alunos.

```javascript
const nomeAluno = "Mariana";
let progresso = 0;

progresso = 25;

console.log(`${nomeAluno} concluiu ${progresso}% do curso.`);
```

Saída:

```text
Mariana concluiu 25% do curso.
```

# 3. Tipos de dados 🧩
Os principais tipos que vamos usar são:

```text
string
number
boolean
array
object
```

## String
Texto.

```javascript
const nome = "Carlos";
const email = "carlos@email.com";
```

## Number
Número.

```javascript
const idade = 25;
const preco = 99.90;
```

## Boolean
Verdadeiro ou falso.

```javascript
const alunoAtivo = true;
const pagamentoAprovado = false;
```

## Array
Lista de dados.

```javascript
const cursos = ["Node.js", "React", "Python"];
```

## Object
Objeto com várias informações.

```javascript
const aluno = {
  nome: "Ana",
  idade: 22,
  curso: "Node.js"
};
```

# 4. Objetos no backend 🧱
Objetos são muito usados em APIs.

Quando um usuário se cadastra, os dados podem chegar assim:

```javascript
const usuario = {
  nome: "Ana",
  email: "ana@email.com",
  senha: "123456"
};
```

Para acessar uma informação:

```text
console.log(usuario.nome);
console.log(usuario.email);
```

## Exemplo: produto de loja 🛒
```javascript
const produto = {
  id: 1,
  nome: "Mouse Gamer",
  preco: 120,
  estoque: 10
};

console.log(`Produto: ${produto.nome}`);
console.log(`Preço: R$${produto.preco}`);
```

Saída:

```text
Produto: Mouse Gamer
Preço: R$120
```

# 5. Arrays no backend 📋
Arrays são listas.

No backend, usamos arrays para representar listas de usuários, produtos, pedidos e cursos.

```javascript
const produtos = ["Mouse", "Teclado", "Monitor"];

console.log(produtos[0]);
console.log(produtos[1]);
```

Saída:

```text
Mouse
Teclado
```

## Array de objetos
Esse formato aparece muito em APIs.

```javascript
const produtos = [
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
];

console.log(produtos);
```

Esse tipo de estrutura será muito usado quando criarmos CRUD.

# 6. Condicionais ✅
Condicionais servem para criar regras.

Usamos:

```text
if
else
```

## Exemplo: idade mínima
```javascript
const idade = 17;

if (idade >= 18) {
  console.log("Cadastro aprovado.");
} else {
  console.log("Cadastro negado.");
}
```

## Exemplo: produto com estoque 📦
```javascript
const produto = {
  nome: "Mouse Gamer",
  estoque: 0
};

if (produto.estoque > 0) {
  console.log("Produto disponível.");
} else {
  console.log("Produto indisponível.");
}
```

# 7. Funções ⚙️
Funções servem para reaproveitar código.

Em backend, usamos funções para organizar regras.

## Exemplo simples
```javascript
function mostrarMensagem() {
  console.log("API funcionando.");
}

mostrarMensagem();
```

## Função com parâmetro
```javascript
function saudarAluno(nome) {
  console.log(`Bem-vindo, ${nome}!`);
}

saudarAluno("Lucas");
saudarAluno("Mariana");
```

## Função com retorno
```javascript
function calcularTotal(preco, quantidade) {
  return preco * quantidade;
}

const total = calcularTotal(120, 3);

console.log(total);
```

Saída:

```text
360
```

# 8. Arrow functions 🏹
Arrow function é uma forma moderna de criar funções.

```javascript
const calcularTotal = (preco, quantidade) => {
  return preco * quantidade;
};

const total = calcularTotal(120, 3);

console.log(total);
```

Quando a função tem apenas uma linha, podemos simplificar:

```javascript
const calcularTotal = (preco, quantidade) => preco * quantidade;

console.log(calcularTotal(120, 3));
```

# 9. Template strings 🧾
Template string permite misturar texto com variáveis.

Usamos crases:

```javascript
const nome = "Ana";
const curso = "Node.js";

console.log(`Meu nome é ${nome} e estudo ${curso}.`);
```

Saída:

```text
Meu nome é Ana e estudo Node.js.
```

# 10. Métodos importantes de array 🔍
No backend, você vai trabalhar muito com listas.

Os métodos mais importantes para começar são:

```text
map
filter
find
```

# 11. map — transformar uma lista
O map percorre uma lista e cria uma nova lista.
## Exemplo: pegar só os nomes dos produtos
```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120 },
  { id: 2, nome: "Teclado Mecânico", preco: 250 },
  { id: 3, nome: "Monitor", preco: 900 }
];

const nomes = produtos.map((produto) => produto.nome);

console.log(nomes);
```

Saída:

```text
[ 'Mouse Gamer', 'Teclado Mecânico', 'Monitor' ]
```

# 12. filter — filtrar uma lista
O filter cria uma nova lista apenas com os itens que passam em uma condição.
## Exemplo: produtos acima de R$200
```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120 },
  { id: 2, nome: "Teclado Mecânico", preco: 250 },
  { id: 3, nome: "Monitor", preco: 900 }
];

const produtosCaros = produtos.filter((produto) => produto.preco > 200);

console.log(produtosCaros);
```

Saída:

```text
[
  { id: 2, nome: 'Teclado Mecânico', preco: 250 },
  { id: 3, nome: 'Monitor', preco: 900 }
]
```

# 13. find — encontrar um item
O find busca o primeiro item que atende uma condição.
## Exemplo: buscar produto por ID
```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120 },
  { id: 2, nome: "Teclado Mecânico", preco: 250 },
  { id: 3, nome: "Monitor", preco: 900 }
];

const produtoEncontrado = produtos.find((produto) => produto.id === 2);

console.log(produtoEncontrado);
```

Saída:

```text
{ id: 2, nome: 'Teclado Mecânico', preco: 250 }
```

Esse tipo de busca será usado quando criarmos rotas como:

```text
GET /produtos/:id
```

# 14. Exemplo completo: regra de pedido 🛒
Agora vamos juntar os conceitos.

```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120, estoque: 10 },
  { id: 2, nome: "Teclado Mecânico", preco: 250, estoque: 0 },
  { id: 3, nome: "Monitor", preco: 900, estoque: 5 }
];

const produtoId = 1;
const quantidade = 2;

const produto = produtos.find((item) => item.id === produtoId);

if (!produto) {
  console.log("Produto não encontrado.");
} else if (produto.estoque < quantidade) {
  console.log("Estoque insuficiente.");
} else {
  const total = produto.preco * quantidade;

  console.log(`Produto: ${produto.nome}`);
  console.log(`Quantidade: ${quantidade}`);
  console.log(`Total: R$${total}`);
}
```

Saída esperada:

```text
Produto: Mouse Gamer
Quantidade: 2
Total: R$240
```

Aqui usamos:

✅ array

✅ objeto

✅ find

✅ condicional

✅ cálculo

✅ template string

Isso é muito parecido com regras reais de backend.

# 15. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ const para valores fixos

✅ let para valores que mudam

✅ tipos básicos de dados

✅ objetos para representar entidades

✅ arrays para listas

✅ condicionais para regras

✅ funções para organizar código

✅ arrow functions

✅ template strings

✅ map, filter e find

# 🧪 Exercícios
## Exercício 1 — Dados de usuário 👤
Crie um arquivo:

```text
exercicio1.js
```

Crie um objeto chamado usuario com:

```text
nome
email
idade
ativo
```

Depois mostre no terminal uma mensagem assim:

```text
Usuário Ana, email ana@email.com, possui 22 anos.
```

Se o usuário estiver ativo, mostre:

```text
Usuário ativo.
```

Se não estiver, mostre:

```text
Usuário inativo.
```

## Exercício 2 — Lista de cursos 🎓
Crie um arquivo:

```text
exercicio2.js
```

Crie um array de cursos:

```javascript
const cursos = [
  { id: 1, nome: "Node.js", cargaHoraria: 40 },
  { id: 2, nome: "React", cargaHoraria: 30 },
  { id: 3, nome: "Python", cargaHoraria: 50 }
];
```

Faça:

Use map para criar uma lista apenas com os nomes dos cursos.
Use filter para listar cursos com carga horária maior que 35.
Mostre os resultados no terminal.

## Exercício 3 — Buscar produto por ID 🛒
Crie um arquivo:

```text
exercicio3.js
```

Crie um array de produtos:

```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120, estoque: 10 },
  { id: 2, nome: "Teclado Mecânico", preco: 250, estoque: 0 },
  { id: 3, nome: "Monitor", preco: 900, estoque: 5 }
];
```

Crie uma variável:

```javascript
const produtoId = 2;
```

Use find para buscar o produto.

Depois crie uma regra:

Se o produto não existir, mostre Produto não encontrado.
Se o estoque for 0, mostre Produto sem estoque.
Se tiver estoque, mostre Produto disponível.
