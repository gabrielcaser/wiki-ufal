---
title: Preparação de Dados para Elegibilidade
---
















<h1> Dump e Restore </h1>

<h3> Banco PDM </h3>

```
create schema pessoa;
create schema academico;
create schema institucional;
commit;
```

<h3> Dump das tabelas do SGP </h3>

```
pg_dump -h localhost -d postgres -U usuario -t pessoa.tb_validacao_cadastro -F c -b -v -f /local/de/destino/dump/2025XX/validacao_cadastro.backup

pg_dump -h localhost -d postgres -U usuario -t pessoa.tb_pessoa -t pessoa.tb_complemento_cadastro -t pessoa.tb_estudante -F c -b -v -f /local/de/destino/dump/2025XX/pessoa.backup

pg_dump -h localhost -d postgres -U rodolfocarneiro -t academico.tb_matricula -F c -b -v -f /local/de/destino/dump/2025XX/matricula.backup

pg_dump -h localhost -d postgres -U rodolfocarneiro -t academico.tb_frequencia_mensal_matricula -F c -b -v -f /local/de/destino/dump/2025XX/frequencia.backup

pg_dump -h localhost -d postgres -U usuario -t institucional.tb_instituicao -t institucional.tb_unidade_ensino -F c -b -v -f/local/de/destino/dump/2025XX/unidade_ensino.backup
```

<h3> Restore no banco PDM </h3>

```
pg_restore -h localhost -U usuario -d pdm -v /local/de/destino/dump/2025XX/validacao_cadastro.backup
pg_restore -h localhost -U usuario -d pdm -v /local/de/destino/dump/2025XX/pessoa.backup
pg_restore -h localhost -U usuario -d pdm -v /local/de/destino/dump/2025XX/matricula.backup
pg_restore -h localhost -U usuario -d pdm -v /local/de/destino/dump/2025XX/frequencia.backup
pg_restore -h localhost -U usuario -d pdm -v /local/de/destino/dump/2025XX/unidade_ensino.backup
```


<h3> Backups das tabelas do SGP </h3>

```
create table bkp.tb_estudante2025XXbkp as select * from sgp.tb_estudante;
commit;

create table bkp.tb_matricula2024XXbkp as select * from sgp.tb_matricula_sgp tms;
commit;

create table bkp.tb_frequencia_mensal_matricula_2024XXbkp as select * from sgp.tb_frequencia_mensal_matricula tfmm;
commit;

create table bkp.tb_validacao_cadastro_2024XXbkp as select 8 from sgp.tb_validacao_cadastro;
commit;

```
<h1> Preparação do banco para atualização </h1>

<h3> Deletar frequências artificiais </h3>

```
delete from sgp.tb_frequencia_mensal_matricula where co_tipo_status_consolidacao_frequencia = 2;
delete from sgp.tb_frequencia_mensal_matricula where co_tipo_status_consolidacao_frequencia = 4;
commit;
```

<h3> Criar tabelas de log_sgp </h3>

```
CREATE TABLE log_sgp.tb_estudante_2025XX as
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

create table log_sgp.tb_matricula_2025XX as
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
	created_at,
	updated_at,
	deleted_at
from academico.tb_matricula tm;

create table log_sgp.tb_frequencia_mensal_matricula_2025XX as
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

create table log_sgp.tb_unidade_ensino_2025xx as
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

<h1> Atualizações </h1>

<h3> Verificações </h3>

```
select count(1) from log_sgp.tb_estudante_2025XX te;
select count(1) from sgp.tb_estudante te;

select count(1) from sgp.tb_matricula_sgp tm;
select count(1) from log_sgp.tb_matricula_2025XX;

select count(1) from sgp.tb_frequencia_mensal_matricula tfmm;
select count(1) from log_sgp.tb_frequencia_mensal_matricula_2025XX;

select count(1) from sgp.tb_unidade_ensino tfmm;
select count(1) from log_sgp.tb_unidade_ensino_2025XX where no_unidade_ensino not like '%teste%' and co_rede is not null;

