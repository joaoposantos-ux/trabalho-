#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//--------------------------------------
// ESTRUTURA DO PRODUTO
//--------------------------------------
typedef struct {
    char nome[50];
    int codigo;
    float preco;
} Produto;

//--------------------------------------
// PROTÓTIPOS
//--------------------------------------
void limpaBuffer();
void ler_string(char *str, int tamanho);
int tamanho(FILE *arquivo);
void cadastrar(FILE *arquivo);
void consultar(FILE *arquivo);

//--------------------------------------
// FUNÇÃO PRINCIPAL
//--------------------------------------
int main() {
    FILE *arquivo = fopen("produtos.dat", "r+b");

    if (arquivo == NULL) {
        arquivo = fopen("produtos.dat", "w+b");
        if (arquivo == NULL) {
            printf("Erro ao criar o arquivo!\n");
            return 1;
        }
    }

    int opcao;

    do {
        printf("\n---- GERENCIADOR DE ESTOQUE ----\n");
        printf("1 - Cadastrar Produto\n");
        printf("2 - Consultar Produto por índice\n");
        printf("3 - Quantidade total de registros\n");
        printf("0 - Sair\n");
        printf("Escolha: ");
        scanf("%d", &opcao);
        limpaBuffer();

        switch (opcao) {
        case 1:
            cadastrar(arquivo);
            break;
        case 2:
            consultar(arquivo);
            break;
        case 3:
            printf("Total de registros: %d\n", tamanho(arquivo));
            break;
        case 0:
            printf("Saindo...\n");
            break;
        default:
            printf("Opção inválida!\n");
        }

    } while (opcao != 0);

    fclose(arquivo);
    return 0;
}

//--------------------------------------
// LIMPA BUFFER
//--------------------------------------
void limpaBuffer() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {}
}

//--------------------------------------
// LEITURA SEGURA DE STRING (COM BÔNUS)
//--------------------------------------
void ler_string(char *str, int tamanho) {
    fgets(str, tamanho, stdin);
    str[strcspn(str, "\n")] = '\0'; // remove \n
}

//--------------------------------------
// RETORNA QUANTIDADE DE REGISTROS
//--------------------------------------
int tamanho(FILE *arquivo) {
    fseek(arquivo, 0, SEEK_END);
    long bytes = ftell(arquivo);
    return bytes / sizeof(Produto);
}

//--------------------------------------
// CADASTRAR PRODUTO
//--------------------------------------
void cadastrar(FILE *arquivo) {
    Produto p;

    printf("Nome do Produto: ");
    ler_string(p.nome, 50);

    printf("Código do Produto: ");
    scanf("%d", &p.codigo);
    limpaBuffer();

    printf("Preço do Produto: ");
    scanf("%f", &p.preco);
    limpaBuffer();

    fseek(arquivo, 0, SEEK_END);
    fwrite(&p, sizeof(Produto), 1, arquivo);

    printf("Produto cadastrado com sucesso!\n");
}

//--------------------------------------
// CONSULTAR PRODUTO
//--------------------------------------
void consultar(FILE *arquivo) {
    int indice;
    Produto p;

    printf("Informe o índice do produto: ");
    scanf("%d", &indice);
    limpaBuffer();

    int total = tamanho(arquivo);

    if (indice < 0 || indice >= total) {
        printf("Índice inválido! Total de registros: %d\n", total);
        return;
    }

    fseek(arquivo, indice * sizeof(Produto), SEEK_SET);
    fread(&p, sizeof(Produto), 1, arquivo);

    printf("\n--- DADOS DO PRODUTO ---\n");
    printf("Nome : %s\n", p.nome);
    printf("Código: %d\n", p.codigo);
    printf("Preço: R$ %.2f\n", p.preco);
}
