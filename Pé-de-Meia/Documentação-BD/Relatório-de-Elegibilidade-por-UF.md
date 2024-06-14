<h3> Número de Estudantes Matriculados</h3>

```
select sg_uf,count(1) from(
	select distinct on(co_pessoa) co_pessoa,sg_uf
	from academico.tb_matricula tm 
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao
	join endereco.tb_uf te using(co_uf)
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
		select distinct on (co_pessoa,co_serie_ano,st_matricula_ativa,st_matricula_prazo_programa) * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by st_matricula_ativa desc, st_matricula_prazo_programa desc, co_serie_ano
	) as subquery) tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
where co_tipo_status_estudante_programa = 1
group by sg_uf;
```

<h3> Número de Estudantes Elegíveis sem pendência </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
where 
  co_tipo_status_estudante_programa <> 99  
  and 
  ( 
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max 
      FROM programa.tb_parcela tp2
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante)  
    )  
    and st_atual_parcela in (1, 2, 3, 20, 22, 4)
   group by sg_uf;
```

<h3> Número de Estudantes Elegíveis com pendência </h3>

```
select no_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
where   
  co_tipo_status_estudante_programa <> 99 
  and 
  (  
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max   
      FROM programa.tb_parcela tp2   
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante) 
    )  
    and st_atual_parcela in (91, 488, 489, 1432, 152, 122)
   group by no_uf;
```

<h3> Número de Estudantes com Elegibilidade Indefinida </h3>

```
select no_uf,count(distinct co_pessoa)
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
where   
  co_tipo_status_estudante_programa <> 99 
  and 
  (  
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max   
      FROM programa.tb_parcela tp2   
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante) 
    )
    and st_atual_parcela in (11, 29, 40, 99, 490)
   group by no_uf;
```

<h3> Número de Estudantes Inelegíveis por Óbito </h3>

```
select no_uf,count(distinct co_pessoa)
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
where   
  co_tipo_status_estudante_programa <> 99  
  and 
  (  
    tpar.nu_ano_mes_competencia IN 
    ( 
      SELECT max(tp2.nu_ano_mes_competencia) AS max   
      FROM programa.tb_parcela tp2   
      WHERE tpar.nu_cpf_estudante = tp2.nu_cpf_estudante) 
    )
    and st_atual_parcela =12 
  group by no_uf;

```
