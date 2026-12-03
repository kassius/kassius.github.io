 > [!warning] 👷🏻‍♂️ MEN AT WORK 🧑🏻‍💼
 > Esse texto ainda está em construção.
 
 ## 0. descrição
 
 para montar urls para a API, você precisa juntar de duas partes, o *endpoint* e os parâmetros

> [!info] sem parâmetros? 
> não é toda *endpoint* que necessita de parâmetros: também pode acontecer duas coisas:
> 1. primeiro, a *endpoint* pode simplesmente não aceitar parâmetros
> 2. segundo, a *endpoint* pode ter valores pré-estabelecidos por padrão: se não for escolhido um valor pelo usuário, o valor entrado será aquele pré-estabelecido como padrão (*default*)

## 1. primeira parte: a endpoint

A *endpoint* é o endereço HTTP(S) do aplicativo que vai executar a função, exemplos:

### 1.1. uma endpoint que não aceita parâmetros

> https://yoke.kassius.org/fortune

A *endpoint* acima não aceita parâmetros, como [está documentado](yoke_api/fortune). Ela pode simplesmente ser acessada pelo navegador (chrome, firefox) ou por algum outro cliente HTTP (curl, wget, httpie)

### 1.2 uma endpoint que exige parâmetros

> GET https://yoke.kassius.org/cowsay

### 1.3 uma endpoint cujos parâmetros são opcionais

> GET https://yoke.kassius.org/drawing-templates-generator

## 2. segunda parte, os parâmetros

para montar a lista de parâmetros você junta todos eles e 

1. coloca uma interrogação **?** antes do primeiro
2. junta todos os outros com **&**

Exemplo

> `**?**parametro1=valor1**&**parametro2=outrovalor**\&**parametro_com_espaço=espacos+devem+ser+substituidos+pelo+simbolo+de+adicao`

que no final das contas é equivalente a

| atributo             | valor que a API recebe                                |
| -------------------- | ----------------------------------------------------- |
| parametro1           | valor1                                                |
| parametro2           | outrovalor                                            |
| parametro_com_espaco | espacos devem ser substituidos pelo simbolo de adicao |

os **valores** que são substituidos por **+** são recebidos como espaços.

então no endereço se junta essas duas partes da API para fazer a chamada (`GET`), por exemplo:

`https://yoke.kassius.org/meu_endpoint?parametro1=valor1&parametro2=outrovalor&parametro_com_espaço=espacos+devem+ser+substituidos+pelo+simbolo+de+adicao`

nesse **exemplo** teríamos

| endereço                                                                                                                  | descrição                           |
| ------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **https://yoke.kassius.org**                                                                                              | endereço da API                     |
| **/meu_endpoint**                                                                                                         | URI da *endpoint*                   |
| `?parametro1=valor1\&parametro2=outrovalor\&parametro_com_espaço=espacos+devem+ser+substituidos+pelo+simbolo+de+adicao` | Lista de atributos com seus valores |

