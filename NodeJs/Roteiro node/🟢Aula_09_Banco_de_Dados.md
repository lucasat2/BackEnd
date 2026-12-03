# Aula 9: Banco de Dados
Status: Não iniciada
# 🚀 Aula 9 — Banco de Dados para Backend
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai entender o papel do banco de dados em uma aplicação backend.

Ao final, você vai saber:

✅ por que usar banco de dados

✅ diferença entre SQL e NoSQL

✅ o que é MongoDB

✅ o que é collection

✅ o que é document

✅ o que é schema

✅ o que é model

✅ como pensar as entidades de um sistema

# 1. Por que precisamos de banco de dados? 🗄️
Até agora, você usou arrays para guardar produtos.

Exemplo:

```javascript
let produtos = [
  {
    id: 1,
    nome: "Mouse Gamer",
    preco: 120
  }
];
```

Isso funciona para aprender, mas não serve para um sistema real.

O problema é simples:

```text
Quando o servidor reinicia, os dados do array somem.
```

Em um projeto real, os dados precisam continuar salvos.

Por isso usamos banco de dados.

# 2. O que o banco de dados guarda? 📦
Um banco de dados pode guardar informações como:

usuários
produtos
pedidos
pagamentos
alunos
cursos
certificados
endereços
histórico de compras

Exemplo em uma loja online:

```text
Usuários fazem login
Produtos são cadastrados
Pedidos são realizados
Pagamentos são registrados
```

Tudo isso precisa ficar salvo.

# 3. Backend + banco de dados ⚙️
O backend é responsável por conversar com o banco de dados.

Exemplo:

```text
Usuário pede a lista de produtos
        ↓
Backend recebe a requisição
        ↓
Backend busca produtos no banco
        ↓
Banco devolve os produtos
        ↓
Backend responde para o usuário
```

Na prática:

```text
GET /produtos
```

responde com dados salvos no banco.

# 4. SQL x NoSQL 🧠
Existem dois tipos muito comuns de banco de dados:

```text
SQL
NoSQL
```

## SQL
Bancos SQL organizam dados em tabelas.

Exemplos:

PostgreSQL
MySQL
SQL Server
SQLite

Exemplo de tabela de produtos:

SQL é muito usado em sistemas financeiros, ERPs, relatórios e sistemas com dados bem estruturados.

## NoSQL
Bancos NoSQL podem guardar dados em formatos mais flexíveis.

O MongoDB, por exemplo, guarda dados em documentos parecidos com JSON.

Exemplo:

```json
{
  "id": 1,
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática"
}
```

No curso, vamos usar MongoDB porque ele combina muito bem com Node.js e JSON.

# 5. O que é MongoDB? 🍃
MongoDB é um banco de dados NoSQL.

Ele guarda dados em documentos.

Esses documentos são muito parecidos com os objetos que você já usa no JavaScript.

Objeto em JavaScript:

```javascript
const produto = {
  nome: "Mouse Gamer",
  preco: 120,
  categoria: "Informática"
};
```

Documento no MongoDB:

```json
{
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática"
}
```

Por isso, para quem está aprendendo Node.js, MongoDB costuma ser mais fácil no começo.

# 6. Collection e document 📁
No MongoDB, você precisa entender dois nomes:

```text
collection
document
```

## Collection
Collection é como se fosse uma “pasta” onde ficam documentos do mesmo tipo.

Exemplos:

```text
users
products
orders
students
courses
```

## Document
Document é cada item salvo dentro de uma collection.

Exemplo de document dentro da collection products:

```json
{
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática",
  "estoque": 10
}
```

Resumo:

```text
collection = conjunto de documentos
document = item salvo no banco
```

# 7. Comparação SQL x MongoDB ⚖️

Exemplo:

SQL:

```text
Tabela: produtos
Linha: Mouse Gamer
Colunas: nome, preco, categoria
```

MongoDB:

```text
Collection: products
Document: produto
Campos: nome, preco, categoria
```

# 8. O que é schema? 🧱
Schema é a estrutura esperada de um dado.

Ele define quais campos um documento deve ter.

Exemplo de produto:

```text
nome: texto obrigatório
preco: número obrigatório
categoria: texto obrigatório
estoque: número obrigatório
```

Mais para frente, no Mongoose, vamos escrever algo parecido com isso:

```javascript
const productSchema = new mongoose.Schema({
  nome: String,
  preco: Number,
  categoria: String,
  estoque: Number
});
```

O schema ajuda a manter o banco organizado.

# 9. O que é model? 🧩
Model é a ferramenta que você usa no código para conversar com uma collection do banco.

Exemplo:

```text
Product
```

Esse model vai permitir ações como:

```text
Product.create()
Product.find()
Product.findById()
Product.findByIdAndUpdate()
Product.findByIdAndDelete()
```

Você ainda não precisa decorar isso agora.

Apenas entenda:

```text
schema = formato dos dados
model = ferramenta para acessar esses dados no código
```

# 10. Entidade: o que é isso? 🎯
Entidade é uma coisa importante do sistema que precisa ser salva.

Exemplos:

Em uma loja online:

```text
Usuário
Produto
Pedido
```

