<h1> View Matrículas</h1>

```
create view matriculas as 
with 
estudantes_nao_elegiveis as(
	select distinct on(co_pessoa)
		co_pessoa,
		co_estudante_nao_elegivel_programa,
		co_tipo_motivo_inelegibilidade,
		dt_avaliacao_elegibilidade,
		case 
			when co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9) then 'não elegível'
			when co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) then 'elegibilidade indefinida'
		end as st_inelegibilidade,
		case 
			when co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9) then 1
			when co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) then 2
		end as prioridade
	from programa.tb_estudante_nao_elegivel_programa tenep
	order by co_pessoa,dt_avaliacao_elegibilidade desc, prioridade asc
),
situacao_bancaria as (
	select distinct on (co_estudante_programa) 
		co_estudante_programa,
		st_atual_parcela,
		case 
			when st_atual_parcela in (1, 2, 3, 20, 22, 4) then 'sem pendência'
			when st_atual_parcela in (91, 488, 489, 1432, 152, 122) then 'com pendencia'
			when st_atual_parcela in (11, 29, 40, 99, 490) then 'indefinida'
			when st_atual_parcela = 12 then 'óbito'
		end as st_bancaria,
		nu_ano_mes_competencia
	from programa.tb_parcela
	order by co_estudante_programa,nu_ano_mes_competencia desc
)
	select 
		tm.co_pessoa,
		tm.co_matricula,
		tm.co_serie_ano,
		tm.st_matricula_ativa,
		tm.st_matricula_prazo_programa,
		case
			when (st_matricula_ativa = true or co_tipo_justificativa_desmatricula <> 1) then true
			else  false
		end as st_matricula_valida, -- matricula que nao foi cancelada por motivo 1
		tm.co_instituicao,
		ti.no_instituicao,
		tfmm.co_frequencia_mensal_matricula,
		tfmm.nu_ano_mes_referencia,
		tue.co_rede as co_rede,
		tue.nu_inep,
		tr.no_instituicao as no_rede,
		tmun.co_municipio,
		tmun.no_municipio,
		tuf.sg_uf,
		tuf.co_uf,
		case 
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'sem pendência' then 1 --'elegível'
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'com pendência' then 3--'elegível com pendência'
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'indefinida' then 4--'elegibilidade indefinida'
			when co_tipo_status_estudante_programa is not null and st_bancaria = 'óbito' then 2 --'não elegível'
			when co_tipo_status_estudante_programa <> 1 then 2 --'não elegível'
			when tep.co_estudante_programa is null and st_inelegibilidade = 'não elegível' then 2--'não elegível'
			when tep.co_estudante_programa is null and st_inelegibilidade = 'elegibilidade indefinida' then 4--'elegibilidade indefinida'
			when tep.co_estudante_programa is null and co_estudante_nao_elegivel_programa is null then 5 -- matrícula não avaliada
			else 0
		end as st_elegibilidade,
		co_tipo_status_estudante_programa,
		co_tipo_motivo_inelegibilidade,
		dt_avaliacao_elegibilidade,
		case 
			when tep.co_estudante_programa is not null and co_serie_ano between 25 and 38 and st_matricula_prazo_programa = true and (st_matricula_ativa = true or co_tipo_justificativa_desmatricula <> 1) then true
			else false
		end as st_matricula_elegivel
	from academico.tb_matricula tm
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao  
	join institucional.tb_instituicao tr on tue.co_rede = tr.co_instituicao
	left join endereco.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
	left join endereco.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join programa.tb_estudante_programa tep on tm.co_pessoa = tep.co_pessoa
	left join estudantes_nao_elegiveis tenep on tm.co_pessoa = tenep.co_pessoa
	left join situacao_bancaria p on tep.co_estudante_programa = p.co_estudante_programa
	left join academico.tb_frequencia_mensal_matricula tfmm on tm.co_matricula = tfmm.co_matricula
	order by co_pessoa, st_elegibilidade;
```

<h3> CTE para consulta </h3>

