
# Introdução ao C++

Nesta guia se apresenta uma rápida introdução na programação em **C++**. Se apresentaram diferentes exemplos introdutórios para compreender o desenho básico de um programa.

## Primeiro programa em C++
Como ponto de início se apresenta um programa que simplesmente imprime uma mensagem no terminal, para este exemplo "Hi World".
```c
// Programa para imprimir uma linha de texto simples
#include <iostream> // Permite imprimir dados na tela

int main()// A função main indica o início do programa
{
cout << "Hello World!!" << endl;
return 0;
// cout << "Hello World!!" Representa a saída e imprime a mensagem
// endl indica uma nova linha
// return 0; indica que o programa acabou exitosamente
} // final da função main
```
uma vez que o script é compilado e executado gera a seguente saída:
```console
Hello World!!
```
Para um melhor entendimento do código anterior serão  descritas as linhas mais relevantes.
#### *Diretivas de pré-processamento*
As diretivas de pré-processamento são tarefas que se realizam antes que o programa seja compilado, por isso deve o seu nome. No código anterior foi indicada a linha:
```c
#include <iostream>
```
Esta linha indica que deve-se incluir no programa fluxos de entrada e saída, é dizer que que se mostrara informação na tela o que receba informação desde  o teclado, através de entradas e saídas ao estilo **C++**. 
#### *Comentários e espaços em branco*
As linhas que iniciam com os caracteres // serão ignoradas pelo compilador, além disso os espaços em branco são ignorados pelo compilador.
#### *A função `main()`*
```c
int main()
return 0;
```
Indica que a execução do programa inicia na seguente linha, onde os parênteses depois de `main()` representa uma função. Um programa em **C++** normalmente se encontra composto por funções e classes (que se apresentara mais na frente). A Palavras-chave `int` na esquerda de `main()` indica que a saída da função será um valor inteiro. Uma Palavras-chave em **C++**, são palavras reservadas para usos específicos.
Finalmente o `return 0` é utilizado para sair o terminar a função.

