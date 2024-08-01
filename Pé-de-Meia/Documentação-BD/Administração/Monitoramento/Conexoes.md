---
title: Conexões
---

Esta consulta permite acompanhar as conexões ao cluster ordenada de forma descrescente pela ultima mudança de estado: 

```
SELECT
    now()-state_change,
    pid,
    state,
    application_name, 
    usename,
    query 
FROM pg_catalog.pg_stat_activity
WHERE datname = 'pdm'      
ORDER BY 1 DESC;
```

[Referência](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)