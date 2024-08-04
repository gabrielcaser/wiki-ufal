---
title: Validação Elegibilidade
---



<h1> Dados de Referência </h1>

- view criada no SGP com os dados do CSV: 

```
--------------------VALIDACOES ELEGIBILIDADE---------
--número de matriculas 8.291.951
select count(1) from programa.mv_pessoa_matricula_temp; 

-- número de matriculas ativas 7.092.637
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa;

--número de matriculas sem cpf e sem nis 43.870
select count(1) from programa.mv_pessoa_matricula_temp 
where rede_nu_cpf is null and rede_nu_nis is null;

--TCI 1102 número de matriculas na serie ano errada  489.658
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano not between 25 and 38; 

--número de matriculas na serie ano correta 7.656.861
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38; 

--TCI 1209 não encontrado 2.385.377
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and "MDS_NU_CPF" is null and "MDS_NU_NIS" is null;

--TCI 1201 cpf divergente
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_nu_cpf is not null and "MDS_NU_CPF" is not null and rede_nu_cpf <> "MDS_NU_CPF"

--TCI 1210 nis divergente
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_nu_nis is not null and "MDS_NU_NIS" is not null and rede_nu_nis <> "MDS_NU_NIS"

--TCI 1207 data de nascimento divergente
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and (rede_dt_nascimento is null or "MDS_DT_NASCIMENTO" is null or rede_dt_nascimento <> "MDS_DT_NASCIMENTO");

--TCI 1206 data de nascimento divergente
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and (rede_no_pessoa is null or "MDS_NO_PESSOA_MDS" is null or rede_no_pessoa <> "MDS_NO_PESSOA_MDS")

--TCI 1203 familia uni 22.265
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and ("MDS_QT_MEMBRO_FAMILIA" is null or "MDS_QT_MEMBRO_FAMILIA" < 2)

--TCI 1204 marc_pbf
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and ("MDS_MARC_PBF" is null or "MDS_MARC_PBF" = 0)

--TCI 1101 idade
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_dt_nascimento not between '1999-04-01' and '2010-03-31';

--TCI 1101 idade
select count(1) from programa.mv_pessoa_matricula_temp
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_st_matricula_prazo_programa is false;

--validacao total
select count(1) from programa.mv_pessoa_matricula_temp
where 
rede_st_matricula_ativa = true 
and rede_st_matricula_prazo_programa = true
and rede_co_serie_ano between 25 and 38
and (rede_nu_cpf is not null and "MDS_NU_CPF" is not null and rede_nu_cpf = "MDS_NU_CPF")
and (rede_dt_nascimento between '1999-04-01' and '2010-03-31')
and (rede_nu_nis is null or "MDS_NU_NIS" is null or rede_nu_nis = "MDS_NU_NIS")
and (rede_no_pessoa = "MDS_NO_PESSOA_MDS")
and (rede_dt_nascimento  = "MDS_DT_NASCIMENTO")
and ("MDS_MARC_PBF" = 1)
and ("MDS_QT_MEMBRO_FAMILIA">1);
```

|Descrição|Quantidade|
|--|--|
|Número de matrículas|8.291.951|
|Matriculas ativas | 7.092.637|
|Matrículas ativas e na série | 6.602.979|
|1101 TCI Idade| 34.744|
|1108 TCI Prazo | 72.649|
|1102 Série ano| 489.658|
|1201 CPF | 1.914 |
|1202 Não encontrado | 3.089.965 |
|1203 Familia uni | 22.265 |
|1204 marc pbf |1291224 |
|1206 Nome | 0|
|1207 Data de nascimento | 34.018 |
|1209 Não encontrado | 2.385.377 |
|1210 NIS | 32.396 |


<h1> Validação de Quantitativo de TCIs Resultantes do Processo</h1>

<h3> Quantitativo de Critérios </h3>

```
select co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade,count(1)
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
group by co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade;
```

<h2> Idade </h2>

<h3> Matrículas consideradas elegíveis, porém com idade fora da faixa </h3>

```
select 
	count(1) 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = True
and dt_nascimento not between '1999-04-01' and '2010-03-31'
```

<h3> Matrículas que receberam TCI 1101, mas estão com idade correta </h3>

```
select 
	count(1) 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1101 
and dt_nascimento between '1999-04-01' and '2010-03-31'
```

<h2> Série-ano </h2>

<h3> Matrículas consideradas elegíveis, mas com série-ano fora da faixa </h3>

```
select 
	te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,st_elegivel 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = true
and co_serie_ano not between 25 and 38;

```

<h3> Matrículas que receberam TCI 1102, mas estão com serie_ano correta </h3>

```
select te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,co_tipo_criterio_inelegibilidade 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1102
and co_serie_ano between 25 and 38;
```

<h2> Prazo do Programa </h2>

<h3> Matrículas consideradas elegíveis, mas fora do prazo do programa </h3>

```
select 
	te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,st_elegivel 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = true
and st_matricula_prazo_programa = false 
```

<h3> Matrículas que receberam TCI 1108, mas estão dentro do prazo </h3>

