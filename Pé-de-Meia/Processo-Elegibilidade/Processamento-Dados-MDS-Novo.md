Sumário
1. Processamento da base de Referência de Janeiro
2. Processamento da base de Referência de Junho 
3. Processamento da base de Referência do Ano
4. Processamento dos Meses Subsequentes

# Processamento da Base de Referência de Janeiro

## 1. Criar pastas
- mds/arquivosmds/
- mds/arquivosmds/202402/pessoa
- mds/arquivosmds/202402/familia
- mds/arquivosmds/202402/referencia

## 2. Subir os arquivos de referência nas respectivas pastas
- ARQ_FAMILIA_202402.csv
- ARQ_PESSOA_202402.csv

## 3. Criar as tabelas pessoa202402 e familia202402 no Athena

- importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).

## 4. Gerar tabela pessoa_familia
- pessoa_fam202402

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
join pessoa202402 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM

```
- remover cpfs duplicados, considerando quem tem data de atualização mais recente

```
create table referencia202402
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202402/referencia/'
) AS 
with
pessoas_rankeadas as(
    select p.*,row_number() over (partition by case when nu_cpf_pessoa is null then 'null group' else nu_cpf_pessoa end order by dt_atualizacao_fam desc) as row_num from pessoa_fam202402 p
)
select cd_ibge_cadastro,co_familiar_fam,marc_pbf,co_chv_natural_pessoa,no_pessoa,nu_nis_pessoa,dt_nasc_pessoa,nu_cpf_pessoa,qt_membro_familia,dt_atualizacao_fam
from pessoas_rankeadas where row_num = 1 or nu_cpf_pessoa is null;
```

# Processamento da Base de Referência de Junho

## 1. Criar pastas
- mds/arquivosmds/
- mds/arquivosmds/202407/pessoa
- mds/arquivosmds/202407/familia
- mds/arquivosmds/202407/referencia

## 2. Subir os arquivos de referência nas respectivas pastas
- ARQ_FAMILIA_202407.csv
- ARQ_PESSOA_202407.csv

## 3. Criar as tabelas pessoa202407 e familia202407 no Athena

- importação de colunas em massa [aqui](https://docs.google.com/spreadsheets/d/15-CNrAFtaEWihpYcpLIZO0zP0JQNcREH5J9-oCnsXrc/edit?usp=sharing).

## 4. Gerar tabela pessoa_familia
- pessoa_fam202402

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
    f.dt_atualizacao_fam,
    vl_renda_media_fam,
    dt_cadastramento_memb
from familia202407 f
join pessoa202407 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;

```
- remover cpfs duplicados, considerando quem tem data de atualização mais recente

```
create table referencia202402
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202402/referencia/'
) AS 
with
pessoas_rankeadas as(
    select p.*,row_number() over (partition by case when nu_cpf_pessoa is null then 'null group' else nu_cpf_pessoa end order by dt_atualizacao_fam desc) as row_num from pessoa_fam202402 p
)
select cd_ibge_cadastro,co_familiar_fam,marc_pbf,co_chv_natural_pessoa,no_pessoa,nu_nis_pessoa,dt_nasc_pessoa,nu_cpf_pessoa,qt_membro_familia,dt_atualizacao_fam,vl_renda_media_fam,dt_cadastramento_memb
from pessoas_rankeadas where row_num = 1 or nu_cpf_pessoa is null;
```

# Gerar a Base de Referência Anual

- União dos dados de referência de janeiro e junho
- Se a pessoa existe nas duas bases, considera-se os dados mais atualizados
  - com exceção do MARC_PBF e QT_MEMBRO_FAM, que são mantidos de janeiro
- Query

```
create table referencia2024_repet
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/2024_com_repet'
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
        dt_cadastramento_memb
    from referencia202402 pjan full outer join referencia202407 pjun on pjan.co_chv_natural_pessoa = pjun.co_chv_natural_pessoa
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
    vl_renda_media_fam
from juncao;
```
- Eliminar cpfs repetidos
  - em caso de repetição considera o registro mais recente, porém conserva o marc_pbf e qt_membro_fam mais antigo
