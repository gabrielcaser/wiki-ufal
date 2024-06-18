<h1> Esquema SGP </h1>

![image](uploads/6e8eb2f9c1ccfaac9e176716d9c51fbc/image.png)

```
create schema sgp;


CREATE TABLE sgp.tb_uf (
	co_uf int primary key,
	no_uf varchar(100) NOT NULL,
	sg_uf char(2) NOT NULL,
	created_at timestamp not null default now(),
	updated_at timestamp,
	deleted_at timestamp
);

CREATE TABLE sgp.tb_municipio (
  co_municipio int PRIMARY KEY,
  no_municipio varchar(100) NOT NULL,
  co_uf int NOT NULL,
  created_at timestamp not null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  FOREIGN KEY (co_uf) REFERENCES sgp.tb_uf (co_uf)
);


CREATE TABLE sgp.tb_dependencia_administrativa (
	co_dependencia_administrativa int primary KEY,
	no_dependencia_administrativa varchar(50) NOT NULL,
	created_at timestamp not null default now(),
	updated_at timestamp,
	deleted_at timestamp
);

CREATE TABLE sgp.tb_rede (
  co_rede int PRIMARY KEY,
  no_rede varchar(200) NOT NULL,
  co_municipio int,
  co_uf int,
  co_dependencia_administrativa int NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_dependencia_administrativa) references sgp.tb_dependencia_administrativa(co_dependencia_administrativa),
  foreign key(co_municipio) references sgp.tb_municipio(co_municipio),
  foreign key(co_uf) references sgp.tb_uf(co_uf)
);

CREATE TABLE sgp.tb_unidade_ensino (
  co_unidade_ensino bigint PRIMARY KEY,
  no_unidade_ensino varchar(200) NOT NULL,
  nu_inep varchar(8),
  co_municipio bigint,
  co_uf bigint,
  co_rede bigint not null,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_rede) references sgp.tb_rede(co_rede),
  foreign key(co_municipio) references sgp.tb_municipio(co_municipio),
  foreign key(co_uf) references sgp.tb_uf(co_uf)
);


CREATE table sgp.tb_estudante (
  co_pessoa bigint PRIMARY KEY,
  no_pessoa varchar(200) NOT NULL,
  nu_cpf varchar(11) UNIQUE,
  nu_nis varchar(11) UNIQUE,
  dt_nascimento date NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);


CREATE TABLE sgp.tb_serie_ano (
  co_serie_ano bigint PRIMARY KEY,
  no_serie_ano varchar(100) NOT NULL,
  created_at timestamp not null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE sgp.tb_matricula_sgp(
	co_matricula_sgp bigint primary key,
	co_pessoa bigint not null,
  	co_serie_ano int not null,
  	co_unidade_ensino bigint not null,
  	st_matricula_ativa boolean not null default true,
  	st_matricula_prazo_programa boolean not null,
	co_tipo_justificativa_desmatricula int,
	dt_inicio_matricula date not null,
	dt_fim_matricula date,
	created_at timestamp not null default now(),
  	updated_at timestamp,
  	deleted_at timestamp,
  	
  	foreign key(co_pessoa) references sgp.tb_estudante(co_pessoa),
  	foreign key(co_unidade_ensino) references sgp.tb_unidade_ensino(co_unidade_ensino),
  	foreign key(co_serie_ano) references sgp.tb_serie_ano(co_serie_ano)
);

```

<h1> Esquema Elegibilidade </h1>

![esquema_elegibilidade](uploads/c20f343720095470ab7039c7695e53f7/esquema_elegibilidade.png)

