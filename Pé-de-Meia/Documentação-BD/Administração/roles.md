---
title: Usuários e Roles
---
## Roles

Atualmente temos 2 ambientes, production(prod) e development(dev). O ambiente development é um backup do banco de production, mascarado.

As roles e suas permissões foram planejadas para que cada aplicação tenha seu próprio usuário. Facilitando assim o controle dos pools e consequentemente das conexões.

Para o controle de permissões criamos grupos que estão divididos da seguinte maneira:

### pdm_group

Para esse grupo foram atribuídos permissões de leitura e escrita ao banco pdm

### pdm_readonly_group

Para esse grupo foram atribuídas permissões de leitura ao banco pdm.

### mec_group

Para esse grupo foram atribuídas permissões de leitura ao banco pdm.

```
GRANT pdm_readonly_group to mec_group
```

### segape_group

Para esse grupo foram atribuídas permissões de leitura ao banco pdm.

```
GRANT pdm_readonly_group TO segape_group; 
```

### sgp_group

Para esse grupo foram atribuídas permissões de leitura ao banco pdm.

```
GRANT pdm_readonly_group TO sgp_group;
```

### dba

Esse grupo de permissão de rds_superuser

### pdm_etl

```
REVOKE ALL PRIVILEGES ON SCHEMA admin_usuario,bkp,elegibilidade,pagamento,programa,public,rds_tools,sgp,sgp_remoto,sgp_usuario FROM pdm_etl;

GRANT USAGE ON SCHEMA sgp,sgp_remoto,elegibilidade,pagamento TO pdm_etl;

GRANT ALL PRIVILEGES ON SCHEMA sgp_remoto TO pdm_etl;

GRANT SELECT ON ALL TABLES IN SCHEMA sgp,elegibilidade,pagamento TO pdm_etl;
```

## Usuários

## 

<table>
<tr>
<th rowspan="2">Usuário</th>
<th rowspan="2">Grupo</th>
<th colspan="2">Homologação</th>
<th colspan="2">Master</th>
<th>Réplica 1</th>
<th>Réplica 2</th>
</tr>
<tr>
<th>Leitura</th>
<th>Escrita</th>
<th>Leitura</th>
<th>Escrita</th>
<th>Leitura</th>
<th>Leitura</th>
</tr>
<tr>
<td colspan="6">

**Aplicações**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>pdm_monitor</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pdm_api</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pdm_portal_usuario_api</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pdm_consulta_estudante</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
</tr>
<tr>
<td>pdm_consulta_publica_estudante</td>
<td>pdm_readonly_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
<td></td>
</tr>
<tr>
<td>pdm_leitor_bi</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pdm_gerador_planilha</td>
<td>pdm_readonly_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pdm_elegibilidade</td>
<td>pdm_group</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
</tr>
<tr>
<td>pdm_pagamento</td>
<td>pdm_group</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
</tr>
<tr>
<td>pdm_arquivo_retorno</td>
<td>pdm_group</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
</tr>
<tr>
<td>pdm_etl</td>
<td>

* leitura todos esquemas
* escrita e leitura em sgp_remoto
</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="6">

**Colaboradores Equipes de Desenvolvimento**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_marcelodamasceno</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_lucasdantas</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
</tr>
<tr>
<td>dev_thiagohenrique</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_felipegabriel</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_ciromoura</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_felipealves</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>dev_keyllyeyglys</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>dev_manoelaquino</td>
<td>pdm_readonly_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_jilcimarfernandes</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_daniloguinami</td>
<td>pdm_readonly_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_demisonalves</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>dev_nickerson</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="6">

**Equipe DBA**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>weksleyviana</td>
<td>rds_superuser</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>rodolfocarneiro</td>
<td>rds_superuser</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>keyllyeyglys</td>
<td>rds_superuser</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>gabrielpereira</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>albertobrito</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>ederferreira</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>thiagobarros</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>dariosoares</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>pauloferreira</td>
<td>pdm_readonly_group</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td colspan="6">

**Usuários do MEC**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>mec_felipemacedo</td>
<td>mec_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>mec_williamcorrea</td>
<td>mec_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>mec_manoelavilela</td>
<td>mec_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td colspan="6">

**Usuários SGP**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>sgp_andrelima</td>
<td>sgp_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>sgp_emanuelqueiroga</td>
<td>sgp_group</td>
<td></td>
<td></td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td colspan="6">

**Usuários SEGAPE**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>segape_caiorogerio</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_ialycordeiro</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_allanoliveira</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_fernandascovino</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_fernandascovino_script</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_daniellopes</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_thiagofelipe</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td>segape_karinemaria</td>
<td>segape_group</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
</tr>
<tr>
<td colspan="6">

**Administração Banco de Dados**
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>pgwatch2</td>
<td></td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>pgbouncer</td>
<td></td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>backup</td>
<td>rds_superuser</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

## 

## Criação de Nova Role

Identificar se a aplicação para qual esta sendo criado a role precisa ter acesso de escrita e leitura ou apenas leitura;

1. A criação da role deverá seguir o seguintes padrões:

- se for usuario de aplicação: pdm_nome_aplicacao;
- se for um colaborador: dev_nomesobrenome
- se for um dba: nomesobrenome
- se for um usuario externo: orgao_nomesobrenome

```
SET password_encryption='md5';
CREATE ROLE <nome_role> WITH   
    INHERIT
    LOGIN
    PASSWORD '<SENHA>'
    CONNECTION LIMIT N;
    
GRANT <nome_grupo> TO <role>;

N é o número de conexões, para usuários de aplicações esse valor deverá ser -1. Para colaboradores, usuários externos e dbas 5 conexões.
```

A politica criação de senhas segue os seguintes critérios:

- 32 caracteres;
- Letras Maiusculas;
- Letras Minisculas;
- Números;
- Caracteres Especiais;

## Permissão a Views Materializadas

Primeiro é necessário dar permissão de uso no esquema e depois permissão de leitura as views materializadas desejadas:

```
GRANT USAGE ON SCHEMA nome_esquema TO nome_usuario;

GRANT SELECT ON nome_view_materializada TO nome_usuario;

Observação: para adicionar varios esquemas, views ou usuarios basta informar separado por virgula
```

## Pgbouncer

Caso o ambiente em qual a role esta sendo criada tenha o pgbouncer, será necessário realizar as seguintes configurações:

No repositório [pdm-pgbouncer](https://gitlab.ufal.br/-/ide/project/nees/pe-de-meia/pdm-pgbouncer), configurar os seguintes arquivos: ser adicionada no arquivo no seguinte padrão:

**helm/values-.yaml**

a role e o hash md5 da senha na variável **userlist**

```
"<role>" "<hash md5>"

Para geração do hash md5:

SELECT 'md5' || md5('<senha>' || 'role');
```

**helm/templates/configmap.yaml**

na variável **pg_hba.conf** adicionar a nova role criada

Após a mudança, comitar no ambiente desejado e esperar a conclusão do termino da pipeline.