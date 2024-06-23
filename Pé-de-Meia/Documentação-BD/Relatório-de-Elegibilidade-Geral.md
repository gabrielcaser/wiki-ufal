<h1>Análise Geral</h1>

<h3>Árvore de Elegibilidade</h3>

![elegibilidade](uploads/afcba92e8dcac1290577fa7cdaa01d06/elegibilidade.png)

<h1> View Matrícula Programa </h1>

```
create view programa.vw_matricula_programa as 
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
		qt_horas_letivas_ofertadas_periodo,
		qt_horas_letivas_presentes_periodo,
		(100*(qt_horas_letivas_presentes_periodo/NULLIF(tfmm.qt_horas_letivas_ofertadas_periodo, 0))) as pc_frequencia,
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
	order by co_pessoa,st_elegibilidade;
```
<h3> Número de Matrículas </h3>

```
select count(distinct co_matricula) from programa.vw_matricula_programa vmp;
```

<h3>Número de Estudantes</h3>

``` 
select count(distinct co_pessoa) from programa.vw_matricula_programa vmp;
```

<h3> Número de Matrículas Válidas </h3>

<p> matrículas não canceladas por informação incorreta (co_tipo_justificativa_desmatricula = 1) </p>

```
select count(distinct co_matricula) from programa.vw_matricula_programa vmp 
where st_matricula_valida = True;
```

<h3> Número de Estudantes com Matrículas Válidas </h3>

```
select count(distinct co_pessoa) from programa.vw_matricula_programa vmp 
where st_matricula_valida = True;
```

<h3> Número de Estudantes com n Matrículas Válidas </h3>

```
select count(1) from (
	select co_pessoa, count(distinct co_matricula) from programa.vw_matricula_programa vmp 
	where st_matricula_valida = true group by co_pessoa 
	having count(distinct co_matricula) = 1
)as subquery;
```

<h3>Número de Estudantes sem Matrícula</h3>

```
select count(distinct co_pessoa) 
from pessoa.tb_estudante left join academico.tb_matricula using(co_pessoa) 
where co_matricula is null;
```


<h3>Número de estudantes ativos no programa</h3>

```
select count(distinct co_pessoa) 
from programa.vw_matricula_programa vmp where co_tipo_status_estudante_programa = 1;
```

<h3>Número de matrículas válidas de estudantes ativos no programa</h3>

```
select count(distinct co_matricula) 
from programa.vw_matricula_programa vmp 
where co_tipo_status_estudante_programa = 1
and st_matricula_valida;
```

<!--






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
-->
