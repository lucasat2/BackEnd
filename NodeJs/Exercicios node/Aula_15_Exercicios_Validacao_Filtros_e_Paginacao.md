# Exercícios — Aula 15: Validação, Filtros e Paginação
Aula de referência: [[🟢Aula_15_Validação, Filtros e Paginação|abrir a aula completa]]

# 🧪 Exercícios
🔗 [[🟢Aula_15_Validação, Filtros e Paginação#5. Criando validação de produto ✅|Rever validação com Zod]] 🔗 [[🟢Aula_15_Validação, Filtros e Paginação#7. Usando Zod no controller 🎮|Rever Zod no controller]]
## Exercício 1 — Validação de aluno 🎓
Crie o arquivo:

```text
src/validations/studentValidation.js
```

Valide os campos:

```text
nome: obrigatório, mínimo 3 caracteres
email: obrigatório
curso: obrigatório
ativo: boolean obrigatório
```

Use Zod.

🔗 [[🟢Aula_15_Validação, Filtros e Paginação#10. Criando filtros na listagem 🔍|Rever filtros]] 🔗 [[🟢Aula_15_Validação, Filtros e Paginação#11. Atualizando o service de listagem ⚙️|Rever filtro no service]]
## Exercício 2 — Filtro de produtos 🛒
Melhore a listagem de produtos para aceitar o filtro:

```text
precoMax
```

Exemplo:

```text
GET /produtos?precoMax=200
```

Deve retornar apenas produtos com preço menor ou igual a 200.

Dica:

```text
query.preco = { $lte: Number(precoMax) };
```

🔗 [[🟢Aula_15_Validação, Filtros e Paginação#13. Entendendo paginação 📄|Rever paginação]] 🔗 [[🟢Aula_15_Validação, Filtros e Paginação#16. Validando page e limit ⚠️|Rever page e limit]]
## Exercício 3 — Paginação de alunos 📄
No CRUD de alunos com MongoDB, implemente paginação:

```text
GET /alunos?page=1&limit=10
```

A resposta deve seguir este formato:

```json
{
  "data": [],
  "page": 1,
  "limit": 10,
  "total": 0
}
```
