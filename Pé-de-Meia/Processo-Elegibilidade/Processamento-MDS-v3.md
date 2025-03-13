# Processamento da Base de Referencia Anual

### Base de Janeiro

- Subir arquivos de referência no S3
  - ARQ_FAMILIA_202402.csv
  - ARQ_PESSOA_202402.csv
- Criar tabelas no Athena
  - pessoa202402

```
CREATE EXTERNAL TABLE IF NOT EXISTS pedemeia_db.pessoa2024XX (
  cd_ibge_cadastro varchar(7),
  co_familiar_fam varchar(11),
  marc_pbf tinyint,
  co_chv_natural_pessoa varchar(11),
  dt_cadastramento_memb date,
  co_est_cadastral_memb tinyint,
  no_pessoa varchar(70),
  nu_nis_pessoa varchar(11),
  no_apelido_pessoa varchar(34),
  co_sexo_pessoa tinyint,
  dt_nasc_pessoa date,
  co_parentesco_rf_pessoa tinyint,
  co_raca_cor_pessoa tinyint,
  no_completo_mae_pessoa varchar(70),
  no_completo_pai_pessoa varchar(70),
  co_certidao_civil_pessoa tinyint,
  co_livro_certidao varchar(8),
  co_folha_certidao varchar(4),
  co_matricula_certidao varchar(32),
  dt_emissao_certidao date,
  sg_uf_certidao char(2),
  nu_cpf_pessoa varchar(11),
  nu_identidade_pessoa varchar(20),
  co_complemento_pessoa varchar(5),
  dt_emissao_ident_pessoa date,
  sg_uf_ident_pessoa char(2),
  sg_orgao_emissor_pessoa char(8),
  co_deficiencia_memb tinyint,
  in_def_cegueira_memb tinyint,
  in_def_baixa_visao_memb tinyint,
  in_def_surdez_profunda_memb tinyint,
  in_def_surdez_leve_memb tinyint,
  in_def_fisica_memb tinyint,
  in_def_mental_memb tinyint,
  in_def_sindrome_down_memb tinyint,
  in_def_transtorno_mental_memb tinyint,
  in_frequenta_escola_memb tinyint,
  no_escola_memb varchar(70),
  co_ibge_munic_escola_memb varchar(7),
  co_censo_inep_memb varchar(8),
  co_curso_frequenta_memb tinyint,
  co_ano_serie_frequenta_memb tinyint,
  in_pmig_rf_cpf_inv_memb tinyint,
  in_pmig_rf_cpf_titular_memb tinyint,
  in_pmig_memb_cpf_titular_memb tinyint,
  in_pmig_memb_cpf_inv_memb tinyint,
  in_paud_rf_cpf_inv_memb tinyint,
  in_paud_rf_cpf_titular_memb tinyint,
  in_paud_memb_cpf_titular_memb tinyint,
  in_paud_memb_cpf_inv_memb tinyint,
  marc_bpc tinyint
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
WITH SERDEPROPERTIES ('field.delim' = ';')
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat' OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://pdm-dados/arquivosmds/2024XX/pessoa/'
TBLPROPERTIES (
  'classification' = 'csv',
  'skip.header.line.count' = '1'
);
```

- familia202402

```
CREATE EXTERNAL TABLE IF NOT EXISTS pedemeia_db.familia2024XX (
  cd_ibge_cadastro varchar(7),
  co_familiar_fam varchar(11),
  marc_pbf tinyint,
  dt_atualizacao_fam date,
  no_localidade_fam varchar(76),
  no_tip_logradouro_fam varchar(38),
  no_tit_logradouro_fam varchar(38),
  no_logradouro_fam varchar(76),
  nu_logradouro_fam varchar(16),
  ds_complemento_fam varchar(22),
  ds_complemento_adic_fam varchar(75),
  nu_cep_logradouro_fam varchar(8),
  no_centro_assist_fam varchar(70),
  co_centro_assist_fam varchar(12),
  qt_membro_familia tinyint,
  vl_renda_media_fam float,
  vl_renda_total_fam float,
  marc_bpc tinyint
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
WITH SERDEPROPERTIES ('field.delim' = ';')
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat' OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://pdm-dados/arquivosmds/2024XX/familia/'
TBLPROPERTIES (
  'classification' = 'csv',
  'skip.header.line.count' = '1'
);
```

- importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).
- Gerar tabela pessoa_fam202402

```
create table pessoa_fam202402
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202402/pessoa_fam/'
) AS 
select 
    distinct p.CD_IBGE_CADASTRO,p.CO_FAMILIAR_FAM,p.MARC_PBF,p.CO_CHV_NATURAL_PESSOA,p.NO_PESSOA,
    case 
        when p.NU_NIS_PESSOA =  '' then null
        else p.nu_nis_pessoa
    end as NU_NIS_PESSOA,
    p.DT_NASC_PESSOA,
    case 
        when NU_CPF_PESSOA = '' then null 
        else lpad(p.NU_CPF_PESSOA,11,'0')
    end as NU_CPF_PESSOA, 
    f.qt_membro_familia,
    f.dt_atualizacao_fam
from familia202402 f
join pessoa202402 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

### Base de Junho

- Subir arquivos de referência no S3
  - ARQ_FAMILIA_202407.csv
  - ARQ_PESSOA_202407.csv
- Criar tabelas no Athena
  - pessoa202407
  - familia202407
  - importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).
- Gerar tabela pessoa_fam202402

```
create table pessoa_fam202407
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202407/pessoa_fam/'
) AS 
select 
    distinct p.CD_IBGE_CADASTRO,p.CO_FAMILIAR_FAM,p.MARC_PBF,p.CO_CHV_NATURAL_PESSOA,p.NO_PESSOA,
    case 
        when p.NU_NIS_PESSOA =  '' then null
        else p.nu_nis_pessoa
    end as NU_NIS_PESSOA,
    p.DT_NASC_PESSOA,
    case 
        when NU_CPF_PESSOA = '' then null 
        else lpad(p.NU_CPF_PESSOA,11,'0')
    end as NU_CPF_PESSOA, 
    f.qt_membro_familia,
    f.dt_atualizacao_fam
from familia202407 f
join pessoa202407 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

### Base de referencia anual

```
create table mds2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2024/'
) AS 
with 
juncao as (
    select 
        pjan.cd_ibge_cadastro as pjan_cd_ibge_cadastro,
        pjan.co_familiar_fam as pjan_co_familiar_fam,
        pjan.marc_pbf as pjan_marc_pbf,
        pjan.co_chv_natural_pessoa as pjan_co_chv_natural_pessoa,
        pjan.dt_atualizacao_fam as pjan_dt_atualizacao_fam,
        pjan.no_pessoa as pjan_no_pessoa,
        pjan.nu_nis_pessoa as pjan_nu_nis_pessoa,
        pjan.dt_nasc_pessoa as pjan_dt_nasc_pessoa,
        pjan.nu_cpf_pessoa as pjan_nu_cpf_pessoa,
        pjan.qt_membro_familia as pjan_qt_membro_familia,
        case when pjan.co_chv_natural_pessoa is not null then 1 else null end as pjan_mes,
        pjun.cd_ibge_cadastro as pjun_cd_ibge_cadastro,
        pjun.co_familiar_fam as pjun_co_familiar_fam,
        pjun.marc_pbf as pjun_marc_pbf,
        pjun.co_chv_natural_pessoa as pjun_co_chv_natural_pessoa,
        pjun.dt_atualizacao_fam as pjun_dt_atualizacao_fam,
        pjun.no_pessoa as pjun_no_pessoa,
        pjun.nu_nis_pessoa as pjun_nu_nis_pessoa,
        pjun.dt_nasc_pessoa as pjun_dt_nasc_pessoa,
        pjun.nu_cpf_pessoa as pjun_nu_cpf_pessoa,
        pjun.qt_membro_familia as pjun_qt_membro_familia,
        vl_renda_media_fam,
        dt_cadastramento_memb,
        case when pjun.co_chv_natural_pessoa is not null then 2 else null end as pjun_mes
    from pessoa_fam202402 pjan full outer join pessoa_fam202407 pjun on pjan.co_chv_natural_pessoa = pjun.co_chv_natural_pessoa
)
select 
    coalesce(pjun_cd_ibge_cadastro, pjan_cd_ibge_cadastro) as cd_ibge_cadastro,
    coalesce(pjun_co_familiar_fam, pjan_co_familiar_fam) as co_familiar_fam,
    coalesce(pjan_marc_pbf,pjun_marc_pbf) as marc_pbf, --janeiro prevalece para o MARC_PBF
    coalesce(pjun_co_chv_natural_pessoa,pjan_co_chv_natural_pessoa) as co_chv_natural_pessoa,
    coalesce(pjun_dt_atualizacao_fam,pjan_dt_atualizacao_fam) as dt_atualizacao_fam,
    coalesce(pjun_no_pessoa,pjan_no_pessoa) as no_pessoa,
    coalesce(pjun_nu_nis_pessoa,pjan_nu_nis_pessoa) as nu_nis_pessoa,
    coalesce(pjun_dt_nasc_pessoa,pjan_dt_nasc_pessoa) as dt_nasc_pessoa,
    coalesce(pjun_nu_cpf_pessoa,pjan_nu_cpf_pessoa) as nu_cpf_pessoa,
    coalesce(pjan_qt_membro_familia,pjun_qt_membro_familia) as qt_membro_familia, -- janeiro prevalece para QT_MEMBRO_FAM
    dt_cadastramento_memb,
    vl_renda_media_fam,
    coalesce(pjun_mes,pjan_mes) as mes_origem
from juncao;
```

