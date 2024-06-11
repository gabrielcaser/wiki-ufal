<h1>Análise Geral</h1>

<h3>Árvore de Elegibilidade</h3>

![arvore_elegibilidade](uploads/edca0dab41ea205898b545f9ed12decb/arvore_elegibilidade.png)


<h2>Número de estudantes</h2>

``` 
select count(co_pessoa) from pessoa.tb_estudante; 
```

<h3>Número de estudantes com matrícula</h3>

```
select count(distinct co_pessoa) 
from pessoa.tb_estudante 
join academico.tb_matricula using(co_pessoa);
```
<h3>Número de estudantes sem matrícula</h3>

```
select count(distinct co_pessoa) 
from pessoa.tb_estudanteleft join academico.tb_matricula using(co_pessoa) 
where co_matricula is null;
```

<h3>Número de estudantes no programa </h3>

```
select count(1) from programa.tb_estudante_programa;
```

<h3>Número de estudantes ativos no programa</h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_programa tep 
where co_tipo_status_estudante_programa = 1;
```

<h3>Número de estudantes inativos no programa</h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_programa tep 
where co_tipo_status_estudante_programa <> 1;
```

<h3>Número de estudantes no programa elegíveis </h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
    and st_atual_parcela in (1, 2, 3, 20, 22, 4);
```

<h3>Número de estudantes no programa elegíveis com pendência</h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
    and st_atual_parcela in (91, 488, 489, 1432, 152, 122);
```

<h3>Número de estudantes no programa com elegibilidade indefinida </h3>

```
select count(distinct co_pessoa)
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
    and st_atual_parcela in (11, 29, 40, 99, 490);
```

<h3> Número de estudantes no programa inelegíveis por óbito identificado pela Caixa </h3>

```
select count(distinct co_pessoa)
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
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
    and st_atual_parcela =12 ;
```

<h3> Número de estudantes fora do programa </h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_nao_elegivel_programa tenep 
left join programa.tb_estudante_programa tep using(co_pessoa) 
where co_estudante_programa is null;
```

<h3> Estudantes fora do programa com elegibilidade indefinida </h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_nao_elegivel_programa tnep 
left join programa.tb_estudante_programa tep using(co_pessoa) 
where 
 co_estudante_programa is null
 and tnep.dt_avaliacao_elegibilidade = (
   select max(dt_avaliacao_elegibilidade) 
   from programa.tb_estudante_nao_elegivel_programa tenep2 
   where tnep.co_estudante_nao_elegivel_programa = tenep2.co_estudante_nao_elegivel_programa)
 and co_tipo_motivo_inelegibilidade in (5, 6, 7, 10);
```

<h3>Estudantes Fora do Programa Não Elegíveis</h3>

```
select count(distinct co_pessoa) 
from programa.tb_estudante_nao_elegivel_programa tnep
left join programa.tb_estudante_programa tep using(co_pessoa) 
where
  co_estudante_programa is null  
  and co_tipo_motivo_inelegibilidade in (1, 2, 3, 4, 8, 9)  
  and co_pessoa not in 
    (
      select distinct co_pessoa 
      from programa.tb_estudante_nao_elegivel_programa tnep 
      left join programa.tb_estudante_programa tep using(co_pessoa)    
      where 
        co_estudante_programa is null 
        and tnep.dt_avaliacao_elegibilidade = (
           select max(dt_avaliacao_elegibilidade) 
           from programa.tb_estudante_nao_elegivel_programa tenep2 
           where tnep.co_estudante_nao_elegivel_programa = tenep2.co_estudante_nao_elegivel_programa)
        and co_tipo_motivo_inelegibilidade in (5, 6, 7, 10) 
    );
```

---
<h1> Análise por Estado </h1>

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
		select distinct on (co_pessoa,co_serie_ano) * 
		from academico.tb_matricula 
		where co_serie_ano between 25 and 38 
		order by co_serie_ano
	) as subquery) tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_instituicao ti using(co_instituicao)
join endereco.tb_uf te using(co_uf)
group by sg_uf;
```

<h3> Número de Estudantes Ativos no Programa </h3>

```
select sg_uf,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep 
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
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
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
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
select no_uf,count(distinct co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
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
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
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
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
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
