# Portal Ilha da Gigóia — o site

Leia isto antes de mexer em qualquer coisa. São 63 páginas × 5 idiomas = 315
páginas HTML escritas à mão, publicadas por FTP. **Não existe teste automático
aqui.** A rede de segurança que protege o bot da Gigi não existe neste repo: a
verificação é alguém abrindo a página no navegador.

O bot de WhatsApp é outro projeto, na pasta `gigi-bot`, com `CLAUDE.md` próprio.
As duas coisas se chamam "Gigi" e **não compartilham nada de código.**

## Quem é quem

- **Max** — desenvolvedor, dono do projeto. Decide tudo.
- **Vinicius ("Vini")** — sócio, opera o dia a dia. Atende o cliente no WhatsApp.
  **Não abre planilha e não mexe no site.** Qualquer processo que dependa dele
  abrir algo não vai acontecer.

## A regra que mais importa: `git push` NÃO publica nada

O repo (`github.com/maxhomsi/portaldailha`, **público**) é só versionamento. O
site no ar é atualizado **por FTP, na mão, pelo Max**.

Uma sessão que faz commit, dá push e diz "pronto, está no ar" **está errada**. O
site não mudou. O que você entrega é:

1. o arquivo alterado, salvo na pasta
2. um `_SUBIR-FTP-<ASSUNTO>-<DIA>.txt` na raiz, listando **exatamente** o que
   arrastar e pra onde (há vários exemplos antigos na raiz — siga o formato)

**Desde 25/10/2026 a lista sai do `atualizar-sitemap.py`.** `python3
atualizar-sitemap.py` compara cada arquivo com a impressão digital (sha256) de como
ele estava no último FTP (`sitemap-estado.json`), atualiza o `<lastmod>` só das
páginas que mudaram de conteúdo, grava `_SUBIR-FTP-<data>.txt` e avisa se mudou
HTML/CSS/JS sem o `sw.js` mudar. Depois que o Max sobe tudo: `python3
atualizar-sitemap.py --subi`. `--conferir` só mostra. **Nunca ponha a data de hoje
em todas as URLs**: o Google ignora `lastmod` atrasado, mas para de confiar no
sitemap que marca tudo como novo. O script não cria nem apaga URL do sitemap (página
nova precisa do bloco com hreflang) — só avisa.

**Desde 02/11/2026 o FTP pode sair do `subir-ftp.py`** (curl, sem Cyberduck): sobe o que
difere do `sitemap-estado.json`, baixa cada arquivo de volta e compara o sha256, e só faz
o `--subi` se todos bateram. Para se o `sw.js` não mudou junto com HTML/CSS/JS. Senha no
`~/.netrc` do Mac, servidor/pasta em `~/.portaldailha-ftp.json` — nada disso no repositório
(é público). `--teste` testa a conexão; `subir-ftp.py arquivo...` sobe só esses, sem registrar.
Motivo: em 02/11 um dos 12 arquivos arrastados no Cyberduck ficou para trás e o `--subi`
registrou mesmo assim.

### E antes de montar essa lista: bumpe o `sw.js`

O site é PWA com service worker. O `sw.js` tem:

```js
const CACHE_NAME = 'ilha-gigoia-v45';
const CACHE_STATIC = 'ilha-static-v45';
```

(v45 desde 30/11/2026, o Pantanal sai mesmo com 1 pessoa (não existe mínimo de 2). v44 desde 27/11/2026, o Kauai virou Venezza Gastrobar. v43 desde 26/11/2026, Pix avulso na página de pagamento. Confira o número no próprio
`sw.js` antes de subir: ele muda a cada leva.)

**Subir HTML/CSS/JS novo sem subir esse número (v43 → v44) entrega o arquivo velho
para quem já visitou o site.** O Max sobe tudo, abre no celular, vê a página
antiga e acha que o FTP falhou. As duas linhas sobem juntas, e o `sw.js` entra na
lista de arquivos a subir. Isso vale para toda mudança de conteúdo — imagem nova
em pasta nova não precisa, arquivo existente alterado precisa.

## As DUAS Gigis

| | Onde | Cérebro | Modelo |
|---|---|---|---|
| **Gigi do site** (widget) | este repo | `cerebro-gigi-pt/en/es/fr/zh.js` + `cerebro-gigi.js` | Google Gemini, via `gigi-proxy.php` |
| **Gigi do WhatsApp** | pasta `gigi-bot` | `index.js` | Groq |

**Ensinar uma não ensina a outra.** Se o Max pede "a Gigi tem que saber X",
pergunte qual das duas — ou faça nas duas e diga que fez. Esse é o buraco mais
fácil de cair aqui.

O `cerebro-gigi.js` (775 linhas) é o motor; os `cerebro-gigi-<idioma>.js` (~1.700
linhas cada) são o conhecimento, um por idioma. Os `dicionario-<idioma>.js` são a
tradução da interface. Mexer no conhecimento quer dizer mexer em **cinco**
arquivos.