### Base de referência anual 2025
Criando a tabela de pessoa_fam202503
```sql
create table pessoa_fam202503
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202503/pessoa_fam/'
) AS 
select 
    distinct 
    p.cd_ibge_cadastro,
    p.co_familiar_fam,
    p.marc_pbf,
    p.co_chv_natural_pessoa,
    f.dt_atualizacao_fam,
    p.no_pessoa, 
    case 
        when p.nu_nis_pessoa =  '' then null
        else p.nu_nis_pessoa
    end as nu_nis_pessoa,
    p.dt_nasc_pessoa,
    case 
        when nu_cpf_pessoa = '' then null 
        else lpad(p.nu_cpf_pessoa,11,'0')
    end as nu_cpf_pessoa, 
    f.qt_membro_familia,
    f.vl_renda_media_fam,
    p.dt_cadastramento_memb
from familia202503 f
join pessoa202503 p on p.co_familiar_fam = f.co_familiar_fam;
```

Criando a referência anual 2025, acrescentando a coluna de `mes_origem`
```sql
create table mds2025
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2025/'
) AS 
select *, 1 as mes_origem from pessoa_fam202503
```

# Atualização Mensal

- Subir arquivos de referência no S3
  - ARQ_FAMILIA_2024XX.csv
  - ARQ_PESSOA_2024XX.csv
- Criar tabelas no Athena
  - pessoa2024XX
  - familia2024XX
  - importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).
- Gerar tabela pessoa_fam2024XX

```
create table pessoa_fam2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/2024XX/pessoa_fam/'
) AS 
select 
    distinct p.CD_IBGE_CADASTRO,p.CO_FAMILIAR_FAM,p.MARC_PBF,p.CO_CHV_NATURAL_PESSOA,p.NO_PESSOA,
    case 
        when p.NU_NIS_PESSOA =  '' then null
        else p.nu_nis_pessoa
    end as NU_NIS_PESSOA,
    p.DT_NASC_PESSOA,
    case 
        when NU_CPF_PESSOA = '' then null 
        else lpad(p.NU_CPF_PESSOA,11,'0')
    end as NU_CPF_PESSOA, 
    f.qt_membro_familia,
    f.dt_atualizacao_fam
from familia2024XX f
join pessoa2024XX p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

- Criação da referência mensal (**Precisa de revisão**)

```
create table mds2024XX_rep_cpf_nis_chv
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2024XX/rep_cpf_nis_chv/'
) AS
select 
    coalesce(atu.co_chv_natural_pessoa,ref.co_chv_natural_pessoa) as co_chv_natural_pessoa,
    coalesce(atu.cd_ibge_cadastro,ref.cd_ibge_cadastro) as cd_ibge_cadastro,
    coalesce(atu.co_familiar_fam,ref.co_familiar_fam) as co_familiar_fam,
    ref.marc_pbf,
    coalesce(atu.dt_atualizacao_fam,ref.dt_atualizacao_fam) as dt_atualizacao_fam,
    coalesce(atu.no_pessoa,ref.no_pessoa) as no_pessoa,
    coalesce(atu.nu_nis_pessoa,ref.nu_nis_pessoa) as nu_nis_pessoa,
    coalesce(atu.dt_nasc_pessoa,ref.dt_nasc_pessoa) as dt_nasc_pessoa,
    coalesce(atu.nu_cpf_pessoa,ref.nu_cpf_pessoa) as nu_cpf_pessoa,
    ref.qt_membro_familia,
    ref.dt_cadastramento_memb,
    ref.vl_renda_media_fam,
    case when atu.co_chv_natural_pessoa is not null then 3 else mes_origem end as mes_origem
