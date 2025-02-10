- matriculas que não estão com 10 ou 11 e estão com 110

```
select co_pessoa,co_matricula_sgp,co_serie_ano,st_matricula_ativa,co_tipo_justificativa_desmatricula,
co_matricula_programa,co_tipo_status_matricula_programa_atual,dt_saida_programa,tmp.updated_at 
from sgp.tb_matricula_sgp tms join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_tipo_status_matricula_programa_atual = 110 and co_tipo_justificativa_desmatricula not in (10,11);
```
- contagem total de parcelas

```
select count(1) from pagamento.tb_parcela;--34.414.913
```

- contagem de parcelas no ultimo mes

```
select count(1) from pagamento.tb_parcela where created_at > (select (to_char(now(),'YYYY-MM')||'-01')::date);--3.615.793
```

- contagem de parcelas por tipo

```
select no_tipo_incentivo,co_grupo_criterio_inelegibilidade,nu_ano_mes_competencia,count(1) 
from pagamento.tb_parcela tp
join pagamento.tb_incentivo using(co_incentivo)
join pagamento.tb_tipo_incentivo tti using(co_tipo_incentivo) where tp.created_at > (select (to_char(now(),'YYYY-MM')||'-01')::date)
group by no_tipo_incentivo,co_grupo_criterio_inelegibilidade,nu_ano_mes_competencia;
```

- pessoas com conclusão: 3.051.797

```
select count(distinct co_pessoa) from pagamento.tb_matricula_programa tmp 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
where co_tipo_status_matricula_programa_atual in (110,111,313);
```

- pessoas concluintes que fizeram enem

```
select count(distinct co_pessoa) from pagamento.tb_matricula_programa tmp 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_estudante te using(co_pessoa)
join sgp.tb_participacao_enem tpe using(nu_cpf)
where co_tipo_status_matricula_programa_atual in (313)
and tp_origem = True;
```

- pessoas concluintes que não receberam parcelas de conclusão

```
with
concluintes as (
	select distinct co_pessoa from pagamento.tb_matricula_programa tmp 
	join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
	where co_tipo_status_matricula_programa_atual in (110,111,313)
),
parcelas_conclusao as (
	select * from pagamento.tb_parcela where nu_ano_mes_competencia = '202411'
),
nao_receberam as (
	select te.* from concluintes 
	join sgp.tb_estudante te using(co_pessoa) 
	left join parcelas_conclusao tp on nu_cpf = nu_cpf_estudante
	where tp.co_parcela is null
)
select co_pessoa,co_matricula_sgp,co_serie_ano,st_matricula_ativa,co_tipo_justificativa_desmatricula,
co_matricula_programa,co_tipo_status_matricula_programa_atual,dt_ingresso_programa,dt_saida_programa
from nao_receberam
join sgp.tb_matricula_sgp tms using(co_pessoa)
join pagamento.tb_matricula_programa tmp2 using(co_matricula_sgp)
where co_tipo_status_matricula_programa_atual in (110,111,313)
```

- contagem de parcelas por status
- 
```
select no_tipo_incentivo,co_grupo_criterio_inelegibilidade,nu_ano_mes_competencia,co_tipo_status_atual_parcela,count(1) 
from pagamento.tb_parcela tp
join pagamento.tb_incentivo using(co_incentivo)
join pagamento.tb_tipo_incentivo tti using(co_tipo_incentivo) where tp.created_at > (select (to_char(now(),'YYYY-MM')||'-01')::date)
group by no_tipo_incentivo,co_grupo_criterio_inelegibilidade,nu_ano_mes_competencia,co_tipo_status_atual_parcela;
```

- pessoas com aprovação/conclusão em mais de uma série: 12.573

```
select co_pessoa,count(1) from sgp.tb_estudante te 
join sgp.tb_matricula_sgp tms using(co_pessoa)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_tipo_status_matricula_programa_atual in (110,111,313)
group by co_pessoa having count(1)> 1;
```
- pessoas com aprovação/conclusão em mais de uma série participantes do enem: 1.773

