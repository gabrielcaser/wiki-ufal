---
title: Preparação de Dados para Elegibilidade
---





# 1. Banco SGP

## 1.1 Criar tabelas temporárias no SGP

- public.tb_estudante_temp

```
CREATE TABLE tb_estudante_202409 as 
SELECT 
	te.co_pessoa,
	no_pessoa,
	nu_cpf,
	nu_nis,
	dt_nascimento,
	null as st_cpf_validado,
	null as dt_validacao_cpf,
	co_genero,
	co_etnia,
	tp.created_at,
	tp.updated_at,
	tp.deleted_at,
    0 as st_impedimento
from pessoa.tb_estudante te
join pessoa.tb_pessoa tp on te.co_pessoa = tp.co_pessoa 
left join pessoa.tb_complemento_cadastro tcc on tcc.co_pessoa = tp.co_pessoa;

```
- public.tb_matricula_sgp

```
create table tb_matricula_202409 as
select 
	co_matricula as co_matricula_sgp,
	co_pessoa,
	co_serie_ano,
	co_instituicao as co_unidade_ensino,
	st_matricula_ativa,
	st_matricula_prazo_programa,
	co_tipo_justificativa_desmatricula,
	dt_inicio as dt_inicio_matricula,
	dt_fim as dt_fim_matricula,
	null as ds_hash_matricula,
    dt_inicio_periodo_letivo,
    dt_emissao_certificado,
    co_forma_oraganizacao_turma,
    nu_turma_organizacao_quantidade_total,
    nu_estudante_eja_ano_periodo,
    estudante_integral as tp_estudante_integral,
    co_matricula_rede,
    co_local_prisional_socioeducativo,
    null as dt_processamento,
co_matricula_rede,
	created_at,
	updated_at,
	deleted_at
from academico.tb_matricula tm;

```
- public.tb_frequencia_mensal_matricula_temp

```
create table tb_frequencia_mensal_matricula_202409 as
select 
    co_frequencia_mensal_matricula,
    co_matricula as co_matricula_sgp,
    nu_ano_mes_referencia,
    qt_horas_letivas_ofertadas_periodo,
    qt_horas_letivas_presentes_periodo,
    co_tipo_justificativa_suspensao_aula,
    co_tipo_justificativa_edicao_frequencia,
    null as pc_frequencia_mensal,
    null as qt_hora_letiva_ofertada_periodo_transferencia,
    null as qt_hora_letiva_presente_periodo_transferencia,
    false as st_frequencia_transferencia,
    null as dt_processamento,
    created_at,
    updated_at,
    deleted_at
from academico.tb_frequencia_mensal_matricula tfmm; 
```

-public.tb_unidade_ensino_temp

```
create table tb_unidade_ensino_temp2024XX as
select 
	ti.co_instituicao as co_unidade_ensino, 
	ti.no_instituicao as no_unidade_ensino, 
	tue.nu_inep, 
	ti.co_municipio, 
	ti.co_uf, 
	tue.co_rede, 
	ti.created_at, 
	ti.updated_at, 
	ti.deleted_at
from institucional.tb_instituicao ti 
join institucional.tb_unidade_ensino tue using(co_instituicao)
```

## 1.2. Fazer dump das tabelas de interesse no banco do SGP

```
pg_dump -h host -U user -d postgres -t public.tb_estudante_2024XX -t public.tb_matricula_2024XX -t public.tb_frequencia_mensal_matricula_2024XX -F c -b -v -f sgp2024XX.backup
```

# 2. Banco PDM

2.0 Limpeza das frequências virtuais

```
delete from sgp.tb_frequencia_mensal_matricula where co_tipo_status_consolidacao_frequencia = 2;
delete from sgp.tb_frequencia_mensal_matricula where co_tipo_status_consolidacao_frequencia = 4;
```

# 2.1 Restore das tabelas temporárias

- estabelecer túnel de conexão
- realizar o restore das tabelas

```
pg_restore -h host -U user -d pdm -v sgp2024XX.backup
```