from mds2024 ref left join pessoa_fam2024XX atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
union
select 
    coalesce(atu.co_chv_natural_pessoa,ref.co_chv_natural_pessoa) as co_chv_natural_pessoa,
    coalesce(atu.cd_ibge_cadastro,ref.cd_ibge_cadastro) as cd_ibge_cadastro,
    coalesce(atu.co_familiar_fam,ref.co_familiar_fam) as co_familiar_fam,
    ref.marc_pbf,
    coalesce(atu.dt_atualizacao_fam,ref.dt_atualizacao_fam) as dt_atualizacao_fam,
    coalesce(atu.no_pessoa,ref.no_pessoa) as no_pessoa,
    coalesce(atu.nu_nis_pessoa,ref.nu_nis_pessoa) as nu_nis_pessoa,
    coalesce(atu.dt_nasc_pessoa,ref.dt_nasc_pessoa) as dt_nasc_pessoa,
    coalesce(atu.nu_cpf_pessoa,ref.nu_cpf_pessoa) as nu_cpf_pessoa,
    ref.qt_membro_familia,
    ref.dt_cadastramento_memb,
    ref.vl_renda_media_fam,
    case when atu.co_chv_natural_pessoa is not null then 3 else mes_origem end as mes_origem
from mds2024 ref left join pessoa_fam2024XX atu on ref.nu_cpf_pessoa=atu.nu_cpf_pessoa
union
select 
    coalesce(atu.co_chv_natural_pessoa,ref.co_chv_natural_pessoa) as co_chv_natural_pessoa,
    coalesce(atu.cd_ibge_cadastro,ref.cd_ibge_cadastro) as cd_ibge_cadastro,
    coalesce(atu.co_familiar_fam,ref.co_familiar_fam) as co_familiar_fam,
    ref.marc_pbf,
    coalesce(atu.dt_atualizacao_fam,ref.dt_atualizacao_fam) as dt_atualizacao_fam,
    coalesce(atu.no_pessoa,ref.no_pessoa) as no_pessoa,
    coalesce(atu.nu_nis_pessoa,ref.nu_nis_pessoa) as nu_nis_pessoa,
    coalesce(atu.dt_nasc_pessoa,ref.dt_nasc_pessoa) as dt_nasc_pessoa,
    coalesce(atu.nu_cpf_pessoa,ref.nu_cpf_pessoa) as nu_cpf_pessoa,
    ref.qt_membro_familia,
    ref.dt_cadastramento_memb,
    ref.vl_renda_media_fam,
    case when atu.co_chv_natural_pessoa is not null then 3 else mes_origem end as mes_origem