## Páginas fora do ar de propósito (Marísis e Pousada Barra, 28/10/2026)

Saíram da parceria. Pedido do Max: tirar **toda** informação publicada sobre elas,
**sem apagar os arquivos** (pode voltar a ter parceria). Então:

- os 10 HTML (`pousada-marisis.html`, `pousada-barra.html`, nos 5 idiomas) e as fotos
  (`assets/pousadas/marisis*`, `barra*`) **continuam** no repo e no servidor, intactos;
- o `.htaccess` redireciona (301) as 10 URLs pra `hoteis-pousadas.html` do idioma;
- saíram: cards e linhas da tabela de `hoteis-pousadas`, a frase de `hospedagem`, a
  linha da lista e a regra da Marísis nos `cerebro-gigi-*.js` e no `cerebro-gigi.js`,
  a resposta do `app.js`, o prompt do `gigi-proxy.php` (5 idiomas), as chaves delas
  nos `dicionario-*.js` e as 10 URLs do `sitemap.xml`;
- `atualizar-sitemap.py` tem `FORA_DO_AR` pra não pedir essas páginas de volta;
- `marisis_reserva_p` ficou no dicionário: o nome é antigo, mas o texto é genérico e
  o `veneza-carioca` usa.

**Pra voltar:** apagar o bloco do `.htaccess`, devolver o resto com o diff do commit
de 28/10 (`git show` dele), tirar do `FORA_DO_AR` e bumpar o `sw.js`. A Gigi do
WhatsApp volta com **SIM** na coluna "A Gigi sugere?" da planilha.

## As DUAS planilhas

Isto não é óbvio e já confundiu: são dois documentos diferentes no Drive.

- **"Eventos"** (`1Jzhxu…`) — abas `Eventos`, `Depoimentos`, **`Preços
  Hospedagem`**, `Preços Passeios`, `Preços Travessia`. É **daqui** que saem os
  preços que a Gigi do WhatsApp fala, e os depoimentos que o site lê.
- **"Gigi Database"** (`1IBxBO…`) — abas `Reservas`, `Passeios Realizados`,
  `Hotel / Restaurante`, `Reserva Perdida`, `Caixa`. É onde o Apps Script
  **escreve** as reservas.

Preço mora na "Eventos". Reserva mora na "Gigi Database".

## Agenda: a aba Eventos, e evento que se repete

A página `agenda-cultural.html` (5 idiomas) e o chat da Gigi do site leem a aba
**Eventos** da planilha "Eventos" pelo CSV publicado no `eventos.js`
(`EVENTOS_SHEET_CSV`). A Gigi do WhatsApp lê o **mesmo** CSV. O endereço não tem
`gid`, então o Google exporta **a primeira aba**: se alguém arrastar outra aba pra
frente da Eventos, o site e as duas Gigis passam a ler a aba errada.

Colunas, achadas pelo **nome** do cabeçalho (nunca pela posição): Data
(`AAAA-MM-DD`, célula formatada como **Texto**), Hora, Titulo, Local, Descricao,
Categoria, **Repete**. A coluna I é a instrução do Max — o CSV traz ela, mas nenhum
parser a lê, e linha sem data e título não vira evento. Categoria é texto livre (vira
só a etiqueta do card; o filtro da página é por mês): use as que já existem — Música,
Feira, Festa.

**Repete** (desde 23/10/2026): vazia = um dia só; `semanal`, `quinzenal`, `fim de
semana` (sábado **e** domingo numa linha só) ou `fim de semana quinzenal`. A Data da
linha é a **primeira vez** — dela sai o dia da semana e o compasso da quinzena; com
fim de semana, a data num dia útil começa no sábado seguinte. Feriado não é
calculado: entra como linha de um dia só.
`evExpandirRepeticoes` espalha as datas pelos próximos `EV_REPETE_DIAS` (30). Texto
que não for nenhum dos dois não vira repetição. Uma linha de um dia só com o mesmo
título e a mesma data de uma repetição ganha dela — é assim que se muda a hora de
um sábado sem mexer na fixa.

**A mesma regra está escrita no bot** (`eventosDaPlanilha` no `gigi-bot`), porque os
projetos não compartilham código. Mudou aqui, muda lá. O `npm test` do `gigi-bot`
roda este `eventos.js` de verdade (`testes/agenda-site.js`) e falha se os dois
espalharem datas diferentes — é o único teste que existe sobre este repo.

## Preço dos PASSEIOS: o site lê da planilha (desde 11/11/2026)

Passeios e jet ski (Pantanal, Pantanal + almoço, Tijucas, Tijucas + almoço, Praia da
Reserva, jet 10/20/30 min e 1 h) **não são mais número escrito à mão** nestes lugares:

- **Gigi do site** — `cerebro-gigi-<idioma>.js`, `GIGI_RESP` no `app.js` e os prompts
  do `gigi-proxy.php` trazem o marcador `{{p:chave}}` no lugar do número.
