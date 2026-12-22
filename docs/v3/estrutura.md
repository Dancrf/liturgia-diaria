# V3 • Estrutura da resposta

[Consultas e exemplos](README.md) · [Celebração](#celebracao) · [Orações](#oracoes) · [Antífonas](#antifonas) · [Leitura](#leitura) · [Opção](#opcao)

Uma consulta por data retorna um objeto `Dia`. Com `periodo`, a resposta é um array de até sete objetos `Dia`, mesmo quando há apenas uma data disponível.

Nos esquemas abaixo, `?` indica uma propriedade opcional e `[]` indica um array.

## Dia

```text
{
  data: string,
  celebracoes: Celebracao[]
}
```

A data segue o formato `DD/MM/AAAA`. O array `celebracoes` contém uma ou mais [celebrações](#celebracao).

## Celebracao

```text
{
  id: string,
  liturgia: string,
  cor: string,
  principal: boolean,
  oracoes: Oracoes,
  antifonas: Antifonas,
  leituras: Leitura[]
}
```

| Propriedade | Descrição |
| --- | --- |
| `id` | Identificador da celebração dentro do dia. |
| `liturgia` | Nome da celebração. |
| `cor` | Cor litúrgica. Os valores usados são `Branco`, `Verde`, `Vermelho`, `Roxo` e `Rosa`. |
| `principal` | Indica qual celebração exibir por padrão. Apenas uma recebe `true`, em qualquer posição do array. |
| `oracoes` | [Orações da Missa](#oracoes). |
| `antifonas` | [Antífonas de entrada e da comunhão](#antifonas). |
| `leituras` | Uma ou mais [leituras](#leitura), na ordem da celebração. |

## Oracoes

```text
{
  coleta: string,
  oferendas: string,
  comunhao?: string,
  extras?: OracaoExtra[]
}
```

`coleta` é a oração do dia, `oferendas` é a oração sobre as oferendas e `comunhao` é a oração depois da comunhão. O array [`extras`](#oracaoextra) pode estar vazio ou ausente.

### OracaoExtra

```text
{
  titulo: string,
  texto: string
}
```

Cada item reúne o título e o texto de uma oração adicional, como a bênção do fogo na Vigília Pascal.

## Antifonas

```text
{
  entrada: string,
  comunhao: string
}
```

`antifonas.comunhao` contém a antífona da comunhão. A oração depois da comunhão fica em `oracoes.comunhao`.

## Leitura

```text
{
  ordem: integer,
  tipo: string,
  rotulo: string,
  opcoes: Opcao[]
}
```

`ordem` começa em 1 e indica a posição do texto na celebração. O campo `rotulo` contém o nome a exibir.

| Valor de `tipo` | Exemplos de `rotulo` |
| --- | --- |
| `leitura` | Primeira Leitura, Segunda Leitura, Epístola |
| `salmo` | Salmo Responsorial |
| `aclamacao` | Aclamação ao Evangelho |
| `evangelho` | Evangelho |
| `extra` | Proclamação da Páscoa (Exulte), Sequência de Pentecostes |

O array [`opcoes`](#opcao) tem pelo menos um item. Quando há uma forma longa e outra breve, ambas pertencem à mesma leitura.

A aclamação aparece antes do Evangelho final. Use `tipo` para localizá-la e `ordem` para exibir os textos na sequência da celebração.

A Vigília Pascal é a única celebração sem uma `aclamacao` separada, pois integra o refrão do salmo anterior ao Evangelho.

Exemplo de 22/03/2024

```json
{
  "ordem": 3,
  "tipo": "aclamacao",
  "rotulo": "Aclamação ao Evangelho",
  "opcoes": [
    {
      "referencia": "Jo 6,63c.68c",
      "refrao": "Glória a Cristo, Palavra eterna do Pai que é amor!",
      "texto": "Senhor, tuas palavras são espírito, são vida; só tu tens palavras de vida eterna!"
    }
  ]
}
```

## Opcao

```text
{
  referencia?: string | null,
  titulo?: string,
  refrao?: string,
  descricao?: string,
  texto: string
}
```

| Propriedade | Descrição |
| --- | --- |
| `referencia` | Referência bíblica, como `Lc 4,16-21`. Pode ser `null` na aclamação. |
| `titulo` | Introdução à leitura, como “Leitura do Livro do Gênesis”. |
| `refrao` | Refrão do salmo ou da aclamação. |
| `descricao` | Identifica a opção, por exemplo “Mais breve” ou “Entrada em Jerusalém”. |
| `texto` | Texto integral da opção. É o único campo obrigatório. |

Nas leituras do tipo `extra`, o nome fica em `rotulo` e cada opção pode conter apenas `texto`. Já uma oração de `oracoes.extras` tem `titulo` e `texto` no próprio objeto.

## Erro

```text
{
  erro: string,
  data?: string
}
```

`erro` contém a mensagem da API. Quando a data solicitada é válida, mas não há liturgia disponível, a resposta HTTP `404` inclui também `data` no formato `DD/MM/AAAA`.

[Voltar à documentação da V3](README.md)
