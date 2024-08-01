---
title: Analise de Performance
---


### pg_stat_statments

Para poder usar essa extensão é necessário cria-la no banco que se deseja monitorar, para isso é necessário que extensão esteja configurada no parâmetro do Postgresql: 

no arquivo **postgresql.conf**

```
shared_preload_libraries = 'pg_stat_statements'
``` 
E depois cria a extensão no banco:

```
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Esta consulta demonstra: 
- quanto em % a consulta ocupou em tempo das instruções listas;
- quantidade de execuções desde a ultima vez que as estatisticas foram resetadas;
- tempo médio de execução da instrução;

```
SELECT round((100 * total_exec_time / sum(total_exec_time)                       
           OVER ())::numeric, 2) percent,                        
           round(total_exec_time::numeric, 2) AS total,                  
           calls,                                                   
           round(mean_exec_time::numeric, 2) AS mean,                    
           substring(query, 1, 40)                                  
FROM pg_stat_statements pgstat
    JOIN pg_catalog.pg_database pgdat ON (pgstat.dbid = pgdat.oid)
WHERE query ILIKE '%elegibilidade%' OR query ILIKE '%pagamento%' OR ILIKE '%sgp%'
ORDER BY total_exec_time DESC;
```

Para resetar as estatisticas: 

```
SELECT pg_stat_statements_reset();
```