# IMOBai

Portal imobiliário que reúne busca de imóveis, favoritos e mensagens. O catálogo permite filtrar por finalidade, tipo, cidade e faixa de preço. O projeto também inclui uma área de conta, gerenciamento de imóveis e um concierge.

A interface usa React, TypeScript e Vite. A comunicação com o servidor usa tRPC e TanStack Query. O servidor usa Express e a persistência usa Drizzle com MySQL.

## Explore a interface

| Tela | O que observar |
| --- | --- |
| [Catálogo](client/src/pages/Catalog.tsx) | Filtros na URL e estados de carregamento, falha com nova tentativa e busca sem resultados. |
| [Favoritos](client/src/pages/Favorites.tsx) | Como os imóveis salvos ganham uma área própria. |
| [Navegação](client/src/App.tsx) | Como as rotas conectam catálogo, favoritos, mensagens e conta. |

## Uma decisão de acessibilidade

O componente raiz usa `MotionConfig reducedMotion="user"` do Framer Motion. Assim, as animações dos componentes seguem a preferência de movimento reduzido configurada no sistema do visitante.

## Executar localmente

Com Node.js 22.12+ e pnpm 10.4.1 instalados, execute na raiz do projeto:

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Abra o endereço exibido no terminal. Em desenvolvimento, o catálogo pode usar dados demonstrativos quando o banco estiver indisponível. Para persistência e integrações externas, consulte [as variáveis de exemplo](.env.example) e o [guia do banco](DATABASE_SETUP.md).

## Verificar

```sh
pnpm check
pnpm test
pnpm build
```

Os testes Vitest deste repositório cobrem código do servidor. Para verificar a interface do catálogo, abra `/catalogo` com um filtro na URL, simule uma falha na primeira consulta tRPC e confirme que aparece **Tentar novamente**. Restabeleça a consulta e clique no botão. Confira se os resultados voltam com o mesmo filtro e se uma busca válida sem correspondências exibe a mensagem de lista vazia.
