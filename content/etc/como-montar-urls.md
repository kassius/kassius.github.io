> [!info] AI TRIGGER WARNING 🥸 
> O texto a seguir foi gerado por inteligência artificial — Google Antigravity/Gemini — e deverá conter edições minhas 
# Como montar uma URL para acessar a API

Não é necessário conhecimento prévio de programação para utilizar a **Yoke API**. Os recursos da API podem ser acessados diretamente pela barra de endereços de qualquer navegador (como Chrome, Firefox etc), bastando montar a **URL** corretamente.

> [!note] formato de uma URL
> Uma URL de requisição é composta por três partes: o **endereço base da API**, o **endpoint** (o recurso desejado) e, quando aplicável, os **parâmetros** (opções de configuração).

---

## Estrutura básica da URL

Todas as requisições seguem o mesmo formato:

```text
https://yoke.kassius.org/endpoint?parametro1=valor1&parametro2=valor2
```

Cada componente cumpre um papel específico:

| Componente                 | Função                                                                          | Exemplo                    |
| -------------------------- | ------------------------------------------------------------------------------- | -------------------------- |
| `https://yoke.kassius.org` | **Endereço base da API** (comum a todos os recursos)                            | `https://yoke.kassius.org` |
| `/endpoint`                | **Endpoint**, isto é, a funcionalidade específica que será executada            | `/cowsay`                  |
| `?parametro1=valor1&...`   | **Parâmetros** enviados para personalizar o resultado (nem sempre obrigatórios) | `?text=exemplo&box=true`   |

---

## 1. O endpoint

O **endpoint** corresponde ao caminho inserido após `https://yoke.kassius.org`, sempre iniciado por uma barra (`/`). Cada endpoint da documentação executa uma operação distinta.

### Endpoints sem parâmetros

Alguns endpoints não aceitam parâmetros adicionais. Para utilizá-los, basta inserir o endereço completo no navegador e pressionar **Enter**:

- `https://yoke.kassius.org/fortune` — retorna uma citação (*fortune*) aleatória ([documentação](/yoke_api/fortune)).
- `https://yoke.kassius.org/specific` — retorna a citação sorteada na inicialização do servidor ([documentação](/yoke_api/specific)).

> [!warning] Sobre o termo `GET` na documentação
> Nos documentos de cada endpoint, a definição aparece no formato:
> `GET https://yoke.kassius.org/cowsay`
>
> A palavra **`GET`** indica apenas o método HTTP da requisição (solicitação de leitura, padrão ao abrir qualquer página web) e **não deve ser copiada** para a barra de endereços. Utilize apenas o trecho a partir de `https://`.

---

## 2. Parâmetros de consulta

Quando um endpoint permite ou exige informações adicionais — como um texto de entrada, uma cor ou um formato de arquivo —, essas opções são passadas como **parâmetros** ao final da URL.

A sintaxe utiliza três caracteres específicos:

1. **`?` (ponto de interrogação):** indica o início da lista de parâmetros. Deve aparecer **uma única vez**, imediatamente após o endpoint.
2. **`=` (sinal de igual):** associa o nome do parâmetro ao respectivo valor (`parametro=valor`).
3. **`&` (e comercial):** separa os parâmetros quando houver mais de um.

### Exemplo com um parâmetro

Na documentação de [/cowsay](/yoke_api/cowsay), há o parâmetro **`text`**, que define a mensagem exibida na saída.

Montando a URL passo a passo:

1. Endereço base + endpoint: `https://yoke.kassius.org/cowsay`
2. Início dos parâmetros: `?`
3. Parâmetro e valor: `text=exemplo`

URL completa para testar no navegador:

```text
https://yoke.kassius.org/cowsay?text=exemplo
```

O mesmo padrão se aplica a [/box](/yoke_api/box), que envolve o texto informado em uma caixa Unicode:

```text
https://yoke.kassius.org/box?text=exemplo
```

---

## 3. Espaços em textos e valores

URLs não admitem espaços em branco literais. Sempre que um valor contiver mais de uma palavra, **substitua cada espaço pelo sinal `+`** (ou pela sequência `%20`).

| Texto desejado | Representação na URL |
| --- | --- |
| `ola mundo` | `ola+mundo` |
| `bom dia a todos` | `bom+dia+a+todos` |

Exemplo completo:

```text
https://yoke.kassius.org/cowsay?text=ola+mundo
```

A API interpreta o `+` como espaço e processa a frase normalmente.

> [!tip] Comportamento dos navegadores
> Navegadores modernos costumam codificar espaços e acentos automaticamente quando digitados na barra de endereços. Ainda assim, utilizar `+` evita falhas ao compartilhar links em documentos, editores de texto ou ferramentas de linha de comando.

---

## 4. Múltiplos parâmetros e valores padrão

Na maioria dos endpoints, não é necessário informar todos os parâmetros listados na tabela de documentação. Quando um parâmetro opcional é omitido, a API adota automaticamente o **valor padrão (*default*)**. Portanto, basta incluir na URL apenas os parâmetros que você deseja alterar.