- criar index para frequencias

```
create index tb_frequencia_mensal_temp_co_frequencia_idx on tb_frequencia_mensal_matricula_2024XX(co_frequencia_mensal_matricula);
```

# 2.2 Verificação de unicidade de chaves
- CPF
```
SELECT 
	t.co_pessoa AS co_pdm,
	t.no_pessoa,
	t.nu_cpf AS cpf_pdm, 
	tm.co_pessoa AS co_sgp,
	tm.no_pessoa,
	tm.nu_cpf AS cpf_sgp
FROM sgp.tb_estudante t, tb_estudante_2024XX tm
WHERE t.co_pessoa <> tm.co_pessoa AND  
      t.nu_cpf = tm.nu_cpf;
```
- NIS
```
SELECT 
	t.co_pessoa AS co_pdm,
	t.no_pessoa,
	t.nu_nis AS nis_pdm,
	tm.co_pessoa AS co_sgp,
	tm.no_pessoa,
	tm.nu_nis AS nis_sgp  
FROM sgp.tb_estudante t, tb_estudante_2024XX tm
WHERE t.co_pessoa <> tm.co_pessoa AND  
      t.nu_nis = tm.nu_nis;
```
- Adicionar códigos de pessoas problemáticas no NOT IN do UPSERT de estudante

## 2.3 Atualização dos dados 

- tb_estudante

```
INSERT INTO sgp.tb_estudante 
(co_pessoa,no_pessoa,nu_cpf, nu_nis,dt_nascimento,st_cpf_validado,dt_validacao_cpf,created_at, updated_at,deleted_at,st_impedimento,co_genero,co_etnia)
SELECT
    et.co_pessoa,
    et.no_pessoa,
    et.nu_cpf,
    et.nu_nis,
    et.dt_nascimento,
    null,--et.st_cpf_validado,
    null,--et.dt_validacao_cpf,
    et.created_at,
    et.updated_at,
    et.deleted_at,
    et.st_impedimento,
    et.co_genero,
    et.co_etnia
FROM tb_estudante_2024XX et left join sgp.tb_estudante t USING (co_pessoa)
WHERE et.co_pessoa not IN (10849593,10876313,10849587,10869081,9781267,9849889,10033945,2797055,3585585,10864674,10864712,1223132,1968363) 
AND 
    ( t.no_pessoa  is distinct from et.no_pessoa OR 
      t.nu_cpf is distinct from et.nu_cpf OR 
      t.nu_nis is distinct from et.nu_nis OR 
      t.dt_nascimento is distinct from et.dt_nascimento OR 
      t.co_genero is distinct from et.co_genero or
      t.co_etnia is distinct from et.co_etnia OR
      t.deleted_at is distinct from et.deleted_at )  
ON CONFLICT (co_pessoa) DO UPDATE
    SET no_pessoa = excluded.no_pessoa,
        nu_cpf = excluded.nu_cpf,
        nu_nis = excluded.nu_nis,
        dt_nascimento = excluded.dt_nascimento,
        co_genero = excluded.co_genero,
        co_etnia = excluded.co_etnia,
        created_at = excluded.created_at,
        updated_at = excluded.updated_at,
        deleted_at = excluded.deleted_at;
```
- Inserir estudantes problemáticos

