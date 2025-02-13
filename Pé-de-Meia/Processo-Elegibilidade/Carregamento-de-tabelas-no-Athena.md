---
title: Carregamento de tabelas no Athena
---


Após a execução do ETL do MDS, será necessário carregar as tabelas, geradas durante o processo, no Athena. Abaixo estão os DDL de criação das tabelas:

- Criar a tabela de pessoa_fam
```sql
CREATE EXTERNAL TABLE pessoa_fam2025XX (
    cd_ibge_cadastro VARCHAR(7),
    co_familiar_fam VARCHAR(11),
    marc_pbf tinyint,
    co_chv_natural_pessoa VARCHAR(11),
    no_pessoa VARCHAR(70),
    nu_nis_pessoa VARCHAR(11),
    dt_nasc_pessoa DATE,
    nu_cpf_pessoa VARCHAR(11),
    qt_membro_familia tinyint,
    dt_atualizacao_fam DATE 
)
STORED AS PARQUET
LOCATION 's3://pdm-dados/arquivosmds/2025XX/etl_mds/pessoa_familia/'
TBLPROPERTIES ("parquet.compression"="SNAPPY");
```

- Criar a tabela de referência mensal
```sql
CREATE EXTERNAL TABLE `mds2025XX`(
  `cd_ibge_cadastro` varchar(7), 
  `co_familiar_fam` varchar(11), 
  `marc_pbf` tinyint, 
  `co_chv_natural_pessoa` varchar(11), 
  `no_pessoa` varchar(70), 
  `nu_nis_pessoa` varchar(70), 
  `dt_nasc_pessoa` date, 
  `nu_cpf_pessoa` string, 
  `qt_membro_familia` tinyint, 
  `dt_atualizacao_fam` date, 
  `vl_renda_media_fam` double, 
  `dt_cadastramento_memb` date)
STORED AS PARQUET
LOCATION 's3://pdm-dados/arquivosmds/2025XX/etl_mds/referencia_mensal/'
TBLPROPERTIES ("parquet.compression"="SNAPPY");
```

- Tuplas EMR

```sql
CREATE EXTERNAL TABLE `tuplas_emr_2025XX`(
  `rede_co_matricula_sgp` bigint, 
  `rede_co_serie_ano` int, 
  `rede_co_unidade_ensino` bigint, 
  `rede_st_matricula_ativa` boolean, 
  `rede_st_matricula_prazo_programa` boolean, 
  `rede_dt_inicio_matricula` date, 
  `rede_dt_fim_matricula` date, 
  `rede_dt_criacao_matricula` timestamp, 
  `nu_ano_matricula` int, 
  `co_tipo_justificativa_desmatricula` int, 
  `rede_dt_inicio_periodo_letivo` date, 
  `rede_co_pessoa` bigint, 
  `rede_no_pessoa` varchar(200), 
  `rede_nu_cpf` varchar(13), 
  `rede_nu_nis` varchar(13), 
  `rede_dt_nascimento` date, 
  `ds_checksum` varchar(34), 
  `cd_ibge_cadastro` varchar(7), 
  `co_familiar_fam` varchar(11), 
  `marc_pbf` tinyint, 
  `co_chv_natural_pessoa` varchar(11), 
  `no_pessoa` varchar(70), 
  `nu_nis_pessoa` varchar(70), 
  `dt_nasc_pessoa` date, 
  `nu_cpf_pessoa` string, 
  `qt_membro_familia` tinyint, 
  `dt_atualizacao_fam` date, 
  `vl_renda_media_fam` double, 
  `dt_cadastramento_memb` date)
  STORED AS PARQUET
LOCATION 's3://pdm-dados/arquivosmds/2025XX/etl_mds/tuplas_emr/'
TBLPROPERTIES ("parquet.compression"="SNAPPY");
```

- Tuplas EJA

```sql
CREATE EXTERNAL TABLE `tuplas_eja_2025XX`(
  `rede_co_matricula_sgp` bigint, 
  `rede_co_serie_ano` int, 
  `rede_co_unidade_ensino` bigint, 
  `rede_st_matricula_ativa` boolean, 
  `rede_st_matricula_prazo_programa` boolean, 
  `rede_dt_inicio_matricula` date, 
  `rede_dt_fim_matricula` date, 
  `rede_dt_criacao_matricula` timestamp, 
  `nu_ano_matricula` int, 
  `co_tipo_justificativa_desmatricula` int, 
  `rede_dt_inicio_periodo_letivo` date, 
  `rede_co_pessoa` bigint, 
  `rede_no_pessoa` varchar(200), 
  `rede_nu_cpf` varchar(13), 
  `rede_nu_nis` varchar(13), 
  `rede_dt_nascimento` date, 
  `ds_checksum` varchar(34), 
  `cd_ibge_cadastro` varchar(7), 
  `co_familiar_fam` varchar(11), 
  `marc_pbf` tinyint, 
  `co_chv_natural_pessoa` varchar(11), 
  `no_pessoa` varchar(70), 
  `nu_nis_pessoa` varchar(70), 
  `dt_nasc_pessoa` date, 
  `nu_cpf_pessoa` string, 
  `qt_membro_familia` tinyint, 
  `dt_atualizacao_fam` date, 
  `vl_renda_media_fam` double, 
  `dt_cadastramento_memb` date)
STORED AS PARQUET
LOCATION 's3://pdm-dados/arquivosmds/2025XX/etl_mds/tuplas_eja/'
TBLPROPERTIES ("parquet.compression"="SNAPPY");
```