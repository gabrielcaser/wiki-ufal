```
with 
avaliacao_elegibilidade as (
	select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
),
tcis_inelegibilidade as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_object_agg(no_tipo_criterio_inelegibilidade,ds_criterio_inelegibilidade) detalhamento_criterios
	from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
	join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
	where co_registro_execucao_elegibilidade = (select max(co_registro_execucao_elegibilidade) from elegibilidade.tb_avaliacao_elegibilidade_matricula)
	and st_criterio_programa = true
	group by co_matricula_sgp
),
tcis_indefinido as (
	select co_matricula_sgp, array_agg(co_tipo_criterio_inelegibilidade) lista_criterios, string_agg(ds_criterio_inelegibilidade, ' | ') as ds_criterios, jsonb_object_agg(no_tipo_criterio_inelegibilidade,ds_criterio_inelegibilidade) detalhamento_criterios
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
	select distinct on (co_parcela) *,jsonb_build_object(no_tipo_pendencia_instituicao_bancaria,ds_tipo_pendencia_instituicao_bancaria) detalhamento_pendencia_bancaria
	from pagamento.tb_parcela_pendencia_instituicao_bancaria tppib
	join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib2 using(co_tipo_pendencia_instituicao_bancaria)
	order by co_parcela,tppib.created_at desc
),
visao as (
	select 
		*,
		case
			when co_tipo_status_matricula_programa_atual in (101,901,902) then no_tipo_status_matricula_programa
			when co_tipo_status_matricula_programa_atual between 200 and 305 then 'Não elegível'
			when tcinel.lista_criterios is not null then 'Não elegível'
			when tciind.lista_criterios is not null then 'Elegibilidade indefinida'
			when co_avaliacao_elegibilidade_matricula is null then 'Matrícula não processada'
		end as no_status_programa,
		case
			when co_tipo_status_matricula_programa_atual = 101 then ds_tipo_status_matricula_programa
			when co_tipo_status_matricula_programa_atual = 901 then ttpib.ds_tipo_pendencia_instituicao_bancaria
			when co_tipo_status_matricula_programa_atual = 902 then 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Caso essa informação esteja ausente, realize a correção e envie na próxima janela de remessa de dados.'
			when co_tipo_status_matricula_programa_atual between 200 and 305 then no_tipo_status_matricula_programa
			when tcinel.lista_criterios is not null then tcinel.ds_criterios
			when tciind.lista_criterios is not null then tciind.ds_criterios
			when co_avaliacao_elegibilidade_matricula is null then 'Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação'
			else null 
		end as ds_status_programa,
		case
			when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is not null then detalhamento_pendencia_bancaria
			when co_tipo_status_matricula_programa_atual = 902 and detalhamento_pendencia_bancaria is null then jsonb_build_object('nome', 'CPF não informado', 'descricao', 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Caso essa informação esteja ausente, realize a correção e envie na próxima janela de remessa de dados.') 
			when co_tipo_status_matricula_programa_atual between 200 and 305 then jsonb_build_object(no_tipo_status_matricula_programa, ds_tipo_status_matricula_programa) 
			when tcinel.lista_criterios is not null then tcinel.detalhamento_criterios
			when tciind.lista_criterios is not null then tciind.detalhamento_criterios
			when co_avaliacao_elegibilidade_matricula is null then jsonb_build_object('nome','Não processada', 'descricao','Matrícula cancelada não processada ou os dados fornecidos são insuficientes para o processo de avaliação')
			else null
		end as ds_detalhamento
	from sgp.tb_matricula_sgp
	left join avaliacao_elegibilidade using (co_matricula_sgp)
	left join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	left join tcis_inelegibilidade tcinel using(co_matricula_sgp)
	left join tcis_indefinido tciind using(co_matricula_sgp)
	left join pagamento.tb_tipo_status_matricula_programa ttsmp on co_tipo_status_matricula_programa_atual = co_tipo_status_matricula_programa
	left join parcelas_matriculas using(co_matricula_programa)
	left join parcelas using(co_parcela)
	left join pendencias_bancarias pb using(co_parcela)
	left join pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib using(co_tipo_pendencia_instituicao_bancaria)
)
```