```
select te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,co_tipo_criterio_inelegibilidade 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1108 
and st_matricula_prazo_programa = true
```

<h2> CPF </h2>

<h3> Matrículas que receberam TCI 1201, mas com CPF nulo no SGP <h3>

```
select 
te.co_pessoa, tms.co_matricula_sgp,nu_cpf
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1201
and nu_cpf is null;
```

<h2> NIS </h2>

<h3> Matrículas que receberam TCI 1210, mas com CPF nulo no SGP </h3>

```
select 
te.co_pessoa, tms.co_matricula_sgp,nu_nis
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1210
and nu_nis is null;
```

# Limpeza do banco PDM, antes de executar a elegibilidade

```
TRUNCATE sgp.tb_transferencia_matricula CASCADE;
ALTER SEQUENCE sgp.tb_transferencia_matricula_co_transferencia_matricula_seq RESTART WITH 1;

ALTER TABLE sgp.tb_matricula_sgp DROP COLUMN ds_hash_matricula;
ALTER TABLE sgp.tb_matricula_sgp add column ds_hash_matricula bpchar(32);

TRUNCATE elegibilidade.tb_avaliacao_elegibilidade_matricula CASCADE;
ALTER SEQUENCE elegibilidade.tb_avaliacao_elegibilidade_ma_co_avaliacao_elegibilidade_ma_seq RESTART WITH 1;

TRUNCATE elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade CASCADE;
ALTER SEQUENCE elegibilidade.tb_avaliacao_elegibilidade_ma_co_avaliacao_elegibilidade_m_seq1 RESTART WITH 1;

TRUNCATE elegibilidade.tb_execucao_elegibilidade_criterio_inelegibilidade CASCADE;
ALTER SEQUENCE elegibilidade.tb_registro_execucao_elegibil_co_registro_execucao_elegibi_seq1 RESTART WITH 1;

TRUNCATE pagamento.tb_matricula_programa CASCADE;
ALTER SEQUENCE pagamento.tb_matricula_programa_co_matricula_programa_seq RESTART WITH 1;

--Limpa as estatísticas de monitoramento de consultas do Postgresql
SELECT pg_stat_statements_reset();
```

## Monitoramento do tempo das consultas

```
--Caso o banco não esteja instalada é necessário instalar a extensão pg_stat_statements
--CREATE EXTENSION pg_stat_statements

SELECT round((100 * total_exec_time / sum(total_exec_time)
           OVER ())::numeric, 2) percent,
           round(total_exec_time::numeric, 2) AS total,
           calls,
           round(mean_exec_time::numeric, 2) AS mean,
           substring(query, 1, 150)
FROM public.pg_stat_statements pgstat
    JOIN pg_catalog.pg_database pgdat ON (pgstat.dbid = pgdat.oid)
WHERE query ILIKE '%elegibilidade%' OR query ILIKE '%pagamento%' OR query ILIKE '%sgp%'
ORDER BY total_exec_time DESC;
```

## Quantitivo de registros nas tabelas afetadas durante a execução da elegibilidade

```
--Quantitativos apos execução da elegibilidade
SELECT 'sgp.tb_matricula_sgp' AS tabelas, count(*) AS total_registros FROM sgp.tb_matricula_sgp GROUP BY 1
UNION 
SELECT 'sgp.tb_transferencia_matricula', count(*) FROM sgp.tb_transferencia_matricula GROUP BY 1
UNION 
SELECT 'pagamento.tb_matricula_programa', count(*) FROM pagamento.tb_matricula_programa GROUP BY 1
UNION 
SELECT 'pagamento.tb_registro_execucao_pagamento', count(*) FROM pagamento.tb_registro_execucao_pagamento GROUP BY 1
UNION 
SELECT 'elegibilidade.tb_avaliacao_elegibilidade_matricula', count(*) FROM elegibilidade.tb_avaliacao_elegibilidade_matricula GROUP BY 1
UNION 
SELECT 'elegibilidade.tb_execucao_elegibilidade_criterio_inelegibilidade', count(*) FROM elegibilidade.tb_execucao_elegibilidade_criterio_inelegibilidade GROUP BY 1
UNION 
SELECT 'elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade', count(*) FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade GROUP BY 1
```

## Matriculas com mais de uma TCI(Tipo de Criterio de Inelegibilidade)

```
SELECT co_matricula_sgp,count(*) 
FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci
GROUP BY 1
HAVING count(*)>1
```

## Quantitativo de TCI(Tipo de Criterio de Inelegibilidade)

```
SELECT co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade,count(1)
    FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
    JOIN elegibilidade.tb_tipo_criterio_inelegibilidade ttci USING (co_tipo_criterio_inelegibilidade)
GROUP BY co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade;
```

## Quantidade de elegiveis

```
SELECT count(*)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula
WHERE st_elegivel;

--OU

SELECT count(*)
FROM pagamento.tb_matricula_programa
WHERE co_tipo_status_matricula_programa_atual IN (101,901,902);

```