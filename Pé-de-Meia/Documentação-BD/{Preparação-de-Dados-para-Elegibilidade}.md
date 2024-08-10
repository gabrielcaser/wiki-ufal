---
title: Preparação de Dados para Elegibilidade
---






# 1. Banco SGP

## 1.1 Criar tabelas temporárias no SGP

- public.tb_estudante_temp

```
CREATE TABLE tb_estudante_temp as 
SELECT 
	te.co_pessoa,
	no_pessoa,
	nu_cpf,
	nu_nis,
        dt_nascimento,
	null as st_cpf_validado,
	null as dt_validacao_cpf,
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
create table tb_matricula_temp as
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
        fl_estudante_integral as tp_estudante_integral,
	created_at,
	updated_at,
	deleted_at
from academico.tb_matricula tm;

```
- public.tb_frequencia_mensal_matricula_temp

```
create table public.tb_frequencia_mensal_matricula_temp as 
select 
	co_frequencia_mensal_matricula,
	co_matricula as co_matricula_sgp,
	nu_ano_mes_referencia,
	qt_horas_letivas_ofertadas_periodo,
	qt_horas_letivas_presentes_periodo,
	co_tipo_justificativa_suspensao_aula,
        co_tipo_justificativa_edicao_frequencia
	null as pc_frequencia_mensal,
        created_at,
	updated_at,
	deleted_at
from academico.tb_frequencia_mensal_matricula tfmm; 

```

## 1.2. Fazer dump das tabelas de interesse no banco do SGP

```
pg_dump -h host -U user -d postgres -t public.tb_estudante_temp -t public.tb_matricula_temp -t public.tb_frequencia_mensal_matricula_temp -F c -b -v -f sgp202408.backup
```

# 2. Banco PDM

# 2.1 Restore das tabelas temporárias

- estabelecer túnel de conexão
- realizar o restore das tabelas

```
pg_restore -h host -U user -d pdm -v sgp202408.backup
```

# 2.2 Verificação de unicidade de chaves
- CPF
```
SELECT t.co_pessoa AS co_pdm,
       tm.co_pessoa AS co_sgp,
       t.no_pessoa,
       tm.no_pessoa,
       t.nu_cpf AS cpf_pdm, 
       tm.nu_cpf AS cpf_sgp
FROM sgp.tb_estudante t, 
    tb_estudante_temp tm --USING (co_pessoa)
WHERE t.co_pessoa <> tm.co_pessoa AND  
      t.nu_cpf = tm.nu_cpf 
```
- NIS
```
SELECT t.co_pessoa AS co_pdm,
       tm.co_pessoa AS co_sgp,
       t.no_pessoa,
       tm.no_pessoa,
       t.nu_nis AS nis_pdm,
       tm.nu_nis AS nis_sgp  
FROM sgp.tb_estudante t, 
    tb_estudante_temp tm --USING (co_pessoa)
WHERE t.co_pessoa <> tm.co_pessoa AND  
      t.nu_nis = tm.nu_nis 
```
- Adicionar códigos de pessoas problemáticas no NOT IN do UPSERT de estudante

## 2.3 Atualização dos dados 

- tb_estudante

```
NSERT INTO sgp.tb_estudante(co_pessoa,no_pessoa,nu_cpf, nu_nis,dt_nascimento,st_cpf_validado,dt_validacao_cpf,created_at, updated_at,deleted_at,st_impedimento)
SELECT
    et.co_pessoa,
    et.no_pessoa,
    et.nu_cpf,
    et.nu_nis,
    et.dt_nascimento,
    et.st_cpf_validado,
    et.dt_validacao_cpf,
    et.created_at,
    et.updated_at,
    et.deleted_at,
    et.st_impedimento
FROM sgp.tb_estudante t JOIN estudante_tmp et USING (co_pessoa)
    
WHERE et.co_pessoa 
                  --NOT IN (X,Y,Z) AND 
    ( t.no_pessoa  <> et.no_pessoa OR 
      t.nu_cpf <> et.nu_cpf OR 
      t.nu_nis <> et.nu_nis OR 
      t.dt_nascimento <> et.dt_nascimento OR 
      t.st_cpf_validado <> et.st_cpf_validado OR 
      t.dt_validacao_cpf <> et.dt_validacao_cpf OR 
      t.st_impedimento <> et.st_impedimento OR 
--      t.created_at <> et.created_at OR 
      t.updated_at <> et.updated_at OR 
      t.deleted_at <> et.deleted_at )
ON CONFLICT (co_pessoa) DO UPDATE
    SET no_pessoa = excluded.no_pessoa,
        nu_cpf = excluded.nu_cpf,
        nu_nis = excluded.nu_nis,
        dt_nascimento = excluded.dt_nascimento,
        created_at = excluded.created_at,
        updated_at = excluded.updated_at,
        deleted_at = excluded.deleted_at,
        st_impedimento = excluded.st_impedimento; 
```
- Inserir estudantes problemáticos
- Matricula

