# Comportamentos conhecidos da API

Particularidades reais das APIs do BCB que a SDK já trata para você:

- **SGS — valores são texto:** o campo `valor` vem como texto com ponto decimal e pode ser **negativo** (séries de variação). A SDK converte para `BigDecimal`.
- **SGS — meta Selic (432) é diária:** série diária preenchida (um registro por dia, inclusive fins de semana), com datas **futuras** até a próxima reunião do Copom; sujeita ao limite de 10 anos.
- **SGS — limite de 10 anos:** só nas séries **diárias** (HTTP 406 acima disso). A SDK fatia automaticamente; mensais são isentas.
- **PTAX — formato de data:** a API usa `MM-dd-yyyy`; a SDK recebe `LocalDate` e converte internamente (passar o formato errado faz a API devolver vazio em silêncio).
- **PTAX — dia sem cotação:** fins de semana, feriados e datas futuras devolvem resultado **vazio**, não erro.
- **PTAX — `dataHoraCotacao`:** texto `yyyy-MM-dd HH:mm:ss.SSSSSS` no horário de Brasília (sem fuso); convertido para `LocalDateTime`.
- **Focus — nomes e campos irregulares:** nomes de EntitySet e capitalização de campos variam entre endpoints; a SDK mapeia cada formato (inclusive o Top 5 Selic, com campos em caixa baixa e `coeficienteVariacao`).
- **Erros heterogêneos:** o SGS responde erro em `text/plain` (404) ou JSON (406); os serviços Olinda embrulham o JSON de erro em `/* ... */`. A SDK normaliza tudo em `ErroBcb`.