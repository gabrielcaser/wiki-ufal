```
-- elegibilidade.mv_elegibilidade_matricula source

CREATE MATERIALIZED VIEW elegibilidade.mv_elegibilidade_matricula
TABLESPACE pg_default
AS WITH criterios AS (
         SELECT DISTINCT ON (temci.co_matricula_sgp) temci.co_matricula_sgp,
            temci.co_registro_execucao_elegibilidade,
            tgci.co_grupo_criterio_inelegibilidade,
            jsonb_agg(jsonb_build_object(temci.co_tipo_criterio_inelegibilidade, ttci.no_tipo_criterio_inelegibilidade)) AS criterio
           FROM elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci
             JOIN elegibilidade.tb_tipo_criterio_inelegibilidade ttci USING (co_tipo_criterio_inelegibilidade)
             JOIN elegibilidade.tb_grupo_criterio_inelegibilidade tgci USING (co_grupo_criterio_inelegibilidade)
          GROUP BY temci.co_matricula_sgp, temci.co_registro_execucao_elegibilidade, tgci.co_grupo_criterio_inelegibilidade
          ORDER BY temci.co_matricula_sgp, temci.co_registro_execucao_elegibilidade DESC, tgci.co_grupo_criterio_inelegibilidade
        ), matricula_elegibilidade_indefinida AS (
         SELECT tms_1.co_matricula_sgp
           FROM sgp.tb_matricula_sgp tms_1
             LEFT JOIN elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade temci USING (co_matricula_sgp)
             LEFT JOIN elegibilidade.tb_tipo_criterio_inelegibilidade ttci USING (co_tipo_criterio_inelegibilidade)
             LEFT JOIN pagamento.tb_matricula_programa tmp_1 USING (co_matricula_sgp)
          WHERE ttci.st_criterio_programa = true OR tmp_1.co_tipo_status_matricula_programa_atual = 902
        )
 SELECT DISTINCT ON (tms.co_matricula_sgp) te.co_pessoa,
    te.no_pessoa,
    te.nu_cpf,
    te.dt_nascimento,
    te.nu_nis,
    tms.co_matricula_sgp AS co_matricula,
    tms.co_serie_ano,
    tue.nu_inep AS co_inep,
    tue.no_unidade_ensino AS no_instituicao,
    tr.co_rede,
    tr.no_rede,
    tm.no_municipio AS no_municipio_unidade_ensino,
    tuf.sg_uf,
    tree.dt_execucao AS dt_avaliacao_elegibilidade,
        CASE
            WHEN taem.st_elegivel = true AND tmp.co_tipo_status_matricula_programa_atual = 101 THEN tsmp.no_tipo_status_matricula_programa::text
            WHEN taem.st_elegivel = true AND tmp.co_tipo_status_matricula_programa_atual >= 201 AND tmp.co_tipo_status_matricula_programa_atual <= 305 THEN 'Não elegível'::text
            WHEN taem.st_elegivel IS NULL OR taem.st_elegivel = false OR taem.st_elegivel = true AND (tmp.co_tipo_status_matricula_programa_atual = ANY (ARRAY[201, 202, 203, 301, 302, 303, 304, 305])) THEN 'Não elegível'::text
            WHEN taem.st_elegivel = true AND tmp.co_tipo_status_matricula_programa_atual = 901 THEN tsmp.no_tipo_status_matricula_programa::text
            WHEN taem.st_elegivel = true AND mei.co_matricula_sgp IS NOT NULL THEN tsmp.no_tipo_status_matricula_programa::text
            ELSE NULL::text
        END AS no_status_programa,
    c.co_grupo_criterio_inelegibilidade AS co_grupo_criterio,
        CASE
            WHEN te.st_impedimento <> 0 THEN te.st_impedimento
            WHEN taem.st_elegivel = true THEN tmp.co_tipo_status_matricula_programa_atual
            ELSE NULL::integer
        END AS co_status,
        CASE
            WHEN te.st_impedimento = ANY (ARRAY[301, 302, 303, 304, 305]) THEN tsmp_imp.ds_tipo_status_matricula_programa
            WHEN taem.co_avaliacao_elegibilidade_matricula IS NULL THEN 'Matrícula não processada ou os dados fornecidos são insuficientes para o processo de avaliação'::text
            ELSE NULL::text
        END AS ds_observacao,
    c.criterio AS ds_criterio,
        CASE
            WHEN taem.st_elegivel = true AND ttsp.co_tipo_status_parcela = 901 AND ttpib.co_tipo_pendencia_instituicao_bancaria IS NOT NULL THEN jsonb_build_object(ttpib.co_tipo_pendencia_instituicao_bancaria, ttpib.no_tipo_pendencia_instituicao_bancaria)
            ELSE NULL::jsonb
        END AS no_status,
        CASE
            WHEN taem.st_elegivel = true THEN tp.nu_ano_mes_competencia
            ELSE NULL::character varying
        END AS nu_ano_mes_competencia
   FROM sgp.tb_matricula_sgp tms
     JOIN sgp.tb_estudante te ON te.co_pessoa = tms.co_pessoa
     JOIN sgp.tb_unidade_ensino tue ON tms.co_unidade_ensino = tue.co_unidade_ensino
     JOIN sgp.tb_rede tr ON tue.co_rede = tr.co_rede
     LEFT JOIN sgp.tb_municipio tm ON tue.co_municipio = tm.co_municipio
     LEFT JOIN sgp.tb_uf tuf ON tue.co_uf = tuf.co_uf
     LEFT JOIN elegibilidade.tb_avaliacao_elegibilidade_matricula taem ON tms.co_matricula_sgp = taem.co_matricula_sgp
     LEFT JOIN elegibilidade.tb_registro_execucao_elegibilidade tree ON taem.co_registro_execucao_elegibilidade = tree.co_registro_execucao_elegibilidade
     LEFT JOIN criterios c ON tms.co_matricula_sgp = c.co_matricula_sgp
     LEFT JOIN pagamento.tb_matricula_programa tmp ON tmp.co_matricula_sgp = tms.co_matricula_sgp
     LEFT JOIN pagamento.tb_tipo_status_matricula_programa tsmp ON tmp.co_tipo_status_matricula_programa_atual = tsmp.co_tipo_status_matricula_programa
     LEFT JOIN pagamento.tb_tipo_status_matricula_programa tsmp_imp ON te.st_impedimento = tsmp_imp.co_tipo_status_matricula_programa
     LEFT JOIN pagamento.tb_parcela tp ON tp.nu_cpf_estudante::text = te.nu_cpf::text
     LEFT JOIN pagamento.tb_tipo_status_parcela ttsp ON tp.co_tipo_status_atual_parcela = ttsp.co_tipo_status_parcela
     LEFT JOIN pagamento.tb_parcela_pendencia_instituicao_bancaria tppib ON tppib.co_parcela = tp.co_parcela
     LEFT JOIN pagamento.tb_tipo_pendencia_instituicao_bancaria ttpib ON ttpib.co_tipo_pendencia_instituicao_bancaria = tppib.co_tipo_pendencia_instituicao_bancaria
     LEFT JOIN matricula_elegibilidade_indefinida mei ON tms.co_matricula_sgp = mei.co_matricula_sgp
  ORDER BY tms.co_matricula_sgp, tree.co_registro_execucao_elegibilidade DESC, tp.co_parcela DESC, tppib.co_parcela_pendencia_instituicao_bancaria DESC
WITH DATA;

-- View indexes:
CREATE INDEX mv_elebilidade_matricula_co_matricula_idx ON elegibilidade.mv_elegibilidade_matricula USING btree (co_matricula);
CREATE INDEX mv_elebilidade_matricula_co_pessoa_idx ON elegibilidade.mv_elegibilidade_matricula USING btree (co_pessoa);
CREATE INDEX mv_elebilidade_matricula_co_rede_idx ON elegibilidade.mv_elegibilidade_matricula USING btree (co_rede);
CREATE INDEX mv_elebilidade_matricula_nu_cpf_idx ON elegibilidade.mv_elegibilidade_matricula USING btree (nu_cpf);
CREATE INDEX mv_elegibilidade_matricula_no_status_programa_idx ON elegibilidade.mv_elegibilidade_matricula USING btree (no_status_programa);
```