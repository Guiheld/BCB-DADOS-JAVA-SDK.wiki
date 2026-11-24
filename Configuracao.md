# Configuração

```java
BcbClientConfig config = BcbClientConfig.builder()
        .maxTentativas(5)
        .timeoutResposta(Duration.ofSeconds(45))
        .vazaoPorSegundo(2.0)
        .build();

BcbClient bcb = BcbClient.comConfig(config);
```

## Parâmetros
| Parâmetro | Padrão | Papel |
|---|---|---|
| `urlBaseSgs` | endpoint do SGS | Base das chamadas ao SGS. |
| `urlBasePtax` | endpoint do PTAX | Base das chamadas ao câmbio. |
| `urlBaseExpectativas` | endpoint do Focus | Base das chamadas ao Focus. |
| `timeoutConexao` | 10 s | Timeout de conexão. |
| `timeoutResposta` | 30 s | Timeout de resposta. |
| `maxTentativas` | 3 | Tentativas totais (a 1ª conta). |
| `backoffInicial` | 500 ms | Base do backoff exponencial. |
| `backoffMaximo` | 10 s | Teto do backoff. |
| `multiplicadorBackoff` | 2.0 | Fator do backoff. |
| `vazaoPorSegundo` | 3.0 | Limite client-side de requisições/s. |
| `janelaMaximaSgs` | 10 anos | Tamanho máximo da janela do SGS diário. |
| `tamanhoPaginaFocus` | 1000 | Tamanho de página do Focus. |
| `userAgent` | `BCB-DADOS-JAVA-SDK/0.1.0` | User-Agent enviado. |
| `objectMapper` | Jackson pré-configurado | Permite injetar um `ObjectMapper` próprio. |