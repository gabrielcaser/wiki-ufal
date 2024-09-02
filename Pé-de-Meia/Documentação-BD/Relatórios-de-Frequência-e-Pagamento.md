---
title: Relatórios de Frequência e Pagamento de Frequência
---
<h1> Frequências </h1>

<h2> Frequências de Matrícula no SGP </h3>

<h3> Frequências de Matrículas no SGP por UF </h3>

```
select sg_uf, 
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf
order by sg_uf;
```

<h3> Frequências de Matrículas no SGP por Rede </h3>

```
select sg_uf,no_municipio,no_rede, 
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
left join sgp.tb_municipio tmun on tr.co_municipio = tmun.co_municipio
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf,no_municipio,no_rede
order by sg_uf,no_municipio,no_rede;
```

<h3> Frequências de Matrículas no SGP por Escola </h3>

```
select sg_uf,no_municipio,no_rede,nu_inep,no_unidade_ensino, 
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
left join sgp.tb_uf using(co_uf)
left join sgp.tb_municipio using(co_municipio)
left join sgp.tb_rede using(co_rede)
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf,no_municipio,no_rede,nu_inep,no_unidade_ensino
order by sg_uf,no_municipio,nu_inep,no_unidade_ensino
```
<h2> Frequências de Matrícula no Programa </h3>

<h3> Frequências de Matrículas no Programa por UF </h3>

```
select sg_uf,
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
join pagamento.tb_matricula_programa using(co_matricula_sgp)
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf
order by sg_uf;
```

<h3> Frequências de Matrículas no Programa por Rede </h3>

```
select sg_uf,no_municipio,no_rede, 
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf
left join sgp.tb_municipio tmun on tmun.co_municipio = tr.co_municipio 
join pagamento.tb_matricula_programa using(co_matricula_sgp)
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf,no_municipio,no_rede
order by sg_uf,no_municipio;
```

<h3> Frequências de Matrículas no Programa por Escola</h3>

```
select sg_uf,no_municipio,no_rede,nu_inep,no_unidade_ensino, 
count(case when nu_ano_mes_referencia = '202402' then 1 else null end) as freq_fev,
count(case when nu_ano_mes_referencia = '202402' and pc_frequencia_mensal >=80 then 1 else null end) as freq_fev_acima,
count(case when nu_ano_mes_referencia = '202403' then 1 else null end) as freq_mar,
count(case when nu_ano_mes_referencia = '202403' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mar_acima,
count(case when nu_ano_mes_referencia = '202404' then 1 else null end) as freq_abr,
count(case when nu_ano_mes_referencia = '202404' and pc_frequencia_mensal >=80 then 1 else null end) as freq_abr_acima,
count(case when nu_ano_mes_referencia = '202405' then 1 else null end) as freq_mai,
count(case when nu_ano_mes_referencia = '202405' and pc_frequencia_mensal >=80 then 1 else null end) as freq_mai_acima
from sgp.tb_frequencia_mensal_matricula tfmm
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
left join sgp.tb_uf using(co_uf)
left join sgp.tb_municipio using(co_municipio)
join sgp.tb_rede tr using(co_rede)
join pagamento.tb_matricula_programa using(co_matricula_sgp)
where co_tipo_justificativa_suspensao_aula is null
group by sg_uf,no_municipio,no_rede,nu_inep,no_unidade_ensino
order by sg_uf,no_municipio,nu_inep,no_unidade_ensino
```

<h1> Pagamento </h1>

<h2> Parcelas Bloqueadas </h2>

<h3> Parcelas Bloqueadas por UF </h3>

```
select sg_uf,
count(case when nu_ano_mes_competencia = '202401' and co_tipo_status_parcela = 106 then 1 else null end) as parc1,
count(case when nu_ano_mes_competencia = '202402' and co_tipo_status_parcela = 106 then 1 else null end) as parc2,
count(case when nu_ano_mes_competencia = '202403' and co_tipo_status_parcela = 106 then 1 else null end) as parc3,
count(case when nu_ano_mes_competencia = '202404' and co_tipo_status_parcela = 106 then 1 else null end) as parc4,
count(case when nu_ano_mes_competencia = '202405' and co_tipo_status_parcela = 106 then 1 else null end) as parc5
from pagamento.mv_status_pagamento
group by sg_uf
order by sg_uf;
```

<h3> Parcelas Bloqueadas por Rede </h3>

