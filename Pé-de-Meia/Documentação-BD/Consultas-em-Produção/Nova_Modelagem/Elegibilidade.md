---
title: Elegibilidade - Novo Modelo
---
```
--Elegiveis ate junho e novos elegiveis
--A consulta considera exclusiva, ou seja, se a pessoa so sera contabilizada em uma ou outra execução
WITH ultima_execucao AS (
    SELECT max(co_registro_execucao_elegibilidade) AS co_registro_execucao_elegibilidade 
    FROM elegibilidade.tb_registro_execucao_elegibilidade tree    
)
    
SELECT 
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade < ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "ate_20/06",
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade = ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "novos",
    count(DISTINCT co_pessoa)
FROM (
    
    SELECT taem.co_registro_execucao_elegibilidade,co_pessoa
    FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem        
        JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)             
    WHERE st_elegivel            
    GROUP BY 1,2
    HAVING count(taem.co_registro_execucao_elegibilidade) = 1
    
) AS pessoas_com_apenas_1_execucao,
     ultima_execucao ue

    
     
--qtd_matriculas
SELECT count(*) 
FROM sgp.tb_matricula_sgp tms;

--qtd_matriculas_validas (não canceladas por erro)
SELECT count(co_matricula_sgp) 
    FROM sgp.tb_matricula_sgp
WHERE st_matricula_ativa OR co_tipo_justificativa_desmatricula <> 8;

--qtd_matriculas_ativas     
SELECT count(*) 
FROM sgp.tb_matricula_sgp tms 
WHERE st_matricula_ativa;

--qtd_estudantes_unicos
SELECT count(DISTINCT co_pessoa) 
FROM sgp.tb_estudante te 

--qtd_estudantes_unicos_com_matricula_ativa
SELECT count(DISTINCT co_pessoa) 
    FROM sgp.tb_estudante te 
        JOIN sgp.tb_matricula_sgp USING (co_pessoa)
WHERE st_matricula_ativa;



--qt_estudantes_elegiveis
SELECT count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_estudante te USING (co_pessoa)
WHERE st_elegivel;

--qt_estudantes_nao_elegiveis
SELECT count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)    
WHERE st_elegivel = false;

--qt_estudantes_elegiveis_com_pendencia
SELECT count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN pagamento.tb_matricula_programa tmp USING (co_matricula_sgp)
WHERE st_elegivel AND co_tipo_status_matricula_programa_atual = 901;

--qt_estudantes_elegibilidade_indefinida
SELECT count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN pagamento.tb_matricula_programa tmp USING (co_matricula_sgp)    
WHERE st_elegivel AND co_tipo_status_matricula_programa_atual = 902;

-------------------------
--UF
-------------------------


--matriculas validas por UF
SELECT sg_uf, count(co_matricula_sgp) 
    FROM sgp.tb_matricula_sgp  
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
        JOIN sgp.tb_uf uf USING (co_uf)
WHERE st_matricula_ativa OR co_tipo_justificativa_desmatricula <> 8
GROUP BY 1
ORDER BY 1;

SELECT sg_uf, count(co_matricula_sgp) 
    FROM sgp.tb_matricula_sgp  
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
        JOIN sgp.tb_uf uf USING (co_uf)
WHERE st_matricula_ativa OR co_tipo_justificativa_desmatricula <> 8
GROUP BY 1
ORDER BY 1;

--qte_elegiveis por UF
SELECT sg_uf,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    JOIN sgp.tb_uf uf USING (co_uf)    
WHERE st_elegivel
GROUP BY 1
ORDER BY 1; 

--qte_nao_elegiveis por UF
SELECT sg_uf,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    JOIN sgp.tb_uf uf USING (co_uf)
WHERE st_elegivel = false
GROUP BY 1
ORDER BY 1;

-------------------------
--MUNICIPIO
-------------------------

--matriculas validas por 
SELECT sg_uf, tm.no_municipio,count(co_matricula_sgp) 
    FROM sgp.tb_matricula_sgp  
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)
        JOIN sgp.tb_municipio tm USING (co_municipio)
        JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)
WHERE st_matricula_ativa OR co_tipo_justificativa_desmatricula <> 8
GROUP BY 1,2
ORDER BY 1,2;


--qte_elegiveis por UF
SELECT sg_uf,tm.no_municipio,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    JOIN sgp.tb_municipio tm USING (co_municipio)
    JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)    
WHERE st_elegivel
GROUP BY 1,2
ORDER BY 1,2; 

--qte_nao_elegiveis por UF
SELECT sg_uf,tm.no_municipio,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    JOIN sgp.tb_municipio tm USING (co_municipio)
    JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)   
WHERE st_elegivel = false
GROUP BY 1,2
ORDER BY 1,2;

WITH ultima_execucao AS (
    SELECT max(co_registro_execucao_elegibilidade) AS co_registro_execucao_elegibilidade 
    FROM elegibilidade.tb_registro_execucao_elegibilidade tree    
)
    
SELECT sg_uf, 
       no_municipio,
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade < ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "ate_20/06",
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade = ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "novos",
    count(DISTINCT co_pessoa)
FROM (
    
    SELECT taem.co_registro_execucao_elegibilidade,co_pessoa, sg_uf, tm.no_municipio
    FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem        
        JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
        JOIN sgp.tb_municipio tm USING (co_municipio)
        JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)
    WHERE st_elegivel            
    GROUP BY 1,2,3,4
    HAVING count(taem.co_registro_execucao_elegibilidade) = 1
    
) AS pessoas_com_apenas_1_execucao,
     ultima_execucao ue
GROUP BY 1,2
ORDER BY 1,2


-------------------------
--REDE
-------------------------

--matriculas validas por 
SELECT sg_uf, tm.no_municipio, co_rede, no_dependencia_administrativa, no_rede, count(co_matricula_sgp) 
    FROM sgp.tb_matricula_sgp  
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)
        LEFT JOIN sgp.tb_rede tr USING (co_rede)
        LEFT JOIN sgp.tb_dependencia_administrativa tda USING (co_dependencia_administrativa)
        LEFT JOIN sgp.tb_municipio tm ON (tue.co_municipio = tm.co_municipio)
        LEFT JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)
WHERE st_matricula_ativa OR co_tipo_justificativa_desmatricula <> 8
GROUP BY 1,2,3,4,5
ORDER BY 1,2,3,4,5;


--qte_elegiveis por UF
SELECT sg_uf,tm.no_municipio,co_rede, no_dependencia_administrativa, no_rede,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    LEFT JOIN sgp.tb_rede tr USING (co_rede)
    LEFT JOIN sgp.tb_dependencia_administrativa tda USING (co_dependencia_administrativa)
    LEFT JOIN sgp.tb_municipio tm ON (tue.co_municipio = tm.co_municipio)
    LEFT JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)    
WHERE st_elegivel
GROUP BY 1,2,3,4,5
ORDER BY 1,2,3,4,5; 

--qte_nao_elegiveis por UF
SELECT sg_uf,tm.no_municipio,count(DISTINCT co_pessoa)
FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem 
    JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
    JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
    JOIN sgp.tb_municipio tm USING (co_municipio)
    JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)   
WHERE st_elegivel = false
GROUP BY 1,2
ORDER BY 1,2;

WITH ultima_execucao AS (
    SELECT max(co_registro_execucao_elegibilidade) AS co_registro_execucao_elegibilidade 
    FROM elegibilidade.tb_registro_execucao_elegibilidade tree    
)
    
SELECT sg_uf, 
       no_municipio,
       co_rede, 
       no_dependencia_administrativa, 
       no_rede,
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade < ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "ate_20/06",
    count(DISTINCT CASE WHEN pessoas_com_apenas_1_execucao.co_registro_execucao_elegibilidade = ue.co_registro_execucao_elegibilidade THEN pessoas_com_apenas_1_execucao.co_pessoa END) AS "novos",
    count(DISTINCT co_pessoa)
FROM (
    
    SELECT taem.co_registro_execucao_elegibilidade,co_pessoa, sg_uf, tm.no_municipio,co_rede, no_dependencia_administrativa, no_rede
    FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem        
        JOIN sgp.tb_matricula_sgp tms USING (co_matricula_sgp)
        JOIN sgp.tb_unidade_ensino tue USING (co_unidade_ensino)        
        LEFT JOIN sgp.tb_rede tr USING (co_rede)
        LEFT JOIN sgp.tb_dependencia_administrativa tda USING (co_dependencia_administrativa)
        LEFT JOIN sgp.tb_municipio tm ON (tue.co_municipio = tm.co_municipio)
        LEFT JOIN sgp.tb_uf uf ON (tm.co_uf = uf.co_uf)  
    WHERE st_elegivel            
    GROUP BY 1,2,3,4,5,6,7
    HAVING count(taem.co_registro_execucao_elegibilidade) = 1
    
) AS pessoas_com_apenas_1_execucao,
     ultima_execucao ue
GROUP BY 1,2,3,4,5
ORDER BY 1,2,3,4,5

```