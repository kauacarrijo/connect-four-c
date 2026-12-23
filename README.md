# Lig 4 em C

O clássico Lig 4 (Connect Four) para dois jogadores no terminal, escrito em C.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)

## Como jogar

Dois jogadores se alternam (`X` e `O`) escolhendo uma coluna de 1 a 7. Vence quem alinhar quatro peças na horizontal, na vertical ou na diagonal. Se o tabuleiro encher sem vencedor, a partida termina empatada.

```
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | |O| | | |
| | |X|X| | | |
| |O|X|O|X| | |
 1 2 3 4 5 6 7
```

## Como funciona

- O tabuleiro é uma matriz 6 x 7 de inteiros
- `inserirJogada` valida a coluna e solta a peça na primeira linha livre, de baixo para cima
- `ganhador` verifica as quatro direções após cada jogada
- `imprimirTabuleiro` desenha o estado atual da partida

## Como executar

Requisito: um compilador C, como o GCC.

```bash
git clone https://github.com/kauacarrijo/connect-four-c.git
cd connect-four-c
gcc lig4.c -o lig4
./lig4
```

## Próximos passos

- Tratar entradas que não sejam números
- Adicionar um modo contra o computador

## Sobre

Projeto acadêmico, desenvolvido na faculdade.
