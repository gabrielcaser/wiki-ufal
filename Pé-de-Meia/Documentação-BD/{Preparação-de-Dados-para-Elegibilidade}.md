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
        fl_estudante_integra as tp_estudante_integral,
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
	null as pc_frequencia_mensal
        created_at,
	updated_at,
	deleted_at,
from academico.tb_frequencia_mensal_matricula tfmm; 

```

## 1.2. Fazer dump das tabelas de interesse no banco do SGP

```
pg_dump -h host -U user -d postgres -t public.tb_estudante_temp -t public.tb_matricula_temp -t public.tb_frequencia_mensal_matricula_temp -F c -b -v sgp202408.backup
```