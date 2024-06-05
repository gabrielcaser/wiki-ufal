<h1>Análise Geral</h1>

**Árvore de Elegibilidade**

![arvore_elegibilidade](uploads/edca0dab41ea205898b545f9ed12decb/arvore_elegibilidade.png)


<h2>Número de estudantes</h2>

``` 
select count(co_pessoa) from pessoa.tb_estudante; 
```

**Número de estudantes com matrícula**

```
select count(distinct co_pessoa) 
from pessoa.tb_estudante 
join academico.tb_matricula using(co_pessoa);
```
**Número de estudantes sem matrícula**

```
select count(distinct co_pessoa) 
from pessoa.tb_estudanteleft join academico.tb_matricula using(co_pessoa) 
where co_matricula is null;
```

<h3>Número de estudantes no programa </h3>

```
select count(1) from programa.tb_estudante_programa;
```

**Número de estudantes ativos no programa**

```
select count(distinct co_pessoa) 
from programa.tb_estudante_programa tep 
where co_tipo_status_estudante_programa = 1;
```