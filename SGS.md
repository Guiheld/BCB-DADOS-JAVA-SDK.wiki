# SGS — séries temporais

Acesso pelo `bcb.sgs()`. Cada valor é um `ValorSerie(LocalDate data, BigDecimal valor)`.

## Métodos
| Método | Descrição |
|---|---|
| `ultimos(serie, n)` | Os `n` valores mais recentes (ordem cronológica crescente). |
| `consultar(serie, inicio, fim)` | Valores em um intervalo, como `List<ValorSerie>`. |
| `stream(serie, inicio, fim)` | Mesmo intervalo, como `Stream<ValorSerie>` preguiçoso. |

Há sobrecargas `(int codigo, Periodicidade periodicidade, ...)` para consultar **qualquer** série do SGS fora do catálogo abaixo.

## Catálogo de séries (`SerieSgs`)
| Enum | Código | Periodicidade |
|---|---|---|
| `SELIC_DIARIA` | 11 | diária |
| `SELIC_META` | 432 | diária |
| `DOLAR_PTAX_VENDA` | 1 | diária |
| `IPCA` | 433 | mensal |
| `CDI` | 12 | diária |
| `IGP_M` | 189 | mensal |

## Exemplos
```java
// Últimos 12 pontos do IPCA (mensal)
List<ValorSerie> ipca = bcb.sgs().ultimos(SerieSgs.IPCA, 12);

// Intervalo de uma série diária (fatiado automaticamente — ver abaixo)
List<ValorSerie> selic = bcb.sgs()
        .consultar(SerieSgs.SELIC_DIARIA, LocalDate.of(2015, 1, 1), LocalDate.of(2026, 1, 1));

// Série fora do catálogo: 24363 (IPCA-15), mensal
List<ValorSerie> ipca15 = bcb.sgs()
        .consultar(24363, Periodicidade.MENSAL, LocalDate.of(2020, 1, 1), LocalDate.now());
```

## Janelamento automático
Séries **diárias** aceitam, por consulta, no máximo **10 anos** (a API responde HTTP 406 fora disso). A SDK **fatia** o período em janelas de até 10 anos e concatena os resultados — você consulta qualquer intervalo sem se preocupar com o limite. Séries **mensais são isentas** e vão em uma única chamada.

```java
long dias = bcb.sgs()
        .stream(SerieSgs.SELIC_DIARIA, LocalDate.of(2000, 1, 1), LocalDate.now())
        .count();
```

> A meta Selic (**432**) é entregue como série **diária preenchida** (um registro por dia, inclusive fins de semana, com datas até a próxima reunião do Copom) e por isso está sujeita ao limite de 10 anos. Veja [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]].