```
INSERT INTO sgp.tb_estudante 
(co_pessoa,no_pessoa,nu_cpf, nu_nis,dt_nascimento,st_cpf_validado,dt_validacao_cpf,created_at, updated_at,deleted_at,st_impedimento)
SELECT
    et.co_pessoa,
    et.no_pessoa,
    et.nu_cpf,
    et.nu_nis,
    et.dt_nascimento,
    null,--et.st_cpf_validado,
    null,--et.dt_validacao_cpf,
    et.created_at,
    et.updated_at,
    et.deleted_at,
    et.st_impedimento
FROM tb_estudante_2024XX et left join sgp.tb_estudante t USING (co_pessoa)
WHERE et.co_pessoa IN (10599515,3534058,10555300,213938,10555298,215495,279842,5012384,10555299,262796) AND 
    ( t.no_pessoa  is distinct from et.no_pessoa OR 
      t.nu_cpf is distinct from et.nu_cpf OR 
      t.nu_nis is distinct from et.nu_nis OR 
      t.dt_nascimento is distinct from et.dt_nascimento OR 
      t.deleted_at is distinct from et.deleted_at )  
ON CONFLICT (co_pessoa) DO UPDATE
    SET no_pessoa = excluded.no_pessoa,
        nu_cpf = excluded.nu_cpf,
        nu_nis = excluded.nu_nis,
        dt_nascimento = excluded.dt_nascimento,
        created_at = excluded.created_at,
        updated_at = excluded.updated_at,
        deleted_at = excluded.deleted_at; 
```
- Unidade de Ensino

```
INSERT INTO sgp.tb_unidade_ensino(
	co_unidade_ensino, 
	no_unidade_ensino, 
	nu_inep, 
	co_municipio, 
	co_uf, 
	co_rede, 
	created_at, 
	updated_at, 
	deleted_at)
select 
	uet.co_unidade_ensino, 
	uet.no_unidade_ensino, 
	uet.nu_inep, 
	uet.co_municipio, 
	uet.co_uf, 
	uet.co_rede, 
	uet.created_at, 
	uet.updated_at, 
	uet.deleted_at
from tb_unidade_ensino_2024XX uet left join sgp.tb_unidade_ensino ue using (co_unidade_ensino)
where 
	uet.no_unidade_ensino not like '%teste%' and (
	ue.no_unidade_ensino is distinct from uet.no_unidade_ensino OR
	ue.nu_inep is distinct from uet.nu_inep OR
	ue.co_municipio is distinct from uet.co_municipio OR
	ue.co_uf is distinct from uet.co_uf OR
	ue.co_rede is distinct from uet.co_rede OR
	ue.deleted_at is distinct from uet.deleted_at)
ON CONFLICT (co_unidade_ensino) DO update
set 
	co_unidade_ensino = excluded.co_unidade_ensino,
	no_unidade_ensino = excluded.no_unidade_ensino,
	nu_inep = excluded.nu_inep,
	co_municipio = excluded.co_municipio,
	co_uf = excluded.co_uf,
	co_rede = excluded.co_rede,
	created_at = excluded.created_at,
	updated_at = excluded.updated_at,
	deleted_at = excluded.deleted_at;
```

- Matrículas

