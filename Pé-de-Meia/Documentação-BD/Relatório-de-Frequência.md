<h3> Número de Frequências Registradas </h3>

```
select count(co_frequencia_mensal_matricula) 
from programa.vw_matricula_programa vmp;
```

<h3> Número de Frequências Registradas de Matrículas Válidas</h3>

```
select count(co_frequencia_mensal_matricula) 
from programa.vw_matricula_programa vmp
where st_matricula_valida = true;
```

<h3> Número de Frequências Registradas de Matrículas Válidas por Mês de Referência</h3>

```
select nu_ano_mes_referencia, count(co_frequencia_mensal_matricula) 
from programa.vw_matricula_programa vmp 
where st_matricula_valida = true
group by nu_ano_mes_referencia;
```

<h3> Número de Frequências Registradas de Matrículas Válidas com Frequência acima de 80%</h3>

```
select nu_ano_mes_referencia, count(co_frequencia_mensal_matricula) 
from programa.vw_matricula_programa vmp 
where st_matricula_valida = true
and pc_frequencia >= 80
group by nu_ano_mes_referencia;
````

<h3> Número de Frequências Registradas de Estudantes Elegíveis com Matrículas Válidas com Frequência acima de 80%</h3>

```
select nu_ano_mes_referencia, count(co_frequencia_mensal_matricula) 
from programa.vw_matricula_programa vmp 
where st_matricula_valida = true
and st_elegibilidade = 1
and pc_frequencia >= 80
group by nu_ano_mes_referencia;
````

<!--
```
with
frequencias as (
	select 
		tm.co_pessoa,
		tm.co_matricula,
		tm.co_serie_ano,
		tm.st_matricula_prazo_programa,
		tfmm.co_frequencia_mensal_matricula,
		tfmm.nu_ano_mes_referencia,
		tfmm.co_tipo_justificativa_suspensao_aula,
		qt_horas_letivas_ofertadas_periodo,
		qt_horas_letivas_presentes_periodo,
		(qt_horas_letivas_presentes_periodo/NULLIF(tfmm.qt_horas_letivas_ofertadas_periodo, 0)) as pc_frequencia,
		co_estudante_programa,
		tep.dt_ingresso_programa,
		tep.co_tipo_status_estudante_programa,
		sg_uf,no_municipio,tue.co_rede,tr.no_instituicao as no_rede,
		case 
			when co_estudante_programa is not null and co_serie_ano between 25 and 38 and st_matricula_prazo_programa = true and (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1) then true
			else false
		end as st_matricula_elegivel,
		case
			when (co_tipo_justificativa_desmatricula is null or co_tipo_justificativa_desmatricula <> 1) then true
			else  false
		end as st_matricula_valida
	from academico.tb_matricula tm 
	left join academico.tb_frequencia_mensal_matricula tfmm on tfmm.co_matricula = tm.co_matricula
	join institucional.tb_instituicao ti on tm.co_instituicao = ti.co_instituicao 
	join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao  
	join institucional.tb_instituicao tr on tue.co_rede = tr.co_instituicao
	left join endereco.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
	left join programa.tb_estudante_programa tep on tm.co_pessoa = tep.co_pessoa
	left join endereco.tb_uf tuf on tr.co_uf = tuf.co_uf
),
indices as (
  select unnest(array[2,223233,223265,14,223234,3,223235,6,223236,1899,1944,2074,2100,2165,2167,2271,16,223227,223238,10,223240,27,223237,18,223241,5420,5533,5542,5573,26,223229,223243,223268,549,577,588,603,624,644,676,685,689,8,223244,223270,2384,2474,2477,2531,2605,2737,2765,2877,2903,3089,3122,17,223223,223231,223232,223245,223248,223262,223269,223271,223287,5150,24,223246,25,223247,197,5,223249,223273,1357,1462,12,223250,223266,223274,1517,1670,13,223230,223251,223275,223281,9,223252,223276,21,223272,223277,223299,3207,3214,3215,3239,3257,3259,3262,19,223224,223225,223226,223228,223253,223264,223267,223279,223283,223288,11,223254,223280,1,223255,4,223256,223282,4639,4676,4687,4835,4855,4944,4959,5003,5019,5075,5096,23,223242,223257,223261,223278,223286,4394,22,223239,223259,223285,15,223258,223284,3315,3359,3430,3526,3626,3639,3641,3653,3707,3751,3829,3842,3859,3880,3901,3918,20,223260,7,223263]) as co_rede,
	generate_series(1,166) as ordem
)
select * from indices
left join (
	select sg_uf,no_municipio,co_rede,no_rede, count(1)
	from frequencias
	where nu_ano_mes_referencia = '202402'
	and st_matricula_elegivel
--	and pc_frequencia > 0.8
--	and co_tipo_justificativa_suspensao_aula = 8
	group by sg_uf,no_municipio,co_rede,no_rede
)  as subquery using (co_rede)
order by ordem
```
-->