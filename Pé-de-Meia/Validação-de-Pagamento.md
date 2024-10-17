<h1> Resultados da Geração </h1>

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
```
