# README
#include &lt;stdio.h> #include &lt;string.h>  struct Aluno {     char nome[50];     int idade; };  int main() {     struct Aluno a1;          strcpy(a1.nome, "Carlos");     a1.idade = 19;          printf("Nome: %s\n", a1.nome);     printf("Idade %d\n", a1.idade);          return 0; }