```
select co_pessoa,count(1) from sgp.tb_estudante te 
join sgp.tb_matricula_sgp tms using(co_pessoa)
join sgp.tb_participacao_enem tpe using(nu_cpf)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_tipo_status_matricula_programa_atual in (110,111,313) and tp_origem = true
group by co_pessoa having count(1)> 1;
```

- investigando quem tá com duas aprovações e não recebeu 996 na parcela
 
```
with
pessoas_duplas_aprovadas as (
	select co_pessoa,count(1) from sgp.tb_estudante te 
	join sgp.tb_matricula_sgp tms using(co_pessoa)
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	where co_tipo_status_matricula_programa_atual in (110,111,313)
	group by co_pessoa having count(1)> 1
)
select 
	co_pessoa,co_matricula_sgp,co_serie_ano,co_tipo_justificativa_desmatricula,
	co_matricula_programa,co_tipo_status_matricula_programa_atual,dt_saida_programa,nu_ano_mes_competencia,co_tipo_status_atual_parcela  
from pagamento.tb_parcela tp join pessoas_duplas_aprovadas using(co_pessoa)
join sgp.tb_matricula_sgp using(co_pessoa)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where nu_ano_mes_competencia = '202411' and co_tipo_status_atual_parcela  not in (996)--,997,998)
and co_tipo_status_matricula_programa_atual in (110,111,313)
order by co_pessoa;
```

- quantidade de pessoas em dupla modalidade: 1200

```
with
emr as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 1 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
),
eja as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 2 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
)
select count(1) from emr join eja using(co_pessoa)
```

- pessoas que tão 997 em conclusão e não estão em dupla

```
with 
pessoas997 as (
	select co_pessoa from pagamento.tb_parcela where nu_ano_mes_competencia = '202411' and co_tipo_status_atual_parcela = 997
),
emr as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 1 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
),
eja as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 2 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
),
dupla as (
	select co_pessoa from emr join eja using(co_pessoa)
)
select * from pessoas997 left join dupla d using(co_pessoa) where d.co_pessoa is null
```

- detalhando casos de pessoas que não estão em dupla (pois uma parcela foi cancelada), mas receberam 997

```
select co_pessoa,co_matricula_sgp,co_serie_ano,st_matricula_ativa,co_tipo_justificativa_desmatricula,
co_matricula_programa,co_tipo_status_matricula_programa_atual,dt_saida_programa,tmp.updated_at 
from sgp.tb_matricula_sgp tms join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_pessoa in (84340,
4465738,
4472361,
4479122,
4480783,
4468988,
4525817,
172745,
4490466,
4491055);
```

- pessoas ingressantes em dupla modalidade

```
with 
emr as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 1 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
--	and dt_ingresso_programa > '20250201'
),
eja as (
	select distinct co_pessoa from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa using(co_matricula_sgp)
	where co_grupo_criterio_inelegibilidade = 2 and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
	and dt_ingresso_programa > '20250201'
)
select co_pessoa from emr join eja using(co_pessoa)
```

- estudantes ppl 

```
select distinct co_pessoa
from sgp.tb_matricula_sgp tms 
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_local_prisional_socioeducativo > 0
and co_tipo_status_matricula_programa_atual in (101,901,902,110,111,313)
and co_grupo_criterio_inelegibilidade = 2
and dt_ingresso_programa > '20250201'

```

<!--<h1> Resultados da Geração </h1>

```
select co_incentivo,co_tipo_status_atual_parcela,count(1) 
from pagamento.tb_parcela where created_at > '20241016'
group by co_incentivo,co_tipo_status_atual_parcela;
```

<h1> Validação EMR </h1>

<h3> Número de Parcelas de Matrícula a serem Geradas</h3>

```
with 
parcelas_ate_set as (
	select * from pagamento.tb_parcela where created_at < '20241001'
)
select count(distinct co_pessoa) 
from sgp.tb_matricula_sgp tms
join sgp.tb_estudante te using(co_pessoa)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
left join parcelas_ate_set on lpad(nu_cpf,11,'0') = nu_cpf_estudante
where tmp.dt_ingresso_programa > '20241001'
and co_grupo_criterio_inelegibilidade = 1
and co_parcela is null
```

