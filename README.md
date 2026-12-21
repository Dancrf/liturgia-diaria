# Liturgia Diária

API que fornece as orações, antífonas e leituras do dia da Santa Missa.

[Liturgia de hoje](https://liturgia.up.railway.app/v3/) · [Swagger UI](https://liturgia.up.railway.app/docs)

## Documentação

### [V3 — Versão atual e recomendada](docs/v3/README.md)

Suporte a múltiplas celebrações para uma mesma data, permitindo consultar a liturgia de acordo com a celebração escolhida pelo sacerdote.

### Versões anteriores

- **[V2](docs/v2/README.md)** — Disponível para aplicações que utilizam a estrutura anterior.
- **[V1](docs/v1/README.md)** — Descontinuada. Consulte o guia de migração para a V3.

## Consultas

```http
GET https://liturgia.up.railway.app/v3/
```

| Consulta | Exemplo |
| --- | --- |
| Dia 20 do mês atual | `/v3/20` |
| 20 de março do ano atual | `/v3/20-03` |
| 2 de abril de 2027 | `/v3/02-04-2027` |
| A mesma data por parâmetros | `/v3/?dia=02&mes=04&ano=2027` |
| Sete dias a partir de hoje | `/v3/?periodo=7` |

As mesmas consultas funcionam com `/v2/`.

## Correções e sugestões

Para informar um erro, [abra uma issue](https://github.com/Dancrf/liturgia-diaria/issues) com a versão da API, a data e a celebração.

---

## Contribua com a manutenção

Se a API está sendo útil para você, qualquer contribuição é bem-vinda!

**[Contribuir pelo LivePix](https://livepix.gg/brazil)**
