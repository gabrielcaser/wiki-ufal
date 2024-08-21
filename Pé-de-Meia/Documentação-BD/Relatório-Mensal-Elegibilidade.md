<h1> Brasil </h1>

<h3> Número de matriculas </h1>

```
select count(1) from sgp.tb_matricula_sgp;
```

<h3> Número de matriculas validas </h3> 

```
select count(1) from sgp.tb_matricula_sgp 
where st_matricula_ativa = true or (st_matricula_ativa = false and co_tipo_justificativa_desmatricula <> 1);
```

<h3> Número de matriculas ativas </h3>

```
select count(1) from sgp.tb_matricula_sgp 
where st_matricula_ativa = true;
```

<h3>número de estudantes </h3>

```
select count(1) from sgp.tb_estudante;
```

<h3> Número de estudantes com matricula </h3>

```
select count(distinct co_pessoa) from sgp.tb_estudante
join sgp.tb_matricula_sgp tms using(co_pessoa);
```

<h3> número de estudantes sem matricula </h3>

```
select count(distinct co_pessoa) from sgp.tb_estudante
left join sgp.tb_matricula_sgp tms using(co_pessoa)
where co_matricula_sgp  is null;
```

<h3> Número de estudantes com matricula ativa </h3>

```
select count(distinct co_pessoa) from sgp.tb_estudante
join sgp.tb_matricula_sgp tms using(co_pessoa)
where st_matricula_ativa = true;
```

<h3> Número de matrículas por situação no programa </h3>

```
select no_situacao,count(1) from elegibilidade.mv_elegibilidade_matricula mem
group by no_situacao ;
```

<h3> Número de estudantes por situação no programa </h3>

```
with 
elegibilidade_estudante as(
	select 
		distinct on (co_pessoa) 
		co_pessoa,
		case 
			when no_situacao = 'Elegível' then 1
			when no_situacao = 'Elegível (pendência bancária)' then 2
			when no_situacao = 'Elegibilidade indefinida' then 3
			else 4
		end as situacao
	from elegibilidade.mv_elegibilidade_matricula mem
	order by co_pessoa,situacao
)
select situacao,count(1) from elegibilidade_estudante
group by situacao;
```

<h1> Estados </h1>

<h3> Quantidade de Matriculas Válidas </h3>

```
select sg_uf,count(1) 
from elegibilidade.mv_elegibilidade_matricula mem
where st_matricula_valida
group by sg_uf;
```

<h3> Quantidade de Estudantes por Situação por Estado </h3>

```
with 
indices as (
	select unnest(array[12,27,13,16,29,23,53,32,52,21,31,50,51,15,25,26,22,41,33,24,11,14,43,42,28,35,17]) as co_uf,
	generate_series(1,27) as ordem
),
elegibilidade_estudante as(
	select 
		distinct on (co_pessoa,co_uf) 
		co_pessoa,
		co_uf,
		sg_uf,
		case 
			when no_situacao = 'Elegível' then 1
			when no_situacao = 'Elegível (pendência bancária)' then 2
			when no_situacao = 'Elegibilidade indefinida' then 3
			else 4
		end as situacao
	from elegibilidade.mv_elegibilidade_matricula mem
	order by co_pessoa,co_uf,situacao
)
select sg_uf, qtd from indices
left join (
	select sg_uf,co_uf,count(distinct co_pessoa) as qtd
	from elegibilidade_estudante
	where situacao = 4
	group by sg_uf,co_uf
)as subquery using(co_uf)
order by ordem;
```

<h3> Quantidade de Elegíveis até Junho 2024

```
with elegiveis_antigos as (
	select co_pessoa,sg_uf from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_uf using(co_uf)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select sg_uf, count(distinct co_pessoa) from elegiveis_antigos
group by sg_uf;
```

<h3> Quantidade de Elegíveis em Agosto 2024 </h3>

```
with elegiveis_antigos as (
	select co_pessoa,sg_uf from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_uf using(co_uf)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select tuf.sg_uf, count(distinct co_pessoa) 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
left join elegiveis_antigos ea using(co_pessoa)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_uf tuf using(co_uf)
where co_registro_execucao_elegibilidade = 2 and st_elegivel = true
and ea.co_pessoa is null
group by tuf.sg_uf;
```

<h3> Quantidade de Parcelas Geradas no Mês </h3>

```
select sg_uf,count(1) from pagamento.tb_parcela tp
join pagamento.tb_parcela_matricula_programa using(co_parcela)
join pagamento.tb_matricula_programa using(co_matricula_programa)
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_uf tuf using(co_uf)
where tp.created_at > '20240801'
group by sg_uf;
```

<h3> Quantidade de Parcelas Bloqueadas no Mês </h3>

```
select sg_uf,count(1) from pagamento.tb_parcela tp
join pagamento.tb_parcela_matricula_programa using(co_parcela)
join pagamento.tb_matricula_programa using(co_matricula_programa)
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_uf tuf using(co_uf)
where co_tipo_status_atual_parcela = 106 and tp.created_at > '20240801'
group by sg_uf;
```

<h1> Redes </h1>

