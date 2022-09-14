
# Introdução ao C++

Nesta guia se apresenta uma rápida introdução na programação em **C++**. Se apresentaram diferentes exemplos introdutórios para compreender o desenho básico de um programa.

## Primeiro programa em C++
Como ponto de início se apresenta um programa que simplesmente imprime uma mensagem no terminal, para este exemplo "Hello World".
```c
// Programa para imprimir uma linha de texto simples
#include <iostream> // Permite imprimir dados na tela

int main()// A função main indica o início do programa
{
	std::cout << "Hello World!!" << std::endl;
	return 0;
} // final da função main
```
uma vez que o script é compilado e executado gera a seguente saída:
```console
Hello World!!
```
Para um melhor entendimento do código anterior serão  descritas as linhas mais relevantes.
#### Diretivas de pré-processamento
As diretivas de pré-processamento são tarefas que se realizam antes que o programa seja compilado, por isso deve o seu nome. No código anterior foi indicada a linha:
```c
#include <iostream>
```
Esta linha indica que deve-se incluir no programa fluxos de entrada e saída, é dizer que que se mostrara informação na tela o que receba informação desde  o teclado, através de entradas e saídas ao estilo **C++**. 
#### Comentários e espaços em branco
As linhas que iniciam com os caracteres // serão ignoradas pelo compilador, além disso os espaços em branco são ignorados pelo compilador.
#### A função `main()`
```c
int main()
return 0;
```
Indica que a execução do programa inicia na seguente linha, onde os parênteses depois de `main()` representa uma função. Um programa em **C++** normalmente se encontra composto por funções e classes (que se apresentara mais na frente). A Palavras-chave `int` na esquerda de `main()` indica que a saída da função será um valor inteiro. Uma Palavras-chave em **C++**, são palavras reservadas para usos específicos.
Finalmente o `return 0` é utilizado para sair o terminar a função.
#### A instrução de saída `cout`
```c
std::cout << "Hello World!!" << std::endl;
```
Isto indica que deve-se realizar a ação de imprimir os caracteres dentro das aspas (""). O conteúdo dentro das aspas são denominados como uma cadeia de caracteres ou string. O compilador não ignora os espaços brancos dentro da cadeia de caracteres.
Portanto a linha completa`cout << "Hello World!!" << endl;`  é conhecido como instrução. a maioria das instruções em **C++** termina em `;`.  Não colocar o `;` ao final de uma instrução é um **erro de sintaxe**, isto significa que não se respeito as regras específicas do linguagem da programação.
#### O espaço `std`
A instrução `std::` na esquerda do `cout` é requerido quando são usados nomes estriados de uma diretiva de pré-processamento, neste caso `#include <iostream>`. a notação `std::cout` indica que é usado o nome `cout` que pertence ao espaço `std`, o `cout` representa o string de saída (dados impressos na tela). Enquanto o `std::endl` finaliza a linha.