```
CREATE SCHEMA elegibilidade;

CREATE TABLE elegibilidade.tb_grupo_criterio_inelegibilidade (
  co_grupo_criterio_inelegibilidade int PRIMARY KEY,
  no_grupo_criterio_inelegibilidade varchar(100),
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);


CREATE TABLE elegibilidade.tb_tipo_criterio_inelegibilidade (
  co_tipo_criterio_inelegibilidade int PRIMARY KEY,
  no_tipo_criterio_inelegibilidade varchar(200) NOT NULL,
  co_grupo_criterio_inelegibilidade int not null,
  st_criterio_ativo boolean NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_grupo_criterio_inelegibilidade) references elegibilidade.tb_grupo_criterio_inelegibilidade(co_grupo_criterio_inelegibilidade)
);

CREATE TABLE elegibilidade.lg_tipo_criterio_inelegibilidade (
  co_log_tipo_criterio_inelegibilidade serial PRIMARY KEY,
  co_tipo_criterio_inelegibilidade int NOT NULL,
  dt_inicio_ativacao timestamp NOT NULL,
  dt_fim_ativacao timestamp,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_tipo_criterio_inelegibilidade) references elegibilidade.tb_tipo_criterio_inelegibilidade(co_tipo_criterio_inelegibilidade)
);

CREATE TABLE elegibilidade.tb_registro_execucao_elegibilidade (
  co_registro_execucao_elegibilidade serial PRIMARY KEY,
  ds_tag varchar(12) NOT NULL,
  dt_execucao timestamp not null default now(),
  co_grupo_criterio_inelegibilidade int not null,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_grupo_criterio_inelegibilidade) references elegibilidade.tb_grupo_criterio_inelegibilidade(co_grupo_criterio_inelegibilidade)
);

CREATE TABLE elegibilidade.tb_registro_execucao_elegibilidade_criterio_inelegibilidade (
  co_registro_execucao_elegibilidade_criterio_inegiblidade serial PRIMARY KEY,
  co_registro_execucao_elegibilidade int NOT NULL,
  co_tipo_criterio_inelegibilidade int NOT NULL,
  ds_observacao text,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_registro_execucao_elegibilidade) references elegibilidade.tb_registro_execucao_elegibilidade(co_registro_execucao_elegibilidade),
  foreign key(co_tipo_criterio_inelegibilidade) references elegibilidade.tb_tipo_criterio_inelegibilidade(co_tipo_criterio_inelegibilidade)
);

CREATE TABLE elegibilidade.tb_avaliacao_elegibilidade_matricula (
  co_avaliacao_elegibilidade_matricula bigserial PRIMARY KEY,
  co_matricula_sgp bigint not null,
  co_registro_execucao_elegibilidade int not null,
  st_elegivel boolean not null,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_matricula_sgp) references sgp.tb_matricula_sgp(co_matricula_sgp),
  foreign key (co_registro_execucao_elegibilidade) references elegibilidade.tb_registro_execucao_elegibilidade(co_registro_execucao_elegibilidade)
);

CREATE TABLE elegibilidade.tb_avaliacao_elegibilidade_matricula_criterio_inelegibilidade (
  co_avaliacao_elegibilidade_matricula_criterio_inelegibilidade bigserial PRIMARY KEY,
  co_avaliacao_elegibilidade_matricula bigint NOT NULL,
  co_tipo_criterio_inelegibilidade int NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_avaliacao_elegibilidade_matricula) references elegibilidade.tb_avaliacao_elegibilidade_matricula(co_avaliacao_elegibilidade_matricula),
  foreign key(co_tipo_criterio_inelegibilidade) references elegibilidade.tb_tipo_criterio_inelegibilidade(co_tipo_criterio_inelegibilidade)
);

```

<h1> Esquema Pagamento </h1>

![esquema_pagamento](uploads/735a6a299e052db662a1e22a648b222d/esquema_pagamento.png)

