# Instalação e começo rápido

## Requisitos
- Java **17** ou superior.

## Instalação

**Maven**
```xml
<dependency>
    <groupId>solutions.held</groupId>
    <artifactId>bcb-dados-java-sdk</artifactId>
    <version>0.1.0</version>
</dependency>
```

**Gradle (Kotlin DSL)**
```kotlin
implementation("solutions.held:bcb-dados-java-sdk:0.1.0")
```

## Criando o cliente
`BcbClient` é imutável e seguro para uso concorrente — crie **um** e reutilize.

```java
BcbClient bcb = BcbClient.criar();                 // configuração padrão
BcbClient bcb = BcbClient.comConfig(config);       // configuração customizada (ver Configuração)
```

## Começo rápido
```java
import java.time.LocalDate;
import solutions.held.bcb.BcbClient;
import solutions.held.bcb.model.enums.SerieSgs;

BcbClient bcb = BcbClient.criar();

// SGS: últimos valores da meta Selic
bcb.sgs().ultimos(SerieSgs.SELIC_META, 1)
        .forEach(v -> System.out.println(v.data() + " = " + v.valor()));

// Câmbio: cotação do dólar em um dia
bcb.cambio().cotacaoDolarDia(LocalDate.of(2026, 11, 19))
        .ifPresent(c -> System.out.println("Dólar venda: " + c.cotacaoVenda()));

// Focus: expectativas anuais de IPCA, mais recentes primeiro
bcb.focus().anuais().indicador("IPCA").ordenarPor("Data", true).top(5).buscar()
        .forEach(e -> System.out.println(e.dataReferencia() + ": " + e.mediana()));
```