```
INSERT INTO sgp.tb_matricula_sgp 
    (co_matricula_sgp,
    co_pessoa,
    co_serie_ano,
    co_unidade_ensino,
    st_matricula_ativa,
    st_matricula_prazo_programa,
    co_tipo_justificativa_desmatricula,
    dt_inicio_matricula,
    dt_fim_matricula,
    ds_hash_matricula,    
    dt_emissao_certificado,
    dt_inicio_periodo_letivo,
    co_forma_oraganizacao_turma,
    nu_turma_organizacao_quantidade_total,
    nu_estudante_eja_ano_periodo,
    tp_estudante_integral,
    co_local_prisional_socioeducativo,
    dt_processamento,
    co_matricula_rede,
    created_at,
    updated_at,
    deleted_at)
SELECT
    mt.co_matricula_sgp,
    mt.co_pessoa,
    mt.co_serie_ano,
    mt.co_unidade_ensino,
    mt.st_matricula_ativa,
    mt.st_matricula_prazo_programa,
    mt.co_tipo_justificativa_desmatricula,
    mt.dt_inicio_matricula,
    mt.dt_fim_matricula,
    m.ds_hash_matricula,
    mt.dt_emissao_certificado,
    mt.dt_inicio_periodo_letivo,
    mt.co_forma_oraganizacao_turma,
    mt.nu_turma_organizacao_quantidade_total,
    mt.nu_estudante_eja_ano_periodo,
    mt.tp_estudante_integral,
    mt.co_local_prisional_socioeducativo,
    NOW(),
    mt.co_matricula_rede,
    mt.created_at,
    mt.updated_at,
    mt.deleted_at
FROM tb_matricula_2024XX mt
     left JOIN sgp.tb_matricula_sgp m USING (co_matricula_sgp)
WHERE 
      mt.co_unidade_ensino <> 223335 AND
	  (m.co_pessoa is distinct from mt.co_pessoa OR 
      m.co_serie_ano is distinct from mt.co_serie_ano OR 
      m.co_unidade_ensino is distinct from mt.co_unidade_ensino OR 
      m.st_matricula_ativa is distinct from mt.st_matricula_ativa OR 
      m.st_matricula_prazo_programa is distinct from mt.st_matricula_prazo_programa OR 
      m.co_tipo_justificativa_desmatricula is distinct from mt.co_tipo_justificativa_desmatricula OR 
      m.dt_inicio_matricula is distinct from mt.dt_inicio_matricula OR 
      m.dt_fim_matricula is distinct from mt.dt_fim_matricula or
      m.dt_emissao_certificado is distinct from mt.dt_emissao_certificado or
      m.dt_inicio_periodo_letivo is distinct from mt.dt_inicio_periodo_letivo or
      m.co_forma_oraganizacao_turma is distinct from mt.co_forma_oraganizacao_turma or
      m.nu_turma_organizacao_quantidade_total is distinct from mt.nu_turma_organizacao_quantidade_total or
      m.nu_estudante_eja_ano_periodo is distinct from mt.nu_estudante_eja_ano_periodo or
      m.tp_estudante_integral is distinct from mt.tp_estudante_integral or
      m.co_local_prisional_socioeducativo is distinct from mt.co_local_prisional_socioeducativo OR
      m.co_matricula_rede is distinct from mt.co_matricula_rede OR
      m.deleted_at is distinct from mt.deleted_at)
ON CONFLICT (co_matricula_sgp) DO UPDATE
   SET co_pessoa = excluded.co_pessoa,
       co_serie_ano = excluded.co_serie_ano,
       co_unidade_ensino = excluded.co_unidade_ensino,
       st_matricula_ativa = excluded.st_matricula_ativa,
       st_matricula_prazo_programa = excluded.st_matricula_prazo_programa,
       co_tipo_justificativa_desmatricula = excluded.co_tipo_justificativa_desmatricula,
       dt_inicio_matricula = excluded.dt_inicio_matricula,
       dt_fim_matricula = excluded.dt_fim_matricula,
       ds_hash_matricula = excluded.ds_hash_matricula,
       dt_emissao_certificado = excluded.dt_emissao_certificado,
       dt_inicio_periodo_letivo = excluded.dt_inicio_periodo_letivo,
       co_forma_oraganizacao_turma = excluded.co_forma_oraganizacao_turma,
       nu_turma_organizacao_quantidade_total = excluded.nu_turma_organizacao_quantidade_total,
       nu_estudante_eja_ano_periodo = excluded.nu_estudante_eja_ano_periodo,
       tp_estudante_integral = excluded.tp_estudante_integral,
       co_local_prisional_socioeducativo = excluded.co_local_prisional_socioeducativo,
       dt_processamento = NOW(),
       co_matricula_rede = excluded.co_matricula_rede,
       created_at = excluded.created_at,
       updated_at = excluded.updated_at,
       deleted_at = excluded.deleted_at;   
```

- Frequência
 - criar index para a chave

```
CREATE INDEX tb_freq_men_mat_co_freq_idx ON tb_frequencia_mensal_matricula_2024XX USING btree (co_frequencia_mensal_matricula);
```