Os endpoints da Yoke API dividem-se em três categorias:

1. **Sem parâmetros:** `/fortune` e `/specific` (utilizados diretamente, sem `?`).
2. **Com parâmetro obrigatório:** `/cowsay` e `/box` (exigem o parâmetro `text`).
3. **Com parâmetros opcionais e valores padrão:** `/dhammapada`, `/display-dhammapada`, `/text-to-image` e `/drawing-templates-generator` (funcionam mesmo sem `?`, mas aceitam parâmetros para personalização).

### Exemplo progressivo com `/display-dhammapada`

O endpoint [/display-dhammapada](/yoke_api/display-dhammapada) exibe um verso do Dhammapada. Observe como a URL evolui conforme novos parâmetros são acrescentados com **`&`**:

- **Sem parâmetros** (retorna um verso aleatório em formato de texto):
  `https://yoke.kassius.org/display-dhammapada`

- **Definindo um verso específico** (`number=1`):
  `https://yoke.kassius.org/display-dhammapada?number=1`

- **Combinando múltiplas opções** (verso 1, saída em imagem `png`, texto amarelo e fundo azul-marinho):
  `https://yoke.kassius.org/display-dhammapada?number=1&format=png&foreground_color=yellow&background_color=navy`

Os demais parâmetros (`padding`, `font_size`, `box`) continuam assumindo seus respectivos valores padrão sem necessidade de declaração.

### Outros exemplos práticos

- **Gerar uma imagem com texto personalizado em `cowsay` e fonte maior** ([/text-to-image](/yoke_api/text-to-image)):
  ```text
  https://yoke.kassius.org/text-to-image?text=bom+dia&cowsay=true&font_size=24
  ```

- **Gerar um modelo de desenho com todas as configurações padrão** ([/drawing-templates-generator](/yoke_api/drawing-templates-generator)):
  ```text
  https://yoke.kassius.org/drawing-templates-generator
  ```

- **Gerar o mesmo modelo alterando apenas o número de colunas e a cor do traço**:
  ```text
  https://yoke.kassius.org/drawing-templates-generator?columns=10&stroke_color=blue
  ```

---

## 5. Como interpretar as tabelas da documentação

As páginas de [yoke_api](/yoke_api/index) descrevem os parâmetros em tabelas com a seguinte estrutura:

| atributo | tipo | padrão | descrição |
| --- | --- | --- | --- |
| **text** | str | - | o texto para ser exibido |
| **font_size** | int | 16 | tamanho do texto da imagem |
| **box** | bool | false | se coloca o conteúdo dentro de uma caixa Unicode |

Significado de cada coluna:

- **atributo:** nome exato do parâmetro a ser escrito antes do `=`. Observe letras minúsculas e sublinhados (`_`), como em `font_size` ou `background_color`.
- **tipo:** formato esperado para o valor após o `=`:
  - `str`: texto ou palavra-chave (ex.: `ola+mundo`, `png`, `blue`).
  - `int`: número inteiro, sem casas decimais (ex.: `1`, `16`, `22`).
  - `float`: número decimal, utilizando **ponto** como separador, nunca vírgula (ex.: `stroke_width=1.5`).
  - `bool`: valor lógico de verdadeiro ou falso — utilize `true` (ativar) ou `false` (desativar), em minúsculas (ex.: `box=true`).
  - `*nulo*` ou `None`: indica ausência de valor padrão quando o parâmetro não é informado.
- **padrão:** valor aplicado automaticamente pela API caso o parâmetro seja omitido.

---

## Erros frequentes a evitar

- **Incluir `GET ` no endereço:** a URL deve iniciar diretamente em `https://`.
- **Omitir o `?` antes do primeiro parâmetro:** `.../cowsaytext=exemplo` resulta em erro; o formato correto é `.../cowsay?text=exemplo`.
- **Repetir o `?` ao adicionar outros parâmetros:** o `?` é usado apenas uma vez; os parâmetros seguintes devem ser separados por `&`.
  - Incorreto: `.../dhammapada?format=png?show_time=false`
  - Correto: `.../dhammapada?format=png&show_time=false`
- **Usar vírgula em números decimais:** utilize ponto (ex.: `2.5` em vez de `2,5`).
- **Alterar a grafia do atributo:** verifique na documentação a presença de sublinhados (ex.: `font_size`, e não `fontsize`).

---

## Interfaces visuais para testar sem montar a URL manualmente

Caso prefira preencher os parâmetros em um formulário visual e visualizar a URL gerada automaticamente, utilize uma das interfaces interativas da API:

- [Scalar da Yoke API](https://yoke.kassius.org/schema/scalar) (interface mais limpa e direta)
- [Swagger da Yoke API](https://yoke.kassius.org/schema/swagger)

Para consultar todos os endpoints disponíveis, acesse a [documentação principal da Yoke API](/yoke_api/index).