```

<h3> Atualização de estudante </h3>

- validar quantidade de updates
  - join para ver updates
  - left join para total de alterações (inserts + updates)

```
select count(1)
FROM log_sgp.tb_estudante_2025XX et join sgp.tb_estudante t USING (co_pessoa)
WHERE
   ( t.no_pessoa  is distinct from et.no_pessoa OR
     t.nu_cpf is distinct from et.nu_cpf OR
     t.nu_nis is distinct from et.nu_nis OR
     t.dt_nascimento is distinct from et.dt_nascimento OR
     t.co_genero is distinct from et.co_genero or
     t.co_etnia is distinct from et.co_etnia OR
     t.deleted_at is distinct from et.deleted_at );
```

- Identificando CPF e NIS conflituosos:

CPF
```sql
SELECT
	t.co_pessoa AS co_pdm,
	t.no_pessoa,
	t.nu_cpf AS cpf_pdm,
	tm.co_pessoa AS co_sgp,
	tm.no_pessoa,
	tm.nu_cpf AS cpf_sgp,
	tm.created_at ,
	tm.updated_at 
FROM sgp.tb_estudante t, log_sgp.tb_estudante_2025XX tm
WHERE t.co_pessoa is distinct from tm.co_pessoa AND 
     t.nu_cpf = tm.nu_cpf
```

NIS
```sql
SELECT
	t.co_pessoa AS co_pdm,
	t.no_pessoa,
	t.nu_nis AS nis_pdm,
	tm.co_pessoa AS co_sgp,
	tm.no_pessoa,
	tm.nu_nis AS nis_sgp,
	tm.created_at ,
	tm.updated_at 
FROM sgp.tb_estudante t, log_sgp.tb_estudante_2025XX tm
WHERE t.co_pessoa is distinct from  tm.co_pessoa AND 
     t.nu_nis = tm.nu_nis;
```

- fazendo update em CPF e NIS conflituoso

```sql
update sgp.tb_estudante set nu_cpf = null WHERE co_pessoa IN (
	SELECT
		t.co_pessoa 
	FROM sgp.tb_estudante t, log_sgp.tb_estudante_2025XX tm
	WHERE t.co_pessoa is distinct from tm.co_pessoa AND 
	     t.nu_cpf = tm.nu_cpf
);

update sgp.tb_estudante set nu_nis = null WHERE co_pessoa IN (
	SELECT
		t.co_pessoa 
	FROM sgp.tb_estudante t, log_sgp.tb_estudante_2025XX tm
	WHERE t.co_pessoa is distinct from tm.co_pessoa AND 
	     t.nu_nis = tm.nu_nis
);
```



- upsert de todos os estudantes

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
   coalesce(et.created_at,et.updated_at,now()),
   et.updated_at,
   et.deleted_at,
   et.st_impedimento,
   et.co_genero,
   et.co_etnia
FROM log_sgp.tb_estudante_2025XX et left join sgp.tb_estudante t USING (co_pessoa)
WHERE 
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
       created_at = coalesce(excluded.created_at,excluded.updated_at,now()),
       updated_at = excluded.updated_at,
       deleted_at = excluded.deleted_at;
```


<h3> Atualização de unidade de ensino </h3>

- quantidade de inserções e atualizações
  - join para updates
  - left join para alterações (insert e update)

```

select *
from log_sgp.tb_unidade_ensino_2025XX uet join sgp.tb_unidade_ensino ue using (co_unidade_ensino)
where
	uet.no_unidade_ensino not like '%teste%' and uet.co_rede is not null and (
	ue.no_unidade_ensino is distinct from uet.no_unidade_ensino OR
	ue.nu_inep is distinct from uet.nu_inep OR
	ue.co_municipio is distinct from uet.co_municipio OR
	ue.co_uf is distinct from uet.co_uf OR
	ue.co_rede is distinct from uet.co_rede OR
	ue.deleted_at is distinct from uet.deleted_at)
```