```
with 
estudantes_nao_elegiveis as(
	select distinct on(co_pessoa)
		co_pessoa,
		co_estudante_nao_elegivel_programa,
		co_tipo_motivo_inelegibilidade,
		dt_avaliacao_elegibilidade,
		case 
			when co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9) then 'não elegível'
			when co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) then 'elegibilidade indefinida'
		end as st_inelegibilidade,
		case 
			when co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9) then 1
			when co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) then 2
		end as prioridade
	from programa.tb_estudante_nao_elegivel_programa tenep
	order by co_pessoa,dt_avaliacao_elegibilidade desc, prioridade asc
),
situacao_bancaria as (
	select distinct on (co_estudante_programa) 
		co_estudante_programa,
		st_atual_parcela,
		case 
			when st_atual_parcela in (1, 2, 3, 20, 22, 4) then 'sem pendência'
			when st_atual_parcela in (91, 488, 489, 1432, 152, 122) then 'com pendencia'
			when st_atual_parcela in (11, 29, 40, 99, 490) then 'indefinida'
			when st_atual_parcela = 12 then 'óbito'
		end as st_bancaria,
		nu_ano_mes_competencia
	from programa.tb_parcela
	order by co_estudante_programa,nu_ano_mes_competencia desc
),
matriculas as (
	select 
		tm.co_pessoa,
		tm.co_matricula,
		tm.co_serie_ano,
		tm.st_matricula_ativa,
		tm.st_matricula_prazo_programa,
		tm.co_instituicao,
		ti.no_instituicao,
		tue.co_rede as co_rede,
		tue.nu_inep,
		tr.no_instituicao as no_rede,
		tmun.co_municipio,
		tmun.no_municipio,
		tuf.sg_uf,
		tuf.co_uf,
		case 
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'sem pendência' then 1 --'elegível'
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'com pendência' then 3--'elegível com pendência'
			when co_tipo_status_estudante_programa = 1 and st_bancaria = 'indefinida' then 4--'elegibilidade indefinida'
			when co_tipo_status_estudante_programa is not null and st_bancaria = 'óbito' then 2 --'não elegível'
			when co_tipo_status_estudante_programa <> 1 then 2 --'não elegível'
			when tep.co_estudante_programa is null and st_inelegibilidade = 'não elegível' then 2--'não elegível'
			when tep.co_estudante_programa is null and st_inelegibilidade = 'elegibilidade indefinida' then 4--'elegibilidade indefinida'
			when tep.co_estudante_programa is null and co_estudante_nao_elegivel_programa is null then 5 -- matrícula não avaliada
			else 0
		end as st_elegibilidade,
		co_tipo_status_estudante_programa,
		co_tipo_motivo_inelegibilidade,
		dt_avaliacao_elegibilidade,
		case 
			when tep.co_estudante_programa is not null and co_serie_ano between 25 and 38 and st_matricula_prazo_programa = true and (st_matricula_ativa = true  or co_tipo_justificativa_desmatricula <> 1) then true
			else false
		end as st_matricula_elegivel,
		case
			when (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1) then true
			else  false
		end as st_matricula_valida -- matricula que nao foi cancelada por motivo 1
	from academico.tb_matricula tm
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao  
	join institucional.tb_instituicao tr on tue.co_rede = tr.co_instituicao
	left join endereco.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
	left join endereco.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join programa.tb_estudante_programa tep on tm.co_pessoa = tep.co_pessoa
	left join estudantes_nao_elegiveis tenep on tm.co_pessoa = tenep.co_pessoa
	left join situacao_bancaria p on tep.co_estudante_programa = p.co_estudante_programa
	order by co_pessoa,st_elegibilidade
)
```

<h3> Número de matrículas por rede</h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(1) from matriculas m
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de matrículas ativas por rede</h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(1) from matriculas m
where m.st_matricula_ativa=true
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes únicos matriculados por rede</h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes únicos com matrícula ativa por rede</h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.st_matricula_ativa=true
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes elegíveis </h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.status = 'elegível'
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes não elegíveis </h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.status = 'não elegível'
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes com elegibilidade indefinida</h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.status = 'elegibilidade indefinida'
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes elegíveis com pendência </h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.status = 'elegível com pendência'
group by sg_uf,no_municipio,co_rede,no_rede;
```

<h3> Número de estudantes por motivo de inelegibilidade </h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
select sg_uf,no_municipio,co_rede,no_rede, count(distinct co_pessoa) from matriculas m
where m.status = 'não elegível' and co_tipo_motivo_inelegibilidade = 4
group by sg_uf,no_municipio,co_rede,no_rede
```

<h3> Para emparelhar resultados englobando resultados 0 </h3>

```
with 
estudantes_nao_elegiveis as(
	...
),
parcelas as (
	...	
),
matriculas as (
	...
)
,
indices as (
	select unnest(array[1,2,3,14,15,16,17,18,19,20,21,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,43,45,62,67,69,70,71,74]) as co_serie_ano,
	generate_series(1,37) as ordem
)
select * from indices
left join (
	select co_serie_ano,count(1) from matriculas
	where st_matricula_elegivel 
	group by co_serie_ano
) as subquery using(co_serie_ano)
order by ordem
```



