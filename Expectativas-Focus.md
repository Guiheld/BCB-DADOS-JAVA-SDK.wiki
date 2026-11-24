# Expectativas / Focus

Acesso pelo `bcb.focus()`. Cada método devolve uma **`ConsultaFocus` fluente** que você finaliza com `buscar()` (`List`) ou `stream()` (paginação automática via `$skip`/`$top`).

## Construindo a consulta
| Método | Efeito |
|---|---|
| `indicador(String)` | Filtra pelo indicador (ex.: `"IPCA"`, `"Selic"`, `"Câmbio"`). |
| `dataReferencia(String)` | Filtra pela data de referência (ex.: `"2026"`, `"11/2026"`). |
| `desde(LocalDate)` / `ate(LocalDate)` | Filtra pela data da coleta (`Data`). |
| `filtro(String)` | Expressão OData `$filter` livre. |
| `ordenarPor(campo, decrescente)` | Ordenação (ex.: `ordenarPor("Data", true)`). |
| `top(int)` | Limita a quantidade. |
| `selecionar(String...)` | Projeta apenas os campos desejados. |

## Pontos de entrada
```
anuais()        mensais()        trimestrais()
inflacao12Meses()   inflacao24Meses()   selic()
top5Anuais()    top5Mensais()    top5Trimestral()    top5Selic()
top5Inflacao12Meses()   top5Inflacao24Meses()
datasReferencia()
```
Campos comuns dos registros: `indicador`, `data` (`LocalDate`), `dataReferencia` (`String`), `media`, `mediana`, `desvioPadrao`, `minimo`, `maximo` — variando por tipo (ex.: `selic()` tem `reuniao`; `top5Selic()` tem `coeficienteVariacao`).

## Exemplos
```java
// IPCA anual, 5 coletas mais recentes
bcb.focus().anuais()
        .indicador("IPCA").ordenarPor("Data", true).top(5)
        .buscar()
        .forEach(e -> System.out.println(e.dataReferencia() + ": " + e.mediana()));

// Expectativas da Selic a partir de uma data de coleta (stream paginado)
bcb.focus().selic()
        .indicador("Selic").desde(LocalDate.of(2026, 1, 1))
        .stream()
        .forEach(e -> System.out.println(e.data() + " " + e.reuniao() + " = " + e.mediana()));

// Top 5 do IPCA a 12 meses
List<?> top5 = bcb.focus().top5Inflacao12Meses().indicador("IPCA").top(10).buscar();
```