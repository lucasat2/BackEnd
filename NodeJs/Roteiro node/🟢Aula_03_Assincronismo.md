# Aula 3: Assincronismo
Status: Não iniciada
# 🚀 Aula 3 — Assincronismo: Promises, Async/Await e Try/Catch
## 🎯 Objetivo da aula
[!abstract] Nesta aula, você vai entender como o JavaScript lida com operações que demoram um pouco para responder.

Na conclusão, você vai saber usar:

✅ código assíncrono

✅ Promise

✅ async

✅ await

✅ try/catch

✅ simulação de busca em banco de dados

# 1. O que é assincronismo? ⏳
No backend, nem tudo acontece na mesma hora.

Algumas tarefas podem demorar alguns segundos, como:

buscar usuário no banco de dados
fazer login
consultar produtos
salvar um pedido
enviar email
buscar dados de uma API externa

Essas tarefas são chamadas de assíncronas.

## Exemplo simples 🧠
Imagine um sistema de loja.

O usuário clica em:

```text
Ver produtos
```

O backend precisa:

Receber o pedido
Buscar produtos no banco
Esperar o banco responder
Enviar os produtos para o usuário

Ou seja, o código precisa saber esperar a resposta antes de continuar.

# 2. Código síncrono x assíncrono
## Código síncrono
Executa linha por linha, em ordem.

```text
console.log("Início");
console.log("Processando...");
console.log("Fim");
```

Saída:

```text
Início
Processando...
Fim
```

## Código assíncrono
Alguma parte do código pode demorar para responder.

```text
console.log("Início");

setTimeout(() => {
  console.log("Buscando dados...");
}, 2000);

console.log("Fim");
```

Saída:

```text
Início
Fim
Buscando dados...
```

O setTimeout simulou uma tarefa que demorou 2 segundos.

# 3. Por que isso importa no backend? ⚙️
Quando criamos APIs com Node.js, muitas operações são assíncronas.

Exemplos:

```text
Buscar usuário no banco
Criar produto no banco
Verificar senha
Gerar token de login
Consultar pedido
```

Se o programador não souber lidar com assincronismo, o sistema pode:

responder antes da hora
retornar dados vazios
quebrar sem tratar erro
travar a experiência do usuário

# 4. O que é uma Promise? 🤝
Uma Promise representa uma operação que ainda vai terminar.

Ela pode ter 3 estados:

## Exemplo de Promise
```javascript
const buscarUsuario = new Promise((resolve, reject) => {
  const usuarioEncontrado = true;

  if (usuarioEncontrado) {
    resolve("Usuário encontrado.");
  } else {
    reject("Usuário não encontrado.");
  }
});
```

Aqui criamos uma promessa:

se der certo, usamos resolve
se der errado, usamos reject

# 5. Consumindo uma Promise com .then() e .catch()
Uma forma de usar Promise é com:

```javascript
.then()
.catch()
```

Exemplo:

```javascript
const buscarUsuario = new Promise((resolve, reject) => {
  const usuarioEncontrado = true;

  if (usuarioEncontrado) {
    resolve("Usuário encontrado.");
  } else {
    reject("Usuário não encontrado.");
  }
});

buscarUsuario
  .then((resultado) => {
    console.log(resultado);
  })
  .catch((erro) => {
    console.log(erro);
  });
```

Saída:

```text
Usuário encontrado.
```

# 6. Exemplo com erro ❌
Agora troque para false:

```javascript
const buscarUsuario = new Promise((resolve, reject) => {
  const usuarioEncontrado = false;

  if (usuarioEncontrado) {
    resolve("Usuário encontrado.");
  } else {
    reject("Usuário não encontrado.");
  }
});

buscarUsuario
  .then((resultado) => {
    console.log(resultado);
  })
  .catch((erro) => {
    console.log(erro);
  });
```

Saída:

```text
Usuário não encontrado.
```

# 7. O que é async e await? ⚡
async e await são formas mais modernas e mais limpas de trabalhar com código assíncrono.

