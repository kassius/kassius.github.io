 > [!warning] 👷🏻‍♂️ MEN AT WORK 🧑🏻‍💼
 > Esse texto ainda está em construção.
 
yoke API está localizada em https://yoke.kassius.org

## como usar

para aprender como montar uma URL com a endpoint mais os parâmetros, veja [[como-montar-urls]]


* navegadores (Chrome, Firefox) colocando o request GET direto na barra de endereço do navegador
* [HTTPie for Web](https://httpie.io/app) (works on browser) funciona no navegador
* [HTTPie CLI](https://httpie.io/docs/cli/main-features) (command line interface)
* curl
  use com 
	```sh
	curl --remote-header-name --remote-name --write-out "%{filename_effective}\n" https://yoke.kassius.org/drawing-templates-generator
    ```
* wget

### via web browser

Para usar em navegaores como Chrome ou Firefox, basta acessar a API colocando na barra de endereço

## interfaces

* https://yoke.kassius.org/schema/rapidoc
* https://yoke.kassius.org/schema/redoc
* https://yoke.kassius.org/schema/scalar
* https://yoke.kassius.org/schema/elements
* https://yoke.kassius.org/schema/swagger (🦊 **recomedndado**)

## endpoints

| endpoint                                                              | what                                                                             |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [/box](/yoke_api/box)                                                 | Coloca o texto dentro de uma caixa                                               |
| [/cowsay](/yoke_api/cowsay)                                           | Coloca texto na `cowsay`                                                         |
| [/dhammapada](/yoke_api/dhammapada)                                   | Mostra o Dhammapada que é sorteado quatro vezes ao dia para meditação e comunhão |
| [/display-dhammapada](/yoke_api/display-dhammapada)                   | Mostra um verso do Dhammapada, que pode ser um escolhido ou aleatório            |
| [/drawing-templates-generator](/yoke_api/drawing-templates-generator) | Cria páginas com templates para arte digital ou impressa                         |
| [/fortune](/yoke_api/fortune)                                         | Mosta uma *fortune* aleatória                                                    |
| [/specific](/yoke_api/specific)                                       | Mostra a *fortune* da inicialização do servidor                                  |