- upsert 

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
from log_sgp.tb_unidade_ensino_2025XX uet left join sgp.tb_unidade_ensino ue using (co_unidade_ensino)
where
	uet.no_unidade_ensino not like '%teste%' and uet.co_rede is not null and (
	ue.no_unidade_ensino is distinct from uet.no_unidade_ensino OR
	ue.nu_inep is distinct from uet.nu_inep OR
	ue.co_municipio is distinct from uet.co_municipio OR
	ue.co_uf is distinct from uet.co_uf OR
	ue.co_rede is distinct from uet.co_rede OR
	ue.deleted_at is distinct from uet.deleted_at)
ON CONFLICT (co_unidade_ensino) DO update
set
	no_unidade_ensino = excluded.no_unidade_ensino,
	nu_inep = excluded.nu_inep,
	co_municipio = excluded.co_municipio,
	co_uf = excluded.co_uf,
	co_rede = excluded.co_rede,
	created_at = excluded.created_at,
	updated_at = excluded.updated_at,
	deleted_at = excluded.deleted_at;
```

<h3> Atualização de matrículas </h3>

- verificações de atualização
  - join para update
  - left join para alterações (insert + update)

```
select count(1)
FROM log_sgp.tb_matricula_2025XX mt JOIN sgp.tb_matricula_sgp m USING (co_matricula_sgp)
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
     m.co_local_prisional_socioeducativo is distinct from mt.co_local_prisional_socioeducativo or
     m.co_matricula_rede is distinct from mt.co_matricula_rede or
     m.deleted_at is distinct from mt.deleted_at)
```

- update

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
FROM log_sgp.
tb_matricula_2025XX mt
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

<h3> Frequencia </h3>

- criar chave primária na frequência

```
alter table log_sgp.tb_frequencia_mensal_matricula_2025XX add primary key (co_frequencia_mensal_matricula);
```

- verificar quantidade de alterações

```
select count(1)
from log_sgp.tb_frequencia_mensal_matricula_2025XX fm
join sgp.tb_frequencia_mensal_matricula f using (co_frequencia_mensal_matricula)
where --fm.nu_ano_mes_referencia = '202410' and
	 (f.co_matricula_sgp is distinct from fm.co_matricula_sgp OR
     f.nu_ano_mes_referencia is distinct from fm.nu_ano_mes_referencia OR
     f.qt_horas_letivas_ofertadas_periodo is distinct from fm.qt_horas_letivas_ofertadas_periodo OR 
     f.qt_horas_letivas_presentes_periodo is distinct from fm.qt_horas_letivas_presentes_periodo OR
     f.co_tipo_justificativa_suspensao_aula is distinct from fm.co_tipo_justificativa_suspensao_aula OR
     f.co_tipo_justificativa_edicao_frequencia is distinct from fm.co_tipo_justificativa_edicao_frequencia OR     
     f.deleted_at is distinct from fm.deleted_at)
```

- upsert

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
       deleted_at,
       co_oficio_justificativa_suspensao_aula,
       st_justificativa_suspensao_aula_aceita)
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
   coalesce(fm.created_at,now()),
   fm.updated_at,
   fm.deleted_at,
   null, -- co_oficio_justificativa_suspensao_aula
   null -- st_justificativa_suspensao_aula_aceita
from log_sgp.tb_frequencia_mensal_matricula_2025XX fm
left join sgp.tb_frequencia_mensal_matricula f using (co_frequencia_mensal_matricula)
WHERE --fm.nu_ano_mes_referencia = '2024XX' and
	(f.co_matricula_sgp is distinct from fm.co_matricula_sgp OR
     f.nu_ano_mes_referencia is distinct from fm.nu_ano_mes_referencia OR
     f.qt_horas_letivas_ofertadas_periodo is distinct from fm.qt_horas_letivas_ofertadas_periodo OR 
     f.qt_horas_letivas_presentes_periodo is distinct from fm.qt_horas_letivas_presentes_periodo OR
     f.co_tipo_justificativa_suspensao_aula is distinct from fm.co_tipo_justificativa_suspensao_aula OR
     f.co_tipo_justificativa_edicao_frequencia is distinct from fm.co_tipo_justificativa_edicao_frequencia OR     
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
      dt_processamento = NOW(),
      created_at = excluded.created_at,
      updated_at = excluded.updated_at,
      deleted_at = excluded.deleted_at,
      co_oficio_justificativa_suspensao_aula = null,
      st_justificativa_suspensao_aula_aceita = null;
```