Elas deixam o código mais parecido com uma leitura normal.

```javascript
async = indica que uma função é assíncrona
await = espera uma Promise terminar
```

## Exemplo básico
```javascript
function buscarProduto() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Produto encontrado.");
    }, 2000);
  });
}

async function executarBusca() {
  const resultado = await buscarProduto();

  console.log(resultado);
}

executarBusca();
```

Saída depois de 2 segundos:

```text
Produto encontrado.
```

# 8. Entendendo passo a passo 🧠
Neste trecho:

```javascript
const resultado = await buscarProduto();
```

O JavaScript faz o seguinte:

Chama a função buscarProduto
Espera a Promise terminar
Guarda o resultado na variável resultado
Continua o código

Sem o await, o código não esperaria a resposta corretamente.

# 9. Exemplo contextualizado: buscar aluno 🎓
Imagine que estamos criando um sistema de cursos.

```javascript
function buscarAluno() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        id: 1,
        nome: "Ana",
        curso: "Node.js"
      });
    }, 2000);
  });
}

async function mostrarAluno() {
  const aluno = await buscarAluno();

  console.log(`Aluno: ${aluno.nome}`);
  console.log(`Curso: ${aluno.curso}`);
}

mostrarAluno();
```

Saída:

```text
Aluno: Ana
Curso: Node.js
```

# 10. Tratando erros com try/catch 🛡️
Quando trabalhamos com backend, erros podem acontecer.

Exemplos:

usuário não encontrado
banco de dados fora do ar
senha incorreta
produto sem estoque
dados inválidos

Por isso usamos:

```text
try/catch
```

## Exemplo simples
```javascript
async function executar() {
  try {
    console.log("Tentando buscar dados...");
  } catch (erro) {
    console.log("Erro ao buscar dados.");
  }
}

executar();
```

O try tenta executar o código.

O catch captura o erro caso algo dê errado.

# 11. Exemplo com Promise dando erro ❌
```javascript
function buscarUsuario() {
  return new Promise((resolve, reject) => {
    const usuarioEncontrado = false;

    setTimeout(() => {
      if (usuarioEncontrado) {
        resolve({
          id: 1,
          nome: "Carlos",
          email: "carlos@email.com"
        });
      } else {
        reject("Usuário não encontrado.");
      }
    }, 2000);
  });
}

async function executarBusca() {
  try {
    const usuario = await buscarUsuario();

    console.log(`Usuário: ${usuario.nome}`);
  } catch (erro) {
    console.log("Erro:", erro);
  }
}

executarBusca();
```

Saída:

```text
Erro: Usuário não encontrado.
```

# 12. Exemplo de mercado: buscar produto por ID 🛒
Agora vamos simular uma busca de produto.

```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120 },
  { id: 2, nome: "Teclado Mecânico", preco: 250 },
  { id: 3, nome: "Monitor", preco: 900 }
];

function buscarProdutoPorId(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const produto = produtos.find((item) => item.id === id);

      if (produto) {
        resolve(produto);
      } else {
        reject("Produto não encontrado.");
      }
    }, 1500);
  });
}

async function mostrarProduto() {
  try {
    const produto = await buscarProdutoPorId(2);

    console.log(`Produto: ${produto.nome}`);
    console.log(`Preço: R$${produto.preco}`);
  } catch (erro) {
    console.log("Erro:", erro);
  }
}

mostrarProduto();
```

Saída:

```text
Produto: Teclado Mecânico
Preço: R$250
```

# 13. Exemplo mudando para erro
Troque esta linha:

```javascript
const produto = await buscarProdutoPorId(2);
```

Por:

```javascript
const produto = await buscarProdutoPorId(10);
```

Saída esperada:

```text
Erro: Produto não encontrado.
```

Esse tipo de lógica será usado no futuro quando criarmos rotas como:

```text
GET /produtos/:id
```

Se o produto existir, retornamos o produto.

Se não existir, retornamos erro.

# 14. Exemplo completo: simulação de login 🔐
Agora vamos simular uma regra muito comum no backend: login.

