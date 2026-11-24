# Câmbio / PTAX

Acesso pelo `bcb.cambio()`. Você passa `LocalDate`; a SDK cuida do formato de data exigido pela API internamente.

## Métodos
| Método | Retorno | Descrição |
|---|---|---|
| `cotacaoDolarDia(data)` | `Optional<CotacaoDolar>` | Cotação do dólar no dia. |
| `cotacaoDolarPeriodo(inicial, finalCotacao)` | `List<CotacaoDolar>` | Cotações do dólar no período. |
| `cotacaoMoedaDia(moeda, data)` | `List<CotacaoMoeda>` | **Todos** os boletins da moeda no dia (abertura, intermediários, fechamento). |
| `cotacaoMoedaDiaFechamento(moeda, data)` | `Optional<CotacaoMoeda>` | Apenas o boletim de **fechamento PTAX**. |
| `cotacaoMoedaPeriodo(moeda, inicial, finalCotacao)` | `List<CotacaoMoeda>` | Cotações da moeda no período. |
| `moedas()` | `List<Moeda>` | Moedas disponíveis no PTAX. |

- `CotacaoDolar`: `cotacaoCompra`, `cotacaoVenda`, `dataHoraCotacao` (**não** tem `tipoBoletim`).
- `CotacaoMoeda`: `paridadeCompra/Venda`, `cotacaoCompra/Venda`, `dataHoraCotacao`, `tipoBoletim`.

## Exemplos
```java
// Dólar de um dia (vazio em fim de semana/feriado)
bcb.cambio().cotacaoDolarDia(LocalDate.of(2026, 11, 19))
        .ifPresent(c -> System.out.println(c.dataHoraCotacao() + " venda=" + c.cotacaoVenda()));

// Fechamento PTAX do euro num dia
bcb.cambio().cotacaoMoedaDiaFechamento("EUR", LocalDate.of(2026, 11, 19))
        .ifPresent(c -> System.out.println("EUR fechamento: " + c.cotacaoVenda()));

// Série de cotações do dólar num período
List<CotacaoDolar> periodo = bcb.cambio()
        .cotacaoDolarPeriodo(LocalDate.of(2026, 11, 1), LocalDate.of(2026, 11, 30));

// Moedas disponíveis
bcb.cambio().moedas().forEach(m -> System.out.println(m.simbolo() + " - " + m.nomeFormatado()));
```

> Dias sem cotação (fim de semana, feriado, data futura) devolvem **vazio**, não erro. Detalhes em [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]].