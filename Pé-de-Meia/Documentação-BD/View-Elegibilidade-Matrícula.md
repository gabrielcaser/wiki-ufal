---
title: View Status Elegibilidade Matrícula
---
<h1> Nova View de Elegibilidade </h1>

```
-- elegibilidade.mv_status_elegibilidade_matricula source

CREATE MATERIALIZED VIEW elegibilidade.mv_status_elegibilidade_matricula
TABLESPACE pg_default
AS WITH avaliacao_elegibilidade AS (
         SELECT taem.co_avaliacao_elegibilidade_matricula,
            taem.co_matricula_sgp,
            taem.co_registro_execucao_elegibilidade,
            taem.st_elegivel,
            tree.co_grupo_criterio_inelegibilidade,
            tgci.no_grupo_criterio_inelegibilidade,
            tree.dt_execucao
           FROM elegibilidade.tb_avaliacao_elegibilidade_matricula taem
             JOIN elegibilidade.tb_registro_execucao_elegibilidade tree USING (co_registro_execucao_elegibilidade)
             JOIN elegibilidade.tb_grupo_criterio_inelegibilidade tgci ON tree.co_grupo_criterio_inelegibilidade = tgci.co_grupo_criterio_inelegibilidade
          WHERE taem.co_registro_execucao_elegibilidade = (( SELECT max(tb_avaliacao_elegibilidade_matricula.co_registro_execucao_elegibilidade) AS max
                   FROM elegibilidade.tb_avaliacao_elegibilidade_matricula))
        ), tcis_inelegibilidade AS (
         SELECT temci.co_matricula_sgp,
            array_agg(temci.co_tipo_criterio_inelegibilidade) AS lista_criterios,
            string_agg(ttci.ds_criterio_inelegibilidade, ' | '::text) AS ds_criterios,
            jsonb_agg(json_build_object('nome', ttci.no_tipo_criterio_inelegibilidade, 'descricao', ttci.ds_criterio_inelegibilidade)) AS detalhamento_criterios
           FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci
             JOIN elegibilidade.tb_tipo_criterio_inelegibilidade ttci USING (co_tipo_criterio_inelegibilidade)
          WHERE temci.co_registro_execucao_elegibilidade = (( SELECT max(tb_avaliacao_elegibilidade_matricula.co_registro_execucao_elegibilidade) AS max
                   FROM elegibilidade.tb_avaliacao_elegibilidade_matricula)) AND ttci.st_criterio_programa = true
          GROUP BY temci.co_matricula_sgp
        ), tcis_indefinido AS (
         SELECT temci.co_matricula_sgp,
            array_agg(temci.co_tipo_criterio_inelegibilidade) AS lista_criterios,
            string_agg(ttci.ds_criterio_inelegibilidade, ' | '::text) AS ds_criterios,
            jsonb_agg(json_build_object('nome', ttci.no_tipo_criterio_inelegibilidade, 'descricao', ttci.ds_criterio_inelegibilidade)) AS detalhamento_criterios
           FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci
             JOIN elegibilidade.tb_tipo_criterio_inelegibilidade ttci USING (co_tipo_criterio_inelegibilidade)
          WHERE temci.co_registro_execucao_elegibilidade = (( SELECT max(tb_avaliacao_elegibilidade_matricula.co_registro_execucao_elegibilidade) AS max
                   FROM elegibilidade.tb_avaliacao_elegibilidade_matricula)) AND ttci.st_criterio_programa = false
          GROUP BY temci.co_matricula_sgp
        ), parcelas_matriculas AS (
         SELECT DISTINCT ON (tpmp.co_matricula_programa) tpmp.co_parcela_matricula_programa,
            tpmp.co_parcela,
            tpmp.co_matricula_programa,
            tpmp.created_at,
            tpmp.updated_at,
            tpmp.deleted_at,
            tpmp.st_habilita_parcela,
            tpmp.nu_cpf_estudante
           FROM pagamento.tb_parcela_matricula_programa tpmp
          ORDER BY tpmp.co_matricula_programa, tpmp.created_at DESC
        ), parcelas AS (
         SELECT DISTINCT ON (tb_parcela.co_parcela) tb_parcela.co_parcela,
            tb_parcela.co_incentivo,
            tb_parcela.nu_cpf_estudante,
            tb_parcela.nu_ano_mes_competencia,
            tb_parcela.nu_tentativa_pagamento_atual,
            tb_parcela.dt_inicio_validade,
            tb_parcela.dt_fim_validade,
            tb_parcela.nu_parcela_estudante,
            tb_parcela.co_tipo_status_atual_parcela,
            tb_parcela.co_arquivo_remessa_atual,
            tb_parcela.created_at,
            tb_parcela.updated_at,
            tb_parcela.deleted_at,
            tb_parcela.co_registro_execucao_pagamento
           FROM pagamento.tb_parcela
          ORDER BY tb_parcela.co_parcela, tb_parcela.created_at DESC
        ), pendencias_bancarias AS (
         SELECT DISTINCT ON (tppib.co_parcela) tppib.co_tipo_pendencia_instituicao_bancaria,
            tppib.co_parcela_pendencia_instituicao_bancaria,
            tppib.co_parcela,
            tppib.created_at,
            tppib.updated_at,
            tppib.deleted_at,
            ttpib2.no_tipo_pendencia_instituicao_bancaria,
            ttpib2.tp_editavel,
            ttpib2.created_at,
            ttpib2.updated_at,
            ttpib2.deleted_at,
            ttpib2.ds_tipo_pendencia_instituicao_bancaria,
            jsonb_build_array(jsonb_build_object('nome', ttpib2.no_tipo_pendencia_instituicao_bancaria, 'descricao', ttpib2.ds_tipo_pendencia_instituicao_bancaria)) AS detalhamento_pendencia_bancaria
           FROM pagamento.tb_parcela_pendencia_instituicao_bancaria tppib
             JOIN pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib2 USING (co_tipo_pendencia_instituicao_bancaria)
          ORDER BY tppib.co_parcela, tppib.created_at DESC
        )
 SELECT te.co_pessoa,
    te.no_pessoa,
    te.nu_cpf,
    te.nu_nis,
    te.dt_nascimento,
    tms.co_matricula_sgp AS co_matricula,
    tms.co_serie_ano,
    tsa.no_serie_ano,
    tms.st_matricula_ativa,
        CASE
            WHEN tms.st_matricula_ativa = true OR tms.st_matricula_ativa = false AND tms.co_tipo_justificativa_desmatricula <> 1 THEN true
            ELSE false
        END AS st_matricula_valida,
    tue.nu_inep,
    tue.no_unidade_ensino,
    tue.co_unidade_ensino,
    tmue.co_municipio AS co_municipio_unidade_ensino,
    tmue.no_municipio AS no_municipio_unidade_ensino,
    tr.co_rede,
    tr.no_rede,
    tr.co_dependencia_administrativa,
    tmr.co_municipio AS co_municipio_rede,
    tmr.no_municipio AS no_municipio_rede,
    tda.no_dependencia_administrativa,
    tuf.sg_uf,
    tuf.no_uf,
    tuf.co_uf,
    ae.dt_execucao AS dt_avaliacao_elegibilidade,
    ae.co_grupo_criterio_inelegibilidade AS co_modalidade_programa,
    ae.no_grupo_criterio_inelegibilidade AS no_modalidade_programa,
        CASE
            WHEN p.co_parcela IS NOT NULL THEN p.nu_ano_mes_competencia
            ELSE NULL::character varying
        END AS nu_ano_mes_competencia,
        CASE
            WHEN te.st_impedimento <> 0 THEN 'Não elegível'::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = ANY (ARRAY[101, 901, 902]) THEN ttsmp.no_tipo_status_matricula_programa
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 AND tciinel.detalhamento_criterios IS NOT NULL THEN 'Não elegível'::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 AND tciinel.detalhamento_criterios IS NULL THEN 'Elegibilidade indefinida'::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual >= 202 AND tmp.co_tipo_status_matricula_programa_atual <= 305 THEN 'Não elegível'::character varying
            WHEN tciinel.lista_criterios IS NOT NULL THEN 'Não elegível'::character varying
            WHEN tciind.lista_criterios IS NOT NULL THEN 'Elegibilidade indefinida'::character varying
            WHEN ae.co_avaliacao_elegibilidade_matricula IS NULL THEN 'Não elegível'::character varying
            ELSE NULL::character varying
        END AS no_status_programa,
        CASE
            WHEN te.st_impedimento <> 0 THEN (( SELECT tb_tipo_status_matricula_programa.ds_tipo_status_matricula_programa
               FROM pagamento.tb_tipo_status_matricula_programa
              WHERE tb_tipo_status_matricula_programa.co_tipo_status_matricula_programa = te.st_impedimento))::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 101 THEN ttsmp.ds_tipo_status_matricula_programa::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 901 AND ttpib.ds_tipo_pendencia_instituicao_bancaria IS NULL THEN ttsmp.ds_tipo_status_matricula_programa::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 901 THEN ttpib.ds_tipo_pendencia_instituicao_bancaria::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 902 AND pb.detalhamento_pendencia_bancaria IS NOT NULL THEN ttpib.ds_tipo_pendencia_instituicao_bancaria::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 902 AND pb.detalhamento_pendencia_bancaria IS NULL THEN 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.'::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 THEN (COALESCE(tciinel.ds_criterios, ''::text) || COALESCE(tciind.ds_criterios, ''::text))::character varying
            WHEN tmp.co_tipo_status_matricula_programa_atual >= 202 AND tmp.co_tipo_status_matricula_programa_atual <= 305 THEN ttsmp.ds_tipo_status_matricula_programa::character varying
            WHEN tciinel.lista_criterios IS NOT NULL THEN (COALESCE(tciinel.ds_criterios, ''::text) || COALESCE(tciind.ds_criterios, ''::text))::character varying
            WHEN tciind.lista_criterios IS NOT NULL THEN (COALESCE(tciinel.ds_criterios, ''::text) || COALESCE(tciind.ds_criterios, ''::text))::character varying
            WHEN ae.co_avaliacao_elegibilidade_matricula IS NULL THEN 'Matrícula não processada pois os dados fornecidos são insuficientes para o processo de avaliação ou ela foi cancelada por informação fornecida de forma incorreta.'::character varying
            ELSE NULL::character varying
        END AS ds_status_programa,
        CASE
            WHEN te.st_impedimento <> 0 THEN jsonb_build_array(jsonb_build_object('nome', ( SELECT tb_tipo_status_matricula_programa.ds_tipo_status_matricula_programa
               FROM pagamento.tb_tipo_status_matricula_programa
              WHERE tb_tipo_status_matricula_programa.co_tipo_status_matricula_programa = te.st_impedimento), 'descricao', ( SELECT tb_tipo_status_matricula_programa.ds_tipo_status_matricula_programa
               FROM pagamento.tb_tipo_status_matricula_programa
              WHERE tb_tipo_status_matricula_programa.co_tipo_status_matricula_programa = te.st_impedimento)))
            WHEN tmp.co_tipo_status_matricula_programa_atual = 902 AND pb.detalhamento_pendencia_bancaria IS NOT NULL THEN pb.detalhamento_pendencia_bancaria
            WHEN tmp.co_tipo_status_matricula_programa_atual = 902 AND pb.detalhamento_pendencia_bancaria IS NULL THEN jsonb_build_array(jsonb_build_object('nome', 'CPF não informado', 'descricao', 'O CPF do estudante não foi fornecido no Sistema Gestão Presente. Realize a correção e envie na próxima janela de remessa de dados.'))
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 AND tciinel.detalhamento_criterios IS NOT NULL AND tciind.detalhamento_criterios IS NOT NULL THEN tciinel.detalhamento_criterios || tciind.detalhamento_criterios
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 AND tciinel.detalhamento_criterios IS NOT NULL AND tciind.detalhamento_criterios IS NULL THEN tciinel.detalhamento_criterios
            WHEN tmp.co_tipo_status_matricula_programa_atual = 201 AND tciinel.detalhamento_criterios IS NULL AND tciind.detalhamento_criterios IS NOT NULL THEN tciind.detalhamento_criterios
            WHEN tmp.co_tipo_status_matricula_programa_atual >= 202 AND tmp.co_tipo_status_matricula_programa_atual <= 305 THEN jsonb_build_array(jsonb_build_object('nome', ttsmp.no_tipo_status_matricula_programa, 'descricao', ttsmp.ds_tipo_status_matricula_programa))
            WHEN tciinel.detalhamento_criterios IS NOT NULL AND tciind.detalhamento_criterios IS NOT NULL AND tciind.detalhamento_criterios IS NOT NULL THEN tciinel.detalhamento_criterios || tciind.detalhamento_criterios
            WHEN tciinel.detalhamento_criterios IS NOT NULL AND tciind.detalhamento_criterios IS NULL THEN tciinel.detalhamento_criterios
            WHEN tciinel.detalhamento_criterios IS NULL AND tciind.detalhamento_criterios IS NOT NULL THEN tciind.detalhamento_criterios
            WHEN ae.co_avaliacao_elegibilidade_matricula IS NULL THEN jsonb_build_array(jsonb_build_object('nome', 'Não processada', 'descricao', 'Matrícula não processada pois os dados fornecidos são insuficientes para o processo de avaliação ou ela foi cancelada por informação fornecida de forma incorreta.'))
            ELSE NULL::jsonb
        END AS ds_detalhamento
   FROM sgp.tb_matricula_sgp tms
     JOIN sgp.tb_estudante te ON tms.co_pessoa = te.co_pessoa
     JOIN sgp.tb_unidade_ensino tue ON tms.co_unidade_ensino = tue.co_unidade_ensino
     LEFT JOIN sgp.tb_municipio tmue ON tue.co_municipio = tmue.co_municipio
     JOIN sgp.tb_serie_ano tsa ON tms.co_serie_ano = tsa.co_serie_ano
     JOIN sgp.tb_rede tr ON tue.co_rede = tr.co_rede
     LEFT JOIN sgp.tb_municipio tmr ON tr.co_municipio = tmr.co_municipio
     LEFT JOIN sgp.tb_uf tuf ON tue.co_uf = tuf.co_uf
     JOIN sgp.tb_dependencia_administrativa tda ON tr.co_dependencia_administrativa = tda.co_dependencia_administrativa
     LEFT JOIN avaliacao_elegibilidade ae ON tms.co_matricula_sgp = ae.co_matricula_sgp
     LEFT JOIN pagamento.tb_matricula_programa tmp ON tms.co_matricula_sgp = tmp.co_matricula_sgp
     LEFT JOIN tcis_inelegibilidade tciinel ON tms.co_matricula_sgp = tciinel.co_matricula_sgp
     LEFT JOIN tcis_indefinido tciind ON tms.co_matricula_sgp = tciind.co_matricula_sgp
     LEFT JOIN pagamento.tb_tipo_status_matricula_programa ttsmp ON tmp.co_tipo_status_matricula_programa_atual = ttsmp.co_tipo_status_matricula_programa
     LEFT JOIN parcelas_matriculas pm ON tmp.co_matricula_programa = pm.co_matricula_programa
     LEFT JOIN parcelas p ON pm.co_parcela = p.co_parcela
     LEFT JOIN pendencias_bancarias pb(co_tipo_pendencia_instituicao_bancaria, co_parcela_pendencia_instituicao_bancaria, co_parcela, created_at, updated_at, deleted_at, no_tipo_pendencia_instituicao_bancaria, tp_editavel, created_at_1, updated_at_1, deleted_at_1, ds_tipo_pendencia_instituicao_bancaria, detalhamento_pendencia_bancaria) ON p.co_parcela = pb.co_parcela
     LEFT JOIN pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib USING (co_tipo_pendencia_instituicao_bancaria)
WITH DATA;

-- View indexes:
CREATE INDEX mv_status_elegibilidade_matricula_co_matricula_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_matricula);
CREATE INDEX mv_status_elegibilidade_matricula_co_pessoa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_pessoa);
CREATE INDEX mv_status_elegibilidade_matricula_co_rede_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (co_rede);
CREATE INDEX mv_status_elegibilidade_matricula_no_status_programa_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (no_status_programa);
CREATE INDEX mv_status_elegibilidade_matricula_nu_cpf_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_cpf);
CREATE INDEX mv_status_elegibilidade_matricula_nu_inep_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_inep);
CREATE INDEX mv_status_elegibilidade_matricula_nu_nis_idx ON elegibilidade.mv_status_elegibilidade_matricula USING btree (nu_nis);
```

<h1> Mudanças para a view mv.elegibilidade_matricula </h1>

- Nome da view
  - elegibilidade.mv_elegibilidade_matricula > elegibilidade.mv_status_elegibilidade_matricula
- Nomes de colunas
  - co_inep > nu_inep
  - no_instituição > no_unidade_ensino
  - co_grupo_criterio > co_modalidade_programa
  - no situação > no_status_programa
  - co_status > -
- ds_observacao > ds_status_programa
- ds_criterio > -
- Colunas criadas
  - ds_detalhamento