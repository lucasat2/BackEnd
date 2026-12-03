# Exercícios — Aula 03: Assincronismo
Aula de referência: [[🟢Aula_03_Assincronismo|abrir a aula completa]]

# 🧪 Exercícios
🔗 [[🟢Aula_03_Assincronismo#9. Exemplo contextualizado: buscar aluno 🎓|Rever busca assíncrona de aluno]] 🔗 [[🟢Aula_03_Assincronismo#7. O que é async e await? ⚡|Rever async/await]]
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

🔗 [[🟢Aula_03_Assincronismo#12. Exemplo de mercado: buscar produto por ID 🛒|Rever busca de produto por ID]]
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

🔗 [[🟢Aula_03_Assincronismo#14. Exemplo completo: simulação de login 🔐|Rever simulação de login]]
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