<h3> Número de Parcelas de Matrícula a serem Bloqueadas PPL (998) </h3>

```
--estudantes PPL
select count(distinct co_pessoa) 
from sgp.tb_matricula_sgp tms
join sgp.tb_estudante te using(co_pessoa)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where tmp.dt_ingresso_programa > '20241001' 
and co_grupo_criterio_inelegibilidade = 1
and co_tipo_status_matricula_programa_atual in (101,901,902)
and co_local_prisional_socioeducativo > 0;
```

<h3> Número de Parcelas de Frequência a serem Bloqueadas por Justificativa 8 (122) </h3>

```
with
parcelas_ate_set as (
	select * from pagamento.tb_parcela where created_at < '20241001'
)
select count(distinct co_pessoa) from sgp.tb_frequencia_mensal_matricula tfmm 
join sgp.tb_matricula_sgp using(co_matricula_sgp)
join sgp.tb_estudante te using(co_pessoa)
join pagamento.tb_correspondencia_parcela_frequencia tcpf on tfmm.nu_ano_mes_referencia = tcpf.nu_ano_mes_consolidacao_frequencia 
left join parcelas_ate_set tpar on lpad(nu_cpf,11,'0') = nu_cpf_estudante and tpar.nu_ano_mes_competencia = tcpf.nu_ano_mes_competencia
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where co_tipo_justificativa_suspensao_aula = 8
and co_tipo_status_matricula_programa_atual in (101,901,902)
and tmp.co_grupo_criterio_inelegibilidade = 1
and co_parcela is null
```

<h1> Estudantes com Dupla Modalidade </h1>

<h3> Matrícula </h3>

```
with 
parcelas_ate_set as (
	select * from pagamento.tb_parcela where created_at < '20241001' and co_incentivo in (2,3)
),
matricula_emr as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 1
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
	and dt_ingresso_programa > '20241001'
),
matricula_eja as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 2
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
	and dt_ingresso_programa > '20241001'
)
select count(distinct co_pessoa) 
from matricula_emr e join matricula_eja using(co_pessoa)
join sgp.tb_estudante te using(co_pessoa)
left join parcelas_ate_set on lpad(e.nu_cpf,11,'0') = nu_cpf_estudante 
and co_parcela is null
```

<h3> Parcelas de Frequência que Devem ser Bloqueadas </h3>

```
with 
parcelas_ate_set as (
	select * from pagamento.tb_parcela where created_at < '20241001' and co_incentivo in (2,3)
),
matricula_emr as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 1
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
	and dt_ingresso_programa > '20241001'
),
matricula_eja as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 2
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
	and dt_ingresso_programa > '20241001'
)
select count(distinct co_pessoa) 
from matricula_emr e join matricula_eja using(co_pessoa)
join sgp.tb_estudante te using(co_pessoa)
left join parcelas_ate_set on lpad(e.nu_cpf,11,'0') = nu_cpf_estudante 
and co_parcela is null
```

<h3> Parcelas de Matrícula que Devem ser Bloqueadas </h3>

```
with 
parcelas_ate_set as (
	select * from pagamento.tb_parcela where created_at < '20241001' and co_incentivo in (2,3)
),
matricula_emr as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 1
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
),
matricula_eja as (
	select * from sgp.tb_matricula_sgp tms 
	join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
	join sgp.tb_estudante te using(co_pessoa)
	where co_grupo_criterio_inelegibilidade = 2
	and co_tipo_status_matricula_programa_atual in (101,901,902)
	and (co_local_prisional_socioeducativo < 1 or co_local_prisional_socioeducativo is null)
)
select count(distinct co_pessoa) 
from matricula_emr e join matricula_eja using(co_pessoa)
join sgp.tb_estudante te using(co_pessoa)
left join parcelas_ate_set on lpad(e.nu_cpf,11,'0') = nu_cpf_estudante 
and co_parcela is null
```-->
