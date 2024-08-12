Script para restaura tabelas afetadas pela elegibilidade em produção

```
-------------PLANO DE RESTAURAÇAO DE BANCO PARA ELEGIBILIDADE-------------
--1.lg_status_matricula_programa
truncate pagamento.lg_status_matricula_programa;
alter sequence pagamento.lg_status_matricula_programa_co_log_status_matricula_progra_seq restart with 1;
commit;
--
--2.tb_parcela_matricula_programa
alter table pagamento.tb_parcela_matricula_programa drop constraint tb_parcela_matricula_programa_co_matricula_programa_fkey;
commit;
--
--3.tb_matricula_programa
truncate pagamento.tb_matricula_programa cascade;
alter sequence pagamento.tb_matricula_programa_co_matricula_programa_seq restart with 1;
commit;
--
--4.tb_elegibilidade_matricula_criterio_inelegibilidade
truncate elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade cascade; 
alter sequence elegibilidade.tb_avaliacao_elegibilidade_ma_co_avaliacao_elegibilidade_m_seq1 restart with 1;
commit;
--
--5.tb_execucao_elegibilidade_criterio_inelegibilidade
truncate elegibilidade.tb_execucao_elegibilidade_criterio_inelegibilidade;
alter sequence elegibilidade.tb_registro_execucao_elegibil_co_registro_execucao_elegibi_seq1 restart with 1;
commit;

--6.tb_avaliacao_elegibilidade_matricula
truncate elegibilidade.tb_avaliacao_elegibilidade_matricula cascade;
alter sequence elegibilidade.tb_avaliacao_elegibilidade_ma_co_avaliacao_elegibilidade_ma_seq restart with 1;
commit;

--7.tb_matricula_sgp > hash
alter table sgp.tb_matricula_sgp drop column ds_hash_matricula;
alter table sgp.tb_matricula_sgp add column ds_hash_matricula bpchar(32);
commit;
--
--8.tb_transferencia_matricula
truncate sgp.tb_transferencia_matricula; --cascade;
alter sequence sgp.tb_transferencia_matricula_co_transferencia_matricula_seq restart with 1;

--9.tb_registro_execucao_elegibilidade
delete from elegibilidade.tb_registro_execucao_elegibilidade where co_registro_execucao_elegibilidade > 1;
alter sequence elegibilidade.tb_registro_execucao_elegibil_co_registro_execucao_elegibil_seq restart with 2;
commit;
--
-->>>
--
--10 tb_execucao_elegibilidade_criterio_inelegibilidade
INSERT INTO elegibilidade.tb_execucao_elegibilidade_criterio_inelegibilidade (co_registro_execucao_elegibilidade,co_tipo_criterio_inelegibilidade) VALUES
(1,1101), --faixa de idade
(1,1102), --etapa de ensino
(1,1203), --familia unipessoal
(1,1204), --não bolsa familia
(1,1205), --cpf divergente
(1,1206), --nome divergente
(1,1207), --data de nascimento divergente
(1,1108), --matricula fora do prazo
(1,1209), --não encontrado no cad
(1,1210); --nis divergente
commit;

-- 11 elegibilidade.tb_avaliacao_elegibilidade_matricula
--pg_restore da migracao/elegibilidade/tb_avalicao_elegibilidade_matricula
select count(1) from elegibilidade.tb_avaliacao_elegibilidade_matricula; --3.165.768

-- 12. tb_elegibilidade_matricula_criterio_inelegibilidade
import do csv tb_elebilidade_matricula_criterio_inelegibilidade.csv
select count(1) from elegibilidade.tb_elegibilidade_matricula_criterio_inelegibilidade; --43.483
alter sequence elegibilidade.tb_avaliacao_elegibilidade_ma_co_avaliacao_elegibilidade_m_seq1 restart with 43484;
commit;

--13. tb_matricula_programa
pg_restore da migracao/pagamento.tb_matricula_programa

--14.tb_parcela_matricula_programa
alter table pagamento.tb_parcela_matricula_programa add CONSTRAINT tb_parcela_matricula_programa_co_matricula_programa_fkey FOREIGN KEY (co_matricula_programa) REFERENCES pagamento.tb_matricula_programa(co_matricula_programa);
commit;
```