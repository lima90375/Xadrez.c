# Xadrez.c

#include <stdio.h>

//-----------------------TORRE------------------------------

void movertorre(int casas, int atual) {

  if (atual > casas) return;


  printf("Direita\n"); // Torre move em linha reta
    movertorre(casas, atual + 1); // chamada recursiva

}

//-----------------BISPO------------------------------------

void moverbispo( int casasvert, int casashoriz, int atualv, int atualh){

    if (atualv > casasvert || atualh > casashoriz) return;// Loops aninhados dentro da recursão:
    
    for (int v = 0; v < 1; v++) { // loop vertical (externo)
        for (int h = 0; h < 1; h++) { // loop horizontal (interno)
            printf("Cima e Direita\n");

        }

}

  moverbispo(casasvert, casashoriz, atualv + 1, atualh + 1); // recursão


}

// Rainha combina Torre (reta) e Bispo (diagonal)
void moverRainha(int casas, int atual) {
    if (atual > casas) return;

    // alterna entre movimento em linha e diagonal
    if (atual % 2 == 0)
        printf("Direita\n");
    else
        printf("Cima e Direita\n");

    moverRainha(casas, atual + 1);
}

// ======================= CAVALO ==========================
// Cavalo: movimento em L (duas para cima e uma para direita)

void moverCavalo() {
    int movimentoVertical = 2;
    int movimentoHorizontal = 1;

    printf("\nMovimentos do Cavalo:\n");

    for (int v = 1; v <= movimentoVertical; v++) { // loop vertical
        for (int h = 1; h <= movimentoHorizontal + 2; h++) { // loop horizontal
            if (v == 2 && h == 2) {
                // Simula a curva do "L"
                printf("Cima\n");
                continue;
            }
            if (v == movimentoVertical && h == movimentoHorizontal + 1) {
                printf("Direita\n");
                break; // finaliza o movimento "L"
            }
        }
    }
}

// ======================= FUNÇÃO PRINCIPAL ==========================
int main() {
    int casasTorre = 4;
    int casasBispoVert = 3;
    int casasBispoHoriz = 3;
    int casasRainha = 5;

    printf("Movimentos da Torre:\n");
    movertorre(casasTorre, 1);

    printf("\nMovimentos do Bispo:\n");
    moverbispo(casasBispoVert, casasBispoHoriz, 1, 1);

    printf("\nMovimentos da Rainha:\n");
    moverRainha(casasRainha, 1);

    moverCavalo();

    return 0;
}











