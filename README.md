# Informática Básica — Aulas

Site das aulas do curso de Informática Básica, baseado na apostila Focar Lab (9 aulas, 1h30 cada, uma entrega por aula).

## Como abrir

- **Home:** `index.html` — apresenta as 9 aulas para selecionar. As Aulas 01, 02 e 03 estão disponíveis; as demais estão marcadas "Em breve".
- **Aula 01:** `aula-01.html` — Arquivos, pastas e atalhos (38 slides, com bloco de sistemas operacionais, Conhecendo o Windows 11 e mini-jogo final). Use o botão **Apresentar em tela cheia**, avance com as setas do teclado ou deslizando, abra o **Índice** para pular de slide e **Imprimir** para gerar um PDF com um slide por página.
- **Aula 02:** `aula-02.html` — Internet e pesquisa (41 slides: navegador, abas, favoritos, histórico, guia anônima, extensões do navegador, pesquisa com filtros, site falso, digitação na barra de casa e mini-jogo final).
- **Aula 03:** `aula-03.html` — Word I: documento profissional (36 slides: tela do Word desenhada em português, formatar fonte e parágrafo, atalhos em português — salvar Ctrl+B, negrito Ctrl+N, selecionar tudo Ctrl+T —, tabela simples, declaração x requerimento, entrega da declaração formatada e mini-jogo final).
- **Mini-jogo (fim das Aulas 01, 02 e 03):** 6 perguntas de múltipla escolha para fixar o conteúdo. No slide da turma, escreva o nome dos até 6 alunos e marque quem faltou (fora da conta). Em cada pergunta, clique no aluno e na opção que ele escolheu (ou direto na letra ao lado do nome); o slide mostra se houve consenso ou a distribuição das respostas, revela a certa com explicação e soma o placar até o pódio final. Tudo local no navegador, sem login e sem enviar dados.
- **Amostra do modelo:** `aula-01-amostra.html` — os 4 slides usados para aprovar o visual.

Tudo funciona offline: fonte Inter (com Arial de reserva), ícones Font Awesome ficam locais em `assets/` e as ilustrações são SVG desenhados inline, sem depender de CDN.

## Estrutura

```
index.html              home com as 9 aulas
aula-01.html            Aula 01 completa
aula-02.html            Aula 02 completa
aula-03.html            Aula 03 completa
aula-01-amostra.html    amostra do modelo aprovado
assets/
  fontes/               Inter (woff2)
  fontawesome/          Font Awesome (CSS + webfonts)
  img/                  imagens reais do Windows 11 e do Explorador
  logos/                logos dos sistemas e navegadores (SVG)
```

## Visual

Fundo rosa clarinho `#FFF5F8`, magenta `#E91E63`, vinho `#4A1028`, borda `#F6C6D8`, cartões brancos flat, sem sombras, sem gradientes, sem emojis. Palco 16:9 que em tela cheia preenche a tela, escala fluida e textos grandes em português.

## Como adicionar uma aula nova

1. Copie `aula-01.html` para `aula-0X.html` e troque os slides pelo conteúdo do capítulo da apostila, mantendo o modelo (rótulo, título, rodapé com contador e setas).
2. Desenhe as ilustrações em SVG inline, nas cores do curso; foto de verdade só quando o Vicente pedir.
3. No `index.html`, troque o card da aula: desenho de capa, selo "Disponível" e botão "Abrir aula" apontando para o novo arquivo.

## Ilustrações

Desenhos SVG próprios, flat, nas cores rosa/magenta/vinho. Sem imagens genéricas de banco.

## Créditos de imagem (Aula 01)

- `assets/img/windows11-menu-iniciar.jpg` e `assets/img/explorador-windows11.jpg`: imagens oficiais da Microsoft (páginas Windows Tips: Start Menu e File Explorer), uso educacional com crédito nos slides.
- `assets/logos/*.svg`: logos de Linux, Apple e Android via Simple Icons (CC0); logos oficiais coloridos de Chrome, Edge, Firefox e Opera via Wikimedia Commons; logos do uBlock Origin e do Dark Reader via Simple Icons (CC0); logo oficial do Microsoft Word via Wikimedia Commons. Marcas de seus respectivos donos.
