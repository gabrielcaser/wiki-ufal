<h3> Número de estudantes duplicados por UF </h3>

```
select sg_uf, count(co_pessoa) from (
	select co_pessoa,sg_uf,count(distinct co_matricula)
	from programa.vw_matricula_programa vmp
	where st_matricula_valida --and st_elegibilidade = 1 and st_matricula_elegivel = True
	group by co_pessoa,sg_uf
	having count(distinct co_matricula) > 1
) as subquery
group by sg_uf
order by sg_uf
```

<h3> Número de estudantes duplicados por UF com apenas uma matrícula elegível </h3>
```
with 
duplicados as (
	select co_pessoa,count(distinct co_matricula) from programa.vw_matricula_programa vmp 
	where st_matricula_valida 
	group by co_pessoa
	having count(distinct co_matricula)>1
)
select sg_uf, count(co_pessoa) from (
	select vmp.co_pessoa,sg_uf,count(distinct co_matricula)
	from programa.vw_matricula_programa vmp
	join duplicados d on vmp.co_pessoa = d.co_pessoa
	where st_matricula_valida and st_elegibilidade = 1 and st_matricula_elegivel
	group by vmp.co_pessoa,sg_uf
	having count(distinct co_matricula) = 1
) as subquery
group by sg_uf
order by sg_uf
```

<h3> Número de estudantes duplicados por rede</h3>

```
with 
indices as (
  select unnest(array[2,14,223235,3,223236,6,2271,223238,223227,16,223240,10,27,223237,223241,18,223243,26,223229,588,685,644,223244,8,2477,223271,223245,3122,17,223223,2737,2605,223262,223231,223246,24,25,223247,5,223249,12,223250,13,1670,223251,1517,223230,9,21,3214,223253,223224,19,3207,223228,3239,11,223254,1,223256,4,223242,23,223257,5096,223261,4944,22,223259,223239,223258,15,3359,3829,3707,3842,20,3859,223260,7,223263]) as co_rede,
	generate_series(1,81) as ordem
)
select * from indices
left join (
	select sg_uf,no_municipio,co_rede,no_rede, count(co_pessoa) from (
		select co_pessoa,sg_uf,no_municipio,co_rede,no_rede,count(distinct co_matricula)
		from programa.vw_matricula_programa vmp
		where st_matricula_valida --and st_elegibilidade = 1 and st_matricula_elegivel = True
		group by co_pessoa,sg_uf,no_municipio,co_rede,no_rede
		having count(distinct co_matricula) > 1
	)as subquery
	group by sg_uf,no_municipio,co_rede,no_rede
	order by sg_uf
) as subsub using(co_rede)
order by ordem;

```