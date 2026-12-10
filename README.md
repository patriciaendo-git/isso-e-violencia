# Isso é violência?

Protótipo da versão digital individual do jogo educativo **Isso é violência?**, parte do **marIA**, o projeto de saúde da mulher do dotLAB (Universidade de Pernambuco, UPE).

O jogo ajuda mulheres e meninas a reconhecer violências de gênero que aparecem disfarçadas de cuidado, brincadeira, praticidade ou demonstração de afeto, e também situações de respeito que não são violência.

> **Status:** protótipo v0.2.0 para discussão do grupo de pesquisa. O texto das cartas ainda será validado por especialistas. Não usar com estudantes antes da validação e da aprovação no Comitê de Ética.

## Como funciona

1. A jogadora lê uma situação do cotidiano e escolhe uma de quatro alternativas.
2. O jogo mostra a resposta, a explicação e a base legal (Lei Maria da Penha, Código Penal ou a cartilha do InternetLab e do STF sobre desinformação e violência de gênero).
3. Barras mostram como outras jogadoras responderam. Quando a jogadora acerta e a maioria errou, aparece o selo **Voz dissidente**.
4. Ao final, um resumo mostra as situações reconhecidas, as vezes em que ela foi voz dissidente, as situações mais tratadas como normais e a rede de apoio (Ligue 180, 190, Disque 100, serviços locais e o NEG da escola).

São 10 situações fictícias: 8 de violência (psicológica, sexual, patrimonial, perseguição e desinformação) e 2 de cuidado ou respeito.

## Como rodar

Não há build nem dependências. Abra `index.html` no navegador ou publique a pasta no GitHub Pages (Settings → Pages → branch `main`, pasta raiz).

As fontes (Unbounded e Poppins) vêm do Google Fonts; sem internet, o navegador usa fontes do sistema.

## Estrutura

```
index.html              jogo completo (HTML, CSS e JavaScript)
assets/maria-logo.svg   assinatura do marIA (símbolo + "maria")
assets/maria-simbolo.svg símbolo do marIA
```

As cartas ficam na constante `C` do script em `index.html`. Cada carta tem: `tag` (contexto), `s` (situação), `o` (alternativas), `a` (índice da resposta), `e` (explicação), `b` (base) e `v` (percentuais de votação).

## Privacidade e segurança

- Botão **Sair rápido** (ou tecla Esc) troca a tela por um bloco de notas neutro. Na versão final, levará a um site neutro.
- Consentimento para a pesquisa começa desmarcado.
- Nenhum dado é gravado nem enviado neste protótipo.

## Limitações do protótipo

- Os percentuais de votação das outras jogadoras são **simulados**.
- Não há registro de respostas nem painel; a versão final deve reaproveitar a base do Isso é normal? (eventos anônimos em JSONL e painel com senha).

## Identidade visual

Manual de marca do marIA: azul-marinho `#010649`, creme `#FFECDC`, azul-aço `#648FAE` e petróleo `#669AA6`, com a faixa de apoio laranja `#E9A23B`, água `#8FDCD6`, verde-azulado `#2A9C97` e petróleo escuro `#0D5257`; tipografia Unbounded (títulos) e Poppins (texto).

**Cores principais do jogo: roxo `#6A2C8E` e creme `#FFECDC`.** O roxo é a cor associada ao enfrentamento da violência contra a mulher e ao feminicídio; ele aparece na abertura, nos botões, no selo de voz dissidente, nas etiquetas e no progresso. O texto usa um roxo bem escuro (`#2B1140`). As cores do marIA entram como apoio: verde-azulado para a resposta correta e a faixa de cores da abertura. O logo do marIA mantém as cores oficiais (marinho sobre fundo claro, creme sobre fundo escuro). No tema escuro, o fundo vira roxo profundo `#1C0B2B` e o roxo vira lilás `#C7A2E3`.

## Créditos

dotLAB · Universidade de Pernambuco (UPE), Caruaru. Coordenação: Profa. Patricia Takako Endo.
Proposta submetida à Chamada CNPq nº 38/2026, Linha 4.
