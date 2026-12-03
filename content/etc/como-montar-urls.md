 ## 0. descrição
 
 para montar urls para a API, você precisa juntar de duas partes, o *endpoint* e os parâmetros

> [!info] sem parâmetros? 
> não é toda *endpoint* que necessita de parâmetros: pode acontecer duas coisas:
> 1. primeiro, a *endpoint* pode simplesmente não aceitar parâmetros
> 2. a *endpoint* pode ter valores pré-estabelecidos por padrão: se não for escolhido um valor pelo usuário

## 1. primeira parte: a endpoint

A *endpoint* é o endereço HTTP(S) do aplicativo que vai executar a função, exemplos:

### 1.1. uma endpoint que não aceita parâmetros

>```
> https://yoke.kassius.org/fortune
> ```

A *endpoint* acima não aceita parâmetros. Ela pode simplesmente ser acessada pelo navegador (chrome, firefox) ou por algum outro cliente HTTP (curl, wget, httpie)

### 1.2 uma endpoint que exige parâmetros

### 1.3 uma endpoint cujos parâmetros são opcionais