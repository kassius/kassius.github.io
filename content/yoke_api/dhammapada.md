mostra um verso do Dhammapada, o qual é escolhido quatro vezes por dia, para meditação e comunhão.

O verso é selecionado aleatoriamente nos horários 0h, 6h, 12h, e 18h, no GMT-3.

## endpoint

```http
GET https://yoke.kassius.org/dhammapada
```

## parâmetros

| atributo      | tipo | padrão | descrição                                                                            |
| ------------- | ---- | ------ | ------------------------------------------------------------------------------------ |
| **format**    | str  | txt    | formato de saída, "txt" para `plain/text` (texto) ou "png" para `image/png` (imagem) |
| **show_time** | bool | true   | se mostrar o tempo que o verso foi escolhido aleatoriamente                          |

## exemplos

### usando o `curl`

```sh title="shell linux"
curl --silent https://yoke.kassius.org/dhammapada
```