```

create schema pagamento;


CREATE TABLE pagamento.tb_tipo_status_matricula_programa (
  co_tipo_status_matricula_programa int PRIMARY KEY,
  no_tipo_status_matricula_programa varchar(200),
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE pagamento.tb_matricula_programa (
  co_matricula_programa bigserial PRIMARY KEY,
  co_matricula_sgp bigint NOT NULL,
  dt_ingresso_programa date NOT null default now(),
  dt_saida_programa date,
  co_tipo_status_matricula_programa_atual int not null,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_matricula_sgp) references sgp.tb_matricula_sgp(co_matricula_sgp),
  foreign key(co_tipo_status_matricula_programa_atual) references pagamento.tb_tipo_status_matricula_programa(co_tipo_status_matricula_programa)
);

CREATE TABLE pagamento.lg_status_matricula_programa (
  co_status_matricula_programa bigserial PRIMARY KEY,
  co_matricula_programa bigint NOT NULL,
  co_tipo_status_matricula_programa int NOT NULL,
  dt_atualizacao_status timestamp NOT null default now(),
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_matricula_programa) references pagamento.tb_matricula_programa(co_matricula_programa),
  foreign key(co_tipo_status_matricula_programa) references pagamento.tb_tipo_status_matricula_programa(co_tipo_status_matricula_programa)
);

CREATE TABLE pagamento.tb_registro_pagamento(
	co_registro_pagamento serial primary key,
	nu_ano_mes_competencia varchar(6),
	nu_sequencia_parcela int,
	created_at timestamp NOT null default now(),
	updated_at timestamp,
	deleted_at timestamp
);

CREATE TABLE pagamento.tb_tipo_incentivo (
  co_tipo_incentivo int PRIMARY KEY,
  no_tipo_incentivo varchar(100) NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE pagamento.tb_incentivo (
  co_incentivo serial PRIMARY KEY,
  co_tipo_incentivo int NOT NULL,
  nu_quantidade_parcelas int,
  vl_beneficio decimal(8,2) NOT NULL,
  dt_inicio_vigencia date NOT NULL,
  dt_final_vigencia date,
  st_ativo boolean NOT NULL DEFAULT true,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_tipo_incentivo) references pagamento.tb_tipo_incentivo(co_tipo_incentivo)
);

CREATE TABLE pagamento.tb_tipo_status_parcela (
  co_tipo_status_parcela int PRIMARY KEY,
  no_tipo_status_parcela varchar(100) NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE pagamento.tb_parcela (
  co_parcela bigserial PRIMARY KEY,
  co_incentivo int NOT NULL,
  nu_cpf_estudante varchar(11) NOT NULL,
  nu_ano_mes_competencia varchar(6) NOT NULL,
  nu_tentativa_pagamento_atual int NOT NULL DEFAULT 1,
  dt_inicio_validade date NOT NULL,
  dt_fim_validade date NOT NULL,
  nu_parcela_estudante int NOT NULL,
  co_tipo_status_atual_parcela int NOT NULL,
  co_arquivo_remessa_atual int not null,
  co_registro_pagamento int not null,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_incentivo) references pagamento.tb_incentivo(co_incentivo),
  foreign key (nu_cpf_estudante) references sgp.tb_estudante(nu_cpf),
  foreign key (co_tipo_status_atual_parcela) references pagamento.tb_tipo_status_parcela(co_tipo_status_parcela),
  foreign key (co_registro_pagamento) references pagamento.tb_registro_pagamento(co_registro_pagamento)
);

create table pagamento.tb_parcela_matricula_programa(
	co_parcela_matricula bigserial primary key,
	co_parcela bigint,
	co_matricula_programa bigint,
	created_at timestamp NOT null default now(),
	updated_at timestamp,
	deleted_at timestamp,
	
	foreign key (co_matricula_programa) references pagamento.tb_matricula_programa(co_matricula_programa),
	foreign key (co_parcela) references pagamento.tb_parcela(co_parcela)
);


CREATE TABLE pagamento.tb_tipo_pendencia_instituicao_bancaria (
  co_tipo_pendencia_instituicao_bancaria int PRIMARY KEY,
  no_tipo_pendencia_instituicao_bancaria varchar(200) NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE pagamento.tb_parcela_pendencia_instituicao_bancaria (
  co_parcela_pendencia_instituicao_bancaria bigserial PRIMARY KEY,
  co_parcela bigint NOT NULL,
  co_tipo_pendencia_instituicao_bancaria int NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key(co_parcela) references pagamento.tb_parcela(co_parcela),
  foreign key(co_tipo_pendencia_instituicao_bancaria) references pagamento.tb_tipo_pendencia_instituicao_bancaria(co_tipo_pendencia_instituicao_bancaria)
);

CREATE TABLE pagamento.tb_arquivo_remessa (
  co_arquivo_remessa bigserial PRIMARY KEY,
  dt_arquivo_remessa timestamp NOT null default now(),
  nu_ano_mes_competencia varchar(6) NOT NULL,
  qt_parcelas int NOT NULL,
  vl_total_parcelas decimal(18,2) NOT NULL,
  no_arquivo varchar(100) NOT NULL,
  ds_hash_arquivo text NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

alter table pagamento.tb_parcela add foreign key(co_arquivo_remessa_atual) references pagamento.tb_arquivo_remessa(co_arquivo_remessa);

CREATE TABLE pagamento.tb_arquivo_retorno (
  co_arquivo_retorno bigserial PRIMARY KEY,
  dt_arquivo_retorno timestamp NOT null default now(),
  nu_ano_mes_competencia varchar(6) NOT NULL,
  qt_parcelas_pagas int NOT NULL,
  qt_parcelas_vencidas int NOT NULL,
  qt_parcelas_rejeitadas int NOT NULL,
  vl_total_registros decimal(18,2) NOT NULL,
  no_arquivo varchar(100) NOT NULL,
  created_at timestamp NOT null default now(),
  updated_at timestamp,
  deleted_at timestamp
);

CREATE TABLE pagamento.lg_status_parcela (
  co_log_status_parcela bigserial PRIMARY KEY,
  co_parcela bigint NOT NULL,
  co_tipo_status_parcela int NOT NULL,
  co_arquivo_remessa int,
  co_arquivo_retorno int,
  dt_atualizacao_status timestamp NOT null default now(),
  nu_tentativa_pagamento int NOT NULL,
  created_at timestamp NOT NULL,
  updated_at timestamp,
  deleted_at timestamp,
  
  foreign key (co_parcela) references pagamento.tb_parcela(co_parcela),
  foreign key (co_tipo_status_parcela) references pagamento.tb_tipo_status_parcela(co_tipo_status_parcela),
  foreign key (co_arquivo_remessa) references pagamento.tb_arquivo_remessa(co_arquivo_remessa),
  foreign key (co_arquivo_retorno) references pagamento.tb_arquivo_retorno(co_arquivo_retorno)
);

```
<h1>Tabelas de Domínio </h1>

