---
title: Validação Elegibilidade
---




<h1> Dados de Referência </h1>

- view criada no SGP com os dados do CSV: 

```
select count(1) from programa.mv_pessoa_matricula_temp
where 
--rede_dt_nascimento not between '1999-04-01' and '2010-03-31' --1101
--rede_co_serie_ano not between 25 and 38 1102 --1102
--rede_st_matricula_prazo_programa = False --1108
--rede_nu_cpf <> "MDS_NU_CPF"; --1201
--rede_dt_nascimento <> "MDS_DT_NASCIMENTO" -- 1207
--rede_nu_nis <> "MDS_NU_NIS" -- 1210
"MDS_QT_MEMBRO_FAMILIA" = 1 and "MDS_MARC_PBF" = 1 --1213
```

|Descrição|Quantidade|
|--|--|
|Número de matrículas|8.291.951|
|1101 Idade| 263.585|
|1108 Prazo | 103.413|
|1102 Série ano| 635.090|
|1201 CPF | 2.430 |
|1202 Não encontrado | 3.089.965 |
|1207 Data de nascimento | 42.857 |
|1210 NIS | 41.093 |
|1213 Familia uni e marc pbf | 18.498 |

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