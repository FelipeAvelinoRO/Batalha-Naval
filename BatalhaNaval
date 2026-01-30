public class BatalhaNaval {

    public static void main(String[] args) {

        // ==============================
        // 1. Representação do Tabuleiro
        // ==============================

        int tamanho = 10; // tamanho fixo 10x10
        int[][] tabuleiro = new int[tamanho][tamanho]; // matriz 10x10

        // Inicializar todas as posições com 0 (água)

        for (int i = 0; i < tamanho; i++) {
            for (int j = 0; j < tamanho; j++) {
                tabuleiro[i][j] = 0;
            }
        }

        // ==============================
        // 2. Representação dos Navios
        // ==============================

        int tamanhoNavio = 3;
        int[] navioHorizontal = new int[tamanhoNavio];
        int[] navioVertical = new int[tamanhoNavio];

        // Todos os navios representados pelo valor 3

        for (int i = 0; i < tamanhoNavio; i++) {
            navioHorizontal[i] = 3;
            navioVertical[i] = 3;
        }

        // ==============================
        // 3. Coordenadas iniciais (pré-definidas)
        // ==============================

        int linhaH = 2; // linha inicial do navio horizontal
        int colunaH = 4; // coluna inicial do navio horizontal

        int linhaV = 6; // linha inicial do navio vertical
        int colunaV = 7; // coluna inicial do navio vertical

        // ==============================
        // 4. Posicionar Navio Horizontal
        // ==============================

        if (colunaH + tamanhoNavio <= tamanho) { // valida se cabe no tabuleiro
            for (int i = 0; i < tamanhoNavio; i++) {
                tabuleiro[linhaH][colunaH + i] = navioHorizontal[i];
            }
        }

        // ==============================
        // 5. Posicionar Navio Vertical
        // ==============================

        if (linhaV + tamanhoNavio <= tamanho) { // valida se cabe no tabuleiro
            for (int i = 0; i < tamanhoNavio; i++) {
                // verifica sobreposição
                if (tabuleiro[linhaV + i][colunaV] == 0) {
                    tabuleiro[linhaV + i][colunaV] = navioVertical[i];
                } else {
                    System.out.println("Erro: Sobreposição detectada!");
                }
            }
        }

        // ==============================
        // 6. Exibir o Tabuleiro
        // ==============================

        System.out.println("\n--- Tabuleiro Batalha Naval ---\n");
        for (int i = 0; i < tamanho; i++) {
            for (int j = 0; j < tamanho; j++) {
                System.out.printf("%d ", tabuleiro[i][j]);
            }
            System.out.println(); // quebra de linha a cada linha da matriz
        }
    }
}
