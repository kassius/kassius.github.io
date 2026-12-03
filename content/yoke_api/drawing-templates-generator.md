implementa https://github.com/iacchus/drawing-templates-generator

## endpoint

```http
GET
```
```
https://yoke.kassius.org/drawing-templates-generator
```

## parâmetros

| atributo             | tipo  | padrão                                      | descrição                                                                                                                                                                              |
| -------------------- | ----- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **shape**            | str   | square                                      | o modo de geração da imagem                                                                                                                                                            |
| **width**            | int   | 1920                                        | a largura da imagem                                                                                                                                                                    |
| **height**           | int   | 1080                                        | a altura da imagem                                                                                                                                                                     |
| **columns**          | int   | 6                                           | o número de colunas                                                                                                                                                                    |
| **page**             | str   | a4                                          | o tipo de página para a geração de PDF; define o tamanho (ignora `width` e `height`)                                                                                                   |
| **dpi**              | int   | 288                                         | a resolução (*dots-per-inch*) do arquivo caso o formato seja  o seja  o seja  o seja  o seja pdf                                                                                       |
| **dont_interlace**   | bool  | `true` para `square`, `false` para `circle` | se *true*, não interlaçar as formas com a linha de baixo                                                                                                                               |
| **file_format**      | str   | png                                         | formato do arquivo gerado                                                                                                                                                              |
| **stroke_width**     | float | 2                                           | a largura do traço                                                                                                                                                                     |
| **stroke_color**     | str   | black                                       | a cor do traço                                                                                                                                                                         |
| **fill_color**       | str   | white                                       | a cor do preenchimento da forma                                                                                                                                                        |
| **background_color** | str   | white                                       | a cor de fundo (*background*)                                                                                                                                                          |
| **equidistant**      | bool  | `false` para `square`, `true` para `circle` | para `circle`, `true` se as origens (centros) dos círculos têm a mesma distância com os circulos abaixo (formando triângulos equiláteros); tem funcionamento sem sentido para `square` |
| **filename**         | str   | *shape*-000.*file_format*                   | nome do arquivo                                                                                                                                                                        |
| **footer**           | bool  | false\*                                     | \* *não implementado*                                                                                                                                                                  |
| **dont_center**      | bool  | false                                       | se `true`, não centraliza o conteúdo (as formas desenhadas) verticalmente, isto é, distribuindo a margem superior e inferior igualmente                                                |
| **number_of_dots**   | int   | 6                                           | para o modo `dots`, o número de pontos desenhado aleatoriamente                                                                                                                        |
| **json_output**      | bool  | false                                       | sem uso na API. na linha de comando, mostra a metadata da imagem gerada como `JSON`                                                                                                    |

## exemplos

### usando o `curl`

```sh title="shella linux"
curl --remote-header-name --remote-name --write-out "%{filename_effective}\n" https://yoke.kassius.org/drawing-templates-generator
```

### usando python

*sooon..*

## try it live

[![Run in Hoppscotch](https://hopp.sh/badge.svg)](https://hopp.sh/r/WNatqLAS9QUb)

<iframe src="https://hopp.sh/e/WNatqLAS9QUb" title="Hoppscotch Embed" style="width: 100%; height: 1024px; border-radius: 4px; border: 1px solid rgba(0, 0, 0, 0.1);"></iframe>