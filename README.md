# Informática Básica — Aulas

Site das aulas do curso de Informática Básica, baseado na apostila Focar Lab (9 aulas, 1h30 cada, uma entrega por aula).

## Como abrir

- **Home:** `index.html` — apresenta as 9 aulas para selecionar. A Aula 01 está disponível; as demais estão marcadas "Em breve".
- **Aula 01:** `aula-01.html` — Arquivos, pastas e atalhos (29 slides). Use o botão **Apresentar em tela cheia**, avance com as setas do teclado ou deslizando, clique nas fotos para ampliar, abra o **Índice** para pular de slide e **Imprimir** para gerar um PDF com um slide por página.
- **Amostra do modelo:** `aula-01-amostra.html` — os 4 slides usados para aprovar o visual.

Tudo funciona offline: fonte Inter (com Arial de reserva), ícones Font Awesome e fotos ficam locais em `assets/`, sem depender de CDN.

## Estrutura

```
index.html              home com as 9 aulas
aula-01.html            Aula 01 completa
aula-01-amostra.html    amostra do modelo aprovado
assets/
  fontes/               Inter (woff2)
  fontawesome/          Font Awesome (CSS + webfonts)
  img/                  fotos reais das aulas
```

## Visual

Fundo rosa clarinho `#FFF5F8`, magenta `#E91E63`, vinho `#4A1028`, borda `#F6C6D8`, cartões brancos flat, sem sombras, sem gradientes, sem emojis. Palco 16:9 que em tela cheia preenche a tela, escala fluida e textos grandes em português.

## Como adicionar uma aula nova

1. Copie `aula-01.html` para `aula-0X.html` e troque os slides pelo conteúdo do capítulo da apostila, mantendo o modelo (rótulo, título, rodapé com contador e setas).
2. Baixe as fotos reais para `assets/img/` e credite no rodapé da aula.
3. No `index.html`, troque o card da aula: foto de capa, selo "Disponível" e botão "Abrir aula" apontando para o novo arquivo.

## Créditos das fotos

Pexels: sala de informática (capa), RDNE Stock project (documentos e pastas coloridas), Soumil Kumar (teclado), Maria Stewart (mouse), kaboompics (pen drive).
