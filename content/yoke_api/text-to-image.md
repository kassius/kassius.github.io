cria uma imagem com o texto entrado via o atributo `text`

## endpoint

```http
GET https://yoke.kassius.org/text-to-image
```

## parâmetros

| atributo             | tipo          | padrão | descrição                                                                                                                        |
| -------------------- | ------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **text**             | str \| *nulo* | *nulo* | o texto para ser gravado na imagem; se não estiver presente é exibida uma *fortune*                                              |
| **padding**          | int           | 22     | caso o `format` seja `png`, esse é o tamanho da margem entre as boardas da imagem e o texto. É ignorado caso `format` seja texto |
| **foreground_color** | str           | white  | a cor do texto da imagem                                                                                                         |
| **background_color** | str           | black  | a cor de fundo da imagem                                                                                                         |
| **font_size**        | int           | 16     | tamanho do texto da imagem                                                                                                       |
| **box**              | bool          | false  | se colocar o verso dentro de uma caixa Unicode                                                                                   |
| **cowsay**           | bool          | false  | se colocar o texto sendo dito pela `cowsay`                                                                                      |

## exemplos

### usando com o `curl`

```sh title="linux shell"
curl --remote-header-name --remote-name --write-out "%{filename_effective}\n" https://yoke.kassius.org/drawing-templates-generator
```