Em uma escola:

```text
Aluno
Curso
Matrícula
Certificado
```

Em um sistema de RH:

```text
Candidato
Vaga
Entrevista
Avaliação
```

Pensar em entidades ajuda você a planejar o banco de dados.

# 11. Exemplo: API de loja online 🛒
Vamos pensar no projeto que estamos construindo.

Uma loja online precisa, no mínimo, de:

```text
Usuário
Produto
Pedido
```

## Usuário 👤
Campos importantes:

```text
nome
email
senha
tipo
```

Exemplo:

```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "123456",
  "tipo": "cliente"
}
```

Mais para frente, a senha será criptografada.

## Produto 📦
Campos importantes:

```text
nome
preco
categoria
estoque
```

Exemplo:

```json
{
  "nome": "Mouse Gamer",
  "preco": 120,
  "categoria": "Informática",
  "estoque": 10
}
```

## Pedido 🧾
Campos importantes:

```text
usuario
produtos
total
status
```

Exemplo:

```json
{
  "usuario": "Ana",
  "produtos": [
    {
      "nome": "Mouse Gamer",
      "quantidade": 2
    }
  ],
  "total": 240,
  "status": "Pago"
}
```

# 12. Exemplo: plataforma de cursos 🎓
Agora imagine uma plataforma de cursos.

Entidades principais:

```text
Aluno
Curso
Matrícula
```

## Aluno
```json
{
  "nome": "Carlos",
  "email": "carlos@email.com",
  "ativo": true
}
```

## Curso
```json
{
  "nome": "Node.js",
  "cargaHoraria": 40,
  "nivel": "Iniciante"
}
```

## Matrícula
```json
{
  "aluno": "Carlos",
  "curso": "Node.js",
  "progresso": 25,
  "status": "Em andamento"
}
```

Nesse caso, a matrícula conecta o aluno ao curso.

# 13. Como pensar antes de criar o banco? 🧠
Antes de sair criando código, responda:

```text
1. Quais dados meu sistema precisa guardar?
2. Quais são as entidades principais?
3. Quais campos cada entidade precisa ter?
4. Quais campos são obrigatórios?
5. Existe relação entre entidades?
```

Exemplo:

Sistema de loja:

```text
Quais dados precisa guardar?
Usuários, produtos e pedidos.

Quais campos produto precisa ter?
Nome, preço, categoria e estoque.

Produto se relaciona com pedido?
Sim. Um pedido pode ter vários produtos.
```

Esse pensamento separa um iniciante perdido de alguém que já começa a pensar como backend.

# 14. Relação entre entidades 🔗
Relação acontece quando uma entidade depende de outra.

Exemplo:

```text
Um pedido pertence a um usuário.
Um pedido tem produtos.
Um curso tem alunos matriculados.
Um certificado pertence a um aluno.
```

No nosso projeto de loja:

```text
Usuário → faz → Pedido
Pedido → contém → Produto
```

Isso será muito importante quando criarmos pedidos no projeto final.

# 15. O que realmente importa para o mercado? 💼
Para uma primeira vaga, você não precisa ser especialista em banco de dados.

Mas precisa entender:

✅ por que usar banco

✅ diferença básica entre SQL e NoSQL

✅ como criar uma entidade

✅ como definir campos importantes

✅ como conectar backend ao banco

✅ como criar, listar, atualizar e deletar dados

✅ como lidar com relacionamento básico

O foco é saber usar banco de dados em uma API real.

# 16. O que vamos fazer nas próximas aulas? 🚀
Nas próximas aulas, você vai:

```text
Conectar a API ao MongoDB
Criar schema de Produto
Criar model de Produto
Trocar o array pelo banco real
Fazer CRUD com MongoDB
```

Ou seja, sua API vai deixar de ser apenas uma simulação.

Ela vai começar a salvar dados de verdade.

# 17. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ banco de dados salva informações de forma permanente

✅ arrays somem quando o servidor reinicia

✅ SQL usa tabelas

✅ MongoDB usa collections e documents

✅ collection é um conjunto de documentos

✅ document é um item salvo no banco

✅ schema define o formato dos dados

✅ model permite acessar os dados pelo código

✅ entidade é algo importante que precisa ser salvo no sistema

✅ usuário, produto e pedido são entidades comuns em sistemas reais

# 🧪 Exercícios
## Exercício 1 — Pensando entidades de uma loja 🛒
Imagine que você vai criar uma API para uma loja online.

Liste 3 entidades principais.

Para cada entidade, escreva pelo menos 4 campos.

Exemplo:

```text
Entidade: Produto
Campos:
- nome
- preco
- categoria
- estoque
```

## Exercício 2 — Plataforma de cursos 🎓
Imagine uma API para uma plataforma de cursos.

Crie as entidades:

```text
Aluno
Curso
Matrícula
```

Para cada uma, defina os campos principais.

Exemplo:

```text
Aluno:
- nome
- email
- ativo
```

## Exercício 3 — SQL ou NoSQL? 🧠
Responda com suas palavras:

O que é SQL?
O que é NoSQL?
O que é uma collection no MongoDB?
O que é um document no MongoDB?
Por que vamos usar MongoDB com Node.js?
