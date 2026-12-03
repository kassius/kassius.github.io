coloca a `cowsay` para falar o texto entrado através do atributo `text`

## endpoint

```http
GET https://yoke.kassius.org/cowsay
```

## parâmetros

| atributo | tipo | padrão | descrição |
| -------- | ---- | ------ | --------- |
| **text** | str  | -      | o texto para a vaquinha dizer     |

## exemplos

### usando o `curl`

```sh
curl --silent https://yoke.kassius.org/cowsay?text=hey+ya
```

```shellsession title="output"
 ________
< hey ya >
 --------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```