```
select tuf.sg_uf,tm.no_municipio,tr.no_rede,
count(case when nu_ano_mes_competencia = '202401' and co_tipo_status_parcela = 106 then 1 else null end) as parc1,
count(case when nu_ano_mes_competencia = '202402' and co_tipo_status_parcela = 106 then 1 else null end) as parc2,
count(case when nu_ano_mes_competencia = '202403' and co_tipo_status_parcela = 106 then 1 else null end) as parc3,
count(case when nu_ano_mes_competencia = '202404' and co_tipo_status_parcela = 106 then 1 else null end) as parc4,
count(case when nu_ano_mes_competencia = '202405' and co_tipo_status_parcela = 106 then 1 else null end) as parc5
from pagamento.mv_status_pagamento
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tr.co_uf = tuf.co_uf 
left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio 
group by tuf.sg_uf,tm.no_municipio,tr.no_rede
order by tuf.sg_uf,tm.no_municipio ;
```

<h3> Parcelas Bloqueadas por Escola</h3>

```
elect sg_uf,no_municipio,no_rede,co_inep,no_unidade_ensino,
count(case when nu_ano_mes_competencia = '202401' and co_tipo_status_parcela = 106 then 1 else null end) as parc1,
count(case when nu_ano_mes_competencia = '202402' and co_tipo_status_parcela = 106 then 1 else null end) as parc2,
count(case when nu_ano_mes_competencia = '202403' and co_tipo_status_parcela = 106 then 1 else null end) as parc3,
count(case when nu_ano_mes_competencia = '202404' and co_tipo_status_parcela = 106 then 1 else null end) as parc4,
count(case when nu_ano_mes_competencia = '202405' and co_tipo_status_parcela = 106 then 1 else null end) as parc5
from pagamento.mv_status_pagamento 
group by sg_uf,no_municipio,no_rede,co_inep,no_unidade_ensino;
```

<h2> Estados de Processamento de Parcelas </h2>

<h3> Estados de Processamento de Parcelas por UF</h3>

```
select sg_uf,  
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204
from pagamento.tb_matricula_programa_processamento_parcela_frequencia tmpppf 
join pagamento.tb_tipo_status_processamento_parcela_frequencia ttsppf using(co_tipo_status_processamento_parcela_frequencia)
join pagamento.tb_matricula_programa using(co_matricula_programa)
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tuf.co_uf = tr.co_uf
group by sg_uf;
```

<h3> Estados de Processamento de Parcelas por Rede</h3>

```
select sg_uf,no_municipio,no_rede,  
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204
from pagamento.tb_matricula_programa_processamento_parcela_frequencia tmpppf 
join pagamento.tb_tipo_status_processamento_parcela_frequencia ttsppf using(co_tipo_status_processamento_parcela_frequencia)
join pagamento.tb_matricula_programa using(co_matricula_programa)
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
join sgp.tb_rede tr using(co_rede)
left join sgp.tb_uf tuf on tuf.co_uf = tr.co_uf
left join sgp.tb_municipio tm on tr.co_municipio = tm.co_municipio
group by sg_uf,no_municipio,no_rede;
```

<h3> Estados de Processamento de Parcelas por Escola</h3>

```
select sg_uf,no_municipio,no_rede,nu_inep,no_unidade_ensino,  
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202402' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202403' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202404' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 101 then 1 else null end) as parc2_101,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 102 then 1 else null end) as parc2_102,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 103 then 1 else null end) as parc2_103,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 104 then 1 else null end) as parc2_104,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 201 then 1 else null end) as parc2_201,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 203 then 1 else null end) as parc2_203,
count (case when nu_ano_mes_competencia = '202405' and co_tipo_status_processamento_parcela_frequencia = 204 then 1 else null end) as parc2_204
from pagamento.tb_matricula_programa_processamento_parcela_frequencia tmpppf 
join pagamento.tb_tipo_status_processamento_parcela_frequencia ttsppf using(co_tipo_status_processamento_parcela_frequencia)
join pagamento.tb_matricula_programa using(co_matricula_programa)
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join sgp.tb_unidade_ensino tue using(co_unidade_ensino)
left join sgp.tb_uf using(co_uf)
left join sgp.tb_municipio using(co_municipio)
join sgp.tb_rede using(co_rede)
group by sg_uf,no_municipio,nu_inep,no_unidade_ensino,no_rede;
```