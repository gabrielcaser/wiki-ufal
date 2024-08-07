Sumário
1. [Processamento da base de Referência de Janeiro](https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-da-base-de-refer%C3%AAncia)
2. [Processamento da base de Referência de Junho] (https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-da-base-de-refer%C3%AAncia-de-junho)
3. [Processamento da base de Referência 2024.2] ()
4. [Processamento dos Meses Subsequentes](https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-mensal)

**TODO preencher CPFs com LPAD**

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

## 4. Gerar tabela de referencia
- referencia202402

```
create table referencia202402
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202402/referencia/'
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
    f.qt_membro_familia
from familia202402 f
join pessoa202402 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;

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

## 4. Gerar tabela de referencia
- referencia202407

```
create table referencia202407
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/202407/referencia/'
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
    f.qt_membro_familia
from familia202407 f
join pessoa202407 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;

```

# Gerar a Base de Referência Anual

- União dos dados de referência de janeiro e junho
- Se a pessoa existe nas duas bases, considera-se os dados mais atualizados
  - com exceção do MARC_PBF e QT_MEMBRO_FAM, que são mantidos de janeiro
- Query

```
create table referencia2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://pdm-dados/arquivosmds/referencia/2024'
) AS 
with 
juncao as (
    select 
        pjan.cd_ibge_cadastro as pjan_cd_ibge_cadastro,
        pjan.co_familiar_fam as pjan_co_familiar_fam,
        pjan.marc_pbf as pjan_marc_pbf,
        pjan.co_chv_natural_pessoa as pjan_co_chv_natural_pessoa,
        pjan.no_pessoa as pjan_no_pessoa,
        pjan.nu_nis_pessoa as pjan_nu_nis_pessoa,
        pjan.dt_nasc_pessoa as pjan_dt_nasc_pessoa,
        pjan.nu_cpf_pessoa as pjan_nu_cpf_pessoa,
        pjan.qt_membro_familia as pjan_qt_membro_familia,
        pjun.cd_ibge_cadastro as pjun_cd_ibge_cadastro,
        pjun.co_familiar_fam as pjun_co_familiar_fam,
        pjun.marc_pbf as pjun_marc_pbf,
        pjun.co_chv_natural_pessoa as pjun_co_chv_natural_pessoa,
        pjun.no_pessoa as pjun_no_pessoa,
        pjun.nu_nis_pessoa as pjun_nu_nis_pessoa,
        pjun.dt_nasc_pessoa as pjun_dt_nasc_pessoa,
        pjun.nu_cpf_pessoa as pjun_nu_cpf_pessoa,
        pjun.qt_membro_familia as pjun_qt_membro_familia,
        vl_renda_media_fam,
        vl_renda_total_fam
    from referencia202402 pjan full outer join referencia202407 pjun on pjan.co_chv_natural_pessoa = pjun.co_chv_natural_pessoa
)
select 
    coalesce(pjun_cd_ibge_cadastro, pjan_cd_ibge_cadastro) as cd_ibge_cadastro,
    coalesce(pjun_co_familiar_fam, pjan_co_familiar_fam) as co_familiar_fam,
    coalesce(pjan_marc_pbf,pjun_marc_pbf) as marc_pbf, --janeiro prevalece para o MARC_PBF
    coalesce(pjun_co_chv_natural_pessoa,pjan_co_chv_natural_pessoa) as co_chv_natural_pessoa,
    coalesce(pjun_no_pessoa,pjan_no_pessoa) as no_pessoa,
    coalesce(pjun_nu_nis_pessoa,pjan_nu_nis_pessoa) as nu_nis_pessoa,
    coalesce(pjun_dt_nasc_pessoa,pjan_dt_nasc_pessoa) as dt_nasc_pessoa,
    coalesce(pjun_nu_cpf_pessoa,pjan_nu_cpf_pessoa) as nu_cpf_pessoa,
    coalesce(pjan_qt_membro_familia,pjun_qt_membro_familia) as qt_membro_familia, -- janeiro prevalece para QT_MEMBRO_FAM
    vl_renda_media_fam,
    vl_renda_total_fam
