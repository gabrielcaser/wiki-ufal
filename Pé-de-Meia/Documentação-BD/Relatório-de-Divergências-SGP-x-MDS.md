<h1> Divergências entre SGP e MDS </h1>


<h3> Divergências na data de nascimento </h3>

```
with 
pessoa as(
	select 
		tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
		tpbf.no_pessoa as no_pessoa_pbf,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
	from pessoa.tb_pessoa tp
	left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
	join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa
	union 
	select 
		tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
		tpbf.no_pessoa as no_pessoa_pbf,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
	from pessoa.tb_pessoa tp
	left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
	join programa.tb_pessoa_pbf tpbf on tcc.nu_nis = tpbf.nu_nis_pessoa
)
select count(1) from pessoa
where dt_nascimento <> dt_nasc_pessoa; 
```

<h3> Divergências no primeiro nome </h3>

```
with 
pessoa as(
	select 
		tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
		tpbf.no_pessoa as no_pessoa_pbf,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
	from pessoa.tb_pessoa tp
	left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
	join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa
	union 
	select 
		tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
		tpbf.no_pessoa as no_pessoa_pbf,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
	from pessoa.tb_pessoa tp
	left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
	join programa.tb_pessoa_pbf tpbf on tcc.nu_nis = tpbf.nu_nis_pessoa
)
select count(1) from pessoa
where translate(lower(split_part(no_pessoa, ' ', 1)), 'áéíóúâêîôûàèìòùäëïöüãõçý', 'aeiouaeiouaeiouaeiouaocy') <> translate(lower(split_part(no_pessoa_pbf, ' ', 1)), 'áéíóúâêîôûàèìòùäëïöüãõçý', 'aeiouaeiouaeiouaeiouaocy')
```

<h3> Divergências no NIS </h3>

```
select 
	count(1)
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa
where nu_nis is not null 
and nu_nis_pessoa is not null 
and nu_nis <> nu_nis_pessoa;
```

<h3> Divergências no CPF </h3>

```
select 
	count(1)
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
join programa.tb_pessoa_pbf tpbf on tcc.nu_nis = tpbf.nu_nis_pessoa
where nu_cpf is not null 
and nu_cpf_pessoa is not null 
and nu_cpf <> nu_cpf_pessoa;
```