```

insert into sgp.tb_dependencia_administrativa (co_dependencia_administrativa, no_dependencia_administrativa)
values (1, 'Federal'),(2, 'Estadual'),(3,'Municipal'),(4,'Privada');

INSERT INTO elegibilidade.tb_grupo_criterio_inelegibilidade (co_grupo_criterio_inelegibilidade, no_grupo_criterio_inelegibilidade, created_at, updated_at)
VALUES(1, 'Ensino Médio'),
      (2, 'EJA');
     
INSERT INTO  elegibilidade.tb_tipo_criterio_inelegibilidade (co_tipo_criterio_inelegibilidade, no_tipo_criterio_inelegibilidade, co_grupo_criterio_inelegibilidade, st_criterio_ativo)
VALUES (1101,'Fora da faixa de idade',1,TRUE),
      (1102,'Etapa de ensino não contemplada',1,TRUE),
      (1103,'Integrante de família unipessoal',1,TRUE),
      (1104,'Não beneficiário do Programa Bolsa Família',1,TRUE),
      (1203,'CPF divergente do Cadastro Único',1,TRUE),
      (1204,'CPF não encontrado no Cadastro Único',1,TRUE),
      (1205,'CPF divergente ou não encontrado no Cadastro Único',1,TRUE),
      (1206,'Nome divergente do Cadastro Único',1,TRUE),
      (1207,'Data de nascimento divergente do Cadastro Único',1,TRUE),
      (1208,'Matrícula registrada fora do prazo',1,TRUE),
      (1209,'Não pertencente a família inscrita no Cadastro Único',1,TRUE),
      (1210,'NIS divergente do Cadastro Único',1,TRUE);


INSERT INTO pagamento.tb_tipo_status_matricula_programa(co_tipo_status_matricula_programa, no_tipo_status_matricula_programa)
VALUES(101, 'Ativo'),
      (201, 'Inativo por perda de requisitos de elegibilidade'),
      (202, 'Inativo por cancelamento de matrícula'),
      (203, 'Inativo por requerimento do interessado'),
      (301, 'Inativo por reprovações consecultivas'),
      (302, 'Inativo por fraude ou irregularidade'),
      (303, 'Inativo por óbito'),
      (901, 'Ativo (pendência)');
     
INSERT INTO pagamento.tb_tipo_status_parcela (co_tipo_status_parcela, no_tipo_status_parcela)
VALUES(103, 'Em processamento'),
      (104, 'Enviada para pagamento'),
      (105, 'Pago'),
      (106, 'Bloqueado'),
      (107, 'Suspenso'),
      (122, 'Pagamento em análise pelo Ministério da Educação'),
      (901, 'Pagamento rejeitado pela instituição bancária');
     
INSERT INTO pagamento.tb_tipo_pendencia_instituicao_bancaria (co_tipo_pendencia_instituicao_bancaria,no_tipo_pendencia_instituicao_bancaria)
VALUES(12, 'Falecido'),
      (20, 'Pagamento realizado'),
      (29, 'CPF invalido'),
      (40, 'Situação do CPF inválida'),
      (91, 'Ordem de pagamento já existente'),
      (122, 'Ausência de qualificação cadastral'),
      (152, 'Exclusivo crédito em conta'),
      (488, 'Informações de endereço ausente'),
      (489, 'Documento não encontrado'),
      (490, 'CPF não encontrado pela instituição'),
      (1432, 'Impedimentos ao CPF identificados pela instituição bancária');

insert into sgp.tb_serie_ano (co_serie_ano,no_serie_ano)
values (1,'Educação Infantil - Creche'),
(2,'Educação Infantil - Pré-escola'),
(3,'Educação Infantil - Unificada'),
(4,'Ensino Fundamental de 8 anos - 1ª Série'),
(5,'Ensino Fundamental de 8 anos - 2ª Série'),
(6,'Ensino Fundamental de 8 anos - 3ª Série'),
(7,'Ensino Fundamental de 8 anos - 4ª Série'),
(8,'Ensino Fundamental de 8 anos - 5ª Série'),
(9,'Ensino Fundamental de 8 anos - 6ª Série'),
(10,'Ensino Fundamental de 8 anos - 7ª Série'),
(11,'Ensino Fundamental de 8 anos - 8ª Série'),
(12,'Ensino Fundamental de 8 anos - Multi'),
(13,'Ensino Fundamental de 8 anos - Correção de Fluxo'),
(14,'Ensino Fundamental de 9 anos - 1º ano'),
(15,'Ensino Fundamental de 9 anos - 2º ano'),
(16,'Ensino Fundamental de 9 anos - 3º ano'),
(17,'Ensino Fundamental de 9 anos - 4º ano'),
(18,'Ensino Fundamental de 9 anos - 5º ano'),
(19,'Ensino Fundamental de 9 anos - 6º ano'),
(20,'Ensino Fundamental de 9 anos - 7º ano'),
(21,'Ensino Fundamental de 9 anos - 8º ano'),
(22,'Ensino Fundamental de 9 anos – Multi'),
(23,'Ensino Fundamental de 9 anos - Correção de Fluxo'),
(24,'Ensino Fundamental de 8 e 9 anos - Multi 8 e 9 anos'),
(25,'Ensino Médio - 1º ano'),
(26,'Ensino Médio - 2º ano'),
(27,'Ensino Médio - 3º ano'),
(28,'Ensino Médio - 4º ano'),
(29,'Ensino Médio - Não seriada'),
(30,'Curso Técnico Integrado (Ensino Médio Integrado) 1ª série'),
(31,'Curso Técnico Integrado (Ensino Médio Integrado) 2ª série'),
(32,'Curso Técnico Integrado (Ensino Médio Integrado) 3ª série'),
(33,'Curso Técnico Integrado (Ensino Médio Integrado) 4ª série'),
(34,'Curso Técnico Integrado (Ensino Médio Integrado) Não seriada'),
(35,'Ensino Médio - Modalidade Normal/Magistério 1ª série'),
(36,'Ensino Médio - Modalidade Normal/Magistério 2ª série'),
(37,'Ensino Médio - Modalidade Normal/Magistério 3ª série'),
(38,'Ensino Médio - Modalidade Normal/Magistério 4ª série'),
(39,'Curso Técnico - Concomitante'),
(40,'Curso Técnico - Subsequente'),
(41,'Ensino Fundamental de 9 anos - 9º ano'),
(43,'EJA - Presencial - 1ª a 4ª Série / EJA - Presencial - Anos Iniciais'),
(44,'EJA - Presencial - 5ª a 8ª Série / EJA - Presencial - Anos Finais'),
(45,'EJA - Presencial - Ensino Médio'),
(46,'EJA - Semipresencial - 1ª a 4ª Série / EJA - Semipresencial - Anos Iniciais'),
(47,'EJA - Semipresencial - 5ª a 8ª Série / EJA - Semipresencial - Anos Finais'),
(48,'EJA - Semipresencial - Ensino Médio'),
(51,'EJA Presencial - 1ª a 8ª Série / EJA Presencial - Anos Iniciais e Anos Finais'),
(56,'Educação Infantil e Ensino Fundamental Multietapa'),
(58,'EJA Semipresencial - 1ª a 8ª Série / EJA Semipresencial - Anos Iniciais e Anos Finais'),
(60,'EJA - Presencial - Integrada à Ed. Profissional de Nível Fundamental – FIC'),
(61,'EJA - Semipresencial - Integrada à Ed. Profissional de Nível Fundamental – FIC'),
(62,'EJA - Presencial - Integrada à Ed. Profissional de Nível Médio'),
(63,'EJA - Semipresencial - Integrada à Ed. Profissional de Nível Médio'),
(64,'Educação Profissional Mista / Curso Técnico Misto (Concomitante e Subsequente)'),
(65,'EJA - Ensino Fundamental - Projovem Urbano'),
(67,'Curso FIC integrado na modalidade EJA - Nível Médio'),
(68,'Curso FIC Concomitante'),
(69,'EJA - Ensino Fundamental - Anos Iniciais'),
(70,'EJA - Ensino Fundamental - Anos Finais'),
(71,'EJA - Ensino Médio'),
(72,'EJA - Ensino Fundamental - Anos iniciais e Anos finais'),
(73,'Curso FIC integrado na modalidade EJA - Nível Fundamental'),
(74,'Curso Técnico Integrado na Modalidade EJA'),
(75,'Educação superior - Graduação'),
(76,'Educação superior - Sequencial'),
(77,'Pós graduação - Mestrado acadêmico'),
(78,'Pós graduação - Mestrado profissional'),
(79,'Pós graduação - Doutorado acadêmico'),
(80,'Pós graduação - Doutorado profissional'),
(81,'Pós graduação - Pós doutorado'),
(82,'Pós graduação - Extensão'),
(83,'Pós graduação - Especialização'),
(84,'Pós-graduação - Curso livre'),
(85,'Residência médica'),
(86,'Residência multiprofissional');
```