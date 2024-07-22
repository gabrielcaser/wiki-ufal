Sumário
1. [Processamento da Base de Referência](https://gitlab.ufal.br/groups/nees/pe-de-meia/-/wikis/P%C3%A9-de-Meia/Documenta%C3%A7%C3%A3o-BD/Processamento-Dados-MDS-Novo#processamento-mensal)

# Processamento da Base de Referência

![processo_inicial](uploads/0cfc510b39eb6c2996bada77ecfd5165/processo_inicial.png)

1. Criar pastas
- arquivosmds/
- arquivosmds/202402/pessoa
- arquivosmds/202402/familia
- arquivosmds/202402/extracao

2. Subir os arquivos de referência nas respectivas pastas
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

4. Gerar tabela de extracao EXTRACAO202402

```
create table extracao202402 
WITH (
    format = 'PARQUET', -- ou 'ORC', 'AVRO', 'TEXTFILE' etc., dependendo do formato desejado
    external_location = 's3://arquivosmds/202402/extracao/'
) AS 
select distinct p.*, f.qt_membro_familia 
from mds.familia202402 f
join mds.pessoa202402 p on p.CO_FAMILIAR_FAM = f.CO_FAMILIAR_FAM;
```

5. Criar pasta para dados de estudante e matrícula sgp

- arquivossgp/202402

6. Subir arquivo estudante_matricula.csv para a pasta criada

7. Criar tabela estudantes_matriculas202402 no Athena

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

8. Join entre extração e estudantes_matriculas202402 

```
select * from estudantes_matriculas202402 em
join extracao202402 e on em.nu_cpf = e.nu_cpf_pessoa
where em.nu_cpf <> ''
union
select * from estudantes_matriculas202402 em
join extracao202402 e on em.nu_nis = e.nu_nis_pessoa
where em.nu_nis <> ''
```
9. Gerar arquivo Tuplas_202402.csv e inserir no bucket para ser consumido pela elegibilidade


# Processamento Mensal

![processo_atualizacao](uploads/f517af8c151e3a423f0b9bf1d3c2339c/processo_atualizacao.png)