```
create table referencia2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/2024'
) AS 
with
registros_recentes as(
    select p.*,row_number() over (partition by nu_cpf_pessoa order by dt_atualizacao_fam desc) as row_num_recente from referencia2024_repet p
),
registros_antigos as (
    select p.*,row_number() over (partition by nu_cpf_pessoa order by dt_atualizacao_fam asc) as row_num_antigo from referencia2024_repet p
)
select 
    rec.cd_ibge_cadastro,
    rec.co_familiar_fam,
    ant.marc_pbf,-- prevalece o mais antigo
    rec.co_chv_natural_pessoa,
    rec.dt_atualizacao_fam,
    rec.no_pessoa,
    rec.nu_nis_pessoa,
    rec.dt_nasc_pessoa,
    rec.nu_cpf_pessoa,
    ant.qt_membro_familia,--prevalece o mais recente
    rec.dt_cadastramento_memb,
    rec.vl_renda_media_fam
from registros_recentes rec join registros_antigos ant on rec.nu_cpf_pessoa = ant.nu_cpf_pessoa
where rec.row_num_recente = 1 and ant.row_num_antigo = 1
union all 
select * from referencia2024_repet where nu_cpf_pessoa is null;
```

- Eliminar nis repetidos

```
create table referencia_anual_2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/referencia2024'
) AS 
with
registros_recentes as(
    select p.*,row_number() over (partition by nu_nis_pessoa order by dt_atualizacao_fam desc) as row_num_recente from referencia2024 p
),
registros_antigos as (
    select p.*,row_number() over (partition by nu_nis_pessoa order by dt_atualizacao_fam asc) as row_num_antigo from referencia2024 p
)
select 
    rec.cd_ibge_cadastro,
    rec.co_familiar_fam,
    ant.marc_pbf,-- prevalece o mais antigo
    rec.co_chv_natural_pessoa,
    rec.dt_atualizacao_fam,
    rec.no_pessoa,
    rec.nu_nis_pessoa,
    rec.dt_nasc_pessoa,
    rec.nu_cpf_pessoa,
    ant.qt_membro_familia,--prevalece o mais recente
    rec.dt_cadastramento_memb,
    rec.vl_renda_media_fam
from registros_recentes rec join registros_antigos ant on rec.nu_nis_pessoa = ant.nu_nis_pessoa
where rec.row_num_recente = 1 and ant.row_num_antigo = 1
union all 
select * from referencia2024 where nu_nis_pessoa is null;
```

# Processamento das Tuplas para o Primeiro Mês

## Gerar dados SGP

- Criar pasta para o mês
 - pdm-dados/arquivossgp/202407
- extrair dados do esquema sgp

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	date(tms.created_at) as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	no_pessoa as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	null as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano not in (45, 48, 62, 63, 67,71,74);
```
- exportar csv gerado para pasta do mês

## Criar a tabela sgp do mes no athena
- sgp202408.csv
- colunas

```
rede_co_matricula_sgp bigint,
rede_co_serie_ano tinyint,
rede_co_unidade_ensino bigint,
rede_st_matricula_ativa boolean,
rede_st_matricula_prazo_programa boolean,
rede_dt_inicio_matricula date, 
rede_dt_fim_matricula date,
rede_dt_criacao_matricula date,
nu_ano_matricula int,
co_tipo_justificativa_desmatricula tinyint,
rede_dt_inicio_periodo_letivo date,
rede_co_pessoa bigint,
rede_no_pessoa varchar,
rede_nu_cpf varchar,
rede_nu_nis varchar,
rede_dt_nascimento date,
ds_checksum varchar
```

## Tratar os dados do sgp

```
create table sgp202408_tratado
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivossgp/202408_tratado'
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
    date(rede_dt_inicio_periodo_letivo) as rede_dt_inicio_periodo_letivo,
    rede_co_pessoa,
    rede_no_pessoa,
    case when rede_nu_cpf <> '' then replace(rede_nu_cpf, '"','') else null end as rede_nu_cpf,
    case when rede_nu_nis <> '' then replace(rede_nu_nis, '"','') else null end as rede_nu_nis,
    rede_dt_nascimento,
    ds_checksum
