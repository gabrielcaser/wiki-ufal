1. Criar buckets 
- 202402/pessoa
- 202402/familia
- 202405/pessoa

2. Subir os arquivos de referência no bucket
- ARQ_FAMILIA_202402.csv
- ARQ_PESSOA_202402.csv

3. Criar as tabelas pessoa202402 e familia202402 no Athena

4. Gerar o arquivo de extracao do MDS202402

```
create table mds202402 
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://atualizacaomds/202402/mds/'
) AS 
select distinct p.*, f.qt_membro_familia 
from mds.familia202402 f
join mds.pessoa202403 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM 
where p.dt_nasc_pessoa between DATE '1999-04-01' and DATE '2010-03-31';
```

5. Adiciona o arquivo ARQ_PESSOA_202405 no bucket

6. Criar a tabela pessoa202405 no Athena

7. Rodar o diff entre o ARQ_PESSOA_202405.csv e a extração MDS202402

```
SELECT DISTINCT 
  p.NU_NIS_PESSOA, p.NO_PESSOA, p.NU_CPF_PESSOA, p.DT_NASC_PESSOA
FROM `ARQ_PESSOA_202404.csv` AS p
JOIN `MDS202402` AS p_ant on p.nu_nis_pessoa = p_ant.NU_NIS_PESSOA
WHERE 
 (p.no_pessoa IS DISTINCT FROM p_ant.no_pessoa
  or p.nu_cpf_pessoa IS DISTINCT FROM p_ant.nu_cpf_pessoa
  or p.dt_nasc_pessoa IS DISTINCT FROM p_ant.dt_nasc_pessoa);
```

8. Gerar arquivo de atualização ATUALIZACAO_202405.csv, fazendo o download do resultado
9. Criar tabela tb_pessoa_pbf_atualizacao
10. Popular tabela tb_pessoa_pbf_atualizacao com o resultado da extração ATUALIZACAO_202405

```
\copy programa.tb_pessoa_pbf_atualizacao(nu_nis_pessoa, no_pessoa, nu_cpf_pessoa, dt_nasc_pessoa) from 'ATUALIZACAO_202405.csv' delimiter ',' csv header;
```
11. Verifique se existe CPFs com menos de 11 digitos e atualize, caso necessário

```
UPDATE programa.tb_pessoa_pbf_atualizacao 
SET nu_cpf_pessoa = LPAD(nu_cpf_pessoa, 11, '0') 
WHERE length(nu_cpf_pessoa)<11;
```

12. Atualize a tabela tb_pessoa_pbf

```
BEGIN TRANSACTION;
UPDATE programa.tb_pessoa_pbf AS p
SET 
    no_pessoa = pa.no_pessoa,
    nu_cpf_pessoa = pa.nu_cpf_pessoa,
    dt_nasc_pessoa = pa.dt_nasc_pessoa
FROM programa.tb_pessoa_pbf_atualizacao AS pa
WHERE
    p.nu_nis_pessoa = pa.nu_nis_pessoa;
COMMIT ;
```