from mds2024 ref left join pessoa_fam2024XX atu on ref.nu_nis_pessoa=atu.nu_nis_pessoa;
```

### Remoção de duplicações

!!!!TODO REMOVER CO CHV NATURAL PESSOA DUPLICADO!!!!

- Remoção de CPF duplicado (**Precisa de revisão**)

```
create table mds2024XX_rep_nis_chv
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2024XX/rep_nis_chv/'
) AS
with
pessoas_rankeadas as(
    select p.*,row_number() over (partition by case when nu_cpf_pessoa is null then 'null group' else nu_cpf_pessoa end order by dt_atualizacao_fam desc, mes_origem desc,vl_renda_media_fam asc nulls last) as row_num from mds2024XX_rep_cpf_nis_chv p
)
select cd_ibge_cadastro,co_familiar_fam,marc_pbf,co_chv_natural_pessoa,no_pessoa,nu_nis_pessoa,dt_nasc_pessoa,nu_cpf_pessoa,qt_membro_familia,dt_atualizacao_fam,vl_renda_media_fam,dt_cadastramento_memb,mes_origem
from pessoas_rankeadas where row_num = 1 or nu_cpf_pessoa is null;
```

- Remoção de NIS duplicado (**Precisa de revisão**)

```
create table mds2024XX_rep_chv
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2024XX/rep_chv/'
) AS
with
pessoas_rankeadas as(
    select p.*,row_number() over (partition by case when nu_nis_pessoa is null then 'null group' else nu_nis_pessoa end order by dt_atualizacao_fam desc,mes_origem desc,vl_renda_media_fam asc nulls last) as row_num from mds2024XX_rep_nis_chv p
)
select cd_ibge_cadastro,co_familiar_fam,marc_pbf,co_chv_natural_pessoa,no_pessoa,nu_nis_pessoa,dt_nasc_pessoa,nu_cpf_pessoa,qt_membro_familia,dt_atualizacao_fam,vl_renda_media_fam,dt_cadastramento_memb,mes_origem
from pessoas_rankeadas where row_num = 1 or nu_nis_pessoa is null;
```

- Remoção de co_chv_natural_pessoa duplicado (**Precisa de revisão**)

```
create table mds2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/mds2024XX/mds/'
) AS
with
pessoas_rankeadas as(
    select p.*,row_number() over (partition by case when co_chv_natural_pessoa is null then 'null group' else co_chv_natural_pessoa end order by dt_atualizacao_fam desc,mes_origem desc,vl_renda_media_fam asc nulls last) as row_num from mds2024XX_rep_chv p
)
select cd_ibge_cadastro,co_familiar_fam,marc_pbf,co_chv_natural_pessoa,no_pessoa,nu_nis_pessoa,dt_nasc_pessoa,nu_cpf_pessoa,qt_membro_familia,dt_atualizacao_fam,vl_renda_media_fam,dt_cadastramento_memb
from pessoas_rankeadas where row_num = 1 or co_chv_natural_pessoa is null;
```

# Extração de Dados do SGP

### Exportação dos dados para CSV

- Tuplas EMR

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	tms.created_at as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	case 
		when no_pessoa ~ '[,;\n"]' then regexp_replace(replace(replace(replace(no_pessoa,',',''),';',''),'"',''),'\n|\r',' ','g')
		else no_pessoa
	end as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	ds_hash_matricula as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano not in (45, 48, 62, 63, 67,71,74);
```

- Tuplas EJA

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	tms.created_at as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	case 
		when no_pessoa ~ '[,;\n"]' then regexp_replace(replace(replace(replace(no_pessoa,',',''),';',''),'"',''),'\n|\r',' ','g')
		else no_pessoa
	end as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	ds_hash_matricula as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano in (45, 48, 62, 63, 67,71,74);
```

### Criação das tabelas no Athena

- Subir os dados no S3
  - arquivossgp/2024XX/emr_raw
  - arquivossgp/2024XX/eja_raw
- Importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).
- sgp_emr_2024XX_raw

```
CREATE EXTERNAL TABLE IF NOT EXISTS `pedemeia_db`.`sgp_emr_202412_raw` (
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
  `ds_checksum` varchar(34)
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
WITH SERDEPROPERTIES ('field.delim' = ';')
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat' OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://pdm-dados/arquivossgp/202412/emr_raw/'
TBLPROPERTIES (
  'classification' = 'csv',
  'skip.header.line.count' = '1'
);
```

- sgp_emr_2024XX

```
create table sgp_emr_2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivossgp/2024XX/emr'
) AS 
select 
    rede_co_matricula_sgp,
    rede_co_serie_ano,
    rede_co_unidade_ensino,
    rede_st_matricula_ativa,
    rede_st_matricula_prazo_programa,
    rede_dt_inicio_matricula,
    rede_dt_fim_matricula,
    rede_dt_criacao_matricula,
    nu_ano_matricula,
    co_tipo_justificativa_desmatricula,
    rede_dt_inicio_periodo_letivo,
    rede_co_pessoa,
    rede_no_pessoa,
    case when rede_nu_cpf <> '' then replace(rede_nu_cpf, '"','') else null end as rede_nu_cpf,
    case when rede_nu_nis <> '' then replace(rede_nu_nis, '"','') else null end as rede_nu_nis,
    rede_dt_nascimento,
    case when ds_checksum <> '' then replace(ds_checksum, '"','') else null end as ds_checksum