from juncao;
```

<!--


![processo_inicial](uploads/2ba78d1958f0352aa89d0ee7f9590992/processo_inicial.png)



```

## 5. Criar pasta para dados de estudante e matrícula sgp

- mds/arquivossgp/202402

## 6. Subir arquivo estudante_matricula.csv para a pasta criada

## 7. Criar tabela estudantes_matriculas202402 no Athena

```
co_pessoa int,
no_pessoa varchar, 
nu_cpf varchar, 
nu_nis varchar,
dt_nascimento date, 
co_matricula_sgp int, 
co_serie_ano int, 
co_unidade_ensino int, 
st_matricula_ativa boolean, 
st_matricula_prazo_programa boolean, 
dt_inicio_matricula date, 
dt_fim_matricula date, 
co_justificativa_desmatricula int 
```

## 8. Criar tabela resultante do join entre extração e estudantes_matriculas202402 

- mds/elegibilidade/202402

```
create table elegibilidade202402 
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://mds/elegibilidade/202402/'
) AS 
select 
    co_matricula_sgp as rede_co_matricula_sgp,
    co_serie_ano as rede_co_serie_ano,
    co_unidade_ensino as rede_co_unidade_ensino,
    st_matricula_ativa as rede_st_matricula_ativa,
    st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
    dt_inicio_matricula as rede_dt_inicio_matricula,
    dt_fim_matricula as rede_dt_fim_matricula,
    co_justificativa_desmatricula,
    co_pessoa as rede_co_pessoa,
    em.no_pessoa as rede_no_pessoa,
    nu_cpf as rede_nu_cpf,
    nu_nis as rede_nu_nis,
    dt_nascimento as rede_dt_nascimento,
    cd_ibge_cadastro as MDS_CD_IBGE_CADASTRO,
    co_familiar_fam as MDS_CO_FAMILIAR_FAM,
    marc_pbf as MDS_MARC_PBF,
    co_chv_natural_pessoa as MDS_CO_CHV_NATURAL_PESSOA,
    r.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA,
    vl_renda_media_fam as MDS_VL_RENDA_MEDIA_FAM
from estudantes_matriculas202402 em
left join referencia_mds2024 r on nu_cpf = nu_cpf_pessoa or nu_nis = nu_nis_pessoa;
```
## 9. Gerar arquivo Tuplas_202402.csv e inserir no bucket para ser consumido pela elegibilidade


# Processamento Mensal

- Após o primeiro mês é necessário tratar as mudanças tanto na base do MDS quanto na base do SGP
- Os dados dos estudantes e das matrículas advindos do SGP já atualizados são extraídos para um arquivo csv
  - nestes dados podem haver novos alunos que não estavam na base original do SGP
  - é preciso verificar se novos alunos estavam na base de referência do MDS para o ano
  - realiza-se um join entre os estudantes e suas matrículas e a base de referência do MDS
  - esse processo gera um conjunto de tuplas contendo os alunos que podem ter direito ao programa
- Esse conjunto de tuplas precisa agora incorporar as atualizações advindas do MDS no mês
  - realiza-se um join entre as tuplas e o arquivo do MDS do mês corrente, calculando as atualizações realizadas
  - um novo arquivo é gerado, contendo atualizações tanto do SGP quanto do MDS, e será usado como entrada para elegibilidade.
 
A figura a seguir ilustra o processo mensal: 

![processo_atualizacao](uploads/2372289246a596ab9058bb4e21190fb8/processo_atualizacao.png)

## 1. Criar pastas
- mds/arquivosmds/202403/pessoa/

## 2. Subir o arquivo de pessoa do mês
- ARQ_PESSOA_202403.csv

## 3. Criar a tabela pessoa202403 no Athena

