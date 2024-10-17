<h1> Resultados da Geração </h1>

```
select co_incentivo,co_tipo_status_atual_parcela,count(1) 
from pagamento.tb_parcela where created_at > '20241016'
group by co_incentivo,co_tipo_status_atual_parcela;
```

<h1> Validação EMR </h1>

<h3> Parcela de Matrícula a ser Gerada</h3>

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

<h3> Parcela de Matrícula a ser Bloqueada PPL (998) </h3>

```
--estudantes PPL
select count(distinct co_pessoa) 
from sgp.tb_matricula_sgp tms
join sgp.tb_estudante te using(co_pessoa)
join pagamento.tb_matricula_programa tmp using(co_matricula_sgp)
where --tmp.dt_ingresso_programa > '20241001' --(matricula)
 co_grupo_criterio_inelegibilidade = 2
and co_tipo_status_matricula_programa_atual in (101,901,902)
and co_local_prisional_socioeducativo > 0;
```

