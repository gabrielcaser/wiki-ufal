<h1> Redes </h1>

<h3> Rede municipal pelo nome do município e estado </h3>

```
SELECT 
  i.co_instituicao,i.no_instituicao,m.co_municipio,m.no_municipio,u.co_uf,u.no_uf 
FROM
  institucional.tb_instituicao i join endereco.tb_municipio m on(i.co_municipio = m.co_municipio) 
INNER JOIN endereco.tb_uf u on(i.co_uf = u.co_uf) 
WHERE co_tipo_instituicao = 2 and co_dependencia_administrativa = 4 and no_municipio = 'Paratinga' and sg_uf = 'BA';
```

<h3> Rede Estadual pela sigla do estado </h3>

```
SELECT 
  i.co_instituicao,i.no_instituicao,u.co_uf,u.no_uf 
FROM institucional.tb_instituicao i 
INNER JOIN endereco.tb_uf u on(i.co_uf = u.co_uf) 
WHERE co_tipo_instituicao = 2 and co_dependencia_administrativa = 3 and sg_uf = 'PI';
```

<h3>Rede Federal pelo nome da instituição</h3>

```
SELECT 
  i.co_instituicao,i.no_instituicao,u.co_uf,u.no_uf 
FROM institucional.tb_instituicao i
INNER JOIN endereco.tb_uf u on(i.co_uf = u.co_uf) 
WHERE no_instituicao ilike 'Instituto Federal do Triângulo Mineiro' and co_tipo_instituicao = 2 and co_dependencia_administrativa = 2;
```

<h3>Escolas pelo código da rede</h3>

```
SELECT
    i.co_instituicao, ue.nu_inep, i.no_instituicao, r.co_instituicao as co_rede, r.no_instituicao as rede, m.no_municipio, uf.no_uf
FROM institucional.tb_instituicao i
INNER JOIN institucional.tb_unidade_ensino ue on (i.co_instituicao = ue.co_instituicao)
LEFT JOIN institucional.tb_instituicao as r on(ue.co_rede = r.co_instituicao) 
LEFT JOIN endereco.tb_uf uf on(i.co_uf = uf.co_uf)
LEFT JOIN endereco.tb_municipio m on(i.co_municipio = m.co_municipio)
WHERE ue.co_rede = 25;
```
<h1> Matrículas </h1>

<h3> Número de Matrículas Ativas </h3>

```
select count(1) from academico.tb_matricula tm where st_matricula_ativa;
```

<h3> Número de estudantes com matrícula ativa </h3>

```
select count(distinct co_pessoa) from academico.tb_matricula tm where st_matricula_ativa;
```

<h3> Matrículas Ativas de uma Pessoa </h3>

```
select 
	co_pessoa,
	co_matricula,
	co_serie_ano,
	st_matricula_ativa,
	st_matricula_prazo_programa,
	co_instituicao 
from academico.tb_matricula  
join institucional.tb_instituicao ti using(co_instituicao)
where co_pessoa = 4819394
order by co_pessoa,co_serie_ano;
```
<h1> Elegibilidade </h1>

<h3> Consutar Elegibilidade de aluno por CPF </h3>

```
select 
	tp.co_pessoa,
	tp.no_pessoa,
	tp.nu_cpf,
	nu_nis,
	dt_nascimento,
	tm.co_matricula,
        tm.co_serie_ano,
	tm.st_matricula_ativa,
	tm.st_matricula_prazo_programa,
	tpbf.no_pessoa,
	tpbf.nu_cpf_pessoa,
	tpbf.nu_nis_pessoa,
	tpbf.dt_nasc_pessoa,
	tpbf.marc_pbf,
	tpbf.qt_membro_familia,
	case
		when 
			tp.dt_nascimento between '1999-04-01' and '2010-03-31'
			and co_serie_ano between 25 and 38
			and st_matricula_ativa = true
			and st_matricula_prazo_programa = true
			and lower(split_part(tp.no_pessoa, ' ',1)) = lower(split_part(tpbf.no_pessoa,' ',1))
			and tp.nu_cpf = tpbf.nu_cpf_pessoa 
			and tp.dt_nascimento = tpbf.dt_nasc_pessoa 
			and tpbf.marc_pbf = 1
			and tpbf.qt_membro_familia > 1
			then true
		else false
	end as elegivel
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa = tcc.co_pessoa
left join academico.tb_matricula tm on tp.co_pessoa = tm.co_pessoa
left join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa
where tp.nu_cpf = '00000000000';
```

<h3> Motivos de inelegibilidade de um Aluno por CPF </h3>

```
select 
	tp.co_pessoa,
	tp.no_pessoa,
	tp.nu_cpf,
	nu_nis,
	dt_nascimento,
	tm.co_matricula,
        tm.co_serie_ano,
	tm.st_matricula_ativa,
	tm.st_matricula_prazo_programa,
	co_tipo_motivo_inelegibilidade,
	dt_avaliacao_elegibilidade,
	tpbf.no_pessoa,
	tpbf.nu_cpf_pessoa,
	tpbf.nu_nis_pessoa,
	tpbf.dt_nasc_pessoa,
	tpbf.marc_pbf,
	tpbf.qt_membro_familia
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa = tcc.co_pessoa
left join academico.tb_matricula tm on tp.co_pessoa = tm.co_pessoa
left join programa.tb_estudante_nao_elegivel_programa tnep on tp.co_pessoa = tnep.co_pessoa 
left join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa
where nu_cpf = '00000000000';
```

<h3> Matrículas elegíveis de um aluno </h3>

```
select 
	co_pessoa, 
        co_matricula,
        co_serie_ano, 
        st_matricula_ativa,
        st_matricula_prazo_programa 
from programa.tb_estudante_programa tep
join academico.tb_matricula tm using(co_pessoa)
where  
	co_pessoa = 17484 and
	co_tipo_status_estudante_programa = 1 and
	exists (
		select
			co_pessoa
		from
			academico.tb_matricula tm
		where
			tm.co_pessoa = tep.co_pessoa
			and st_matricula_ativa = true
			and co_serie_ano between 25 and 38
			and st_matricula_prazo_programa = true
		)
	and st_matricula_ativa = true and co_serie_ano between 25 and 38 and st_matricula_prazo_programa = true;
```

<h3> Match entre pessoa SGP e MDS </h3>

```
select 
	tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
	tpbf.no_pessoa,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
join programa.tb_pessoa_pbf tpbf on tp.nu_cpf = tpbf.nu_cpf_pessoa

union 

select 
	tp.co_pessoa,tp.no_pessoa,tp.nu_cpf,tcc.nu_nis,tp.dt_nascimento,
	tpbf.no_pessoa,tpbf.nu_cpf_pessoa,tpbf.nu_nis_pessoa,tpbf.dt_nasc_pessoa
from pessoa.tb_pessoa tp
left join pessoa.tb_complemento_cadastro tcc on tp.co_pessoa=tcc.co_pessoa
join programa.tb_pessoa_pbf tpbf on tcc.nu_nis = tpbf.nu_nis_pessoa;
```