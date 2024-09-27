---
title: Usuários e Roles
---
<h2> Usuários e roles <h2>

<table>
        <thead>
            <tr>
                <th rowspan="2">Usuário</th>
                <th colspan="2">Dev</th>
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
        </thead>
        <tbody>
            <tr>
                <td>usuario</td>
                <td>X</td>
                <td>X</td>
                <td>X</td>
                <td>X</td>
                <td>X</td>
                <td>X</td>
            </tr>
            <tr>
                <td>usuario</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
        </tbody>
    </table>



## Roles

Atualmente temos 2 ambientes, production(prod) e development(dev). O ambiente development é um backup do banco de production, mascarado.

As roles e suas permissões foram planejadas para que cada aplicação tenha seu próprio usuário. Facilitando assim o controle dos pools e consequentemente das conexões.

Para o controle de permissões criamos grupos que estão divididos da seguinte maneira:

### pdm_group

Para esse grupo foram atribuídos permissões de leitura e escrita ao banco pdm

- pdm-elegibilidade;
- pdm-pagamento;
- pdm-arquivo-retorno;

### pdm_readonly_group

Para esse grupo foram atribuídas permissões de leitura ao banco pdm.

**Roles das Aplicações**

As roles das aplicações tem acesso ao banco de **dev** e **prod**

- pdm_monitor;
- pdm_api;
- pdm_portal_usuario_api;
- pdm_consulta_estudante;
- pdm_leitor_bi;

**Colaboradores**

Essas roles tem acesso ao banco de **dev**

- dev_marcelodamasceno;
- dev_nickerson;
- dev_lucasdantas(dev e prod);
- dev_thiagohenrique;
- dev_felipegabriel;
- dev_ciromoura;
- dev_felipealves;
- dev_manoelaquino (dev e prod)

**Usuários Externos(MEC)**

Essa role tem acesso ao banco de **prod**

- mec_felipemacedo
- mec_williamcorrea
- mec_manoelavilela

### dba

Para esse grupo foram atribuídas permissões de rds_superuser ao banco pdm

- weksleyviana;
- rodolfocarneiro;
- gabrielpereira;
- albertobrito;

### Sem Grupo

Essas rolessão utilizadas em ferramentas administrativas de atividades de monitoramento e controle dos pools:

- pgwatch2;
- pgbouncer;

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


