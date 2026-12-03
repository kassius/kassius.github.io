coloca o texto entrado em uma caixa de texto Unicode

## endpoint

```http
GET https://yoke.kassius.org/box
```

## parâmetros


| atributo | tipo | padrão | descrição                                         |
| -------- | ---- | ------ | ------------------------------------------------- |
| **text** | str  |        | o texto para ser colocado dentro da caixa Unicode |

## exemplos

## usando o `curl`

```sh title="shell linux com *curl*"
curl --silent 'https://yoke.kassius.org/text=hey+you'
```

### output
```shellsession
┌─────────┐
│ hey you │
└─────────┘
```