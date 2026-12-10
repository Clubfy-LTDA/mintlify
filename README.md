# Central de Ajuda do Clubfy

Código do site [ajuda.clubfy.me](https://ajuda.clubfy.me), feito no Mintlify.

- `docs.json`: marca, navegação, topo e rodapé.
- `index.mdx`: a home.
- `gestores/`: páginas para quem organiza uma comunidade.
- `participantes/`: páginas para membros e participantes de eventos.
- `logo/` e `favicon.svg`: cópia dos arquivos oficiais do design system.

As regras de conteúdo estão em [`AGENTS.md`](AGENTS.md). O essencial: tudo que está aqui é público, e a fonte das regras é o `clubfy-brain`.

## Ver no computador

```bash
npx mint@latest dev
```

Abre em `http://localhost:3000`.

## Publicar

Mudança entra por branch e pull request para a `main`. O Mintlify publica quando a `main` muda.