```
INSERT INTO sgp.tb_frequencia_mensal_matricula 
        (co_frequencia_mensal_matricula,
        co_matricula_sgp,
        nu_ano_mes_referencia,
        qt_horas_letivas_ofertadas_periodo,
        qt_horas_letivas_presentes_periodo,
        co_tipo_justificativa_suspensao_aula,       
        co_tipo_justificativa_edicao_frequencia,
        qt_hora_letiva_ofertada_periodo_transferencia,
        qt_hora_letiva_presente_periodo_transferencia,
        st_frequencia_transferencia,
        dt_processamento,
        created_at,
        updated_at,
        deleted_at)
SELECT
    fm.co_frequencia_mensal_matricula,
    fm.co_matricula_sgp,
    fm.nu_ano_mes_referencia,
    fm.qt_horas_letivas_ofertadas_periodo,
    fm.qt_horas_letivas_presentes_periodo,
    fm.co_tipo_justificativa_suspensao_aula,
    fm.co_tipo_justificativa_edicao_frequencia,
    null, --fm.qt_hora_letiva_ofertada_periodo_transferencia,
    null, --fm.qt_hora_letiva_presente_periodo_transferencia,
    false, --fm.st_frequencia_transferencia,
    NOW(),--fm.dt_processamento    
    fm.created_at,
    fm.updated_at,
    fm.deleted_at
from tb_frequencia_mensal_matricula_2024XX fm 
left join sgp.tb_frequencia_mensal_matricula f using (co_frequencia_mensal_matricula)
WHERE (f.co_matricula_sgp is distinct from fm.co_matricula_sgp OR 
      f.nu_ano_mes_referencia is distinct from fm.nu_ano_mes_referencia OR
      f.qt_horas_letivas_ofertadas_periodo is distinct from fm.qt_horas_letivas_ofertadas_periodo OR  
      f.qt_horas_letivas_presentes_periodo is distinct from fm.qt_horas_letivas_presentes_periodo OR 
      f.co_tipo_justificativa_suspensao_aula is distinct from fm.co_tipo_justificativa_suspensao_aula OR 
      f.co_tipo_justificativa_edicao_frequencia is distinct from fm.co_tipo_justificativa_edicao_frequencia OR      
--     f.created_at <> et.created_at OR 
--     f.updated_at <> et.updated_at OR 
      f.deleted_at is distinct from fm.deleted_at)
ON CONFLICT (co_frequencia_mensal_matricula) DO UPDATE
   SET co_matricula_sgp = excluded.co_matricula_sgp,
       nu_ano_mes_referencia = excluded.nu_ano_mes_referencia,
       qt_horas_letivas_ofertadas_periodo = excluded.qt_horas_letivas_ofertadas_periodo,
       qt_horas_letivas_presentes_periodo = excluded.qt_horas_letivas_presentes_periodo,
       co_tipo_justificativa_suspensao_aula = excluded.co_tipo_justificativa_suspensao_aula,
       co_tipo_justificativa_edicao_frequencia = excluded.co_tipo_justificativa_edicao_frequencia,
       pc_frequencia_mensal = null,
       qt_hora_letiva_ofertada_periodo_transferencia = null,
       qt_hora_letiva_presente_periodo_transferencia = null,
       st_frequencia_transferencia = false,
       dt_processamento = null,
       created_at = excluded.created_at,
       updated_at = excluded.updated_at,
       deleted_at = excluded.deleted_at; 
```

# 2.4 Gerar CSV para Athena
- EMR

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	tms.created_at as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	case 
		when no_pessoa ~ '[,;\n"]' then regexp_replace(replace(replace(replace(no_pessoa,',',''),';',''),'"',''),'\n|\r',' ','g')
		else no_pessoa
	end as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	ds_hash_matricula as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano not in (45, 48, 62, 63, 67,71,74);
```
- EMR

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	tms.created_at as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	case 
		when no_pessoa ~ '[,;\n"]' then regexp_replace(replace(replace(replace(no_pessoa,',',''),';',''),'"',''),'\n|\r',' ','g')
		else no_pessoa
	end as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	ds_hash_matricula as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano in (45, 48, 62, 63, 67,71,74);
```

- Subir CSV para o Athena
- Realizar o join entre SGP e MDS

```
select * from sgp202407
left join referencia_anual_2024 on rede_nu_cpf = "MDS_NU_CPF" or rede_nu_nis = "MDS_NU_NIS";

```
- Fazer download do csv