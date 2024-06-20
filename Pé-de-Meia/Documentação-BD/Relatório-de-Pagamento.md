```
with
parcelas as (
	select --distinct on(tep.co_estudante_programa,co_parcela)
		tm.co_pessoa,
		tm.co_matricula,
		tm.st_matricula_ativa,
		tm.co_instituicao,
		ti.no_instituicao,
		tue.co_rede as co_rede,
		tr.no_instituicao as no_rede,
		tmun.co_municipio,
		tmun.no_municipio,
		tuf.sg_uf,
		co_parcela,
		nu_ano_mes_competencia,
		st_atual_parcela,
		case 
			when tm.co_serie_ano between 25 and 38 then 1
			else 2
		end as prioridade
	from academico.tb_matricula tm
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao  
	join institucional.tb_instituicao tr on tue.co_rede = tr.co_instituicao
	left join endereco.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
	left join endereco.tb_uf tuf on tr.co_uf = tuf.co_uf
	join programa.tb_estudante_programa tep on tm.co_pessoa = tep.co_pessoa
	join programa.tb_parcela tp on tep.co_estudante_programa = tp.co_estudante_programa
	order by tep.co_estudante_programa,co_parcela,prioridade
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_parcela) from parcelas m
where nu_ano_mes_competencia = '202404' --and st_atual_parcela = 20
group by sg_uf,no_municipio,co_rede,no_rede
```