- **Dicionário** — `dicionario-<idioma>.js` usa o mesmo marcador; o `t()` resolve.
- **Páginas** — `pantanal-carioca`, `ilhas-tijucas`, `jet-ski`, `reserva`,
  `passeios-rotas`, `a-ilha`, `index` e `restaurantes` (5 idiomas) têm
  `<span data-preco="chave">100</span>`. O número dentro do span é o valor de reserva
  (o que aparece se a planilha não responder e o que o Google lê).

O núcleo fica no topo do `dicionario.js` (`GIGI_PRECOS`, `gigiPrecos`,
`gigiPrecosDoCsv`, `gigiPrecosNaPagina`): lê a aba `Preços Passeios` publicada
(gid 230079925), guarda 20 min no navegador, ignora linha fora do "Vale de/até".
O `gigi-proxy.php` tem a mesma leitura do lado do servidor (`gigi_precos`), com cópia
de 20 min num arquivo temporário. Os apelidos das linhas são os do `PRECO_ITENS` do
gigi-bot: **renomeou uma linha, confira os três lugares**.

Ao escrever texto novo com preço de passeio: use o marcador (JS/PHP) ou o span (HTML),
nunca o número solto. Valor padrão novo = trocar em `GIGI_PRECOS` (dicionario.js), no
reserva do `app.js` e em `gigi_precos_padrao()` (PHP).

**Continuam à mão** (a seção abaixo ainda vale pra eles): hospedagem, travessia,
`planeje.html`, o JSON-LD (`Offer.price`) e as meta descriptions.

A Gigi do site também manda pra IA as últimas falas da conversa (`history`, montado
por `gigiLembrar` no `app.js`, conferido no `gigi-proxy.php`).

## Preço: 233 páginas à mão contra uma planilha

O site publica preço em **233 páginas** (50 pt + 50 en + 50 es + 50 fr + 33 zh).
Esses valores estão **escritos no HTML**, um por um. A planilha não alimenta o
site — alimenta só a Gigi do WhatsApp, com cache de 20 minutos.

Então: **mudar o preço na planilha não muda o site**, e mudar no site não muda o
que a Gigi fala. Conferido em 22/10/2026 contra as três abas: **os valores batem
com a planilha.** Mas isso é coincidência mantida à mão, não garantia — e os 5
idiomas **não** estão em pé de igualdade entre si; a tabela abaixo diz página por
página.

Ao mexer em preço: **não existe um número fixo de idiomas, e não existe regra por
categoria. É por página.** As categorias abaixo servem para organizar a tabela e
dizer de que aba da planilha o valor vem — não para prever o alcance. Conferido em
22/10/2026 contra as **três** abas de preço:

**Hospedagem** (aba `Preços Hospedagem`)

- as **7 páginas de item no ar** que publicam valor (`casanova`, `veneza-carioca`,
  `pousada-babel`, `lux-48`, `casa-venti`, `casa-goia`, `casa-estatua`): preço nos
  **5 idiomas**. `pousada-marisis` e `pousada-barra` também têm preço, mas estão
  **fora do ar** desde 28/10/2026 (ver abaixo)
- `hoteis-pousadas.html` (página-lista): **4** — zh não publica valor nela

**Passeios** (aba `Preços Passeios`)

- `pantanal-carioca`, `solar-palmeiras`, `reserva`, `gaivota`, `oasis`: **4** —
  zh não tem preço nenhum nelas
- `ilhas-tijucas`: 13 menções de preço em pt, en, es e fr e **1** em zh (só a
  diária principal, `每人R$ 150`). Não é "tem ou não tem": é **parcial**
- `jet-ski` (R$150/250/450/750) e `passeios-rotas`: **5 idiomas**, completos

**Travessia** (aba `Preços Travessia`)

Não tem página própria: aparece dentro de `pantanal-carioca` e `ilhas-tijucas`
como "R$ 2 a R$ 5 por pessoa". A aba diz chalana **2** em horário comum e **5** de
madrugada.

### Então confira, não assuma

```sh
for d in . en es fr zh; do echo -n "$d: "; grep -c 'R\$' $d/<pagina>.html; done
```

E lembre que a Gigi do WhatsApp leva **20 min** pra pegar o valor novo da planilha.

**Por que esta seção é tão detalhada:** a primeira versão dela dizia "mude nas 5
páginas do item", o que é verdade só para hospedagem. Uma sessão lendo o documento
percebeu que `pantanal-carioca` e `solar-palmeiras` estavam na lista das 17 páginas
sem preço em zh, e que as duas publicam preço de **passeio** — ou seja, a regra
estava certa para pousada e errada justamente para a categoria onde está a
promoção com prazo. Ela também notou que a conferência de 22/10 tinha sido feita
só contra `Preços Hospedagem`. As duas observações estavam certas, e a verificação
das outras duas abas veio daí.

## Chave de API: nunca no git, nunca no browser