from sgp202408
where rede_co_matricula_sgp is not null;
```

## Fazer o left join entre a tabela sgp e a tabela de referência

```
create table tuplas202408
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/elegibilidade/202408'
) AS 
with 
match_cpf as (
    select * from sgp202408_tratado s join referencia_anual_2024 r on (s.rede_nu_cpf = r.nu_cpf_pessoa) -- 5.297.150
),
match_nis as (
    select s.*,r.* from sgp202408_tratado s join referencia_anual_2024 r on (s.rede_nu_nis = r.nu_nis_pessoa) -- 72.552
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp where mc.rede_co_matricula_sgp is null
),
sem_match as (
    select s.*,null,null,null,null,null,null,null,null,null,null,null,null from sgp202408_tratado s -- 2.603.618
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

## Gerar o CSV para elegibilidade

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
from tuplas202408;
```

# Processamento Mensal

## Processar atualização do MDS do mês

- Criar pasta para o mês
 - pdm-dados/arquivosmds/202409/pessoa
 - pdm-dados/arquivosmds/202409/familia
- Subir arquivo csv de pessoa do mes 
  - delimitador ';' 
- Criar tabela pessoa202409 no Athena
- Criar tabela familia202409 no Athena
- Analisar pessoa202409

```
--número de registros 91.549.301
select count(1) from pessoa202409;

--registros com nome nulo 0
select count(1) from pessoa202409 where no_pessoa is null;

--registros com dt_nasc nulo 0
select count(1) from pessoa202409 where dt_nasc_pessoa is null;

--analise de cpf
select count(1) from pessoa202409 where nu_cpf_pessoa is null; -- 0
select count(1) from pessoa202409 where nu_cpf_pessoa = ''; --1
select length(nu_cpf_pessoa),count(1) from pessoa202409 group by length(nu_cpf_pessoa) order by length(nu_cpf_pessoa) desc;
-- 11 57.948.785
-- 10 30.748.546
-- 9 2.550.366
-- 8 272.989
-- 7 25.490
-- 6 2.817
-- 5 274
-- 4 33
-- 0 1

--cpfs repetidos 1.686
select nu_cpf_pessoa,count(1) from pessoa202409 group by nu_cpf_pessoa having count(1)>1;

--analise de nis
select count(1) from pessoa202409 where nu_nis_pessoa is null; -- 0
select count(1) from pessoa202409 where nu_nis_pessoa = ''; --1.877
select count(1) from pessoa202409 where nu_nis_pessoa <> '' and length(nu_nis_pessoa)<11; --0

--cpfs repetidos 1
select nu_nis_pessoa,count(1) from pessoa202409 group by nu_nis_pessoa having count(1)>1;

--analise de divergencias no nome
select ref.co_chv_natural_pessoa, ref.no_pessoa,atu.no_pessoa from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.no_pessoa <> atu.no_pessoa limit 10;
select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('324951385','324819746','324881601','325065370','324739022','324463833','325059877','324672351','324643753','324802224')

--analise de divergencias na data de nascimento
select ref.co_chv_natural_pessoa, ref.dt_nasc_pessoa,atu.dt_nasc_pessoa from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.dt_nasc_pessoa <> atu.dt_nasc_pessoa limit 10;
select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('324687926','324584145','325067190','324881601','325030841','325067125','324953021','88800123','280803070','260259835')


--analise de divergencias no cpf
select ref.co_chv_natural_pessoa, ref.nu_cpf_pessoa,lpad(atu.nu_cpf_pessoa,11,'0') from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_cpf_pessoa <> lpad(atu.nu_cpf_pessoa,11,'0') limit 10;
select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('251668452','236057003','250426216','83462128','229431241','231218367','19208910','82376085','324022430','310056241')

--analise de cpf adicionado
select ref.co_chv_natural_pessoa, ref.nu_cpf_pessoa,lpad(atu.nu_cpf_pessoa,11,'0') from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_cpf_pessoa is null and atu.nu_cpf_pessoa <> '' limit 10

select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('324525715','325024143','324739022','226045929','239485111','233059058','92979766','79477240','310072755','302778489')

--analise de cpf removido
select ref.co_chv_natural_pessoa, ref.nu_cpf_pessoa,lpad(atu.nu_cpf_pessoa,11,'0') from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_cpf_pessoa is not null and atu.nu_cpf_pessoa = '' limit 10

select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('251668452','236057003','250426216','83462128','229431241','231218367','19208910','82376085','324022430','310056241')

--analise de divergencias no nis
select ref.co_chv_natural_pessoa, ref.nu_nis_pessoa,atu.nu_nis_pessoa from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_nis_pessoa <> atu.nu_nis_pessoa limit 10;

select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('324971083','293914786','298062575','324914091','257150392','278681529','291324358','285972271','322676565','273067812')


--analise de nis adicionado
select ref.co_chv_natural_pessoa, ref.nu_nis_pessoa,atu.nu_nis_pessoa from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_nis_pessoa is null and atu.nu_nis_pessoa <> '' limit 10;

select * from referencia_mensal_202409 where co_chv_natural_pessoa in ('324687926','323746887','324979345','325044414','324869046','324961116','325073680','324772912','324736061','325059668')

--analise de nis removido
select ref.co_chv_natural_pessoa, ref.nu_nis_pessoa,atu.nu_nis_pessoa from referencia_anual_2024 ref 
join pessoa202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
where ref.nu_nis_pessoa is not null and atu.nu_nis_pessoa = '' limit 10;

--analise de cpf duplicado 470
select nu_cpf_pessoa,count(1) from referencia_mensal_202409 group by nu_cpf_pessoa having count(1)>1;

--analise de nis duplicado 433
select nu_nis_pessoa,count(1) from referencia_mensal_202409 group by nu_nis_pessoa having count(1)>1;

```

- Criar tabela pessoa-familia para o mes

```
create table pessoa_fam202409
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202409/pessoa_fam/'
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
    f.dt_atualizacao_fam,
    vl_renda_media_fam,
    dt_cadastramento_memb
from familia202409 f
join pessoa202409 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

- Criar tabela de referencia para o mes (com repetição)

```
create table referencia_mensal_202409_repet
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202409/referencia_repet'
) AS 
select 
    ref.co_chv_natural_pessoa,
    ref.cd_ibge_cadastro,
    ref.co_familiar_fam,
    ref.marc_pbf,
    atu.dt_atualizacao_fam,
    coalesce(atu.no_pessoa,ref.no_pessoa) as no_pessoa,
    case
        when atu.co_chv_natural_pessoa is not null and atu.nu_nis_pessoa <> '' then atu.nu_nis_pessoa
        when atu.co_chv_natural_pessoa is not null and atu.nu_nis_pessoa = '' then null
        else ref.nu_nis_pessoa
    end as nu_nis_pessoa,
    coalesce(atu.dt_nasc_pessoa,ref.dt_nasc_pessoa) as dt_nasc_pessoa,
    case 
        when atu.co_chv_natural_pessoa is not null and atu.nu_cpf_pessoa <> '' then lpad(atu.nu_cpf_pessoa,11,'0')
        when atu.co_chv_natural_pessoa is not null and atu.nu_cpf_pessoa = '' then null
        else ref.nu_cpf_pessoa
    end as nu_cpf_pessoa,
    ref.qt_membro_familia,
    ref.dt_cadastramento_memb,
    ref.vl_renda_media_fam
from referencia_anual_2024 ref 
left join pessoa_fam202409 atu on ref.co_chv_natural_pessoa=atu.co_chv_natural_pessoa
```

- Eliminar repetição de cpf

```
create table referencia202409
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/2024'
) AS 
with
registros_recentes as(
    select p.*,row_number() over (partition by nu_cpf_pessoa order by dt_atualizacao_fam desc) as row_num_recente from referencia2024_repet p
),
registros_antigos as (
    select p.*,row_number() over (partition by nu_cpf_pessoa order by dt_atualizacao_fam asc) as row_num_antigo from referencia2024_repet p
)
select 
    rec.cd_ibge_cadastro,
    rec.co_familiar_fam,
    ant.marc_pbf,-- prevalece o mais antigo
    rec.co_chv_natural_pessoa,
    rec.dt_atualizacao_fam,
    rec.no_pessoa,
    rec.nu_nis_pessoa,
    rec.dt_nasc_pessoa,
    rec.nu_cpf_pessoa,
    ant.qt_membro_familia,--prevalece o mais recente
    rec.dt_cadastramento_memb,
    rec.vl_renda_media_fam
from registros_recentes rec join registros_antigos ant on rec.nu_cpf_pessoa = ant.nu_cpf_pessoa
where rec.row_num_recente = 1 and ant.row_num_antigo = 1
union all 
select * from referencia2024_repet where nu_cpf_pessoa is null;
```

- Eliminar nis repetidos

```
create table referencia_anual_2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/referencia2024'
) AS 
with
registros_recentes as(
    select p.*,row_number() over (partition by nu_nis_pessoa order by dt_atualizacao_fam desc) as row_num_recente from referencia2024 p
),
registros_antigos as (
    select p.*,row_number() over (partition by nu_nis_pessoa order by dt_atualizacao_fam asc) as row_num_antigo from referencia2024 p
)
select 
    rec.cd_ibge_cadastro,
    rec.co_familiar_fam,
    ant.marc_pbf,-- prevalece o mais antigo
    rec.co_chv_natural_pessoa,
    rec.dt_atualizacao_fam,
    rec.no_pessoa,
    rec.nu_nis_pessoa,
    rec.dt_nasc_pessoa,
    rec.nu_cpf_pessoa,
    ant.qt_membro_familia,--prevalece o mais recente
    rec.dt_cadastramento_memb,
    rec.vl_renda_media_fam
from registros_recentes rec join registros_antigos ant on rec.nu_nis_pessoa = ant.nu_nis_pessoa
where rec.row_num_recente = 1 and ant.row_num_antigo = 1
union all 
select * from referencia2024 where nu_nis_pessoa is null;
```
 
## Gerar dados SGP

- Criar pasta para o mês
 - pdm-dados/arquivossgp/202409
- extrair dados do esquema sgp

```
select 
	co_matricula_sgp as rede_co_matricula_sgp, 
	co_serie_ano as rede_co_serie_ano, 
	co_unidade_ensino as rede_co_unidade_ensino,
	st_matricula_ativa as rede_st_matricula_ativa, 
	st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
	dt_inicio_matricula as rede_dt_inicio_matricula, 
	dt_fim_matricula as rede_dt_fim_matricula,
	date(tms.created_at) as rede_dt_criacao_matricula, 
	extract (year from tms.created_at)as nu_ano_matricula,
	co_tipo_justificativa_desmatricula, 
	dt_inicio_periodo_letivo as rede_dt_inicio_periodo_letivo,
	te.co_pessoa as rede_co_pessoa,
	no_pessoa as rede_no_pessoa, 
	nu_cpf as rede_nu_cpf, 
	nu_nis as rede_nu_nis, 
	dt_nascimento as rede_dt_nascimento,
	null as ds_checksum
from sgp.tb_estudante te
join sgp.tb_matricula_sgp tms on te.co_pessoa = tms.co_pessoa
where co_serie_ano not in (45, 48, 62, 63, 67,71,74);
```
- exportar csv gerado para pasta do mês

## Criar a tabela sgp do mes no athena
- sgp202409.csv
- colunas

```
rede_co_matricula_sgp bigint,
rede_co_serie_ano tinyint,
rede_co_unidade_ensino bigint,
rede_st_matricula_ativa boolean,
rede_st_matricula_prazo_programa boolean,
rede_dt_inicio_matricula date, 
rede_dt_fim_matricula date,
rede_dt_criacao_matricula date,
nu_ano_matricula int,
co_tipo_justificativa_desmatricula tinyint,
rede_dt_inicio_periodo_letivo date,
rede_co_pessoa bigint,
rede_no_pessoa varchar,
rede_nu_cpf varchar,
rede_nu_nis varchar,
rede_dt_nascimento date,
ds_checksum varchar
```

## Tratar os dados do sgp

```
create table sgp202409_tratado
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivossgp/202408_tratado'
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
    date(rede_dt_inicio_periodo_letivo) as rede_dt_inicio_periodo_letivo,
    rede_co_pessoa,
    rede_no_pessoa,
    case when rede_nu_cpf <> '' then replace(rede_nu_cpf, '"','') else null end as rede_nu_cpf,
    case when rede_nu_nis <> '' then replace(rede_nu_nis, '"','') else null end as rede_nu_nis,
    rede_dt_nascimento,
    ds_checksum
from sgp202409
where rede_co_matricula_sgp is not null;
```

## Fazer o left join entre a tabela sgp e a tabela de referência

```
create table tuplas202409
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/elegibilidade/202409'
) AS 
with 
match_cpf as (
    select * from sgp202409_tratado s join referencia_mensal_202409 r on (s.rede_nu_cpf = r.nu_cpf_pessoa) -- 5.297.150
),
match_nis as (
    select s.*,r.* from sgp202408_tratado s join referencia_anual_2024 r on (s.rede_nu_nis = r.nu_nis_pessoa) -- 72.552
    left join match_cpf mc on s.rede_co_matricula_sgp = mc.rede_co_matricula_sgp where mc.rede_co_matricula_sgp is null
),
sem_match as (
    select s.*,null,null,null,null,null,null,null,null,null,null,null,null from sgp202408_tratado s -- 2.603.618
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

## Gerar o CSV para elegibilidade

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
from tuplas202409;
```
