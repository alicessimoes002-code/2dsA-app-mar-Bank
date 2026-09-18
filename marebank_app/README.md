# MaréBank

Aplicação frontend local para gestão financeira pessoal.

## Requisitos

- Node.js 18+
- npm 9+

## Primeiros passos

```bash
cd marebank_app
npm install
npm run dev
```

A aplicação ficará disponível em:

- http://localhost:5173

## Scripts úteis

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

## Observações para desenvolvimento local

- O app salva os dados no `localStorage` do navegador.
- A autenticação é simulada localmente, sem backend externo.
- O Vite foi configurado para expor o projeto na rede local e resolver aliases como `@/` corretamente.

## Estrutura principal

- `src/pages`: telas da aplicação.
- `src/lib/local-data.js`: dados e autenticação locais.
- `src/api/localClient.js`: cliente local usado pela app.
- `vite.config.js`: configuração do ambiente local de desenvolvimento.
