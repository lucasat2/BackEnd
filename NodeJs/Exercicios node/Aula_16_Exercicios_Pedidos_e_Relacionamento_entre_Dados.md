# Exercícios — Aula 16: Pedidos e Relacionamento entre Dados
Aula de referência: [[🟢Aula_16_Pedidos e Relacionamento entre Dados|abrir a aula completa]]

# 🧪 Exercícios
🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#5. Criando o model de pedido 🧱|Rever model de pedido]] 🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#8. Criando o service de pedidos ⚙️|Rever service de pedidos]] 🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#11. Criando o controller de pedidos 🎮|Rever controller de pedidos]]
## Exercício 1 — Criar pedido com múltiplos produtos 🛒
Crie um pedido com pelo menos 2 produtos diferentes.

Exemplo:

```json
{
  "itens": [
    {
      "produtoId": "ID_DO_PRODUTO_1",
      "quantidade": 2
    },
    {
      "produtoId": "ID_DO_PRODUTO_2",
      "quantidade": 1
    }
  ]
}
```

Teste se o total foi calculado corretamente.

🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#7. Criando validação de pedido ✅|Rever validação de pedido]] 🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#20. Atualizando estoque depois do pedido 📉|Rever atualização de estoque]]
## Exercício 2 — Bloquear pedido sem estoque 📦
Tente criar um pedido com quantidade maior que o estoque disponível.

Exemplo:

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

A API deve retornar erro de estoque insuficiente.

🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#15. Rotas criadas nesta aula 📌|Rever permissões das rotas]] 🔗 [[🟢Aula_16_Pedidos e Relacionamento entre Dados#19. Testando atualização de status 👑|Rever teste de permissão]]
## Exercício 3 — Testar permissões de pedido 🔐
Teste os cenários:

Criar pedido sem token
Criar pedido com token válido
Listar seus pedidos
Buscar pedido de outro usuário
Atualizar status com usuário cliente
Atualizar status com usuário admin

Anote:

```text
rota usada
token usado
body enviado
status retornado
resposta da API
```
