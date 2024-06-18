<h3> Número de matrículas ativas por estado </h3>

```
select sg_uf,count(1)
from academico.tb_matricula tm 
join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao
join endereco.tb_uf te using(co_uf)
where st_matricula_ativa = true
group by sg_uf
order by sg_uf;
```

<h3> Número de Estudantes Matriculados</h3>

```
select sg_uf,count(1) from(
	select distinct on(co_pessoa) co_pessoa,sg_uf
	from academico.tb_matricula tm 
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao
	join endereco.tb_uf te using(co_uf)
	where st_matricula_ativa = True
) as subquery
group by sg_uf
order by sg_uf;
```

<h3> Número de Estudantes no Programa </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join (
	select distinct on (co_pessoa) * 
	from (
		select distinct on (co_pessoa,co_serie_ano,st_matricula_ativa,st_matricula_prazo_programa) * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
group by sg_uf;
```

<h3> Número de Estudantes Ativos no Programa </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep 
join (
	select distinct on (co_pessoa) * 
	from (
		select * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) 
	tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
join endereco.tb_uf tuf on ti.co_uf = tuf.co_uf
where co_tipo_status_estudante_programa = 1
group by sg_uf
order by sg_uf;
```

<h3> Número de Estudantes no programa Elegíveis sem pendência </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (
	select distinct on (co_pessoa) * 
	from (
		select * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) 
	tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
where 
  co_tipo_status_estudante_programa = 1  
  and 
  ( 
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max 
      FROM programa.tb_parcela tp2
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante)  
    )  
    and st_atual_parcela in (1, 2, 3, 20, 22, 4)
   group by sg_uf
   order by sg_uf;
```

<h3> Número de Estudantes no programa Elegíveis com pendência </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (
	select distinct on (co_pessoa) * 
	from (
		select * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) 
	tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
where 
  co_tipo_status_estudante_programa = 1  
  and 
  ( 
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max 
      FROM programa.tb_parcela tp2
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante)  
    )  
    and st_atual_parcela in (91, 488, 489, 1432, 152, 122)
   group by sg_uf
   order by sg_uf;
```


<h3> Número de Estudantes no programa com Elegibilidade Indefinida </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (
	select distinct on (co_pessoa) * 
	from (
		select * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) 
	tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
where   
  co_tipo_status_estudante_programa = 1 
  and 
  (  
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max   
      FROM programa.tb_parcela tp2   
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante) 
    )
    and st_atual_parcela in (11, 29, 40, 99, 490)
   group by sg_uf
   order by sg_uf;
```

<h3> Número de Estudantes no programa Inelegíveis por Óbito </h3>

```
select no_uf,count(distinct tep.co_pessoa)
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (
	select distinct on (co_pessoa) * 
	from (
		select * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) 
	tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
where   
  co_tipo_status_estudante_programa = 1 
  and 
  (  
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max   
      FROM programa.tb_parcela tp2   
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante) 
    )
    and st_atual_parcela = 12 
  group by no_uf;

```

<h3> Estudantes no programa Inelegíveis </h3>

```
select sg_uf, count(1) from (
	select distinct on (tep.co_pessoa) tep.co_pessoa,sg_uf
	from programa.tb_estudante_programa tep
	join academico.tb_matricula tm on (tep.co_pessoa = tm.co_pessoa)
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join endereco.tb_uf tuf on ti.co_uf = tuf.co_uf
	where co_tipo_status_estudante_programa <> 1
) as suquery
group by sg_uf
order by sg_uf;
```

<h3> Estudantes fora do programa inelegíveis </h3>

```
select sg_uf, count(1) from (
	select distinct on (tnep.co_pessoa) tnep.co_pessoa, sg_uf
	from programa.tb_estudante_nao_elegivel_programa tnep
	join academico.tb_matricula tm on (tnep.co_pessoa = tm.co_pessoa)
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join endereco.tb_uf tuf on ti.co_uf = tuf.co_uf
	left join programa.tb_estudante_programa tep on tep.co_pessoa = tnep.co_pessoa 
	where
	  co_estudante_programa is null  
	  and co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9)  
	  and tnep.co_pessoa not in 
	    (
	      select distinct tnep.co_pessoa 
	      from programa.tb_estudante_nao_elegivel_programa tnep 
	      left join programa.tb_estudante_programa tep using(co_pessoa)    
	      where 
	        co_estudante_programa is null 
	        and tnep.dt_avaliacao_elegibilidade = (
	           select max(dt_avaliacao_elegibilidade) 
	           from programa.tb_estudante_nao_elegivel_programa tenep2 
	           where tnep.co_estudante_nao_elegivel_programa = tenep2.co_estudante_nao_elegivel_programa)
	        and co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) 
	    )
) as subquery
group by sg_uf
order by sg_uf;
``` 

<h3> Estudantes fora do programa com elegibilidade indefinida</h3>

```
select sg_uf, count(1) from (
	select distinct on (tnep.co_pessoa) tnep.co_pessoa, sg_uf
	from programa.tb_estudante_nao_elegivel_programa tnep 
	join academico.tb_matricula tm on (tnep.co_pessoa = tm.co_pessoa)
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join endereco.tb_uf tuf on ti.co_uf = tuf.co_uf
	left join programa.tb_estudante_programa tep on tep.co_pessoa = tnep.co_pessoa 
	where 
	 co_estudante_programa is null
	 and tnep.dt_avaliacao_elegibilidade = (
	   select max(dt_avaliacao_elegibilidade) 
	   from programa.tb_estudante_nao_elegivel_programa tenep2 
	   where tnep.co_estudante_nao_elegivel_programa = tenep2.co_estudante_nao_elegivel_programa)
	 and co_tipo_motivo_inelegibilidade in (5, 6, 7, 10)
) as subquery
group by sg_uf
order by sg_uf;
```

<h3> Estudantes por motivo de inelegibilidade Etapa Ensino não contemplada </h3>

```
select sg_uf, count(1) 
from programa.tb_estudante_nao_elegivel_programa tnep
left join programa.tb_estudante_programa tep using(co_pessoa)
join (
		select distinct on (co_pessoa) * from academico.tb_matricula 
		where co_serie_ano not between 25 and 38
	)tm on tnep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti on ti.co_instituicao = tm.co_instituicao
join endereco.tb_uf te using(co_uf)
where co_estudante_programa is null
and co_tipo_motivo_inelegibilidade = 2
group by sg_uf
order by sg_uf;
```

<h3> Estudantes por motivo de inelegibilidade idade </h3>

```
select sg_uf, count(1) from(
	select distinct on(tenep.co_pessoa) tenep.co_pessoa,sg_uf
	from programa.tb_estudante_nao_elegivel_programa tenep
	left join programa.tb_estudante_programa tep using(co_pessoa)
	join (
		select * 
		from academico.tb_matricula 
		order by co_pessoa,co_serie_ano
		) tm on tenep.co_pessoa = tm.co_pessoa
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join endereco.tb_uf tuf on ti.co_uf = tuf.co_uf
	where co_estudante_programa is null
	and co_tipo_motivo_inelegibilidade = 1
) as subquery
group by sg_uf
order by sg_uf;
```