- A chave do Gemini vive **só** em `gigi-config.php`, que está no `.gitignore` e
  **sobe apenas por FTP**. Nunca commite esse arquivo, nunca ponha chave no
  `gigi-proxy.php`, nunca em `.js` (o browser mostra para qualquer visitante).
- Por que isto está escrito com tanta ênfase: em 07/05/2026 um commit chamado
  "Gemini direto do browser, sem proxy PHP" pôs a chave como `const KEY` dentro
  do `cerebro-gigi.js`. Ela ficou **67 commits** num repo **público**. Duas chaves
  passaram por isso (`…xktk` e `…uIJk`); as duas já foram revogadas e os commits
  hoje carregam chave morta, então não há nada a limpar no histórico. A
  arquitetura atual (browser → `gigi-proxy.php` → `gigi-config.php`) é a certa.
- **31/10/2026 — Google e conversão.** Depoimentos da aba Depoimentos agora aparecem
  também nas páginas do Pantanal e das Tijucas (5 idiomas), logo depois do botão de
  agendar: `<div id="depoimentos" data-passeio="pantanal|tijuca">`, filtrado pela coluna
  Passeio, no máximo 3 (`carregarDepoimentos`). Trilhas (BreadcrumbList) corrigidas: em
  en/es/fr/zh estavam com nomes em português ("Início", "Comer & Beber") e a de `a-ilha`
  apontava pra URL em português; as 5 home tinham trilha com o título do h1 (tirada).
  Café da Poesia ganhou trilha. Guias de texto novos (`<!--seo:guia-restaurantes-->` e
  `<!--seo:guia-bares-drinks-->`) nas 5 línguas — a fonte está em
  `Claude outputs/guias-31-10/*.json`. sw.js v24. Na mesma leva, guias em mais 18 páginas
  que tinham pouco texto (casas e pousadas, eventos, cafés, Reserva, agenda, história,
  boas práticas, AK Bar, Ilha Gourmet), mesmo formato e mesma pasta (`lote1..6.json`).
  Regra seguida: só fato que já estava publicado no site; preço novo nenhum (só os
  da travessia e do pacote R$ 100, que a Gigi também fala).
