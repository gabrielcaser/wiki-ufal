---
title: Validação Elegibilidade
---
<h3> View criada e Números Gerais </h3>

```programa.mv_pessoa_matricula```

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa = true 
and rede_st_matricula_prazo_programa = true
and rede_co_serie_ano between 25 and 38
and (rede_nu_cpf is not null and "MDS_NU_CPF" is not null and rede_nu_cpf = "MDS_NU_CPF")
and (rede_dt_nascimento between '1999-04-01' and '2010-03-31')
and (rede_nu_nis is null or "MDS_NU_NIS" is null or rede_nu_nis = "MDS_NU_NIS")
and (rede_no_pessoa = "MDS_NO_PESSOA_MDS")
and (rede_dt_nascimento  = "MDS_DT_NASCIMENTO")
and ("MDS_MARC_PBF" = 1)
and ("MDS_QT_MEMBRO_FAMILIA" > 1);
```

<h2> Validações dos TCIs </h2>

<h3> TCI 1102 número de matriculas na serie ano errada </h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa = true and (rede_co_serie_ano not between 25 and 38);  
```
- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
where st_elegivel = true 
and co_serie_ano not between 25 and 38;
```

<h3> TCI 1209 não encontrado</h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and "MDS_NU_CPF" is null and "MDS_NU_NIS" is null;
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and "MDS_NO_PESSOA_MDS" is null;
```

<h3> TCI 1201 cpf divergente </h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_nu_cpf is not null and rede_nu_cpf <> "MDS_NU_CPF"
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and rede_nu_cpf <> "MDS_NU_CPF"
```

<h3> TCI 1210 nis divergente </h3>

- Consulta
 
```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_nu_nis <> "MDS_NU_NIS"
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and rede_nu_nis <> "MDS_NU_NIS"
```

<h3> TCI 1207 data de nascimento divergente </h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and (rede_dt_nascimento is null or "MDS_DT_NASCIMENTO" is null or rede_dt_nascimento <> "MDS_DT_NASCIMENTO");
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and rede_dt_nascimento <> "MDS_DT_NASCIMENTO"
```

<h3> TCI 1203 familia uni </h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and ("MDS_QT_MEMBRO_FAMILIA" is null or "MDS_QT_MEMBRO_FAMILIA" < 2)
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and "MDS_QT_MEMBRO_FAMILIA" = 1;
```

<h3> TCI 1204 marc_pbf </h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and ("MDS_NU_CPF" is not null or "MDS_NU_NIS" is not null)
and ("MDS_MARC_PBF" is null or "MDS_MARC_PBF" = 0)
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and "MDS_MARC_PBF" = 0;
```

<h3>TCI 1101 idade </h3>

-Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_dt_nascimento not between '1999-04-01' and '2010-03-31';
```
- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_ativa = true
and rede_dt_nascimento not between '1999-04-01' and '2010-03-31';
```

<h3>TCI 1108 prazo</h3>

- Consulta

```
select count(1) from programa.mv_pessoa_matricula
where rede_st_matricula_ativa and rede_co_serie_ano between 25 and 38
and rede_st_matricula_prazo_programa is false;
```

- Falsos positivos

```
select * from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms using(co_matricula_sgp)
join programa.mv_pessoa_matricula mpm on co_matricula_sgp = rede_co_matricula_sgp
where st_elegivel = true 
and st_matricula_prazo_programa = false
```

<!--


<h1> Dados de Referência </h1>

- view criada no SGP com os dados do CSV: 

```
select count(1) from programa.mv_pessoa_matricula_temp
where 
--rede_dt_nascimento not between '1999-04-01' and '2010-03-31' --1101
--rede_co_serie_ano not between 25 and 38 1102 --1102
--rede_st_matricula_prazo_programa = False --1108
--rede_nu_cpf <> "MDS_NU_CPF"; --1201
--rede_dt_nascimento <> "MDS_DT_NASCIMENTO" -- 1207
--rede_nu_nis <> "MDS_NU_NIS" -- 1210
"MDS_QT_MEMBRO_FAMILIA" = 1 and "MDS_MARC_PBF" = 1 --1213
```

|Descrição|Quantidade|
|--|--|
|Número de matrículas|8.291.951|
|1101 Idade| 263.585|
|1108 Prazo | 103.413|
|1102 Série ano| 635.090|
|1201 CPF | 2.430 |
|1202 Não encontrado | 3.089.965 |
|1207 Data de nascimento | 42.857 |
|1210 NIS | 41.093 |
|1213 Familia uni e marc pbf | 18.498 |

<h1> Validação de Quantitativo de TCIs Resultantes do Processo</h1>

<h3> Quantitativo de Critérios </h3>

```
select co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade,count(1)
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci 
join elegibilidade.tb_tipo_criterio_inelegibilidade ttci using(co_tipo_criterio_inelegibilidade)
group by co_tipo_criterio_inelegibilidade,no_tipo_criterio_inelegibilidade;
```

<h2> Idade </h2>

<h3> Matrículas consideradas elegíveis, porém com idade fora da faixa </h3>

```
select 
	count(1) 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = True
and dt_nascimento not between '1999-04-01' and '2010-03-31'
```

<h3> Matrículas que receberam TCI 1101, mas estão com idade correta </h3>

```
select 
	count(1) 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1101 
and dt_nascimento between '1999-04-01' and '2010-03-31'
```

<h2> Série-ano </h2>

<h3> Matrículas consideradas elegíveis, mas com série-ano fora da faixa </h3>

```
select 
	te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,st_elegivel 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = true
and co_serie_ano not between 25 and 38;

```

<h3> Matrículas que receberam TCI 1102, mas estão com serie_ano correta </h3>

```
select te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,co_tipo_criterio_inelegibilidade 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1102
and co_serie_ano between 25 and 38;
```

<h2> Prazo do Programa </h2>

<h3> Matrículas consideradas elegíveis, mas fora do prazo do programa </h3>

```
select 
	te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,st_elegivel 
from elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
join sgp.tb_matricula_sgp tms on taem.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where st_elegivel = true
and st_matricula_prazo_programa = false 
```

<h3> Matrículas que receberam TCI 1108, mas estão dentro do prazo </h3>

```
select te.co_pessoa, tms.co_matricula_sgp,dt_nascimento,co_tipo_criterio_inelegibilidade 
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1108 
and st_matricula_prazo_programa = true
```

<h2> CPF </h2>

<h3> Matrículas que receberam TCI 1201, mas com CPF nulo no SGP <h3>

```
select 
te.co_pessoa, tms.co_matricula_sgp,nu_cpf
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1201
and nu_cpf is null;
```

<h2> NIS </h2>

<h3> Matrículas que receberam TCI 1210, mas com CPF nulo no SGP </h3>

```
select 
te.co_pessoa, tms.co_matricula_sgp,nu_nis
from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade  temci
join sgp.tb_matricula_sgp tms on temci.co_matricula_sgp = tms.co_matricula_sgp 
join sgp.tb_estudante te on tms.co_pessoa = te.co_pessoa
where co_tipo_criterio_inelegibilidade = 1210
and nu_nis is null;
```

-->