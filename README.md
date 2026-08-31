# Ao cubo3 - Redirect

Projeto super simples em HTML + JavaScript para redirecionamento imediato para o site resultados3.com.br com parâmetros UTM.

## Objetivo

Ao abrir a página, o usuário é redirecionado instantaneamente para:

`https://resultados3.com.br/?utm_source=aocubo3&utm_campaign=campaing_redirect`

## Como funciona

- `location.replace(...)` faz o redirecionamento imediato via JavaScript.
- `meta refresh` atua como fallback caso JavaScript esteja desativado.
- Página de ponte sem conteúdo visual.

## Arquivos

- `index.html`: página mínima de redirecionamento.

## Publicação

Pode ser hospedado em qualquer serviço estático (GitHub Pages, Netlify, Vercel, servidor próprio etc.).
