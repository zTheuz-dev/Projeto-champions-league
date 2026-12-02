# ⚽ API Champions League

API REST de jogadores de futebol, feita com **Node.js, TypeScript e Express**.
Permite listar, buscar, cadastrar, atualizar estatísticas e remover jogadores.

> Projeto feito durante a formação Node.js da [DIO](https://www.dio.me). Os dados ficam em memória: reiniciar o servidor volta à lista original.

## O que pratiquei

- Organização em camadas: **rotas → controllers → services → repositories**
- Respostas HTTP padronizadas (`200`, `201`, `204`, `400`) com funções auxiliares em `utils/http-helper.ts`
- Tipagem dos dados com interfaces (`models/`)

## Rotas

Todas começam com `/api`.

| Método | Rota | O que faz |
| ------ | ---- | --------- |
| GET | `/players` | Lista todos os jogadores |
| GET | `/players/:id` | Busca um jogador pelo id |
| POST | `/players` | Cadastra um jogador (corpo no formato de `PlayerModel`) |
| PATCH | `/players/:id` | Atualiza as estatísticas de um jogador |
| DELETE | `/players/:id` | Remove um jogador |

Exemplo de atualização de estatísticas:

```bash
curl -X PATCH http://localhost:3001/api/players/1 \
  -H "Content-Type: application/json" \
  -d '{"Overall": 95, "Pace": 80, "Shooting": 92, "Passing": 91, "Dribbling": 94, "Defending": 35, "Physical": 65}'
```

## Como rodar

Pré-requisito: Node.js 20 ou mais recente.

```bash
npm install
cp .env.example .env   # define a porta (padrão 3001)
npm run start:dev
```

## Estrutura

```
src/
├── server.ts          # sobe o servidor
├── app.ts             # cria o app Express
├── routes.ts          # define as rotas
├── controllers/       # recebem a requisição e devolvem a resposta
├── services/          # regras de negócio
├── repositories/      # acesso aos dados (lista em memória)
├── models/            # tipos dos dados
└── utils/             # respostas HTTP padronizadas
```
