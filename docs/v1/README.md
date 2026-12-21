# Migração da V1 para a V3

A V1 foi descontinuada. As consultas sem versão e as rotas da V1 retornam HTTP `410 Gone`.

| V1 | V3 |
| --- | --- |
| `/` ou `/v1/` | `/v3/` |
| `/20-03` | `/v3/20-03` |
| `/?dia=16&mes=05&ano=2027` | `/v3/?dia=16&mes=05&ano=2027` |

## Mudanças no JSON

A propriedade `data` permanece na raiz. Na V3, cada item de `celebracoes` reúne os textos de uma Missa. Para exibir apenas a celebração principal, selecione o item com `principal: true`.

| Campo na V1 | Campo dentro de cada celebração na V3 |
| --- | --- |
| `liturgia`, `cor`, `antifonas` | `liturgia`, `cor`, `antifonas` |
| `dia` (oração do dia) | `oracoes.coleta` |
| `oferendas`, `comunhao` | `oracoes.oferendas`, `oracoes.comunhao` |
| `primeiraLeitura`, `salmo`, `segundaLeitura`, `evangelho` | `leituras`, na ordem da celebração |

O Evangelho é identificado por `"tipo": "evangelho"` no array `leituras`. As formas disponíveis ficam em `opcoes`.

[Documentação da V3](../v3/README.md) · [Swagger UI](https://liturgia.up.railway.app/docs)