```
CD_IBGE_CADASTRO varchar, 
CO_FAMILIAR_FAM varchar, 
MARC_PBF int,
CO_CHV_NATURAL_PESSOA varchar, 
DT_CADASTRAMENTO_MEMB date,
NO_PESSOA varchar, 
NU_NIS_PESSOA varchar, 
DT_NASC_PESSOA date, 
NU_CPF_PESSOA varchar
```
## 4. Criar a pasta para dadados de estudante e matrícula sgp do mês
- mds/arquivossgp/202403/

## 5. Subir arquivo estudantes_matriculas.csv para a pasta criada

## 6. Criar tabela estudantes_matriculas202403 no Athena

```
co_pessoa int,
no_pessoa varchar, 
nu_cpf varchar, 
nu_nis varchar,
dt_nascimento date, 
co_matricula_sgp int, 
co_serie_ano int, 
co_unidade_ensino int, 
st_matricula_ativa boolean, 
st_matricula_prazo_programa boolean, 
dt_inicio_matricula date, 
dt_fim_matricula date, 
co_justificativa_desmatricula int 
```

## 7. Criar pasta para guardar elegibilidade 202403 temporária
- mds/elegibilidade_temp/202403

## 8. Criar tabela resultante do join entre referencia_mds2024 e estudantes_matriculas202403

```
create table elegibilidade202403_temp
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://mds/elegibilidade_temp/202403/'
) AS 
select 
    co_matricula_sgp as rede_co_matricula_sgp,
    co_serie_ano as rede_co_serie_ano,
    co_unidade_ensino as rede_co_unidade_ensino,
    st_matricula_ativa as rede_st_matricula_ativa,
    st_matricula_prazo_programa as rede_st_matricula_prazo_programa,
    dt_inicio_matricula as rede_dt_inicio_matricula,
    dt_fim_matricula as rede_dt_fim_matricula,
    co_justificativa_desmatricula,
    co_pessoa as rede_co_pessoa,
    em.no_pessoa as rede_no_pessoa,
    nu_cpf as rede_nu_cpf,
    nu_nis as rede_nu_nis,
    dt_nascimento as rede_dt_nascimento,
    cd_ibge_cadastro as MDS_CD_IBGE_CADASTRO,
    co_familiar_fam as MDS_CO_FAMILIAR_FAM,
    marc_pbf as MDS_MARC_PBF,
    co_chv_natural_pessoa as MDS_CO_CHV_NATURAL_PESSOA,
    r.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA,
    vl_renda_media_fam as MDS_VL_RENDA_MEDIA_FAM
from estudantes_matriculas202403 em
left join referencia_mds2024 r on nu_cpf = nu_cpf_pessoa or nu_nis = nu_nis_pessoa;
```
## 9. Criar pasta de elegibilidade
- mds/elegiblidade/202403/

## 10. Criar elegibilidade202403 com novos dados do MDS do mês

```
create table elegibilidade202403
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://mds/elegibilidade/202403/'
) AS
select 
    rede_co_matricula_sgp,
    rede_co_serie_ano,
    rede_co_unidade_ensino,
    rede_st_matricula_ativa,
    rede_st_matricula_prazo_programa,
    rede_dt_inicio_matricula,
    rede_dt_fim_matricula,
    co_justificativa_desmatricula,
    rede_co_pessoa,
    rede_no_pessoa,
    rede_nu_cpf,
    rede_nu_nis,
    rede_dt_nascimento,
    mds_cd_ibge_cadastro,
    mds_co_familiar_fam,
    mds_co_chv_natural_pessoa,
    mds_marc_pbf,
    no_pessoa as mds_no_pessoa,
    nu_nis_pessoa as mds_nu_nis,
    dt_nasc_pessoa as mds_dt_nascimento,
    nu_cpf_pessoa as mds_cpf_pessoa
from elegibilidade202403_temp e
left join pessoa202403 p on e.MDS_CO_CHV_NATURAL_PESSOA = p.co_chv_natural_pessoa;
```
## 10. Gerar arquivo elegiblidade202403.csv e inserir no bucket para ser consumido pela elegibilidade
-->