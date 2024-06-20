```
with
frequencias as (
	select 
		tm.co_pessoa,
		tm.co_matricula,
		tm.co_serie_ano,
		tm.st_matricula_prazo_programa,
		tfmm.co_frequencia_mensal_matricula,
		tfmm.nu_ano_mes_referencia,
		tfmm.co_tipo_justificativa_suspensao_aula,
		qt_horas_letivas_ofertadas_periodo,
		qt_horas_letivas_presentes_periodo,
		(qt_horas_letivas_presentes_periodo/NULLIF(tfmm.qt_horas_letivas_ofertadas_periodo, 0)) as 
		pc_frequencia,
		co_estudante_programa,
		tep.dt_ingresso_programa,
		tep.co_tipo_status_estudante_programa,
		sg_uf,no_municipio,tue.co_rede,tr.no_instituicao as no_rede,
		case 
			when co_estudante_programa is not null and co_serie_ano between 25 and 38 and st_matricula_prazo_programa = true and (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1) then true
			else false
		end as st_matricula_elegivel,
		case
			when (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1) then true
			else  false
		end as st_matricula_valida
	from academico.tb_matricula tm 
	left join academico.tb_frequencia_mensal_matricula tfmm on tfmm.co_matricula = tm.co_matricula
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao  
	join institucional.tb_instituicao tr on tue.co_rede = tr.co_instituicao
	left join endereco.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
	left join programa.tb_estudante_programa tep on tm.co_pessoa = tep.co_pessoa
	left join endereco.tb_uf tuf on tr.co_uf = tuf.co_uf
--	where (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1)	
)
select count(distinct co_matricula)
from frequencias
where st_matricula_elegivel = True
--todas 8.291.951
--serie ano
```