- **01/11/2026 — SEO: páginas órfãs e rodapé "Guia da Ilha".** Search Console (ago–out):
  "o que fazer na ilha da gigoia" caía na home (posição ~11) porque `o-que-fazer.html`
  não tinha **nenhum** link interno; o mesmo com `experiencia-completa` e `planeje` (0),
  `melhor-epoca`/`historia-cultura` (1) e `como-chegar` (4). Rodapé ganhou a coluna
  `footer__col--guia` nos 310 arquivos (5 idiomas; script em `Claude outputs/seo-01-11/guia_rodape.py`) com
  O que fazer, Como chegar, Pousadas (`hoteis-pousadas`, que é a que rankeia "pousadas na
  ilha"), Restaurantes (`restaurantes.html`, a lista), Agenda, Melhor época, Planeje,
  História, Experiência completa. CSS: rodapé com 4 colunas (`1.6fr 1fr 1fr 1fr`) e a
  coluna do guia em 2 colunas no celular. Home: "como chegar" e "o que dá para fazer"
  do parágrafo "em poucas linhas" viraram links (5 idiomas). `restaurantes.html`: título,
  og/twitter e nome no JSON-LD com "Restaurantes na Ilha da Gigóia" (PT) e equivalentes;
  descrição PT com os nomes das casas. sw.js v26. A busca pelo nome ("ilha da gigoia",
  ~9.500 impressões, posição ~10) é dominada por blogs grandes — sobe com autoridade de
  fora, não só com ajuste na página.
- **Origem de QR/campanha e perguntas sem resposta** (31/10/2026). O `app.js` guarda por
  30 dias (localStorage `gigiOrigemCampanha`) quem chegou com `utm_source` ou `gclid`
  (/p → panfleto, /q → adesivo) e põe `(ref: …)` no fim de toda mensagem de WhatsApp
  (links `wa.me` e `window.open`); a Gigi do bot lê e tira. O `gigi-proxy.php` manda cada
  pergunta que chegou nele (o cérebro local não tinha resposta) pra aba "Perguntas sem
  resposta" da Gigi Database, depois de responder o visitante — precisa de
  `GIGI_PLANILHA_URL` e `GIGI_PLANILHA_SENHA` no `gigi-config.php` (fora do git). sw.js v25.
- **Limite por visitante no `gigi-proxy.php`** (31/10/2026): 30 perguntas a cada 10
  min por IP (contador em arquivo no temp do servidor). Acima disso devolve 429 e o
  `app.js` cai no fallback, como em qualquer erro. Se o servidor não deixar gravar o
  contador, a pergunta passa. Na mesma data saíram do prompt os eventos que já tinham
  passado (Comida di Buteco, Copa, Junina) — evento agora só pela agenda do site — e
  a travessia foi pra R$2 (R$5 de madrugada), como nas páginas.

## "E com almoço?" na Gigi do site (26/11/2026)

A pergunta de seguimento "e com almoço?" (depois de "quanto custa o pantanal?") casava
com a palavra `almoco` da regra de restaurantes e recebia a lista de restaurantes. A
regra de preços (a do `quanto custa`) ganhou `com almoco`, `with lunch`, `con almuerzo`,
`avec dejeuner`, `avec le dejeuner` e `avec repas` nos 5 `cerebro-gigi-<idioma>.js`: a
palavra-chave mais longa vence, então ela ganha de `almoco`/`lunch`/`almuerzo`/`dejeuner`,
e perde pras frases da promoção ("passeio com almoco", "tour with lunch") e pra
"restaurante". O zh já tinha `含午餐` na regra da promoção.

## Página de pagamento: modo avulso (26/11/2026)

O `pix 40` da equipe agora manda o link de `pagar/` em vez do código solto. A API da Gigi
devolve `avulso: true` (valor, referência, sem passeio/data/sinal) e o `pagar/index.html`
desenha "Pagamento AVxxxx" / "Pagamento confirmado!" / "Este link venceu" (status
`expirado`, depois de 24h). A reserva continua igual. Textos novos nos 5 idiomas:
`pagamento`, `referente`, `valor`, `pagoAvP`, `vencidoT`, `vencidoP`.

## Lotação do barco (26/11/2026)

Mesma regra da Gigi do WhatsApp (o Vinicius respondeu "Temos embarcações para até 50
pessoas" e a Gigi do WhatsApp tinha inventado "até 12"): **Pantanal Carioca, até 50
pessoas; Ilhas Tijucas e os outros passeios, a equipe confirma.** Regra nova nos 5
`cerebro-gigi-<idioma>.js` (logo depois da regra de duração, que perdeu as palavras de
lotação — "quantas pessoas cabem" respondia a duração) e uma linha em cada um dos 5 prompts
do `gigi-proxy.php`, com "nunca diga outro número". Em francês a regra não usa
"combien de personnes" sozinho: "combien de personnes habitent" é a da população.
Mudou o número? Os dois projetos (aqui e o `index.js` do gigi-bot, entrada `lotacao_barco`).

## Os 5 idiomas

Português na raiz; `en/`, `es/`, `fr/`, `zh/` com os **mesmos 63 nomes de
arquivo**. Mudou uma página, mudou nas cinco — ou o site fica inconsistente e o
Google indexa versões que discordam.

Não há include nem template: `<footer>` está escrito dentro de cada página. Por
isso trocar um telefone no rodapé é uma mudança de **310 arquivos** (62 por
idioma), e por isso os `_SUBIR-FTP.txt` antigos têm listas enormes. Faça com
script, nunca à mão.

São 62 e não 63 porque a `offline.html` — a página que o PWA mostra sem internet —
não tem rodapé **de propósito**, igual nos 5 idiomas. Não conserte isso.

**O zh está atrasado:** 33 páginas com preço contra 50 nas outras. Faltam em
`a-ilha`, `agenda-cultural`, `bar-joana`, `bar-kauai`, `bares-drinks`,
`cafe-lanches`, `como-chegar`, `espacos-eventos`, `eventos-experiencias`,
`gaivota`, `hoteis-pousadas`, `oasis`, `pantanal-carioca`, `reserva`,
`restaurante-laguna`, `restaurantes`, `solar-palmeiras`.

## Cuidado: existem cópias velhas das páginas

Duas pastas guardam versões **antigas** de páginas que também existem na raiz:

- `_upload-precos-pousadas/` — 25 arquivos (5 páginas × 5 idiomas), sobra de uma
  leva de upload de preços. **Não está no `.gitignore`**, então entra num
  `git add -A` sem avisar.
- `.stage/` — 4 páginas e um zip. Está ignorada.

Conferido em 22/10/2026: os **preços nelas são idênticos** aos da raiz; o que
muda é o resto do conteúdo, e a raiz é a versão mais nova. Então não há preço
errado escondido ali — mas **edite sempre a raiz**. Mexer em
`_upload-precos-pousadas/casanova.html` pensando que é a página do site é um erro
que não dá erro: você salva, manda subir, e nada muda no ar.

## SEO e Analytics: o que está montado

Conferido nos arquivos em 22/10/2026. **Esta seção descreve o que EXISTE, não a
estratégia** — o porquê de cada escolha, o que foi tentado e não funcionou, e qual
página traz reserva não está em arquivo nenhum. Se for mexer nisso, pergunte ao
Max antes de supor.

**Indexação**

- `sitemap.xml` — 300 URLs e 1.800 entradas de `hreflang`. A conta fecha assim:
  315 páginas − 5 `offline.html` − 5 `termos.html` − 5
  `politica-privacidade.html` = 300, e as 5 home entram como `/`, `/en/`, `/es/`,
  `/fr/`, `/zh/` (forma canônica), não como `index.html`. **Está certo, não
  "conserte".**
- **Um endereço só: `https://www`.** O `.htaccess` manda `http://` e o endereço sem
  `www` para `https://www.ilhadagigoia.com.br` (301), antes de qualquer outra
  regra. Até 25/10/2026 o site abria nas 4 formas e o Search Console listava as
  variações como não indexadas. `/links.html` (404 conhecido do Google) vai para a
  home. Testado num Apache local antes de subir: sem loop, `/q` e os 301 antigos
  chegam no destino.
- **Search Console:** propriedade de domínio `ilhadagigoia.com.br`, verificada
  pelo provedor do domínio (por isso não há arquivo nem meta de verificação aqui).
  Dados desde 24/07/2026; sitemap enviado em 07/10.
- `robots.txt` — libera tudo, bloqueia `/offline.html` e `/*.php$`, aponta o
  sitemap.
- Em **62 das 63** páginas de cada idioma (a 63ª é a `offline.html`):
  `rel="canonical"`, `hreflang`, `meta name="description"`, Open Graph, Twitter
  card e `application/ld+json`.
- Schema.org em uso: `TouristDestination`, `FAQPage` (`Question`/`Answer`),
  `BreadcrumbList`, `PostalAddress`, `GeoCoordinates`, `WebSite`, `ListItem`.

**Medição**

- GA4 **`G-XCW0LJGF7S`**, declarado no `app.js` e carregado por `setupAnalytics()`.
  Com `GA4_ID` vazio nada é carregado — é assim de propósito.
- Todo evento passa por **`window.medir(evento, dados)`**, um ponto único que:
  anexa `pagina`, `titulo_pagina` e `idioma` em toda chamada; **não quebra o site**
  se o gtag não existir (bloqueador, rede fora, ID vazio); e corta em 100
  caracteres, que é o limite de parâmetro do GA4.
- **`window.limpaTextoParaMedicao()`** troca e-mail por `[email]` e sequências de 9
  dígitos ou mais por `[numero]` **antes** de enviar. O GA4 não aceita dado
  pessoal, e o visitante escreve telefone na conversa com a Gigi. **Nunca mande
  texto livre do visitante sem passar por aqui.**
- Eventos hoje: `clique_whatsapp` (com a URL de origem — é o que diz qual das
  páginas gera reserva), `clique_telefone` (link `tel:` do rodapé, desde 25/10),
  `pergunta_gigi`, `botao_gigi`, `troca_idioma` (manda só
  o idioma novo; o parâmetro base `idioma` ainda é o antigo naquele instante, e o
  par de/para sai de graça). Chamados de `app.js` e `depoimentos.js`. Clique em
  link que sai do site (Instagram, mapa) o GA4 já conta sozinho como `click`.
- **Aparelho da equipe não conta** (25/10). Abrir o site uma vez com `?equipe=1`
  grava `ilg_equipe` no `localStorage` daquele navegador e mostra um aviso na
  tela; dali em diante todo evento sai com `traffic_type=internal`, que o filtro
  "Internal Traffic" do GA4 exclui. `?equipe=0` tira. Não é por IP de propósito:
  celular troca de IP.
- **No GA4, já configurado** (conferido em 25/10): retenção de 14 meses;
  `clique_whatsapp` e `pergunta_gigi` como eventos principais; os parâmetros
  `origem`, `pagina`, `idioma`, `idioma_novo`, `botao`, `pergunta`, `achou_regra`
  e `link_url` registrados como dimensões; Search Console (`ilhadagigoia.com.br`,
  domínio) ligado desde 19/10; anotações em 23/10 (flyer) e 25/10.
- **`ilhadagigoia.com` (sem .br) é só do flyer.** O encaminhamento na GoDaddy
  (302) leva para a home com `utm_source=flyer&utm_medium=impresso&
  utm_campaign=flyer_out26&utm_content=digitado`. O QR do flyer de 23/10 aponta
  para a home sem marca — essas visitas caem em Direct.
- **QR do adesivo novo (25/10) aponta para `https://www.ilhadagigoia.com.br/q`**,
  endereço que só existe no QR. A regra no `.htaccess` (302) manda para a home com
  `utm_source=flyer&utm_medium=impresso&utm_campaign=flyer_v2&utm_content=qr`.
  Mudar destino ou campanha é só mexer nessa linha — **nunca apague a regra**
  enquanto houver adesivo na rua, senão o QR cai no 404. A arte está em
  `Claude outputs/adesivo-qr-novo.png`.
- A Gigi do WhatsApp guarda na reserva a página do site de onde a conversa veio
  (`origemSite`, a partir do texto pronto dos links `wa.me`). **Não mude o texto
  pronto desses links sem mudar o `SITE_SAUDACOES` do `gigi-bot` junto.**
- Não há GTM, nem segundo rastreador, nem pixel de rede social. Não há arquivo nem
  meta de verificação do Search Console no repo: a propriedade é de domínio,
  verificada pelo provedor do domínio (conferido em 25/10/2026).

**Histórico que existe em arquivo, fora do git**

A pasta `Claude outputs/` (está no `.gitignore`, então só existe na máquina do
Max) guarda o que sessões anteriores produziram: entre outros, uma auditoria linha
a linha de 30/09/2026 que corrigiu 172 trechos em português que apareciam nas
páginas em inglês, espanhol e chinês, além de prints e listas de upload de SEO.
**Vale abrir antes de propor mudança de SEO** — boa chance de o assunto já ter
sido varrido.

**Ao mexer em `app.js`**

É um arquivo para as 315 páginas, então toda mudança nele atinge o site inteiro —
e cai na regra do `sw.js`: bumpe a versão ou o visitante antigo continua com o
`app.js` velho.

## Como trabalhar aqui

- **Não mude o que não foi pedido.** O Max pediu isso explicitamente.
- **A página do site é a da raiz** (ou a de `en/`, `es/`, `fr/`, `zh/`). Qualquer
  outra cópia é sobra.
- **Sem teste, a verificação é olhar.** Depois de mexer em página, confira o HTML
  (tag fechada, acento, link) e diga ao Max o que ele precisa abrir no navegador.
- **Comentário e mensagem de commit explicam POR QUE**, com o caso real que
  motivou. No projeto do bot o `git log` é a documentação de verdade; aqui
  também.
- **Nunca invente preço, horário, telefone ou endereço.** Se não está na planilha
  nem numa página existente, pergunte.

### Atualize esta documentação no MESMO commit

**Regra, não sugestão.** Mudou algo que este arquivo afirma — a contagem de
páginas, a versão do `sw.js`, o estado, uma pendência, o nome de um arquivo? O
commit que muda o código é o mesmo que corrige o texto.

Documento desatualizado é pior que documento nenhum: a sessão nova lê isto antes
de olhar o código e decide errado com confiança. No projeto do bot esse bug
apareceu três vezes em dois dias. Aqui o risco é maior, porque não há teste que
cobre — **no `gigi-bot` existe o `testes/docs.js` para isso; neste repo a
responsabilidade é inteiramente sua.**

## Estado em 25/10/2026

- **25/10: marca de equipe (`?equipe=1`) e `clique_telefone`** no `app.js`, `sw.js`
  v18 — lista em `_SUBIR-FTP-ANALYTICS-25OUT.txt`. Subiu por FTP e foi conferido
  no ar em 25/10: com a marca, `page_view` e `clique_telefone` saem com
  `tt=internal`. O filtro "Internal Traffic" do GA4 foi **ativado** em seguida.
  Pendente: marcar `clique_telefone` como evento principal quando ele aparecer na
  lista de eventos do GA4 (só aparece depois do primeiro clique de visitante).
- **23/10: card da Agenda na página inicial aparece em todo acesso** (antes o X
  escondia por 7 dias, e parecia que o card tinha sumido). Subiu por FTP e foi
  conferido no ar em 25/10.
- **23/10: agenda com evento que se repete — já subiu por FTP e foi conferida no ar.** `eventos.js`, `sw.js`
  (v16) e as 5 `agenda-cultural.html` (`eventos.js?v=4`) — lista em
  `_SUBIR-FTP-AGENDA-RECORRENTE-23OUT.txt`. Não commitado: os três arquivos já
  estavam no bolo de não-commitados, e commitar levaria junto o que não é meu.
- **O bolo de não-commitados foi commitado em 25/10** (`77ae130`, com o Max):
  396 arquivos, inclusive a limpeza do `gigi-proxy.php`. Ficaram fora de
  propósito `_upload-precos-pousadas/`, os `_SUBIR-*.txt`, `segmentar.py` e
  `assets/marinagemeos/`.
- O `HEAD` publicado no GitHub (`7e7fb5a`) ainda contém a chave morta no
  `gigi-proxy.php`. Commitar a limpeza resolve o presente; o histórico fica, e
  está tudo bem porque a chave não vale mais nada.
- `_to_delete/` tem 14 itens, entre eles `HEAD.lock.*` — sobra de git rodado por
  sessões anteriores, que nesta pasta não consegue apagar os próprios locks.
  Lixo, pode ignorar.
- A promoção "Passeio + Almoço no Pantanal Carioca" (R$100) tem validade até
  **31/12/2026** na planilha. O site publica sem prazo. Em 01/01/2027 a Gigi do
  WhatsApp para de falar esse valor e as páginas continuam.

## Onde estão as coisas

```
*.html                    63 páginas em português (raiz)
en/ es/ fr/ zh/           as mesmas 63, por idioma
cerebro-gigi.js           motor do widget da Gigi do site
cerebro-gigi-<id>.js      conhecimento dela, um por idioma
dicionario-<id>.js        tradução da interface
app.js                    JS geral do site
sw.js                     service worker — BUMPE A VERSÃO ao subir
gigi-proxy.php            chama o Gemini; sem chave dentro
gigi-config.php           A CHAVE. gitignored, só FTP
depoimentos.js            lê a aba Depoimentos da planilha "Eventos"
eventos.js mapa-ilha.js   agenda e mapa
assets/                   312 imagens
.htaccess                 404 e cache de imagens (7 dias)
_SUBIR-FTP-*.txt          listas de upload antigas — siga o formato
Claude outputs/           relatórios e listas de sessões anteriores (ignorada)
_upload-precos-pousadas/  CÓPIAS VELHAS de 5 páginas — não é o site
.stage/                   CÓPIAS VELHAS de 4 páginas — não é o site (ignorada)
_to_delete/               lixo de sessões anteriores (ignorada)
```

Fora da raiz e das 4 pastas de idioma não existe página do site.

## Pendências

- Decidir o que fazer com os 315 arquivos não commitados — entre eles o `app.js`,
  com **932 linhas adicionadas e 98 removidas** que nunca foram commitadas
- Registrar a estratégia de SEO e venda: hoje os arquivos mostram **o que** está
  montado, e nada registra **por quê**, o que já foi tentado, ou qual página
  converte
- Decidir se `_upload-precos-pousadas/` deve ser apagada ou entrar no
  `.gitignore` — hoje ela pode ser commitada por acidente
- Conferir com as pousadas os valores marcados "CONFERIR se ainda vale" na aba
  `Preços Hospedagem`
- Decidir o que acontece com a promoção do Pantanal em 01/01/2027
- Em `como-chegar.html` (5 idiomas, no FAQ visível e no JSON-LD) e em `cc_barco_d` dos
  `dicionario-*.js`, a travessia ainda aparece como faixa "R$ 2,00 a R$ 5,00" para a
  "travessia comum". Pantanal e Ilhas Tijucas já dizem "R$ 2 (R$ 5 de madrugada)" desde 02/11
- Conferido em 02/11: os preços em chinês **já existem** (escritos "N 雷亚尔", por isso a
  busca por "R$" não achava) e a Babel em `fr/hoteis-pousadas.html` aparece duas vezes
  (uma escrita "270 R$"). Não eram pendências de verdade

## Pantanal em inglês: "Pantanal Carioca", com "Rio's Everglades" (22/11/2026)

Decisão do Max e do Vini. Em inglês o passeio se chama **Pantanal Carioca** (nunca
"Carioca Pantanal" — era assim até 22/11 e foi trocado nas 48 páginas `en/`, no
`dicionario-en.js`, nos cérebros e no `gigi-proxy.php`): é o nome que o cliente usa
no WhatsApp, na planilha e com o marinheiro. **"Rio's Everglades"** entra como
explicação (título e descrição da página do Pantanal, cards da home e de passeios),
nunca no lugar do nome, e sempre com a ressalva de escala: barco comum, 35–40 min,
não é airboat. As Gigis (site e WhatsApp) entendem "Everglades" como o Pantanal.
Os outros idiomas não mudaram.

## Página de pagamento /pagar/ (23/11/2026)
- `pagar/index.html` (página do cliente, 5 idiomas, noindex) e `pagar/dados.php` (ponte pra Gigi no Railway). O `.htaccess` faz `/pagar/<token>` abrir a mesma página; o `sw.js` não mexe em nada de `/pagar/`; o robots bloqueia.
- `dados.php` lê `GIGI_API_URL` do `gigi-config.php` (fora do git). Sem essa linha a Gigi continua mandando o Pix do jeito antigo.
- Não remover `data-pagina="pagamento-gigi"` do `<html>`: é por ele que a Gigi sabe que o endereço `/pagar/<token>` funciona.


## O Kauai agora é Venezza Gastrobar (27/11/2026, comunicado oficial)

Mesmo lugar (Ilha do Ipê), cara nova, nova equipe. Decisões do Max: a página **continua
`bar-kauai.html`** (não perder o Google; o id e as chaves `*_kauai*` também ficam), Área
Kids e música ao vivo continuam, e o Réveillon Encanta Rio (31/12, 21h, ingressos
válidos) entra no site e nas duas Gigis.
- Nome: pt "Venezza Gastrobar (antigo Kauai)", en "(formerly Kauai)", es "(antiguo Kauai)",
  fr "(ex-Kauai)", zh "（原 Kauai）"; curto "Venezza (antigo Kauai)" onde era só "Kauai".
  "Gastrolounge" virou "Gastrobar".
- `bar-kauai.html` (5 idiomas) ganhou o quadro do comunicado (`kauai_novo` nos 5
  dicionários) antes de "Sobre o Gastrobar". As fotos ainda são as do Kauai.
- Gigi do site: a regra de família (`kauai`) acha também "venezza"/"gastrobar"; a regra
  de Réveillon (que dizia "nada confirmado") agora fala do Encanta Rio no Venezza, nos 5
  `cerebro-gigi-*.js`; `cerebro-gigi.js`, `app.js` e o prompt do `gigi-proxy.php` também.
