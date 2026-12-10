# Isso é violência?

Hotsite do jogo educativo **Isso é violência?** e protótipo da sua versão digital individual. O jogo faz parte do **marIA**, o projeto de saúde da mulher do dotLAB (Universidade de Pernambuco, UPE).

- `index.html` é o **hotsite**: o projeto, as duas formas de jogar (em sala com cartas e sozinha no celular), a rodada e a pontuação, a base normativa, os materiais, onde buscar ajuda e quem faz.
- `jogo/index.html` é o **jogo individual**, com aviso de protótipo demonstrativo no topo. A menção à Chamada CNPq 38/2026 fica só no jogo; o hotsite é neutro.

O jogo ajuda mulheres e meninas a reconhecer violências de gênero que aparecem disfarçadas de cuidado, brincadeira, praticidade ou demonstração de afeto, e também situações de respeito que não são violência.

> **Status:** protótipo demonstrativo v0.3.0, feito apenas para ilustrar o jogo proposto ao CNPq (Chamada 38/2026). O texto das cartas ainda será validado por especialistas. Não usar com estudantes antes da validação e da aprovação no Comitê de Ética.

## Como funciona

Esta é a versão digital **individual** do jogo de cartas: cada pessoa joga sozinha, no próprio ritmo.

1. A jogadora lê uma situação do cotidiano e escolhe uma de quatro alternativas.
2. O jogo mostra a resposta, a explicação e a base legal (Lei Maria da Penha, Código Penal ou a cartilha do InternetLab e do STF sobre desinformação e violência de gênero).
3. Ao final, um resumo mostra quantas situações ela reconheceu, a lista de situações para rever (com a resposta de cada uma) e a rede de apoio (Ligue 180, 190, Disque 100, serviços locais e o NEG da escola).

São 10 situações fictícias: 8 de violência (psicológica, sexual, patrimonial, perseguição e desinformação) e 2 de cuidado ou respeito.

Esse jogo faz parte do marIA, um projeto do dotLAB (UPE) sobre saúde da mulher.

## Como rodar

Não há build nem dependências. Abra `index.html` (o hotsite) no navegador ou publique a pasta no GitHub Pages (Settings → Pages → branch `main`, pasta raiz).

As fontes (Unbounded e Poppins) vêm do Google Fonts; sem internet, o navegador usa fontes do sistema.

## Estrutura

```
index.html                    hotsite do projeto
jogo/index.html               jogo individual (HTML, CSS e JavaScript)
assets/img/maria-logo.svg     assinatura do marIA (símbolo + "maria")
assets/img/maria-simbolo.svg  símbolo do marIA
assets/img/azulejo-creme.svg  padrão de azulejo (fundos roxos)
assets/img/logos/             logos da régua (dotLAB, Coletivo Trovoada)
assets/img/previa/            prévias das cartas e do manual, com o texto borrado
```

As cartas do jogo ficam na constante `C` do script em `jogo/index.html`. Cada carta tem: `tag` (contexto), `s` (situação), `o` (alternativas), `a` (índice da resposta), `e` (explicação) e `b` (base). O campo `_v` guarda percentuais de uma versão anterior e não é usado.

## Base normativa (hotsite)

Norma principal: **Lei Maria da Penha** (Lei nº 11.340/2006). Documentos de apoio: CEDAW (Decreto nº 4.377/2002), Convenção de Belém do Pará (Decreto nº 1.973/1996), Convenção sobre a Eliminação da Discriminação Racial (Decreto nº 65.810/1969), Política Nacional de Enfrentamento à Violência contra as Mulheres, Norma Técnica de Uniformização dos Centros de Referência, Manual de Atuação do CNMP, ato normativo do CNJ e Lei nº 14.164/2021.

## Materiais

O hotsite mostra só a estrutura das cartas e do manual, com o texto borrado nas próprias imagens (não por CSS), porque o conteúdo ainda está em validação. Os PDFs de impressão não são publicados.

## Privacidade e segurança

- Botão **Sair rápido** (ou tecla Esc) no jogo apaga as respostas da partida e leva para o hotsite.
- Consentimento para a pesquisa começa desmarcado.
- Nenhum dado é gravado nem enviado neste protótipo.

## Limitações do protótipo

- Faltam as logos da UPE, da Secretaria da Mulher de Pernambuco e do CNPq na régua (há marcadores no lugar).
- Não há registro de respostas nem painel; a versão final deve reaproveitar a base do Isso é normal? (eventos anônimos em JSONL e painel com senha).

## Identidade visual

Manual de marca do marIA: azul-marinho `#010649`, creme `#FFECDC`, azul-aço `#648FAE` e petróleo `#669AA6`, com a faixa de apoio laranja `#E9A23B`, água `#8FDCD6`, verde-azulado `#2A9C97` e petróleo escuro `#0D5257`; tipografia Unbounded (títulos) e Poppins (texto).

**Cores principais do jogo: roxo `#6A2C8E` e creme `#FFECDC`.** O roxo é a cor associada ao enfrentamento da violência contra a mulher e ao feminicídio; ele aparece na abertura, nos botões, nas etiquetas e no progresso. O texto usa um roxo bem escuro (`#2B1140`). As cores do marIA entram como apoio: verde-azulado para a resposta correta e a faixa de cores da abertura. O logo do marIA mantém as cores oficiais (marinho sobre fundo claro, creme sobre fundo escuro). No tema escuro, o fundo vira roxo profundo `#1C0B2B` e o roxo vira lilás `#C7A2E3`.

## Créditos

dotLAB · Universidade de Pernambuco (UPE), Caruaru. Coordenação: Profa. Patricia Takako Endo.
Proposta submetida à Chamada CNPq nº 38/2026, Linha 4.
