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
