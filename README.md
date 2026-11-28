# Jogo da Vida

Projeto em C que simula o **Jogo da Vida de Conway**, um autômato celular criado pelo matemático John Conway.

O programa representa cada célula em uma matriz: ela pode estar viva ou morta. A cada geração, o estado das células muda de acordo com a quantidade de vizinhas vivas — incluindo as posições horizontais, verticais e diagonais.

## Regras

- Uma célula viva com menos de duas vizinhas vivas morre.
- Uma célula viva com duas ou três vizinhas vivas continua viva.
- Uma célula viva com mais de três vizinhas vivas morre.
- Uma célula morta com exatamente três vizinhas vivas ganha vida.

Essas regras são conhecidas como **B3/S23**. As mudanças de uma geração são calculadas ao mesmo tempo, usando a geração atual como referência.

## Sobre o projeto

Este projeto foi desenvolvido como exercício da disciplina **Fundamentos de Programação 1**, da UTFPR. A atividade envolve alocação e liberação de matrizes e a implementação das regras do jogo.
