# Turismo internacional no Brasil, 2020 a 2024

Análise em SQL (MySQL) das chegadas de turistas internacionais, com funções de janela para montar rankings por ano.

## Principais resultados

| Ano | Chegadas |
|---|---:|
| 2020 | 2.146.435 |
| 2021 | 745.871 |
| 2022 | 3.630.031 |
| 2023 | 5.908.341 |
| 2024 | 6.657.377 |

- As chegadas caíram 65% em 2021 e em 2024 já eram o triplo de 2020.
- **Origem:** a Argentina lidera em todos os anos, exceto 2021, quando os Estados Unidos ficaram à frente. Em 2024 foram 1.953.548 argentinos, 29% do total.
- **Destino:** São Paulo é a principal porta de entrada nos cinco anos, com 2.207.015 chegadas em 2024, seguido do Rio de Janeiro, com 1.513.235.

Os dados registram o estado de **entrada** no país, que nem sempre é o destino final da viagem.

## A consulta principal

Os cinco países que mais enviaram turistas em cada ano:

```sql
SELECT ano, pais, total_de_chegadas
FROM (
    SELECT ano, pais, SUM(chegadas) AS total_de_chegadas,
           DENSE_RANK() OVER (PARTITION BY ano ORDER BY SUM(chegadas) DESC) AS ranque
    FROM chegadas_br
    GROUP BY ano, pais
) AS ranques
WHERE ranque <= 5
ORDER BY ano, total_de_chegadas DESC;
```

## Dados e estrutura

[Estimativas de chegadas de turistas internacionais, dados.gov.br](https://dados.gov.br/dados/conjuntos-dados/estimativas-de-chegadas-de-turistas-internacionais-ao-brasil).

- `Dados/`: um CSV por ano
- `Consultas/`: criação da tabela e análises
