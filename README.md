# ProjetoParaWeb

# DevClub Refri

Este projeto é uma página interativa feita com HTML, CSS e JavaScript. A ideia principal é apresentar diferentes sabores de refrigerante, com imagens, cores de fundo e botões de navegação para trocar entre os itens.

## Sobre o projeto

A página mostra três opções de sabores: Morango, Abacate e Laranja. Cada sabor possui um título, uma imagem principal da lata e uma imagem de fruta como elemento visual de destaque.

O layout foi criado com posicionamento absoluto no CSS, permitindo centralizar os elementos na tela e criar uma composição visual mais chamativa. As setas laterais permitem avançar ou voltar entre os sabores.

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript

## Como funciona

No HTML, cada sabor fica dentro de uma `div` com a classe `item`. Apenas o item que possui a classe `active` aparece na tela.

No CSS, a classe `.item` começa com `display: none`, escondendo todos os itens. Quando um item recebe `.active`, ele passa para `display: block` e fica visível.

No JavaScript, os botões `next` e `prev` controlam qual item está ativo. Ao clicar em uma seta, o script remove a classe `active` do sabor atual e adiciona essa classe ao próximo ou ao anterior.

## Objetivo

O objetivo deste projeto é praticar a conexão entre HTML, CSS e JavaScript, além de trabalhar conceitos como:

- seleção de elementos com `querySelectorAll` e `getElementById`;
- manipulação de classes com `classList`;
- eventos de clique;
- posicionamento e camadas com CSS;
- animações simples com `@keyframes`.

## Status

Projeto em desenvolvimento para fins de estudo e prática.

