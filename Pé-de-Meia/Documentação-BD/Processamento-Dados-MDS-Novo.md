Sumário
1. [Processamento da base de Referência](https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-da-base-de-refer%C3%AAncia)
2. [Processamento dos Meses Subsequentes](https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-mensal)

# Processamento da Base de Referência

- O processamento da base de referência para o ano letivo é o primeiro processamento de dados do MDS
- Os dados de pessoa e família do MDS são concatenados para que se obtenha a quantidade de membros da família e a renda média de cada pessoa
  - a concatenação é feita usando o atributo co_familiar_fam
  - essa concatenação gera a base de referência do ano, contendo atributos que não serão atualizados ao longo do ano
- Em seguida é feito um left join entre os estudantes da base do sgp e as pessoas do MDS, resultando em um conjunto de dados contendo os dados de aluno e matrícula e seus dados correspondentes no MDS
  - essa junção é feita pelo CPF ou NIS do estudante
  - o arquivo resultante é um conjunto de tuplas onde cada tupla contém todos os dados necessários para a avaliação de elegibilidade de uma matrícula

O processo de tratamento da base de referência é ilustrado pela figura a seguir:

![processo_inicial](uploads/2ba78d1958f0352aa89d0ee7f9590992/processo_inicial.png)

## 1. Criar pastas
- arquivosmds/
- arquivosmds/202402/pessoa
- arquivosmds/202402/familia
- arquivosmds/202402/referencia

## 2. Subir os arquivos de referência nas respectivas pastas
- ARQ_FAMILIA_202402.csv
- ARQ_PESSOA_202402.csv

## 3. Criar as tabelas pessoa202402 e familia202402 no Athena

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

## 4. Gerar tabela de referencia
- referencia_mds_2024

```
create table referencia_mds_2024
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://arquivosmds/202402/referencia/'
) AS 
select distinct p.*, f.qt_membro_familia, f.vl_renda_media_fam
from mds.familia202402 f
join mds.pessoa202402 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

## 5. Criar pasta para dados de estudante e matrícula sgp

- arquivossgp/202402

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

- elegibilidade/202402

```
create table elegibilidade202402 
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://elegibilidade/202402/'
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
    e.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA
from estudantes_matriculas202402 em
join extracao202402 e on em.nu_cpf = e.nu_cpf_pessoa
where em.nu_cpf <> ''
union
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
    e.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA
from estudantes_matriculas202402 em
join extracao202402 e on em.nu_nis = e.nu_nis_pessoa
where em.nu_nis <> ''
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

![processo_atualizacao](uploads/86cca2c08ea7e9c8f3e698ae68ff6101/processo_atualizacao.png)

## 1. Criar pastas
- arquivosmds/202403/pessoa

## 2. Subir o arquivo de pessoa do mês
- ARQ_PESSOA_202403.csv

## 3. Criar a tabela pessoa202403 no Athena

```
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
```
## 4. Criar a pasta para dadados de estudante e matrícula sgp do mês
- arquivossgp/202403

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

## 7. Criar tabela resultante do join entre ARQ_PESSOA202402 e estudantes_matriculas202403

```
create table tuplas202403_desatualizadas 
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://tuplas/202403/'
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
    p.cd_ibge_cadastro as MDS_CD_IBGE_CADASTRO,
    p.co_familiar_fam as MDS_CO_FAMILIAR_FAM,
    p.marc_pbf as MDS_MARC_PBF,
    p.co_chv_natural_pessoa as MDS_CO_CHV_NATURAL_PESSOA,
    p.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA
from estudantes_matriculas202403 em
join pessoa202402 p on em.nu_cpf = p.nu_cpf_pessoa
join familia202402 f on f.co_familiar_fam = p.co_familiar_fam
where em.nu_cpf <> ''
union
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
    p.cd_ibge_cadastro as MDS_CD_IBGE_CADASTRO,
    p.co_familiar_fam as MDS_CO_FAMILIAR_FAM,
    p.marc_pbf as MDS_MARC_PBF,
    p.co_chv_natural_pessoa as MDS_CO_CHV_NATURAL_PESSOA,
    p.no_pessoa as MDS_NO_PESSOA_MDS,
    nu_cpf_pessoa as MDS_NU_CPF,
    nu_nis_pessoa as MDS_NU_NIS,
    dt_nasc_pessoa as MDS_DT_NASCIMENTO,
    qt_membro_familia as MDS_QT_MEMBRO_FAMILIA
from estudantes_matriculas202403 em
join pessoa202402 p on em.nu_nis = p.nu_nis_pessoa
join familia202402 f on f.co_familiar_fam = p.co_familiar_fam
where em.nu_nis <> ''
```

## 8. Criar tuplas202403 com novos dados do MDS do mês

```
create table tuplas202403
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://tuplas/202403/'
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
    no_pessoa,
    nu_nis_pessoa,
    dt_nasc_pessoa,
    nu_cpf_pessoa,
    nu_nis_pessoa
from tuplas202403 t
join pessoa202403 p on t.MDS_CO_CHV_NATURAL_PESSOA = p.co_chv_natural_pessoa;
```
## 9. Gerar arquivo Tuplas_202402.csv e inserir no bucket para ser consumido pela elegibilidade