from sgp_emr_2024XX_raw;
```

- sgp_eja_2024XX_raw

```
CREATE EXTERNAL TABLE IF NOT EXISTS `pedemeia_db`.`sgp_eja_2024XX_raw` (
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
  `ds_checksum` varchar(34)
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
WITH SERDEPROPERTIES ('field.delim' = ';')
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat' OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://pdm-dados/arquivossgp/2024XX/eja_raw/'
TBLPROPERTIES (
  'classification' = 'csv',
  'skip.header.line.count' = '1'
);
```

- sgp_eja_2024XX

```
create table sgp_eja_2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivossgp/2024XX/eja'
) AS 
select 
    rede_co_matricula_sgp,
    rede_co_serie_ano,
    rede_co_unidade_ensino,
    rede_st_matricula_ativa,
    rede_st_matricula_prazo_programa,
    rede_dt_inicio_matricula,
    rede_dt_fim_matricula,
    rede_dt_criacao_matricula,
    nu_ano_matricula,
    co_tipo_justificativa_desmatricula,
    rede_dt_inicio_periodo_letivo,
    rede_co_pessoa,
    rede_no_pessoa,
    case when rede_nu_cpf <> '' then replace(rede_nu_cpf, '"','') else null end as rede_nu_cpf,
    case when rede_nu_nis <> '' then replace(rede_nu_nis, '"','') else null end as rede_nu_nis,
    rede_dt_nascimento,
    case when ds_checksum <> '' then replace(ds_checksum, '"','') else null end as ds_checksum
from sgp_eja_2024XX_raw;
```

# Geração das Tuplas do Mês

### Tuplas EMR

```
create table tuplas_emr_2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/elegibilidade/2024XX/tuplas_emr/'
) AS 
with 
match_cpf as (
    select * from sgp_emr_2024XX s join mds2024XX r on (s.rede_nu_cpf = r.nu_cpf_pessoa)
),
match_nis as (
    select s.*,r.* from sgp_emr_2024XX s join mds2024XX r on (s.rede_nu_nis = r.nu_nis_pessoa) 
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp where mc.rede_co_matricula_sgp is null 
),
sem_match as (
    select s.*,null,null,null,null,null,null,null,null,null,null,null,null from sgp_emr_2024XX s 
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp
    left join match_nis mn on s.rede_co_matricula_sgp = mn.rede_co_matricula_sgp 
    where mc.rede_co_matricula_sgp is null and mn.rede_co_matricula_sgp is null
)
select * from match_cpf 
union
select * from match_nis
union
select * from sem_match;
```

- Exportar CSV de tuplas_emr para EC2

```
select 
    rede_co_matricula_sgp, 
    rede_co_serie_ano, 
    rede_co_unidade_ensino,
    rede_st_matricula_ativa,
    rede_st_matricula_prazo_programa,
    rede_dt_inicio_matricula, 
    rede_dt_fim_matricula,
    rede_dt_criacao_matricula, 
    rede_dt_inicio_periodo_letivo,
    nu_ano_matricula,
    co_tipo_justificativa_desmatricula,
    rede_co_pessoa,
    rede_no_pessoa,
    rede_nu_cpf,
    rede_nu_nis,
    rede_dt_nascimento,
    ds_checksum, 
    cd_ibge_cadastro as mds_cd_ibge_cadastro,
    co_familiar_fam as mds_co_familiar_fam,
    marc_pbf as mds_marc_pbf, 
    co_chv_natural_pessoa as mds_co_chv_natural_pessoa,
    no_pessoa as mds_no_pessoa_mds,
    nu_nis_pessoa as mds_nu_nis, 
    dt_nasc_pessoa as mds_dt_nascimento, 
    nu_cpf_pessoa as mds_nu_cpf,
    qt_membro_familia as mds_qt_membro_familia, 
    vl_renda_media_fam as mds_vl_renda_media_fam
