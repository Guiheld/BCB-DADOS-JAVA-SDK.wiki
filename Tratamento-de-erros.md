# Tratamento de erros

Todas as exceções derivam de `BcbException` (não checada).

| Exceção | Quando ocorre |
|---|---|
| `BcbClientException` | Erro de cliente (HTTP 4xx), como código de série inexistente. |
| `BcbRateLimitException` | Excesso de requisições (HTTP 429); expõe `tempoEsperaSugerido()` (do `Retry-After`). |
| `BcbLimiteJanelaException` | Série diária consultada com janela > 10 anos (HTTP 406). |
| `BcbServerException` | Erro de servidor (HTTP 5xx), após esgotar as tentativas. |
| `BcbSerializationException` | Falha ao desserializar a resposta. |
| `BcbException` | Falha de comunicação/rede ou erro genérico. |

`BcbApiException` (base dos erros HTTP) expõe `codigoStatus()`, `corpoResposta()` e `erro()` (`Optional<ErroBcb>`) para inspeção.

```java
try {
    bcb.sgs().ultimos(SerieSgs.IPCA, 12);
} catch (BcbRateLimitException e) {
    e.tempoEsperaSugerido().ifPresent(d -> System.out.println("Aguardar " + d));
} catch (BcbException e) {
    System.err.println("Falha: " + e.getMessage());
}
```

> Usando o janelamento automático do [[SGS]], você normalmente **não** vê `BcbLimiteJanelaException` — ela só aparece se forçar uma consulta crua acima de 10 anos.