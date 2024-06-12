<h3> Estudantes Matriculados por Rede </h3>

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

<h3> Estudantes Elegíveis sem Pendência </h3>

```
select co_rede,count(distinct tep.co_pessoa) 
from programa.tb_estudante_programa tep
join programa.tb_parcela tpar ON tep.co_estudante_programa = tpar.co_estudante_programa
join (select distinct on (co_pessoa) * from (select distinct on (co_pessoa,co_serie_ano) * from academico.tb_matricula where co_serie_ano between 25 and 38 order by co_serie_ano) as subquery) tm on tep.co_pessoa = tm.co_pessoa
join institucional.tb_unidade_ensino tue on tm.co_instituicao = tue.co_instituicao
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
   group by co_rede;`
```

