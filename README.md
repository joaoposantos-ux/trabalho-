#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// --- 1. DEFINIÇÃO DA ESTRUTURA (STRUCT) ---
// Atende ao requisito: Pelo menos 3 campos de tipos diferentes
typedef struct {
    char titulo[50];  // Tipo char[]
    int ano;          // Tipo int
    float nota;       // Tipo float (0.0 a 10.0)
} Filme;

// --- PROTÓTIPOS DAS FUNÇÕES ---
// Atende ao requisito: Modularização
void limpaBuffer();
void ler_string(char *buffer, int tamanho);
int tamanho(FILE *arq);
void cadastrar(FILE *arq);
void consultar(FILE *arq);

// --- FUNÇÃO PRINCIPAL (MAIN) ---
int main() {
    // Atende ao requisito: Abrir/Criar arquivo binário na main
    FILE *arq = fopen("filmes.dat", "r+b"); // Tenta abrir para leitura/escrita

    // Se o arquivo não existir, cria um novo (w+b)
    if (arq == NULL) {
        arq = fopen("filmes.dat", "w+b");
        if (arq == NULL) {
            printf("Erro ao criar o arquivo!\n");
            return 1;
        }
    }

    int opcao;

    do {
        printf("\n=== GERENCIADOR DE COLECAO DE FILMES ===\n");
        printf("1. Cadastrar Novo Filme\n");
        printf("2. Consultar Filme (por indice)\n");
        printf("3. Ver Quantidade de Registros\n");
        printf("0. Sair\n");
        printf("Escolha: ");
        scanf("%d", &opcao);
        limpaBuffer(); // Limpa o enter deixado pelo scanf

        switch (opcao) {
            case 1:
                cadastrar(arq);
                break;
            case 2:
                consultar(arq);
                break;
            case 3:
                printf("Total de filmes cadastrados: %d\n", tamanho(arq));
                break;
            case 0:
                printf("Salvando e encerrando...\n");
                break;
            default:
                printf("Opcao invalida!\n");
        }

    } while (opcao != 0);

    // Fechar o arquivo ao sair
    fclose(arq);
    return 0;
}

// --- IMPLEMENTAÇÃO DAS FUNÇÕES ---

// Atende ao requisito: Padronização de Nomenclatura
void limpaBuffer() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}

// Atende ao Requisito Bônus: Leitura segura com fgets e strcspn
void ler_string(char *buffer, int tamanho) {
    if (fgets(buffer, tamanho, stdin) != NULL) {
        // Remove o \n do final da string, se existir
        buffer[strcspn(buffer, "\n")] = '\0';
    } else {
        limpaBuffer(); // Limpa se houver erro
    }
}

// Atende ao requisito: Calcular número total de registros
int tamanho(FILE *arq) {
    fseek(arq, 0, SEEK_END); // Vai para o final do arquivo
    long bytes = ftell(arq); // Pega a posição em bytes
    // Divide o total de bytes pelo tamanho de uma struct para saber quantos registros existem
    return (int)(bytes / sizeof(Filme)); 
}

// Atende ao requisito: Cadastrar usando fseek(END) e fwrite
void cadastrar(FILE *arq) {
    Filme f;

    printf("\n--- NOVO CADASTRO ---\n");
    
    printf("Titulo do Filme: ");
    ler_string(f.titulo, 50); // Usa a função segura

    printf("Ano de Lancamento: ");
    scanf("%d", &f.ano);
    limpaBuffer();

    printf("Nota (0-10): ");
    scanf("%f", &f.nota);
    limpaBuffer();

    // Posiciona no final para gravar
    fseek(arq, 0, SEEK_END);
    // Escreve a struct no arquivo
    fwrite(&f, sizeof(Filme), 1, arq);

    printf(">> Filme cadastrado com sucesso! (Indice: %d)\n", tamanho(arq) - 1);
}

// Atende ao requisito: Consultar por índice usando fseek(SET) e fread
void consultar(FILE *arq) {
    int indice;
    int total = tamanho(arq);

    if (total == 0) {
        printf(">> Arquivo vazio. Cadastre algo primeiro.\n");
        return;
    }

    printf("\n--- CONSULTA POR INDICE ---\n");
    printf("Digite o indice (0 a %d): ", total - 1);
    scanf("%d", &indice);
    limpaBuffer();

    // Validação do índice
    if (indice < 0 || indice >= total) {
        printf(">> Erro: Indice invalido!\n");
        return;
    }

    Filme f;
    // Pula para a posição exata do registro desejado
    // Se cada struct tem 100 bytes e queremos o índice 2, pulamos 200 bytes.
    fseek(arq, indice * sizeof(Filme), SEEK_SET);
    
    // Lê os dados do disco para a memória RAM
    fread(&f, sizeof(Filme), 1, arq);

    printf("\n[REGISTRO ENCONTRADO]\n");
    printf("Titulo: %s\n", f.titulo);
    printf("Ano: %d\n", f.ano);
    printf("Nota: %.1f\n", f.nota);
}