```
INSERT INTO sgp.tb_estudante 
                            (co_pessoa,
                            no_pessoa,
                            nu_cpf,
                            nu_nis,
                            dt_nascimento,
                            st_cpf_validado,
                            dt_validacao_cpf,
                            created_at,
                            updated_at,
                            deleted_at,
                            st_impedimento)
SELECT
    et.co_pessoa,et.no_pessoa,et.nu_cpf,et.nu_nis,et.dt_nascimento,et.st_cpf_validado, et.dt_validacao_cpf,et.created_at,et.updated_at,et.deleted_at, et.st_impedimento
FROM sgp.tb_estudante t
     JOIN estudante_tmp et USING (co_pessoa)
WHERE 
et.co_pessoa IN (X) AND 
    ( t.no_pessoa  <> et.no_pessoa  OR 
      t.no_pessoa <> et.no_pessoa OR 
      t.nu_cpf <> et.nu_cpf OR 
      t.nu_nis <> et.nu_nis OR 
      t.dt_nascimento <> et.dt_nascimento OR 
      t.st_cpf_validado <> et.st_cpf_validado OR 
      t.dt_validacao_cpf <> et.dt_validacao_cpf OR 
      t.st_impedimento <> et.st_impedimento OR 
--      t.created_at <> et.created_at OR 
     t.updated_at <> et.updated_at OR 
      t.deleted_at <> et.deleted_at )
ON CONFLICT (co_pessoa) DO UPDATE
    SET no_pessoa = excluded.no_pessoa,
        nu_cpf = excluded.nu_cpf,
        nu_nis = excluded.nu_nis,
        dt_nascimento = excluded.dt_nascimento,
        created_at = excluded.created_at,
        updated_at = excluded.updated_at,
        deleted_at = excluded.deleted_at,
        st_impedimento = excluded.st_impedimento;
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
    mt.ds_hash_matricula,
    mt.dt_emissao_certificado,
    mt.dt_inicio_periodo_letivo,
    mt.co_forma_oraganizacao_turma,
    mt.nu_turma_organizacao_quantidade_total,
    mt.nu_estudante_eja_ano_periodo,
    mt.tp_estudante_integral,
    mt.created_at,
    mt.updated_at,
    mt.deleted_at
FROM sgp.tb_matricula_sgp m 
     JOIN matricula_sgp_tmp mt  USING (co_matricula_sgp)
WHERE (m.co_pessoa <> mt.co_pessoa OR 
      m.co_serie_ano  <> mt.co_serie_ano OR 
      m.co_unidade_ensino <> mt.co_unidade_ensino OR 
      m.st_matricula_ativa <> mt.st_matricula_ativa OR 
      m.st_matricula_prazo_programa <> mt.st_matricula_prazo_programa OR 
      m.co_tipo_justificativa_desmatricula <> mt.co_tipo_justificativa_desmatricula OR 
      m.dt_inicio_matricula <> mt.dt_inicio_matricula OR 
      m.dt_fim_matricula <> mt.dt_fim_matricula OR
      m.ds_hash_matricula <> mt.ds_hash_matricula OR
--      t.created_at <> et.created_at OR 
     t.updated_at <> et.updated_at OR 
      m.deleted_at <> mt.deleted_at)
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
       created_at = excluded.created_at,
       updated_at = excluded.updated_at,
       deleted_at = excluded.deleted_at;
```

- Frequência

```
INSERT INTO sgp.tb_frequencia_mensal_matricula 
        (co_frequencia_mensal_matricula,
        co_matricula_sgp,
        nu_ano_mes_referencia,
        qt_horas_letivas_ofertadas_periodo,
        qt_horas_letivas_presentes_periodo,
        co_tipo_justificativa_suspensao_aula,       
        co_tipo_justificativa_edicao_frequencia,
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
    fm.created_at,
    fm.updated_at,
    fm.deleted_at
FROM
    sgp.tb_frequencia_mensal_matricula f 
    JOIN frequencia_mensal_matricula_tmp fm USING (co_frequencia_mensal_matricula)
WHERE (f.co_matricula_sgp <> fm.co_matricula_sgp OR 
      f.qt_horas_letivas_ofertadas_periodo <> fm.qt_horas_letivas_ofertadas_periodo OR  
      f.qt_horas_letivas_presentes_periodo <> fm.qt_horas_letivas_presentes_periodo OR 
      f.co_tipo_justificativa_suspensao_aula <> fm.co_tipo_justificativa_suspensao_aula OR 
      f.co_tipo_justificativa_edicao_frequencia <> fm.co_tipo_justificativa_edicao_frequencia OR      
--     f.created_at <> et.created_at OR 
     f.updated_at <> et.updated_at OR 
      f.deleted_at <> fm.deleted_at)
ON CONFLICT (co_frequencia_mensal_matricula) DO UPDATE
   SET co_matricula_sgp = excluded.co_matricula_sgp,
       nu_ano_mes_referencia = excluded.nu_ano_mes_referencia,
       qt_horas_letivas_ofertadas_periodo = excluded.qt_horas_letivas_ofertadas_periodo,
       qt_horas_letivas_presentes_periodo = excluded.qt_horas_letivas_presentes_periodo,
       co_tipo_justificativa_suspensao_aula = excluded.co_tipo_justificativa_suspensao_aula,
       co_tipo_justificativa_edicao_frequencia = excluded.co_tipo_justificativa_edicao_frequencia,
       pc_frequencia_mensal = excluded.pc_frequencia_mensal,
       created_at = excluded.created_at,
       updated_at = excluded.updated_at,
       deleted_at = excluded.deleted_at;
```

# 2.4 Gerar CSV para Athena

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
	rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	no_pessoa as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	null as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa;
where co_serie_ano not in (45, 48, 62, 63, 67,71,74);
```
- Subir CSV para o Athena
- Realizar o join entre SGP e MDS

```
select * from sgp202407
left join referencia_anual_2024 on rede_nu_cpf = "MDS_NU_CPF" or rede_nu_nis = "MDS_NU_NIS";

```
- Fazer download do csv