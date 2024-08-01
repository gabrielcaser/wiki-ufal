---
title: Autovaccum
---
Esta consulta permite analisar fatores como utilização de seq_scan e index_scan, quando temos tabelas grandes realizando seq_scan isso pode ser um sinal de que é necessário a criação de indices.

Outro ponto importante que pode ser avaliado é a questão de inchaço das tabelas olhando para os campos de M% e S% e as ultimas execuções do **vacuum** e do **analyze**.

O autovacuum e o autoanalyze deverão ser disparados de acordo com o percentual definidos nos respectivos parametros: autovacuum_vacuum_scale_factor e autovacuum_analyze_scale_factor


```
SELECT
    t.schemaname Esquema, 
    t.relname Tabela, 
    seq_scan,
    idx_scan,
    CASE WHEN idx_scan + seq_scan = 0 THEN NULL ELSE idx_scan*100 / (idx_scan + seq_scan) END "Idx%",
    t.n_live_tup,
    to_char(t.n_tup_ins + t.n_tup_upd + t.n_tup_del, '999G999G999G999') "Ins+Upd+Del", 
    to_char(t.n_live_tup, '999G999G999G999') Live, 
    pg_size_pretty(pg_relation_size(t.relid)) Size,
    'ANALYZE ==>>>>>' AS ANALYZE,
    to_char(t.n_mod_since_analyze, '999G999G999G999') "Mod.PUAnal", --Modificações Pos Ultimo Analyze
    --CASE t.n_live_tup WHEN 0 THEN '0 bytes' ELSE pg_size_pretty(( pg_relation_size(t.relid)::NUMERIC * t.n_mod_since_analyze::NUMERIC)/(t.n_live_tup+t.n_mod_since_analyze)::NUMERIC) END Mod Size,
    CASE t.n_live_tup WHEN 0 THEN 0 ELSE trunc(t.n_mod_since_analyze*100::NUMERIC/(t.n_live_tup)::NUMERIC,1) END "M%", 
    trunc(coalesce(ca.scale,sa.setting)::NUMERIC * 100,5) "S%",    
    CASE WHEN t.last_autoanalyze IS NULL THEN 'never AUTO' ELSE to_char(t.last_autoanalyze, 'YY-MM-DD HH24:MI:SS') END last_a, 
    CASE WHEN t.last_analyze IS NULL THEN 'never MANUAL' ELSE to_char(t.last_analyze, 'YY-MM-DD HH24:MI:SS') END last_m,
    to_char(now() - greatest(t.last_autoanalyze, t.last_analyze), 'DD HH24:MI:SS') 
        || CASE WHEN coalesce(t.last_autoanalyze, '-infinity') > coalesce(t.last_analyze, '-infinity') THEN ' A' ELSE ' M' END "Last Analyze",
    t.autoanalyze_count "Qt. Analyze.",    
    CASE t.autoanalyze_count when 0 THEN NULL ELSE to_char((now() - d.stats_reset) / t.autoanalyze_count,'DD HH24:MI:SS') END "Avg time",
    
    'AUTOVACUUM ==>>>>>' AS VACUUM,
    to_char(t.n_ins_since_vacuum, '999G999G999G999') Ins_PUVac, --Insert pos ultimo vacuum   
    --CASE t.n_live_tup WHEN 0 THEN '0 bytes' ELSE pg_size_pretty(( pg_relation_size(t.relid)::NUMERIC * t.n_mod_since_analyze::NUMERIC)/(t.n_live_tup+t.n_mod_since_analyze)::NUMERIC) END Mod Size,
    CASE t.n_live_tup WHEN 0 THEN 0 ELSE trunc(t.n_ins_since_vacuum*100::NUMERIC/(t.n_live_tup)::NUMERIC,1) END "I%", 
    trunc(coalesce(cv.scale,sv.setting)::NUMERIC * 100,5) "S%", 
    to_char(now() - greatest(t.last_autovacuum, t.last_vacuum), 'DD HH24:MI:SS') 
        || CASE WHEN coalesce(t.last_autovacuum, '-infinity') > coalesce(t.last_vacuum, '-infinity') THEN ' A' ELSE ' M' END "Last Vacuum",
    CASE t.autoanalyze_count when 0 THEN NULL ELSE to_char((now() - d.stats_reset) / t.autoanalyze_count,'DD HH24:MI:SS') END "Avg time"   
FROM 
    pg_stat_user_tables t
    LEFT JOIN (SELECT trim('autovacuum_analyze_scale_factor=' FROM reloptions) scale, oid
        FROM (SELECT unnest(reloptions) reloptions, oid FROM pg_class WHERE reloptions IS NOT NULL) i
        WHERE reloptions LIKE 'autovacuum_analyze_scale_factor=%') ca ON t.relid = ca.oid
    LEFT JOIN (SELECT trim('autovacuum_vacuum_scale_factor=' FROM reloptions) scale, oid
        FROM (SELECT unnest(reloptions) reloptions, oid FROM pg_class WHERE reloptions IS NOT NULL) i
        WHERE reloptions LIKE 'autovacuum_vacuum_scale_factor=%') cv ON t.relid = cv.oid
    JOIN pg_stat_database d ON d.datname = current_database()
    JOIN pg_settings sa ON sa.name = 'autovacuum_analyze_scale_factor'
    JOIN pg_settings sv ON sv.name = 'autovacuum_vacuum_scale_factor'
    
WHERE 
t.schemaname in ('elegibilidade','pagamento')
ORDER BY 5 DESC;
```

[Referência](https://speakerdeck.com/fabiotr/ajuste-fino-no-autovacuum)