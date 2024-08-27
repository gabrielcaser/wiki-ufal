<h1> Nova View de Elegibilidade </h1>

```
create materialized view elegibilidade.mv_status_elegibilidade_matricula as
with 
avaliacao_elegibilidade as (
	select 
		taem.co_avaliacao_elegibilidade_matricula,taem.co_matricula_sgp,taem.co_registro_execucao_elegibilidade,st_elegivel,
		tree.co_grupo_criterio_inelegibilidade,no_grupo_criterio_inelegibilidade, tree.dt_execucao
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem
	join elegibilidade.tb_registro_execucao_elegibilidade tree using(co_registro_execucao_elegibilidade)
	join elegibilidade.tb_grupo_criterio_inelegibilidade tgci on tree.co_grupo_criterio_inelegibilidade = tgci.co_grupo_criterio_inelegibilidade 
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
),
tcis_inelegibilidade as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_agg(json_build_object('nome',no_tipo_criterio_inelegibilidade,'descricao',ds_criterio_inelegibilidade)) detalhamento_criterios
	from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
	join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
	and st_criterio_programa = true
	group by co_matricula_sgp
),
tcis_indefinido as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_agg(json_build_object('nome',no_tipo_criterio_inelegibilidade,'descricao',ds_criterio_inelegibilidade)) detalhamento_criterios
	from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
	join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
	and st_criterio_programa = false
	group by co_matricula_sgp
),
parcelas_matriculas as (
	select distinct on (co_matricula_programa) * from pagamento.tb_parcela_matricula_programa tpmp
	order by co_matricula_programa,created_at desc
),
parcelas as (
	select distinct on (co_parcela) * from pagamento.tb_parcela
	order by co_parcela,created_at desc
),
pendencias_bancarias as (
	select distinct on (co_parcela) *,jsonb_build_array(jsonb_build_object('nome',no_tipo_pendencia_instituicao_bancaria,'descricao',ds_tipo_pendencia_instituicao_bancaria)) detalhamento_pendencia_bancaria
	from pagamento.tb_parcela_pendencia_instituicao_bancaria tppib
	join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib2 using(co_tipo_pendencia_instituicao_bancaria)
	order by co_parcela,tppib.created_at desc
)
select 
	te.co_pessoa,
	te.no_pessoa,
	te.nu_cpf,
	te.nu_nis,
	te.dt_nascimento,
	tms.co_matricula_sgp AS co_matricula,
	tms.co_serie_ano,
	tsa.no_serie_ano,
	tms.st_matricula_ativa,
	case
		when st_matricula_ativa = true or (st_matricula_ativa = false and co_tipo_justificativa_desmatricula <> 1) then true
		else false
	end as st_matricula_valida,
	tue.nu_inep ,
	tue.no_unidade_ensino,
	tue.co_unidade_ensino,
	tmue.co_municipio as co_municipio_unidade_ensino,
	tmue.no_municipio AS no_municipio_unidade_ensino,
	tr.co_rede,
	tr.no_rede,
	tr.co_dependencia_administrativa,
	tmr.co_municipio as co_municipio_rede,
	tmr.no_municipio As no_municipio_rede,
	tda.no_dependencia_administrativa,
	tuf.sg_uf,
    tuf.no_uf,
	tuf.co_uf,
	ae.dt_execucao AS dt_avaliacao_elegibilidade,
	ae.co_grupo_criterio_inelegibilidade AS co_modalidade_programa,
	ae.no_grupo_criterio_inelegibilidade as no_modalidade_programa,
	case
	    WHEN p.co_parcela is not null THEN p.nu_ano_mes_competencia
	    ELSE NULL
	end AS nu_ano_mes_competencia,
	case
		when te.st_impedimento <> 0 then 'Não elegível'
		when co_tipo_status_matricula_programa_atual in (101,901,902) then no_tipo_status_matricula_programa
		when co_tipo_status_matricula_programa_atual = 201 and tciinel.detalhamento_criterios is not null then 'Não elegível'
		when co_tipo_status_matricula_programa_atual = 201 and tciinel.detalhamento_criterios is null then 'Elegibilidade indefinida'
		when co_tipo_status_matricula_programa_atual between 202 and 305 then 'Não elegível'
		when tciinel.lista_criterios is not null then 'Não elegível'
		when tciind.lista_criterios is not null then 'Elegibilidade indefinida'
		when co_avaliacao_elegibilidade_matricula is null then 'Matrícula não processada'
	end as no_status_programa,
	case
		when te.st_impedimento <> 0 then (select no_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento)
		when co_tipo_status_matricula_programa_atual = 101 then ds_tipo_status_matricula_programa
		WHEN tmp.co_tipo_status_matricula_programa_atual = 901 and ttpib.ds_tipo_pendencia_instituicao_bancaria is null then ttsmp.ds_tipo_status_matricula_programa
                when co_tipo_status_matricula_programa_atual = 901 then ttpib.ds_tipo_pendencia_instituicao_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is not null then ttpib.ds_tipo_pendencia_instituicao_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is null then 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.'
		when co_tipo_status_matricula_programa_atual = 201 then coalesce(tciinel.ds_criterios, '')|| coalesce(tciind.ds_criterios,'')
		when co_tipo_status_matricula_programa_atual between 202 and 305 then no_tipo_status_matricula_programa
		when tciinel.lista_criterios is not null then coalesce(tciinel.ds_criterios, '') || coalesce(tciind.ds_criterios,'')
		when tciind.lista_criterios is not null then coalesce(tciinel.ds_criterios, '') || coalesce(tciind.ds_criterios,'')
		when co_avaliacao_elegibilidade_matricula is null then 'Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação'
		else null 
	end as ds_status_programa,
	case
		when te.st_impedimento <> 0 then jsonb_build_array( jsonb_build_object('nome',(select no_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento),'descricao',(select ds_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento)))
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is not null then detalhamento_pendencia_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is null then jsonb_build_array(jsonb_build_object('nome', 'CPF não informado', 'descricao', 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.')) 
		when co_tipo_status_matricula_programa_atual = 201 and tciinel.detalhamento_criterios is not null and tciind.detalhamento_criterios is not null then tciinel.detalhamento_criterios || tciind.detalhamento_criterios
		when co_tipo_status_matricula_programa_atual = 201 and tciinel.detalhamento_criterios is not null and tciind.detalhamento_criterios is null then tciinel.detalhamento_criterios
		when co_tipo_status_matricula_programa_atual = 201 and tciinel.detalhamento_criterios is null and tciind.detalhamento_criterios is not null then tciind.detalhamento_criterios
		when co_tipo_status_matricula_programa_atual between 202 and 305 then jsonb_build_array(jsonb_build_object('nome',no_tipo_status_matricula_programa,'descricao',ds_tipo_status_matricula_programa)) 
		when tciinel.detalhamento_criterios is not null and tciind.detalhamento_criterios is not null and tciind.detalhamento_criterios is not null then tciinel.detalhamento_criterios || tciind.detalhamento_criterios
		when tciinel.detalhamento_criterios is not null and tciind.detalhamento_criterios is null then tciinel.detalhamento_criterios
		when tciinel.detalhamento_criterios is null and tciind.detalhamento_criterios is not null then tciind.detalhamento_criterios
		when co_avaliacao_elegibilidade_matricula is null then jsonb_build_array(jsonb_build_object('nome','Não processada', 'descricao','Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação'))
		else null
	end as ds_detalhamento
from sgp.tb_matricula_sgp tms
inner join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
inner join sgp.tb_unidade_ensino tue on tms.co_unidade_ensino = tue.co_unidade_ensino 
left join sgp.tb_municipio tmue on tue.co_municipio = tmue.co_municipio 
inner join sgp.tb_serie_ano tsa on tms.co_serie_ano = tsa.co_serie_ano
inner join sgp.tb_rede tr on tue.co_rede = tr.co_rede 
left join sgp.tb_municipio tmr on tr.co_municipio = tmr.co_municipio
left JOIN sgp.tb_uf tuf ON tue.co_uf = tuf.co_uf
inner join sgp.tb_dependencia_administrativa tda on tr.co_dependencia_administrativa = tda.co_dependencia_administrativa 
left join avaliacao_elegibilidade ae on tms.co_matricula_sgp = ae.co_matricula_sgp
left join pagamento.tb_matricula_programa tmp on tms.co_matricula_sgp = tmp.co_matricula_sgp
left join tcis_inelegibilidade tciinel on tms.co_matricula_sgp = tciinel.co_matricula_sgp
left join tcis_indefinido tciind on tms.co_matricula_sgp = tciind.co_matricula_sgp
left join pagamento.tb_tipo_status_matricula_programa ttsmp on co_tipo_status_matricula_programa_atual = co_tipo_status_matricula_programa
left join parcelas_matriculas pm on tmp.co_matricula_programa = pm.co_matricula_programa
left join parcelas p on pm.co_parcela = p.co_parcela
left join pendencias_bancarias pb on p.co_parcela = pb.co_parcela
left join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib using(co_tipo_pendencia_instituicao_bancaria)


CREATE index mv_status_elegibilidade_matricula_co_pessoa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_pessoa);
CREATE index mv_status_elegibilidade_matricula_nu_cpf_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_cpf);
CREATE index mv_status_elegibilidade_matricula_nu_nis_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_nis);
CREATE index mv_status_elegibilidade_matricula_co_matricula_idx  ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_matricula);
CREATE index mv_status_elegibilidade_matricula_co_rede_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_rede);
CREATE index mv_status_elegibilidade_matricula_no_status_programa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (no_status_programa);
```

