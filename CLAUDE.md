# CLAUDE.md: contexto do projeto para o Claude Code

## O que é
Plataforma de dados abertos, atualizada continuamente, sobre a pressão da dengue na capacidade assistencial de **Minas Gerais** (853 municípios), com histórico desde 2022. Não é análise pontual. É o Projeto Aplicado da pós-graduação em Engenharia e Arquitetura de Dados com IA (XP Educação), do aluno Plínio. **Sem componente de IA nem previsão.** Plataforma de dados apenas.

## Objetivo (SMART)
Até 22/11/2026, ter a plataforma com SINAN, CNES, SIH e InfoDengue de MG por município e semana epidemiológica desde 2022, com indicador de pressão sobre a capacidade e o "dados até" de cada indicador.
Metas: 853 municípios e todas as semanas de 2022 até hoje; atualização em até 7 dias após cada publicação das fontes; 100% das tabelas finais com testes aprovados; casos SINAN x InfoDengue com divergência de até 15% em 90% dos pares município-semana com 10 casos ou mais (semanas com mais de 9 semanas de idade). O limite inicial era 5% e foi calibrado para 15% no R6 (75,3% dos pares dentro de 5%, 86,8% de 10%, 90,9% de 15%; ver ADR-0004).

## Prazo
3 sprints de 1 semana: S1 02/11 a 08/11, S2 09/11 a 15/11, S3 16/11 a 22/11/2026 (datas a confirmar). Equipe de uma pessoa.

## Backlog
Ver `docs/backlog.md` (R1 a R10, com artefato de evidência de cada um). Estado atual: Sprint 2 executada com dados reais (15/11): bruta, tratada e 66 de 68 testes ok; reconciliação R6 com 90,9% dos pares dentro de 15% (meta 90%; 75,3% dentro de 5%) após alinhar a convenção do InfoDengue (casprov, semana de sintomas, município de notificação) e calibrar o limite; ver ADR-0004. Segunda execução da ingestão sem nenhuma carga nova (idempotência comprovada em docs/evidencias/R2 e R3). Sprint 3 (R7 a R10): pipeline executado em 22/11 com dados reais (tabela final com 218.368 linhas, 84 de 86 testes, frescor ok, R6 em 90,85%); fluxo do GitHub executado em 23/11 (3ª execução verde, código 0, as 4 fontes em ok; logs em docs/evidencias/R9/); capturas do painel no relatório (R10); R1 a R10 com evidência.

## Decisões já tomadas (não reabrir sem motivo)
Ver `docs/adr/`. Resumo: MG e 2022+; bruta (Parquet, tudo texto) / tratada / final; ingestão idempotente e versionada, chave (fonte, arquivo, sha256); Python + DuckDB/Parquet + dbt-core (dbt-duckdb) + Streamlit; agendamento por GitHub Actions ou cron em VPS; só ferramentas open source e gratuitas.

## Fatos sobre as fontes (medidos em 25/10/2026)
- SINAN prelim: atualizado a cada 1 a 6 dias; maior DT_NOTIFIC 2026-10-18. Regra dos 60 dias: caso fica aberto até 60 dias, então semanas recentes mudam. O arquivo final de 2025 contém datas de 2026 (qualidade).
- CNES LT: mensal; competência 2026-09 publicada em 15/10. SIH RD: mensal, cerca de 2 meses de atraso (2026-08).
- InfoDengue alertcity: semanal (SE 2026-41), tem nowcast (`casos_est`); **não traz código IBGE** (a ingestão acrescenta `geocodigo`).
- CNES e SIH usam município de 6 dígitos; IBGE e InfoDengue usam 7. Padronizar na camada tratada.
- O FTP `ftp.datasus.gov.br` e a API do InfoDengue são acessíveis; os portais `dadosabertos.saude.gov.br` estiveram fora do ar, por isso não são usados.

## Hipóteses (priorizadas)
H1 (verificar com a tabela final): correlação entre casos (SINAN) e internações (SIH) por município. H6: reconciliação SINAN x InfoDengue. H4: revisão das semanas preliminares. H2: ranking de municípios por incidência x por pressão. H3: a capacidade relevante depende da região de saúde (internações por município de residência x de ocorrência, SIH). **H5 (clima) e H7 (validação por entrevistas) estão fora deste ciclo.**

## Convenções
- Textos, comentários, documentação e mensagens em português (Brasil). Redação impessoal na documentação do relatório (sem primeira pessoa).
- Código em `src/dengue_mg/`, testes em `tests/` (pytest), ADRs numerados em `docs/adr/`. Dados em `data/` (fora do Git).
- Bruta nunca corrige dado; correções só na tratada. Toda tabela nova tem teste. Todo indicador final carrega "dados até".
- Dados públicos e anonimizados apenas; a camada de consulta expõe agregados, nunca registros individuais (LGPD).

## Como rodar
Ver `README.md`. Testes: `PYTHONPATH=src pytest`.

## Limitações a ter em mente
- Os testes exigem DuckDB, PyArrow e dbt-duckdb instalados. Rodar `pytest` antes de qualquer mudança.
- A descompactação de .dbc é em Python puro (lenta em arquivos nacionais; o maior, SINAN 2024, leva cerca de 21 minutos). Se passar de cerca de 30 minutos por arquivo, trocar por biblioteca nativa mantendo a interface de `dbc.ler_registros`.
- O FTP do DATASUS às vezes não responde (tempo esgotado), e a execução diária falha nesses dias. Ainda não há nova tentativa automática.

## Definição de pronto de cada requisito
Código ou modelo no repositório + teste + o artefato de evidência listado em `docs/backlog.md` salvo em `docs/evidencias/Rn/` (log, relatório ou captura). Esses artefatos alimentam a seção 2 do relatório.