```javascript
const usuarios = [
  {
    id: 1,
    nome: "Ana",
    email: "ana@email.com",
    senha: "123456"
  }
];

function buscarUsuarioPorEmail(email) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const usuario = usuarios.find((item) => item.email === email);

      if (usuario) {
        resolve(usuario);
      } else {
        reject("Usuário não encontrado.");
      }
    }, 1500);
  });
}

async function fazerLogin(email, senha) {
  try {
    const usuario = await buscarUsuarioPorEmail(email);

    if (usuario.senha !== senha) {
      console.log("Senha incorreta.");
      return;
    }

    console.log(`Login realizado com sucesso. Bem-vinda, ${usuario.nome}!`);
  } catch (erro) {
    console.log("Erro:", erro);
  }
}

fazerLogin("ana@email.com", "123456");
```

Saída:

```text
Login realizado com sucesso. Bem-vinda, Ana!
```

## Teste com senha errada
Troque:

```text
fazerLogin("ana@email.com", "123456");
```

Por:

```text
fazerLogin("ana@email.com", "senhaerrada");
```

Saída:

```text
Senha incorreta.
```

## Teste com email errado
Troque por:

```text
fazerLogin("teste@email.com", "123456");
```

Saída:

```text
Erro: Usuário não encontrado.
```

# 15. O que mais aparece no mercado? 💼
No backend com Node.js, você vai usar muito:

```javascript
async function criarProduto() {
  try {
    // tenta salvar no banco
  } catch (erro) {
    // trata erro
  }
}
```

Esse padrão aparece em:

cadastro de usuário
login
criação de produto
atualização de pedido
busca no banco
integração com pagamento
envio de email

Por isso, async/await e try/catch são essenciais.

# 16. Resumo da aula 📌
[!abstract] Nesta aula, você aprendeu:

✅ código assíncrono é usado quando uma tarefa demora

✅ Promise representa algo que vai terminar no futuro

✅ resolve é usado quando dá certo

✅ reject é usado quando dá erro

✅ async cria uma função assíncrona

✅ await espera uma Promise terminar

✅ try/catch trata erros

✅ backend usa assincronismo o tempo todo

# 🧪 Exercícios
## Exercício 1 — Buscar aluno 🎓
Crie um arquivo:

```text
exercicio1.js
```

Crie uma função buscarAluno que retorna uma Promise.

A Promise deve devolver este aluno depois de 2 segundos:

```json
{
  id: 1,
  nome: "Mariana",
  curso: "Node.js"
}
```

Depois, crie uma função mostrarAluno com async/await para mostrar:

```text
Aluno: Mariana
Curso: Node.js
```

## Exercício 2 — Buscar produto por ID 🛒
Crie um arquivo:

```text
exercicio2.js
```

Use este array:

```javascript
const produtos = [
  { id: 1, nome: "Mouse Gamer", preco: 120 },
  { id: 2, nome: "Teclado Mecânico", preco: 250 },
  { id: 3, nome: "Monitor", preco: 900 }
];
```

Crie uma função buscarProdutoPorId(id) que:

usa Promise
usa setTimeout
busca o produto pelo ID
se encontrar, retorna o produto
se não encontrar, retorna erro

Depois teste com:

```text
buscarProdutoPorId(1);
```

E também com:

```text
buscarProdutoPorId(10);
```

## Exercício 3 — Simular login 🔐
Crie um arquivo:

```text
exercicio3.js
```

Use este array:

```javascript
const usuarios = [
  {
    id: 1,
    nome: "Ana",
    email: "ana@email.com",
    senha: "123456"
  }
];
```

Crie:

Uma função buscarUsuarioPorEmail(email)
Uma função fazerLogin(email, senha)
Use async/await
Use try/catch

Regras:

Se o email não existir, mostrar Usuário não encontrado.
Se a senha estiver errada, mostrar Senha incorreta.
Se estiver tudo certo, mostrar Login realizado com sucesso.
