# API de Filmes — Gêneros

API REST simples para cadastro e consulta de **gêneros de filmes**, desenvolvida em aula da disciplina de API e Banco de Dados (Tecnologia em Sistemas Inteligentes, Fatec Shunji Nishimura).

## Tecnologias

- Node.js e Express 5
- TypeScript
- SQLite

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| GET | `/generos` | Lista os gêneros |
| POST | `/generos` | Cadastra um gênero (campo `nome`, obrigatório) |

Exemplos de requisição em `http/generos.http`.

## Como executar

```bash
npm install
npm run dev
```

O servidor sobe em `http://localhost:3000`.

## Autora

Juliana Amorim da Silva