<h3> Tabela de validação de cadastro </h3>

- verificação de atualizações

```
select count(1) from pessoa.tb_validacao_cadastro vt
join sgp.tb_validacao_cadastro t using(co_validacao_cadastro)
where
	vt.co_pessoa is distinct from t.co_pessoa
	or vt.fl_no_pessoa_validado is distinct from t.fl_no_pessoa_validado
	or vt.fl_dt_nascimento_validado is distinct from t.fl_dt_nascimento_validado
	or vt.fl_no_mae_validado is distinct from t.fl_no_mae_validado
	or vt.st_situacao_cpf is distinct from t.st_situacao_cpf
	or vt.dt_validacao_cadastral is distinct from t.dt_validacao_cadastral
	or vt.deleted_at is distinct from t.deleted_at
	or vt.vl_rate_no_pessoa_validado is distinct from t.vl_rate_no_pessoa_validado
	or vt.vl_rate_no_mae_validado is distinct from t.vl_rate_no_mae_validado
	or vt.no_pessoa_receita is distinct from t.no_pessoa_receita
	or vt.dt_nascimento_receita is distinct from t.dt_nascimento_receita
	or vt.no_mae_receita is distinct from t.no_mae_receita;
```

- upsert

```
insert into sgp.tb_validacao_cadastro(
	co_validacao_cadastro,
	co_pessoa,
	fl_no_pessoa_validado,
	fl_dt_nascimento_validado,
	fl_no_mae_validado,
	st_situacao_cpf,
	dt_validacao_cadastral,
	created_at,
	updated_at,
	deleted_at,
	vl_rate_no_pessoa_validado,
	vl_rate_no_mae_validado,
	no_pessoa_receita,
	dt_nascimento_receita,
	no_mae_receita)
select
	vt.co_validacao_cadastro,
	vt.co_pessoa,
	vt.fl_no_pessoa_validado,
	vt.fl_dt_nascimento_validado,
	vt.fl_no_mae_validado,
	vt.st_situacao_cpf,
	vt.dt_validacao_cadastral,
	vt.created_at,
	vt.updated_at,
	vt.deleted_at,
	vt.vl_rate_no_pessoa_validado,
	vt.vl_rate_no_mae_validado,
	vt.no_pessoa_receita,
	vt.dt_nascimento_receita,
	vt.no_mae_receita
from pessoa.tb_validacao_cadastro vt left join sgp.tb_validacao_cadastro t using(co_validacao_cadastro)
where
	vt.co_pessoa is distinct from t.co_pessoa
	or vt.fl_no_pessoa_validado is distinct from t.fl_no_pessoa_validado
	or vt.fl_dt_nascimento_validado is distinct from t.fl_dt_nascimento_validado
	or vt.fl_no_mae_validado is distinct from t.fl_no_mae_validado
	or vt.st_situacao_cpf is distinct from t.st_situacao_cpf
	or vt.dt_validacao_cadastral is distinct from t.dt_validacao_cadastral
	or vt.deleted_at is distinct from t.deleted_at
	or vt.vl_rate_no_pessoa_validado is distinct from t.vl_rate_no_pessoa_validado
	or vt.vl_rate_no_mae_validado is distinct from t.vl_rate_no_mae_validado
	or vt.no_pessoa_receita is distinct from t.no_pessoa_receita
	or vt.dt_nascimento_receita is distinct from t.dt_nascimento_receita
	or vt.no_mae_receita is distinct from t.no_mae_receita
on conflict (co_validacao_cadastro) do update set
	co_pessoa = excluded.co_pessoa,
	fl_no_pessoa_validado = excluded.fl_no_pessoa_validado,
	fl_dt_nascimento_validado = excluded.fl_dt_nascimento_validado,
	fl_no_mae_validado = excluded.fl_no_mae_validado,
	st_situacao_cpf = excluded.st_situacao_cpf,
	dt_validacao_cadastral = excluded.dt_validacao_cadastral,
	created_at = excluded.created_at,
	updated_at = excluded.updated_at,
	deleted_at = excluded.deleted_at,
	vl_rate_no_pessoa_validado = excluded.vl_rate_no_pessoa_validado,
	vl_rate_no_mae_validado = excluded.vl_rate_no_mae_validado,
	no_pessoa_receita = excluded.no_pessoa_receita,
	dt_nascimento_receita = excluded.dt_nascimento_receita,
	no_mae_receita = excluded.no_mae_receita;
```


