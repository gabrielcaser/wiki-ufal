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

<h3> Quantidade de Elegíveis após Agosto</h3>

```
with 
elegiveis_antigos as(
	select count(distinct co_pessoa)
	from pagamento.tb_matricula_programa tmp 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	where dt_ingresso_programa < '20240801' and co_tipo_status_matricula_programa_atual = 101
)
select count(distinct co_pessoa)
from pagamento.tb_matricula_programa tmp 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
left join elegiveis_antigos ea using(co_pessoa)
where dt_ingresso_programa >= '20240801' and co_tipo_status_matricula_programa_atual = 101
and ea.co_pessoa is null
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

<h3> Quantidade de Elegíveis até Junho 2024 </h3>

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

<h3> Quantidade de Matrículas Válidas </h3>

```
select sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede,count(1) 
from elegibilidade.mv_elegibilidade_matricula mem
where st_matricula_valida = true 
group by sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede;
```

<h3> Quantidade de Estudantes Elegíveis </h3>

```
with 
indices as (
	select unnest(array[2,223233,223265,14,223234,3,223235,6,223236,1899,1944,2074,2100,2145,2165,2167,2271,16,223227,223238,10,223240,27,223237,18,223241,5420,5533,5542,5573,26,223229,223243,223268,549,577,588,603,624,644,676,685,689,8,223244,223270,2384,2474,2477,2531,2605,2737,2765,2877,2903,3089,3122,17,223223,223231,223232,
223245,223248,223262,223269,223271,223287,5150,24,223246,25,223247,197,5,223249,223273,1357,1462,12,223250,223266,223274,1517,1670,13,223230,223251,223275,223281,9,223252,223276,21,223272,223277,223299,3207,3214,3215,3239,3257,3259,3262,19,223224,223225,223226,223228,223253,223264,223267,223279,223283,
223288,11,223254,223280,1,223255,4,223256,223282,4639,4676,4687,4835,4855,4944,4959,5003,5019,5075,5096,23,223242,223257,223261,223278,223286,4394,22,223239,223259,223285,15,223258,223284,3315,3359,3430,3526,3626,3639,3641,3653,3707,3751,3829,3842,3859,3880,3901,3918,20,223260,7,223263]) 
as co_rede,
	generate_series(1,167) as ordem
),
elegibilidade_estudante as(
	select 
		distinct on (co_pessoa,co_uf,co_rede) 
		co_pessoa,
		co_uf,
		sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede,
		case 
			when no_situacao = 'Elegível' then 1
			when no_situacao = 'Elegível (pendência bancária)' then 2
			when no_situacao = 'Elegibilidade indefinida' then 3
			else 4
		end as situacao
	from elegibilidade.mv_elegibilidade_matricula mem
	order by co_pessoa,co_uf,co_rede,situacao
)
select sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede, qtd from indices
left join (
	select sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede,count(distinct co_pessoa) as qtd
	from elegibilidade_estudante
	where situacao = 1
	group by sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede
)as subquery using(co_rede)
order by ordem;
```

<h3> Quantidade de Estudantes Elegíveis até Junho 2024 </h3>

```
with 
indices as (
	select unnest(array[2,223233,223265,14,223234,3,223235,6,223236,1899,1944,2074,2100,2145,2165,2167,2271,16,223227,223238,10,223240,27,223237,18,223241,5420,5533,5542,5573,26,223229,223243,223268,549,577,588,603,624,644,676,685,689,8,223244,223270,2384,2474,2477,2531,2605,2737,2765,2877,2903,3089,3122,17,223223,223231,223232,
223245,223248,223262,223269,223271,223287,5150,24,223246,25,223247,197,5,223249,223273,1357,1462,12,223250,223266,223274,1517,1670,13,223230,223251,223275,223281,9,223252,223276,21,223272,223277,223299,3207,3214,3215,3239,3257,3259,3262,19,223224,223225,223226,223228,223253,223264,223267,223279,223283,
223288,11,223254,223280,1,223255,4,223256,223282,4639,4676,4687,4835,4855,4944,4959,5003,5019,5075,5096,23,223242,223257,223261,223278,223286,4394,22,223239,223259,223285,15,223258,223284,3315,3359,3430,3526,3626,3639,3641,3653,3707,3751,3829,3842,3859,3880,3901,3918,20,223260,7,223263]) 
as co_rede,
	generate_series(1,167) as ordem
),
elegiveis_antigos as (
	select co_pessoa,sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr using(co_rede)
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede, qtd from indices
left join (
	select sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede, count(distinct co_pessoa) as qtd
	from elegiveis_antigos
	group by sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede
)as subquery using(co_rede)
order by ordem;
```

<h3> Quantidade de Estudantes em Agosto </h3>

```
with 
indices as (
	select unnest(array[2,223233,223265,14,223234,3,223235,6,223236,1899,1944,2074,2100,2145,2165,2167,2271,16,223227,223238,10,223240,27,223237,18,223241,5420,5533,5542,5573,26,223229,223243,223268,549,577,588,603,624,644,676,685,689,8,223244,223270,2384,2474,2477,2531,2605,2737,2765,2877,2903,3089,3122,17,223223,223231,223232,
223245,223248,223262,223269,223271,223287,5150,24,223246,25,223247,197,5,223249,223273,1357,1462,12,223250,223266,223274,1517,1670,13,223230,223251,223275,223281,9,223252,223276,21,223272,223277,223299,3207,3214,3215,3239,3257,3259,3262,19,223224,223225,223226,223228,223253,223264,223267,223279,223283,
223288,11,223254,223280,1,223255,4,223256,223282,4639,4676,4687,4835,4855,4944,4959,5003,5019,5075,5096,23,223242,223257,223261,223278,223286,4394,22,223239,223259,223285,15,223258,223284,3315,3359,3430,3526,3626,3639,3641,3653,3707,3751,3829,3842,3859,3880,3901,3918,20,223260,7,223263]) 
as co_rede,
	generate_series(1,167) as ordem
),
elegiveis_antigos as (
	select co_pessoa,sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr using(co_rede)
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select sg_uf,no_municipio,co_rede,no_dependencia_administrativa,no_rede, qtd from indices
left join (
	select tuf.sg_uf,tm.no_municipio,tr.co_rede,tda.no_dependencia_administrativa,tr.no_rede, count(distinct co_pessoa) as qtd
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	left join elegiveis_antigos ea using(co_pessoa)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr on tr.co_rede = tue.co_rede
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 2 and st_elegivel = true
	and ea.co_pessoa is null
	group by tuf.sg_uf,tm.no_municipio,tr.co_rede,tda.no_dependencia_administrativa,tr.no_rede
)as subquery using(co_rede)
order by ordem;
```

<h1> Secretarias Estaduais </h1>

<h3> Quantidade de Matrículas Válidas </h3>

```
select sg_uf,no_rede,count(1) 
from elegibilidade.mv_elegibilidade_matricula mem
where st_matricula_valida = true and no_rede ilike 'Secretaria Estadual%'
group by sg_uf,no_municipio_rede,co_rede,no_dependencia_administrativa,no_rede;
```

<h3> Quantidade de Elegíveis </h3>

```
with 
indices as (
	select unnest(array[2,14,3,6,16,10,27,18,26,8,17,24,25,5,12,13,9,21,19,11,1,4,23,22,15,20,7]) as co_rede,
	generate_series(1,27) as ordem
),
elegibilidade_estudante as(
	select 
		distinct on (co_pessoa,co_uf,co_rede) 
		co_pessoa,
		co_uf,
		sg_uf,co_rede,no_rede,
		case 
			when no_situacao = 'Elegível' then 1
			when no_situacao = 'Elegível (pendência bancária)' then 2
			when no_situacao = 'Elegibilidade indefinida' then 3
			else 4
		end as situacao
	from elegibilidade.mv_elegibilidade_matricula mem
	order by co_pessoa,co_uf,co_rede,situacao
)
select sg_uf,no_rede, qtd from indices
left join (
	select sg_uf,co_rede,no_rede,count(distinct co_pessoa) as qtd
	from elegibilidade_estudante
	where situacao = 1
	group by sg_uf,co_rede,no_rede
)as subquery using(co_rede)
order by ordem;
```

<h3> Quantidade de Elegíveis até Junho </h3>

```
with 
indices as (
	select unnest(array[2,14,3,6,16,10,27,18,26,8,17,24,25,5,12,13,9,21,19,11,1,4,23,22,15,20,7]) as co_rede,
	generate_series(1,27) as ordem
),
elegiveis_antigos as (
	select co_pessoa,sg_uf,co_rede,no_rede
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr using(co_rede)
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select sg_uf,co_rede,no_rede, qtd from indices
left join (
	select sg_uf,co_rede,no_rede, count(distinct co_pessoa) as qtd
	from elegiveis_antigos
	group by sg_uf,co_rede,no_rede
)as subquery using(co_rede)
order by ordem;
```

<h3> Elegíveis a partir de Agosto </h3>

```
with 
indices as (
	select unnest(array[2,14,3,6,16,10,27,18,26,8,17,24,25,5,12,13,9,21,19,11,1,4,23,22,15,20,7]) 
as co_rede,
	generate_series(1,27) as ordem
),
elegiveis_antigos as (
	select co_pessoa,sg_uf,co_rede,no_rede
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr using(co_rede)
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 1 and st_elegivel = true
)
select sg_uf,co_rede,no_rede, qtd from indices
left join (
	select tuf.sg_uf,tr.co_rede,tr.no_rede, count(distinct co_pessoa) as qtd
	from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	left join elegiveis_antigos ea using(co_pessoa)
	join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
	join sgp.tb_rede tr on tr.co_rede = tue.co_rede
	left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
	left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
	join sgp.tb_dependencia_administrativa tda using(co_dependencia_administrativa)
	where co_registro_execucao_elegibilidade = 2 and st_elegivel = true
	and ea.co_pessoa is null
	group by tuf.sg_uf,tr.co_rede,tr.no_rede
)as subquery using(co_rede)
order by ordem;
```
