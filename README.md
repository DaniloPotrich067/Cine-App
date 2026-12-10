# Cine-App

Aplicação de catálogo de filmes feita como atividade acadêmica (08/06/2026), para praticar **rotas** em React.

## Funcionalidades

- Lista de filmes na página inicial, com cartões
- Página de detalhes de cada filme (`/filme/:id`) com sinopse, ano, gênero e duração
- Página "Sobre" e página de rota não encontrada
- Layout compartilhado entre as páginas

## Tecnologias

`React 19` `TypeScript` `Vite` `React Router`

## Como rodar

```bash
npm install
npm run dev
```

## Estrutura

```
src/
├── components/   # Layout e CartaoFilmes
├── data/         # lista de filmes
├── pages/        # Home, DetalhesFilmes, Sobre, NaoEncontrado
└── types/        # tipos TypeScript
```
