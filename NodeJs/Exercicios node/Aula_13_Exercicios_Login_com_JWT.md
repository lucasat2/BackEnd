# Exercícios — Aula 13: Login com JWT
Aula de referência: [[🟢Aula_13_Login_com_JWT|abrir a aula completa]]

# 🧪 Exercícios
🔗 [[🟢Aula_13_Login_com_JWT#8. Criando o controller de autenticação 🎮|Rever controller de autenticação]] 🔗 [[🟢Aula_13_Login_com_JWT#14. Criando as rotas de autenticação 🔗|Rever rotas de login]]
## Exercício 1 — Criar login de usuário 🔐
Crie a rota:

```text
POST /login
```

Ela deve receber:

```json
{
  "email": "ana@email.com",
  "senha": "123456"
}
```

Regras:

email é obrigatório
senha é obrigatória
se o usuário não existir, retornar 401
se a senha estiver errada, retornar 401
se estiver tudo certo, retornar token JWT

🔗 [[🟢Aula_13_Login_com_JWT#11. Gerando o token JWT 🎫|Rever geração do token]] 🔗 [[🟢Aula_13_Login_com_JWT#12. O que é o payload?|Rever payload]]
## Exercício 2 — Melhorar resposta do login 👤
Na resposta do login, além do token, retorne os dados básicos do usuário.

Exemplo:

```json
{
  "mensagem": "Login realizado com sucesso.",
  "token": "token_aqui",
  "usuario": {
    "id": "665f1f7a3c9f4b0012a8e999",
    "nome": "Ana",
    "email": "ana@email.com",
    "tipo": "cliente"
  }
}
```

Atenção:

```text
Não retorne a senha.
```

🔗 [[🟢Aula_13_Login_com_JWT#16. Testando no Postman 🧪|Rever testes no Postman]] 🔗 [[🟢Aula_13_Login_com_JWT#19. Testando campos obrigatórios ❌|Rever erros de validação]]
## Exercício 3 — Testar erros no Postman 🧪
Teste no Postman os seguintes cenários:

Login correto
Senha errada
Email inexistente
Sem email
Sem senha

Para cada caso, anote:

```text
URL usada
Body enviado
Status retornado
Resposta da API
```