from tuplas_emr_2024XX;
```

### Tuplas EJA

```
create table tuplas_eja_2024XX
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/elegibilidade/2024XX/tuplas_eja/'
) AS 
with 
match_cpf as (
    select * from sgp_eja_2024XX s join mds2024XX r on (s.rede_nu_cpf = r.nu_cpf_pessoa)
),
match_nis as (
    select s.*,r.* from sgp_eja_2024XX s join mds2024XX r on (s.rede_nu_nis = r.nu_nis_pessoa) 
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp where mc.rede_co_matricula_sgp is null 
),
sem_match as (
    select s.*,null,null,null,null,null,null,null,null,null,null,null,null from sgp_eja_2024XX s 
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp
    left join match_nis mn on s.rede_co_matricula_sgp = mn.rede_co_matricula_sgp 
    where mc.rede_co_matricula_sgp is null and mn.rede_co_matricula_sgp is null
)
select * from match_cpf 
union
select * from match_nis
union
select * from sem_match;
```

- Exportar CSV de tuplas_eja para EC2

```
select 
    rede_co_matricula_sgp, 
    rede_co_serie_ano, 
    rede_co_unidade_ensino,
    rede_st_matricula_ativa,
    rede_st_matricula_prazo_programa,
    rede_dt_inicio_matricula, 
    rede_dt_fim_matricula,
    rede_dt_criacao_matricula, 
    rede_dt_inicio_periodo_letivo,
    nu_ano_matricula,
    co_tipo_justificativa_desmatricula,
    rede_co_pessoa,
    rede_no_pessoa,
    rede_nu_cpf,
    rede_nu_nis,
    rede_dt_nascimento,
    ds_checksum, 
    cd_ibge_cadastro as mds_cd_ibge_cadastro,
    co_familiar_fam as mds_co_familiar_fam,
    marc_pbf as mds_marc_pbf, 
    co_chv_natural_pessoa as mds_co_chv_natural_pessoa,
    no_pessoa as mds_no_pessoa_mds,
    nu_nis_pessoa as mds_nu_nis, 
    dt_nasc_pessoa as mds_dt_nascimento, 
    nu_cpf_pessoa as mds_nu_cpf,
    qt_membro_familia as mds_qt_membro_familia, 
    vl_renda_media_fam as mds_vl_renda_media_fam
from tuplas_eja_2024XX;
```

# Validação das TCIs

### Tuplas EMR

**OBS:** onde aparece _2025-02-07_ deve ser substituido pela data de fechamento da janela de frequência.

```
select count(1) from tuplas_emr_2024XX;

--matriculas ativas
select count(1) from tuplas_emr_2024XX where (rede_st_matricula_ativa = True);

-- TCI 1101 idade
select count(1) from tuplas_emr_2024XX 
where (rede_st_matricula_ativa = True
OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
OR rede_dt_fim_matricula > date '2025-02-07'))
and rede_co_serie_ano between 25 and 38
and rede_dt_nascimento not between date '1999-04-01' and date '2010-03-31' 

-- TCI 1102 serie 
select count(1) from tuplas_emr_2024XX 
where (rede_st_matricula_ativa = True
OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
OR rede_dt_fim_matricula > date '2025-02-07'))
and (rede_co_serie_ano < 25 or rede_co_serie_ano >38)

--TCI 1201 
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
)
and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and rede_nu_cpf <> nu_cpf_pessoa

--TCI 1202 cpf não encontrado
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and nu_cpf_pessoa is null

--TCI 1206 nome 
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
)
and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null  and
LOWER(
            regexp_replace(
                regexp_replace(
                    regexp_replace(
                        regexp_replace(
                            regexp_replace(
                                regexp_replace(
                                    regexp_replace(
                                        regexp_replace(
                                            split(rede_no_pessoa, ' ')[1],
                                            '[áàãâäåæÁÀÃÂÄ]', 'a'
                                        ),
                                        '[éèêëÉÈÊË]', 'e'
                                    ),
                                    '[íìîïÍÌÎÏ]', 'i'
                                ),
                                '[óòõôöøœÓÒÕÔÖ]', 'o'
                            ),
                            '[úùûüÚÙÛÜ]', 'u'
                        ),
                        '[çÇ]', 'c'
                    ),
                    '[ñÑ]', 'n'
                ),
                '[ýÝÿ]', 'y'
            )
        ) <>
LOWER(
            regexp_replace(
                regexp_replace(
                    regexp_replace(
                        regexp_replace(
                            regexp_replace(
                                regexp_replace(
                                    regexp_replace(
                                        regexp_replace(
                                            split(no_pessoa, ' ')[1],
                                            '[áàãâäåæÁÀÃÂÄ]', 'a'
                                        ),
                                        '[éèêëÉÈÊË]', 'e'
                                    ),
                                    '[íìîïÍÌÎÏ]', 'i'
                                ),
                                '[óòõôöøœÓÒÕÔÖ]', 'o'
                            ),
                            '[úùûüÚÙÛÜ]', 'u'
                        ),
                        '[çÇ]', 'c'
                    ),
                    '[ñÑ]', 'n'
                ),
                '[ýÝÿ]', 'y'
            )
        )

