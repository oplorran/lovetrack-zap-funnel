# Funil LoveTrack Zap

Modelo padrão de funil. **Cada funil é um SITE SEPARADO da Cúpula**: repo
próprio, pasta própria (`C:\Cupula_Server\sites\<slug>`) e slug próprio no
painel. O `cupula-manager` é só painel + protocolo de integração — nunca hospeda
o funil.

## Separação (CS-016)

- **Protocolo de integração** (`server.js` + `robo.js`): idêntico em todos os funis.
  Injeta o pixel do domínio, o modo do funil, o robô de teste e faz proxy de
  `/api/*` para a Cúpula Manager.
- **Funil em si** (`public/`, `funnel.config.json`): páginas, textos e visual
  específicos de cada funil.

## Variáveis de ambiente (do site do funil)

| Variável | Descrição |
|---|---|
| `PORT` | Porta (a Cúpula define) |
| `FUNNEL_API_BASE` | URL da Cúpula Manager: `https://cupula-manager.cupulaserver.online`. **Obrigatória**: sem ela `/api/*` responde 503 e o boot avisa |
| `FUNNEL_FUNIL_ID` | Id do funil cadastrado no painel (ex.: `csc`). Se divergir do `funnel.config.json`, o boot avisa — vale a env |
| `FUNNEL_MODO` | `afiliado` (padrão) ou `produtor` |
| `PIXELS` | Fallback local `{"host":"pixelId"}` (JSON) |
| `FB_PIXEL_ID` | Fallback local quando não há `PIXELS` |
| `CLOAKING_*` | Configuração opcional do cloaking (desligado por padrão) |

## Endpoints consumidos na Cúpula

O `public/index.html` do molde **demonstra os quatro** (lead, track, CAPI e
checkout) para servirem de referência copiável. Nenhum deles deve ser chamado
direto por `fetch` no `funil.js`: use o `ctx` (`apiBase`, `fetchComTimeout`,
`hostDe`).

- `GET /api/checkout/pagina?funil=&idioma=&pagina=&aff=` — todos os checkouts daquela página (o front pode ter dois).
- `GET /api/checkout/gateway?funil=&idioma=&slot=&pagina=&aff=` — um checkout da página, já com o código do afiliado e a query persistida da visita.
- `GET /api/pixel?host=&funil=&slot=&aff=` — pixel do produto, senão do domínio (o token nunca sai da Cúpula). Também devolve `tiktok_pixel_id`.
- `POST /api/capi/event` — eventos para a Meta via CAPI.
- `POST /api/tiktok/event` — eventos para o TikTok via Events API.
- `POST /api/leads` e `POST /api/track` — lead e jornada do visitante, com a URL completa.

O `server.js` injeta `/js/jornada.js` em todo HTML. Esse script persiste os parâmetros da URL, reaplica nos links internos, dispara Meta/CAPI/TikTok e leva a query até o checkout. A página declara `data-pagina` no `<body>` (`index.html`, `cta.html`, `upsell/up1`) e cada botão declara `data-checkout` com a chave cadastrada no painel (`basic`, `complete`, `up1`).

## Sem `FUNNEL_API_BASE`

O site sobe (fail-open é proposital), mas o boot imprime um bloco de aviso,
`/api/health` devolve `apiCentral: false` e `/api/*` responde **503** nomeando a
variável — 404 fazia parecer rota quebrada.

## Robô de teste (bloco `robo` do config)

No painel, o robô abre a URL informada (com caminho e parâmetros) e mostra o
endereço usado. `jornada.js` e o próprio `robo.js` devolvem `robo`, `px` e
`alvo` quando a página seguinte perde esses parâmetros. Na caixa de entrada o
robô clica em `#vipBtn` para chegar ao CTA.

O `robo.js` é o mesmo em todos os funis. O que muda é o bloco `robo` do
`funnel.config.json`, que declara o que é específico daquele funil:

| Chave | Papel |
|---|---|
| `rotaConfig` | rota que devolve os checkouts por idioma/plano |
| `chaveLead` | chave de `localStorage` que marca o lead capturado |
| `seletorTelefone` / `seletorCodigoPais` | campos do formulário de telefone |
| `seletorUsuario` | campo de usuário quando o funil usa esse fluxo |
| `seletorIniciar` / `seletorSpy` | botões que disparam a busca |
| `seletorGenero` / `generoPadrao` | opção de gênero que o robô marca |
| `fnIniciar` / `fnGenero` | funções globais da página, quando existirem |
| `seletorAvancar` | botão da etapa intermediária que leva ao CTA, por exemplo `#vipBtn` |

Funil com markup diferente: preencha o bloco. Funil com fluxo totalmente
diferente: o robô cai no genérico (preenche e clica no que achar) e os seletores
vazios simplesmente não casam — nunca quebram a página.

## Como criar um funil novo (site separado)

**O conteúdo de venda deste molde nunca é editado.** O padrão de publicação
fica neste README. Todo funil nasce de uma cópia limpa dele, em
`nova_cupula/funis/<slug>/`, com repo Git próprio.

1. `node _ferramentas/novo-funil.mjs <slug> "Nome do funil"` — copia o molde sem
   `node_modules`, `.git`, `.env*` e `package-lock.json`, e já acerta o
   `funnel.config.json`.
2. Substitua o conteúdo de `public/` pelas páginas reais do funil, preservando
   o visual. Nos botões de compra, peça o checkout ao gateway pelo
   `/api/checkout/gateway` (exemplo em `public/index.html`).
3. Na pasta do funil: `npm install`, `git init` e `git remote add origin <repo do funil>`.
   O `.env` é local e nunca é commitado; ele também é criado pela Cúpula no servidor.
4. Publique no padrão dos funis molde que já estão no ar como produto:
   - site Node `criar_site` com o slug do funil
   - URL pública `https://<slug>.cupulaserver.online`
   - repositório `oplorran/<slug>-funnel`, ou `oplorran/<slug>` se o slug já terminar em `-funnel`
   - `site_cupula` = slug e `base_url` = URL pública
   - variáveis: `FUNNEL_API_BASE=https://cupula-manager.cupulaserver.online`, `FUNNEL_FUNIL_ID=<slug>`, `FUNNEL_MODO=afiliado`
   - se o funil busca perfil Instagram, grave também `RAPIDAPI_KEY` e `INSTA_RAPIDAPI_HOST` nas variáveis do site; a chave não entra no Git
5. Cadastre o funil no painel (`/admin/funis`), abra o funil, cadastre as
   páginas de venda (`index.html`, `upsell/up1`) e só então os checkouts de
   cada página. O HTML declara o mesmo caminho em `data-pagina`.
6. Pixel oficial no Manager só entra com id **e** token CAPI. Sem esse par, o
   funil ainda vende; o PageView do HTML da origem pode disparar, mas CAPI e
   Purchase oficiais da Cúpula ficam mudos. Não invente token.
7. Caminho antigo some e responde 404. Inclua o slug do próprio funil e, se
   houver funil irmão, o slug cruzado, para o molde não devolver a home.

Para melhorar a integração de todos os funis (proxy, pixel, cloaking, robô), a
mudança é feita **aqui no molde** e replicada nos funis já existentes — nunca o
contrário.

## Marcador de versão do protocolo

A cópia grava `_protocolo.json` com a data e o hash de `server.js`/`robo.js` do
molde de origem. Depois de mudar o protocolo, confira quem divergiu:

```powershell
node _ferramentas/checar-protocolo.mjs
```

Saída 1 e a lista de pendências quando um funil está atrás. Funil sem
`_protocolo.json` (copiado antes do marcador) também é apontado. Copie o arquivo
do molde por cima e regenere o marcador com o hash atual.
