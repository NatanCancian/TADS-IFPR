# appEstoque — API de controle de estoque

Backend em **NestJS + Prisma + PostgreSQL**. Atividades 01 e 02 do 4º bimestre: módulos de **Produtos** e **Movimentações**.

## Como rodar

```bash
docker compose up -d                 # sobe o PostgreSQL
cd backend
cp .env.example .env                 # cria o .env (ajuste se precisar)
npm install
npx prisma migrate deploy            # cria as tabelas
npx prisma db seed                   # categorias, produtos e usuário iniciais
npm run start:dev
```

Documentação (Swagger): http://localhost:3000/docs — rotas agrupadas pelas tags `categorias`, `produtos` e `movimentacoes`.

## O que foi implementado

```
backend/src/
├── produtos/
│   ├── dto/create-produto.dto.ts
│   ├── produtos.controller.ts
│   ├── produtos.module.ts
│   └── produtos.service.ts
├── movimentacoes/
│   ├── dto/create-movimentacao.dto.ts
│   ├── movimentacoes.controller.ts
│   ├── movimentacoes.module.ts
│   └── movimentacoes.service.ts
├── app.module.ts   ← registra PrismaModule, ProdutosModule e MovimentacoesModule
└── main.ts         ← configura o Swagger em /docs
```

| Método | Rota | O que faz | Erros |
|---|---|---|---|
| GET | `/produtos` | Lista os produtos por nome, cada um com a sua categoria | — |
| GET | `/produtos/:id` | Um produto com a categoria | 404 não existe · 400 id não numérico |
| POST | `/produtos` | Cadastra `{ nome, preco, quantidade, categoriaId }` | 400 validação ou campo extra · 404 categoria inexistente |
| DELETE | `/produtos/:id` | Remove um produto | 404 não existe · 409 já tem movimentações |
| GET | `/movimentacoes` | Histórico da mais recente para a mais antiga, com produto e categoria | — |
| POST | `/movimentacoes` | Registra `{ produtoId, tipo, quantidade }` e atualiza o estoque | 400 validação · 400 estoque insuficiente · 404 produto inexistente |

A movimentação e a atualização do estoque rodam dentro de um `prisma.$transaction`: se uma falhar (por exemplo, saída maior que o estoque), nenhuma das duas fica gravada.

## Prints

As chamadas foram feitas pelo **Swagger**, na ordem abaixo, a partir do banco recém-populado pelo seed (Refrigerante 2L: 20 un., Bebidas · Detergente: 5 un., Limpeza). O roteiro segue os critérios de aceite da atividade. Cada print mostra o corpo enviado, o `curl` equivalente, o status e a resposta do servidor.

### Produtos

**GET /produtos — 200** · Detergente e Refrigerante 2L, cada um com a sua categoria

![GET /produtos](prints/produtos-listar.png)

**GET /produtos/:id — 200**

![GET /produtos/:id](prints/produtos-buscar.png)

**POST /produtos — 201** · cadastro do "Suco de Uva" (R$ 6,00, 10 un., Bebidas)

![POST /produtos](prints/produtos-criar.png)

**GET /produtos — 200** · o Suco de Uva passa a aparecer na lista

![GET /produtos com Suco de Uva](prints/produtos-listar-com-suco.png)

**Erro: POST /produtos com `categoriaId` 999 — 404**

![Erro 404 categoria](prints/produtos-erro-categoria.png)

**Erro: POST /produtos sem `preco` — 400**

![Erro 400 sem preço](prints/produtos-erro-sem-preco.png)

**Erro: POST /produtos com campo extra `desconto` — 400**

![Erro 400 campo extra](prints/produtos-erro-campo-extra.png)

**Erro: GET /produtos/999 — 404**

![Erro 404 produto](prints/produtos-erro-404.png)

**Erro: GET /produtos/abc — 400** · feito pelo terminal, porque o Swagger não deixa enviar texto num parâmetro numérico

![Erro 400 id não numérico](prints/produtos-erro-id-texto.png)

### Movimentações

**POST /movimentacoes — 201** · entrada de 10 Detergentes

![Entrada de 10 Detergentes](prints/movimentacoes-entrada.png)

**GET /movimentacoes — 200** · a entrada aparece em primeiro lugar

![GET /movimentacoes após a entrada](prints/movimentacoes-listar-1.png)

**POST /movimentacoes — 201** · saída de 3 Refrigerantes

![Saída de 3 Refrigerantes](prints/movimentacoes-saida.png)

**Erro: saída de 50 Detergentes com 15 em estoque — 400**

![Erro estoque insuficiente](prints/movimentacoes-erro-estoque.png)

**GET /movimentacoes — 200** · histórico completo: a saída recusada não foi gravada

![GET /movimentacoes](prints/movimentacoes-listar.png)

**Erro: `tipo` "TROCA" — 400**

![Erro 400 tipo](prints/movimentacoes-erro-tipo.png)

**Erro: `quantidade` 0 — 400**

![Erro 400 quantidade](prints/movimentacoes-erro-quantidade.png)

**Erro: produto inexistente — 404**

![Erro 404 produto](prints/movimentacoes-erro-404.png)

### Produtos depois das movimentações

**GET /produtos — 200** · Detergente com 15 un. (5 + 10) e Refrigerante 2L com 17 un. (20 − 3); a saída de 50 não alterou o estoque

![Estoque atualizado](prints/produtos-estoque-atualizado.png)

**Erro: DELETE /produtos/2 (Detergente, que tem movimentações) — 409**

![Erro 409](prints/produtos-erro-409.png)

**DELETE /produtos/3 (Suco de Uva, sem movimentações) — 200**

![DELETE /produtos/:id](prints/produtos-remover.png)