<h3> Exportação de dados para Athena </h3> 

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

- EJA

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
where co_serie_ano in (45, 48, 62, 63, 67, 71, 74);
```

<!--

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
 - criar index para a chave primária

```
CREATE INDEX tb_frequencia_mensal_matricula2025xx_nu_ano_mes_referencia_idx ON log_sgp.tb_frequencia_mensal_matricula_2025xx USING btree (nu_ano_mes_referencia);
alter table log_sgp.tb_frequencia_mensal_matricula_2025xx add primary key (co_frequencia_mensal_matricula);
```

- Encontrar os valores mínimo e máximo para realizar o upsert em blocos

```sql
-- encontrar os valores mínimos e máximo para realizar o upsert
select MIN(co_frequencia_mensal_matricula), max(co_frequencia_mensal_matricula) from sgp.tb_frequencia_mensal_matricula
```

- Contar as alterações em cada competência
```
select count(1)
from log_sgp.tb_frequencia_mensal_matricula_2025XX fm
join sgp.tb_frequencia_mensal_matricula f using (co_frequencia_mensal_matricula)
where fm.nu_ano_mes_referencia = '2024xx' and
	 (f.co_matricula_sgp is distinct from fm.co_matricula_sgp OR
     f.nu_ano_mes_referencia is distinct from fm.nu_ano_mes_referencia OR
     f.qt_horas_letivas_ofertadas_periodo is distinct from fm.qt_horas_letivas_ofertadas_periodo OR 
     f.qt_horas_letivas_presentes_periodo is distinct from fm.qt_horas_letivas_presentes_periodo OR
     f.co_tipo_justificativa_suspensao_aula is distinct from fm.co_tipo_justificativa_suspensao_aula OR
     f.co_tipo_justificativa_edicao_frequencia is distinct from fm.co_tipo_justificativa_edicao_frequencia OR     
     f.deleted_at is distinct from fm.deleted_at);
```

- Separar os upserts em blocos de 10 milhões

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
       deleted_at,
       co_oficio_justificativa_suspensao_aula,
       st_justificativa_suspensao_aula_aceita)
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
   coalesce(fm.created_at,now()),
   fm.updated_at,
   fm.deleted_at,
   null, -- co_oficio_justificativa_suspensao_aula
   null -- st_justificativa_suspensao_aula_aceita
from log_sgp.tb_frequencia_mensal_matricula_2025XX fm
left join sgp.tb_frequencia_mensal_matricula f using (co_frequencia_mensal_matricula)
WHERE (co_frequencia_mensal_matricula between INICIO_BLOCO and FIM_BLOCO) and
	(f.co_matricula_sgp is distinct from fm.co_matricula_sgp OR
     f.nu_ano_mes_referencia is distinct from fm.nu_ano_mes_referencia OR
     f.qt_horas_letivas_ofertadas_periodo is distinct from fm.qt_horas_letivas_ofertadas_periodo OR 
     f.qt_horas_letivas_presentes_periodo is distinct from fm.qt_horas_letivas_presentes_periodo OR
     f.co_tipo_justificativa_suspensao_aula is distinct from fm.co_tipo_justificativa_suspensao_aula OR
     f.co_tipo_justificativa_edicao_frequencia is distinct from fm.co_tipo_justificativa_edicao_frequencia OR     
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
      dt_processamento = NOW(),
      created_at = excluded.created_at,
      updated_at = excluded.updated_at,
      deleted_at = excluded.deleted_at,
      co_oficio_justificativa_suspensao_aula = null,
      st_justificativa_suspensao_aula_aceita = null;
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

-->