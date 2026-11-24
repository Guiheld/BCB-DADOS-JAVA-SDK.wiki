# BCB-DADOS-JAVA-SDK

SDK Java para as APIs de **dados econômicos** do Banco Central do Brasil: séries temporais (**SGS**), câmbio (**PTAX**) e expectativas de mercado (**Focus**). Imutável, resiliente e com **dependência de runtime única** (Jackson) — o HTTP é feito pelo `HttpClient` do próprio JDK.

- **Coordenadas:** `solutions.held:bcb-dados-java-sdk:0.1.0`
- **Requisito:** Java 17+
- **Licença:** Apache-2.0
- **API oficial do BCB:** https://dadosabertos.bcb.gov.br/

### Comece por aqui
- [[Instalação e começo rápido|Instalacao-e-comeco-rapido]]
- Módulos: [[SGS]] · [[Câmbio / PTAX|Cambio-PTAX]] · [[Expectativas / Focus|Expectativas-Focus]]
- [[Tratamento de erros|Tratamento-de-erros]] · [[Configuração|Configuracao]] · [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]]

### Em três linhas
```java
BcbClient bcb = BcbClient.criar();
bcb.sgs().ultimos(SerieSgs.SELIC_META, 1).forEach(System.out::println);
bcb.cambio().cotacaoDolarDia(LocalDate.now()).ifPresent(System.out::println);
```

> Projeto independente, **sem afiliação** com o Banco Central do Brasil. "Banco Central do Brasil", "SGS", "PTAX" e "Focus" pertencem aos seus respectivos detentores.