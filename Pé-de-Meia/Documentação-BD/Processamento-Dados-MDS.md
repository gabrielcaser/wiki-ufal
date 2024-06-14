<h3> Geração de dados de Referência </h3>

1. Criar buckets 
- 202402/pessoa
- 202402/familia

2. Subir os arquivos de referência no bucket
- ARQ_FAMILIA_202402.csv
- ARQ_PESSOA_202402.csv

3. Criar as tabelas pessoa202402 e familia202402 no Athena

- Importar colunas em massa de Familia
```
CD_IBGE_CADASTRO varchar, 
CO_FAMILIAR_FAM varchar, 
MARC_PBF int, 
DT_ATUALIZACAO_FAM date,
NO_LOCALIDADE_FAM varchar, 
NO_TIP_LOGRADOURO_FAM varchar, 
NO_TIT_LOGRADOURO_FAM varchar,
NO_LOGRADOURO_FAM varchar, 
NU_LOGRADOURO_FAM varchar, 
DS_COMPLEMENTO_FAM varchar,
DS_COMPLEMENTO_ADIC_FAM varchar, 
NU_CEP_LOGRADOURO_FAM varchar,
NO_CENTRO_ASSIST_FAM varchar, 
CO_CENTRO_ASSIST_FAM int, 
QT_MEMBRO_FAMILIA int
```

- Importar colunas em massa de Pessoa
````
CD_IBGE_CADASTRO varchar, 
CO_FAMILIAR_FAM varchar, 
MARC_PBF int,
CO_CHV_NATURAL_PESSOA varchar, 
NO_PESSOA varchar, 
NU_NIS_PESSOA varchar, 
CO_SEXO_PESSOA int,
DT_NASC_PESSOA date, 
CO_PARENTESCO_RF_PESSOA int, 
CO_RACA_COR_PESSOA int,
NO_COMPLETO_MAE_PESSOA varchar, 
NO_COMPLETO_PAI_PESSOA varchar,
CO_CERTIDAO_CIVIL_PESSOA int, 
CO_LIVRO_CERTIDAO varchar, 
CO_FOLHA_CERTIDAO varchar, 
CO_MATRICULA_CERTIDAO varchar, 
DT_EMISSAO_CERTIDAO date, 
SG_UF_CERTIDAO varchar,
NU_CPF_PESSOA varchar, 
NU_IDENTIDADE_PESSOA varchar, 
CO_COMPLEMENTO_PESSOA varchar,
DT_EMISSAO_IDENT_PESSOA date, 
SG_UF_IDENT_PESSOA  varchar,
SG_ORGAO_EMISSOR_PESSOA  varchar, 
CO_DEFICIENCIA_MEMB tinyint,
IN_DEF_CEGUEIRA_MEMB tinyint, 
IN_DEF_BAIXA_VISAO_MEMB tinyint,
IN_DEF_SURDEZ_PROFUNDA_MEMB tinyint, 
IN_DEF_SURDEZ_LEVE_MEMB tinyint,
IN_DEF_FISICA_MEMB tinyint, 
IN_DEF_MENTAL_MEMB tinyint, 
IN_DEF_SINDROME_DOWN_MEMB tinyint,
IN_DEF_TRANSTORNO_MENTAL_MEMB tinyint, 
IN_FREQUENTA_ESCOLA_MEMB tinyint,
NO_ESCOLA_MEMB varchar, 
CO_IBGE_MUNIC_ESCOLA_MEMB varchar, 
CO_CENSO_INEP_MEMB varchar,
CO_CURSO_FREQUENTA_MEMB tinyint, 
CO_ANO_SERIE_FREQUENTA_MEMB tinyint
````

4. Gerar tabela de extracao do MDS202402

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

<h3> Gerar dados para atualização </h3>
1. Crie uma nova pasta no bucket para os dados do mês

- ex: 202406/pessoa

2. Adiciona o arquivo ARQ_PESSOA_202406 no bucket

3. Criar a tabela pessoa202406 no Athena

4. Rodar o diff entre o ARQ_PESSOA_202406.csv e a extração MDS202402

```
SELECT 
    DISTINCT p.NU_NIS_PESSOA, p.NO_PESSOA, p.NU_CPF_PESSOA, p.DT_NASC_PESSOA
FROM mds.pessoa202406 AS p
JOIN extracao202402 AS p_ant on p.nu_nis_pessoa = p_ant.NU_NIS_PESSOA
WHERE 
  p.nu_nis_pessoa <> '' and
 (
     p.no_pessoa IS DISTINCT FROM p_ant.no_pessoa or
      p.nu_cpf_pessoa IS DISTINCT FROM p_ant.nu_cpf_pessoa or
      p.dt_nasc_pessoa IS DISTINCT FROM p_ant.dt_nasc_pessoa
  );
```

5. Validações de verificação

- quantidade de linhas
- número de linhas sem cpf
- número de linhas com com cpf com menos de 11 dígitos

6. Crie um backup da tabela programa.tb_pessoa_pbf em produção

```
create table programa.tb_pessoa_pbf_bkp2024046 as
select * from programa.tb_pessoa_pbf;
```

7. Gerar arquivo de atualização ATUALIZACAO_202406.csv, fazendo o download do resultado
 
8. Criar tabela tb_pessoa_pbf_atualizacao

```
CREATE TABLE programa.tb_pessoa_pbf_atualizacao20240614(
	co_pessoa_pbf bigserial PRIMARY KEY ,
	no_pessoa varchar(200),
	nu_cpf_pessoa varchar(11),
	nu_nis_pessoa varchar(11),
	dt_nasc_pessoa date
);
CREATE INDEX tb_pessoa_pbf_atualizacao20240614_nu_nis_pessoa_idx ON programa.tb_pessoa_pbf_atualizacao20240614USING btree (nu_nis_pessoa);
);
```

9. Popular tabela tb_pessoa_pbf_atualizacao com o resultado da extração ATUALIZACAO_202405

```
\copy programa.tb_pessoa_pbf_atualizacao20240614(nu_nis_pessoa, no_pessoa, nu_cpf_pessoa, dt_nasc_pessoa) from 'extracao202406.csv' delimiter ',' csv header;
```
10. Substitua CPF = '' por null

```
UPDATE programa.tb_pessoa_pbf_atualizacao20240614 
SET nu_cpf_pessoa = null 
WHERE nu_cpf_pessoa = '';
```

11. Verifique se existe CPFs com menos de 11 digitos e atualize, caso necessário

```
UPDATE programa.tb_pessoa_pbf_atualizacao20240614 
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
FROM programa.tb_pessoa_pbf_atualizacao20240614 AS pa
WHERE
    p.nu_nis_pessoa = pa.nu_nis_pessoa;
COMMIT ;
```