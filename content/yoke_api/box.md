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

## try live

<iframe src="https://hopp.sh/e/R7mr0Wrng6Si" title="Hoppscotch Embed" style="width: 100%; height: 512px; border-radius: 4px; border: 1px solid rgba(0, 0, 0, 0.1);"></iframe>