<!--
```
create materialized view elegibilidade.mv_status_elegibilidade_matricula as
with 
avaliacao_elegibilidade as (
	select 
		taem.co_avaliacao_elegibilidade_matricula,taem.co_matricula_sgp,taem.co_registro_execucao_elegibilidade,st_elegivel,
		tree.co_grupo_criterio_inelegibilidade,no_grupo_criterio_inelegibilidade, tree.dt_execucao
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem
	join elegibilidade.tb_registro_execucao_elegibilidade tree using(co_registro_execucao_elegibilidade)
	join elegibilidade.tb_grupo_criterio_inelegibilidade tgci on tree.co_grupo_criterio_inelegibilidade = tgci.co_grupo_criterio_inelegibilidade 
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
),
tcis_inelegibilidade as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_agg(json_build_object('nome',no_tipo_criterio_inelegibilidade,'descricao',ds_criterio_inelegibilidade)) detalhamento_criterios
	from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
	join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
	and st_criterio_programa = true
	group by co_matricula_sgp
),
tcis_indefinido as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_agg(json_build_object('nome',no_tipo_criterio_inelegibilidade,'descricao',ds_criterio_inelegibilidade)) detalhamento_criterios
	from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
	join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
	and st_criterio_programa = false
	group by co_matricula_sgp
),
parcelas_matriculas as (
	select distinct on (co_matricula_programa) * from pagamento.tb_parcela_matricula_programa tpmp
	order by co_matricula_programa,created_at desc
),
parcelas as (
	select distinct on (co_parcela) * from pagamento.tb_parcela
	order by co_parcela,created_at desc
),
pendencias_bancarias as (
	select distinct on (co_parcela) *,jsonb_build_object('nome',no_tipo_pendencia_instituicao_bancaria,'descricao',ds_tipo_pendencia_instituicao_bancaria) detalhamento_pendencia_bancaria
	from pagamento.tb_parcela_pendencia_instituicao_bancaria tppib
	join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib2 using(co_tipo_pendencia_instituicao_bancaria)
	order by co_parcela,tppib.created_at desc
)
select 
	te.co_pessoa,
	te.no_pessoa,
	te.nu_cpf,
	te.nu_nis,
	te.dt_nascimento,
	tms.co_matricula_sgp AS co_matricula,
	tms.co_serie_ano,
	tms.st_matricula_ativa,
	case
		when st_matricula_ativa = true or (st_matricula_ativa = false and co_tipo_justificativa_desmatricula <> 1) then true
		else false
	end as st_matricula_valida,
	tue.nu_inep ,
	tue.no_unidade_ensino,
	tmue.co_municipio as co_municipio_unidade_ensino,
	tmue.no_municipio AS no_municipio_unidade_ensino,
	tr.co_rede,
	tr.no_rede,
	tr.co_dependencia_administrativa,
	tmr.co_municipio as co_municipio_rede,
	tmr.no_municipio As no_municipio_rede,
	tda.no_dependencia_administrativa,
	tuf.sg_uf,
    tuf.no_uf,
	tuf.co_uf,
	ae.dt_execucao AS dt_avaliacao_elegibilidade,
	ae.co_grupo_criterio_inelegibilidade AS co_modalidade_programa,
	ae.no_grupo_criterio_inelegibilidade as no_modalidade_programa,
	case
	    WHEN p.co_parcela is not null THEN p.nu_ano_mes_competencia
	    ELSE NULL
	end AS nu_ano_mes_competencia,
	case
		when te.st_impedimento <> 0 then 'Não elegível'
		when co_tipo_status_matricula_programa_atual in (101,901,902) then no_tipo_status_matricula_programa
		when co_tipo_status_matricula_programa_atual between 200 and 305 then 'Não elegível'
		when tciinel.lista_criterios is not null then 'Não elegível'
		when tciind.lista_criterios is not null then 'Elegibilidade indefinida'
		when co_avaliacao_elegibilidade_matricula is null then 'Matrícula não processada'
	end as no_status_programa,
	case
		when te.st_impedimento <> 0 then (select no_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento)
		when co_tipo_status_matricula_programa_atual = 101 then ds_tipo_status_matricula_programa
		when co_tipo_status_matricula_programa_atual = 901 then ttpib.ds_tipo_pendencia_instituicao_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is not null then ttpib.ds_tipo_pendencia_instituicao_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is null then 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.'
		when co_tipo_status_matricula_programa_atual = 201 then coalesce(tciinel.ds_criterios, '')|| coalesce(tciind.ds_criterios,'')
		when co_tipo_status_matricula_programa_atual between 202 and 305 then no_tipo_status_matricula_programa
		when tciinel.lista_criterios is not null then coalesce(tciinel.ds_criterios, '') || coalesce(tciind.ds_criterios,'')
		when tciind.lista_criterios is not null then coalesce(tciinel.ds_criterios, '') || coalesce(tciind.ds_criterios,'')
		when co_avaliacao_elegibilidade_matricula is null then 'Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação'
		else null 
	end as ds_status_programa,
	case
		when te.st_impedimento <> 0 then jsonb_build_object('nome',(select no_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento),'descricao',(select ds_tipo_status_matricula_programa from pagamento.tb_tipo_status_matricula_programa where co_tipo_status_matricula_programa = te.st_impedimento))
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is not null then detalhamento_pendencia_bancaria
		when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is null then jsonb_build_object('nome', 'CPF não informado', 'descricao', 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.') 
		when co_tipo_status_matricula_programa_atual = 201 then coalesce(tciinel.detalhamento_criterios, '{}'::jsonb) || coalesce(tciind.detalhamento_criterios, '{}'::jsonb)
		when co_tipo_status_matricula_programa_atual between 202 and 305 then jsonb_build_object('nome',no_tipo_status_matricula_programa,'descricao',ds_tipo_status_matricula_programa) 
		when tciinel.lista_criterios is not null then coalesce(tciinel.detalhamento_criterios, '{}'::jsonb) || coalesce(tciind.detalhamento_criterios, '{}'::jsonb)
		when tciind.lista_criterios is not null then coalesce(tciinel.detalhamento_criterios, '{}'::jsonb) || coalesce(tciind.detalhamento_criterios, '{}'::jsonb)
		when co_avaliacao_elegibilidade_matricula is null then jsonb_build_object('nome','Não processada', 'descricao','Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação')
		else null
	end as ds_detalhamento
from sgp.tb_matricula_sgp tms
inner join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
inner join sgp.tb_unidade_ensino tue on tms.co_unidade_ensino = tue.co_unidade_ensino 
left join sgp.tb_municipio tmue on tue.co_municipio = tmue.co_municipio 
inner join sgp.tb_rede tr on tue.co_rede = tr.co_rede 
left join sgp.tb_municipio tmr on tr.co_municipio = tmr.co_municipio
left JOIN sgp.tb_uf tuf ON tue.co_uf = tuf.co_uf
inner join sgp.tb_dependencia_administrativa tda on tr.co_dependencia_administrativa = tda.co_dependencia_administrativa 
left join avaliacao_elegibilidade ae on tms.co_matricula_sgp = ae.co_matricula_sgp
left join pagamento.tb_matricula_programa tmp on tms.co_matricula_sgp = tmp.co_matricula_sgp
left join tcis_inelegibilidade tciinel on tms.co_matricula_sgp = tciinel.co_matricula_sgp
left join tcis_indefinido tciind on tms.co_matricula_sgp = tciind.co_matricula_sgp
left join pagamento.tb_tipo_status_matricula_programa ttsmp on co_tipo_status_matricula_programa_atual = co_tipo_status_matricula_programa
left join parcelas_matriculas pm on tmp.co_matricula_programa = pm.co_matricula_programa
left join parcelas p on pm.co_parcela = p.co_parcela
left join pendencias_bancarias pb on p.co_parcela = pb.co_parcela
left join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib using(co_tipo_pendencia_instituicao_bancaria)

CREATE index mv_status_elegibilidade_matricula_co_pessoa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_pessoa);
CREATE index mv_status_elegibilidade_matricula_nu_cpf_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_cpf);
CREATE index mv_status_elegibilidade_matricula_nu_nis_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_nis);
CREATE index mv_status_elegibilidade_matricula_co_matricula_idx  ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_matricula);
CREATE index mv_status_elegibilidade_matricula_co_rede_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_rede);
CREATE index mv_status_elegibilidade_matricula_no_status_programa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (no_status_programa);

```
-->

<h1> Mudanças para a view mv.elegibilidade_matricula </h1>

- Nome da view
  - elegibilidade.mv_elegibilidade_matricula > elegibilidade.mv_status_elegibilidade_matricula
- Nomes de colunas
  - co_inep > nu_inep
  - no_instituição > no_unidade_ensino
  - co_grupo_criterio > co_modalidade_programa
  - no situação > no_status_programa
  - co_status > -
- ds_observacao > ds_status_programa
- ds_criterio > -
- Colunas criadas
  - ds_detalhamento