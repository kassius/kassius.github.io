mostra um verso do Dhammapada; `number` se estiver presente, caso o atributo `number` não esteja presente, é exibido um verso aleatório do Dhammapada.

#### endpoint

```http
GET https://yoke.kassius.org/display-dhammapada
```

### parâmetros

| atributo             | tipo        | padrão | descrição                                                                                                                        |
| -------------------- | ----------- | ------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **number**           | int \| None | *nulo* | número do verso do Dhammapada para exibir; caso não seja fornecido será exibido um verso aleatório                               |
| **format**           | str         | txt    | formato da saída, "txt" para `text/plain` (texto) ou "png" para `image/png` (imagem)                                             |
| **padding**          | int         | 22     | caso o `format` seja `png`, esse é o tamanho da margem entre as boardas da imagem e o texto. É ignorado caso `format` seja texto |
| **foreground_color** | str         | white  | cor do texto da imagem                                                                                                           |
| **background_color** | str         | black  | cor de fundo da imagem                                                                                                           |
| **font_size**        | int         | 16     | tamanho do texto da imagem                                                                                                       |
| **box**              | bool        | false  | se colocar o verso dentro de uma caixa Unicode                                                                                   |
### exemplos

#### usando o `curl`

```sh
curl --silent https://yoke.kassius.org/display-dhammapada
```