--TCI 1207 dt_nascimento
select count(1) from tuplas_emr_2024XX 
where  (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and rede_dt_nascimento <> dt_nasc_pessoa

--TCI 1209 não encontrado
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is null

--TCI 1210 nis divergente
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and rede_nu_nis <> nu_nis_pessoa

--TCI 1212 renda superior
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and vl_renda_media_fam > 706

--TCI 1213 
select count(1) from tuplas_emr_2024XX 
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano between 25 and 38
and co_chv_natural_pessoa is not null and marc_pbf = 1 and qt_membro_familia < 2
```

### Tuplas EJA

```
--714.243
select count(1) from tuplas_eja_2024XX;

--matriculas ativas 547.304
select count(1) from tuplas_eja_2024XXwhere rede_st_matricula_ativa = True;

-- TCI 2101 idade 268.873
select count(1) from tuplas_eja_2024XX
where (
  rede_st_matricula_ativa = True
  OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
  OR rede_dt_fim_matricula > date '2025-02-07')
)
and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and rede_dt_nascimento not between date '2000-01-01'  and date '2005-12-31'

-- TCI 2102 serie 0
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
)
and rede_co_serie_ano not in (45, 48, 62, 63, 67,71,74)

--TCI 1108 prazo programa 165.116*


--TCI 2201 696
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and rede_nu_cpf <> nu_cpf_pessoa

--TCI 2202 cpf não encontrado 77
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and nu_cpf_pessoa is null

--TCI 2206 nome 7.245
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null  and
LOWER(
            regexp_replace(
                regexp_replace(
                    regexp_replace(
                        regexp_replace(
                            regexp_replace(
                                regexp_replace(
                                    regexp_replace(
                                        regexp_replace(
                                            split(rede_no_pessoa, ' ')[1],
                                            '[áàãâäåæÁÀÃÂÄ]', 'a'
                                        ),
                                        '[éèêëÉÈÊË]', 'e'
                                    ),
                                    '[íìîïÍÌÎÏ]', 'i'
                                ),
                                '[óòõôöøœÓÒÕÔÖ]', 'o'
                            ),
                            '[úùûüÚÙÛÜ]', 'u'
                        ),
                        '[çÇ]', 'c'
                    ),
                    '[ñÑ]', 'n'
                ),
                '[ýÝÿ]', 'y'
            )
        ) <>
LOWER(
            regexp_replace(
                regexp_replace(
                    regexp_replace(
                        regexp_replace(
                            regexp_replace(
                                regexp_replace(
                                    regexp_replace(
                                        regexp_replace(
                                            split(no_pessoa, ' ')[1],
                                            '[áàãâäåæÁÀÃÂÄ]', 'a'
                                        ),
                                        '[éèêëÉÈÊË]', 'e'
                                    ),
                                    '[íìîïÍÌÎÏ]', 'i'
                                ),
                                '[óòõôöøœÓÒÕÔÖ]', 'o'
                            ),
                            '[úùûüÚÙÛÜ]', 'u'
                        ),
                        '[çÇ]', 'c'
                    ),
                    '[ñÑ]', 'n'
                ),
                '[ýÝÿ]', 'y'
            )
        )

--TCI 2207 dt_nascimento 7.534
select count(1) from tuplas_eja_2024XX
where  (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and rede_dt_nascimento <> dt_nasc_pessoa

--TCI 2209 não encontrado 137.929
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is null

--TCI 2210 nis divergente 5.992
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and rede_nu_nis <> nu_nis_pessoa

--TCI 2212 renda superior 41.982
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and vl_renda_media_fam > 706

--TCI 2213 312
select count(1) from tuplas_eja_2024XX
where (
    rede_st_matricula_ativa = True
    OR (co_tipo_justificativa_desmatricula IN (10, 11, 12, 13)
    OR rede_dt_fim_matricula > date '2025-02-07')
) and rede_co_serie_ano in (45, 48, 62, 63, 67,71,74)
and co_chv_natural_pessoa is not null and marc_pbf = 1 and qt_membro_familia < 2
```