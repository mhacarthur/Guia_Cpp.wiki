Nesta guia se apresenta uma rápida introdução na programação em **C++**. Se apresentaram diferentes exemplos introdutórios para compreender o desenho básico de um programa.

## Primeiro Programa em C++
Como ponto de início se apresenta um programa que simplesmente imprime uma mensagem no terminal, para este exemplo "Hello World". O arquivo é nomeado como *hi_world.cpp*.
```c
// Programa para imprimir uma linha de texto simples
// hi_world.cpp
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

## Modificando o Programa C++
Agora serão apresentados diferentes exemplos de como modificar o programa original.
#### Gerar uma linha de texto com varias instruções
Para isto vai se imprimir a frase "Hello World, my name is Gisella. Hi everybody". Esta cadeia de caracteres será criada com duas instruções.
```c
// Programa para imprimir uma linha de texto simples
// hi_world_name.cpp
#include <iostream> // Permite imprimir dados na tela

int main()// A função main indica o início do programa
{
	std::cout << "Hello World, ";
	std::cout << "my name is Gisella. ";
	std::cout << "Hi everybody";
	return 0;
} // final da função main
```
No programa anterior, como na linha `std::cout << "Hello World!!";` não se indicou o final da linha, no momento de continuar com a seguente instrução `std::cout << "my name is Gisella";` e logo com  `std::cout << "Hi everybody";`, o **C++** imprimiu todas as cadeias de caracteres na mesma linha, sendo:
```console
Hello World, my name is Gisella. Hi everybody
```
#### Varias linhas de texto com diferentes instruções
No caso de serem desejadas linhas diferentes para cada cadeia de caracteres, as seguintes instruções podem ser usadas:
```c
// Programa para imprimir uma linha de texto simples
// hi_world_name2.cpp
#include <iostream> // Permite imprimir dados na tela

int main()// A função main indica o início do programa
{
	std::cout << "Hello World, " << std::endl;
	std::cout << "my name is Gisella. " << std::endl;
	std::cout << "Hi everybody" << std::endl;
	return 0;
} // final da função main
```
Gerando o seguente:
```console
Hello World, 
my name is Gisella.
Hi everybody
```

#### Varias linhas de texto com só uma instrução
Como pode ser visto no exemplo anterior, para cada linha de texto foi utilizada uma instrução. No entanto, se muitas linhas forem desejadas, esse formato se tornará tedioso. Para isso você pode usar caracteres de nova linha.
```c
// Programa para imprimir uma linha de texto simples
// hi_world_name3.cpp
#include <iostream> // Permite imprimir dados na tela

int main()// A função main indica o início do programa
{
	std::cout << "Hello World,\nmy name is Gisella.\nHi everybody";
	return 0;
} // final da função main
```
Gerando a mesma saída do exemplo anterior, mas com apenas uma linha de instruções.
```console
Hello World, 
my name is Gisella.
Hi everybody
```
## Programa Básico de Suma
O programa a seguir recebe dois inteiros inseridos pelo usuário e retorna a soma de ambos. Começamos definindo dois inteiros iguais a 0. Quando o usuário digitar os inteiros, eles substituirão os valores iniciais. Ao final do código a soma será obtida e finalmente exibida na tela.
```c
// Programa que recebe dois numeros enteiros e retorna a soma
// suma_inteiros.cpp
#include <iostream>
int main()
{
	int numero1 = 0; //primeiro enteiro definido como 0
	int numero2 = 0; //segundo enteiro definido como 0
	int suma = 0;//suma definida como 0
	
	std::cout << "insira o um numero inteiro";//usuário digita o número
	std::cin >> numero1;//número inserido é definido na variável numero1
	
	std::cout << "insira o um numero inteiro";//usuário digita o número
	std::cin >> numero2;//número inserido é definido na variável numero2
	
	suma = numero1 + numero2;//suma os números
	
	std::cout << "Total: " << suma << std::endl;//imprime a suma
}
```


