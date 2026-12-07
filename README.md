# Dengue e capacidade assistencial em Minas Gerais

Plataforma de dados abertos, atualizada diariamente, que mede a pressão da dengue sobre os leitos dos 853 municípios de Minas Gerais, semana a semana, desde 2022.

Projeto Aplicado de conclusão da pós-graduação em Engenharia e Arquitetura de Dados com IA (XP Educação).

![Painel de consulta](docs/evidencias/R10/painel_estado.png)

## O problema

Em uma epidemia de dengue, a gestão de saúde precisa saber onde a rede hospitalar está sendo pressionada, e não só onde há mais casos. Os dados para isso são públicos, mas estão em sistemas separados, com formatos, códigos de município e atrasos de publicação diferentes:

| Fonte | O que traz | Publicação |
|---|---|---|
| SINAN | Casos de dengue notificados | A cada poucos dias |
| CNES | Leitos por município e tipo | Mensal |
| SIH | Internações por dengue (município de residência e do hospital) | Mensal, com cerca de 2 meses de atraso |
| InfoDengue (Fiocruz/FGV) | Casos prováveis e nowcast; usado para conferir a contagem | Semanal |

## A solução

Um pipeline que coleta as fontes automaticamente, padroniza e cruza os dados, roda testes de qualidade e publica uma tabela por município e semana epidemiológica. A partir dela, calcula o **indicador de pressão**: internações por dengue na semana ÷ leitos clínicos e pediátricos do município. Não é taxa de ocupação, que as fontes abertas não informam, mas mostra o peso da dengue sobre os leitos existentes. Cada indicador informa até que data a fonte tem dados publicados, e uma semana ainda sem dados aparece vazia, e não como zero.

## Arquitetura

![Arquitetura em camadas](docs/img/arquitetura.png)

| Camada | Nome no código | O que faz |
|---|---|---|
| Bronze (raw) | `bronze` / bruta | Guarda cada arquivo como publicado, em Parquet e com todas as colunas como texto. Nunca corrige dado. |
| Silver (curated) | `tratada` | Modelos dbt: município de 6 para 7 dígitos, semana epidemiológica, região de saúde, fatos de casos, leitos e internações. |
| Gold (aggregated) | `final` | Tabela por município e semana com o indicador de pressão e a data de referência de cada fonte. |

Decisões de engenharia (registradas em [`docs/adr/`](docs/adr/)):

- **Ingestão idempotente e versionada.** Cada carga é identificada por fonte, arquivo e hash SHA-256. Arquivo sem mudança não é baixado de novo, e rodar duas vezes não gera linhas novas.
- **Testes em todas as tabelas.** 92 testes no dbt (chaves, nulos, datas fora do período, faixas de valores) e testes de ponta a ponta em pytest com dados sintéticos.
- **Reconciliação entre fontes.** Os casos do SINAN são conferidos contra o InfoDengue por município e semana: 90,9% das comparações ficam dentro de 15% depois de alinhar a regra de contagem ([ADR-0004](docs/adr/0004-tratada-e-reconciliacao.md)).
- **Monitor de frescor.** Cada fonte tem uma tolerância de idade; o pipeline sai com erro se alguma estiver atrasada.
- **Atualização diária** no GitHub Actions ([`.github/workflows/atualizacao.yml`](.github/workflows/atualizacao.yml)), com cache dos dados entre execuções.
- **Privacidade.** Só dados públicos e anonimizados; o painel lê apenas agregados publicados em Parquet (LGPD).

![Reconciliação SINAN x InfoDengue](docs/img/reconciliacao.png)

## O que os dados mostraram

![Belo Horizonte, 2024](docs/img/bh_2024.png)

- No estado, o pico de internações veio cerca de 1 semana depois do pico de casos (4 de 5 anos). Nos municípios, isoladamente, o padrão não é consistente.
- Os municípios com mais casos quase não coincidem com os de maior pressão sobre os leitos.
- 94,9% das internações de residentes de MG acontecem na região de saúde onde o paciente mora: a capacidade deve ser analisada por região.

Análise completa em [`docs/evidencias/hipoteses/`](docs/evidencias/hipoteses/). É exploratória: correlação não é causalidade.

## Stack

Python 3.11 · DuckDB · Parquet · dbt-core (dbt-duckdb) · pytest · GitHub Actions · Streamlit. Apenas ferramentas open source e gratuitas.

## Como rodar

```
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export PYTHONPATH=src                                  # Windows (PowerShell): $env:PYTHONPATH="src"
python -m dengue_mg.pipeline                           # ingestão + dbt com testes + frescor + publicação
streamlit run app/painel.py                            # painel de consulta
pytest                                                 # testes
```

A primeira execução baixa todo o histórico (cerca de 1h30); as seguintes são incrementais.

## Estrutura do repositório

```
src/dengue_mg/   ingestão, pipeline, frescor, revisão do SINAN e análises
dbt/             modelos das camadas tratada (silver) e final (gold), testes e seeds
app/             painel em Streamlit
tests/           testes em pytest
docs/            ADRs, catálogo de fontes, modelo e dicionário de dados, backlog e evidências
```

## Limitações e próximos passos

- A pressão usa internações por leito existente, e não ocupação. Sem população, ainda não há incidência por 100 mil habitantes.
- A tolerância de 15% da reconciliação foi calibrada depois de ver os dados.
- As fontes públicas às vezes não respondem (tempo esgotado no FTP do DATASUS); o próximo passo é tentar de novo e avisar automaticamente.
- Evolução prevista: incluir a população do IBGE, analisar a pressão por região de saúde e prever casos e internações com machine learning.

## Licença

[MIT](LICENSE).

---

## Detalhes técnicos por sprint

O projeto foi desenvolvido em 3 sprints de uma semana, com 10 requisitos (R1 a R10). O backlog e a evidência de cada requisito estão em [`docs/backlog.md`](docs/backlog.md) e [`docs/evidencias/`](docs/evidencias/).


### Instalação
```
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Ingestão (camada bruta)
```
export PYTHONPATH=src                                  # Windows (PowerShell): $env:PYTHONPATH="src"
python -m dengue_mg.ingest --lista sinan_prelim sinan_final cnes_lt sih_rd   # o que há para carregar
python -m dengue_mg.ingest cnes_lt sih_rd ibge         # começar pelas fontes menores
python -m dengue_mg.ingest sinan_final sinan_prelim
python -m dengue_mg.ingest infodengue                  # depende de `ibge` ter rodado
python -m dengue_mg.ingest cnes_lt sih_rd              # segunda execução: deve dizer "sem mudança"
pytest
```
Saídas em `data/` (ignorada pelo Git): `data/bronze/<fonte>/*.parquet` e a tabela `bronze_loads` em `data/plataforma.duckdb`.

### Evidência da Sprint 1
- `docs/adr/` e `docs/catalogo_fontes.md` (R1).
- Log de duas execuções seguidas sem duplicar (R2, R3) e a consulta `SELECT * FROM bronze_loads` (tabela de metadados).

### Sprint 2: camada tratada, testes e reconciliação
Pré-requisito: a bruta carregada (comandos acima, incluindo `ibge` e `infodengue`).
```
python -m dengue_mg.tratada          # dbt seed + run + test (esquemas `tratada` e `final` no DuckDB)
python -m dengue_mg.relatorio        # gera docs/evidencias/R5/relatorio_testes.md e R6/relatorio_divergencia.md
pytest tests/test_tratada.py         # teste de ponta a ponta com dados sintéticos
```
- Modelos em `dbt/` (staging, dimensões, fatos e `rec_*`); modelo de dados em `docs/modelo_dados.md`; regras em `docs/adr/0004-tratada-e-reconciliacao.md`.
- Região de saúde: preencher `dbt/seeds/regiao_saude_mg.csv` (cod6, regiao_saude, macrorregiao_saude). Preenchido com a base territorial do DATASUS (jun/2026).
- `--hoje AAAA-MM-DD` fixa a data de referência (execução reprodutível).

### Evidência da Sprint 2
- R4: `docs/modelo_dados.md` e `dbt/models/`. R5: `docs/evidencias/R5/relatorio_testes.md`. R6: `docs/evidencias/R6/relatorio_divergencia.md`.

### Sprint 3: tabela final, revisão, agendamento e painel
```
python -m dengue_mg.pipeline         # ingestão incremental + dbt (seed, run, test) + revisão (R8) + frescor + publicação em Parquet
python -m dengue_mg.pipeline --sem-ingestao   # só reprocessa tratada e final
python -m dengue_mg.revisao          # só o R8: docs/evidencias/R8/relatorio_revisao.md
streamlit run app/painel.py          # painel (R10), lê data/publicacao/*.parquet
```
- **R7:** `dbt/models/final/indicadores_municipio_semana.sql`; dicionário em `docs/dicionario_dados.md`; indicador de pressão no ADR-0005.
- **R8:** compara cada versão do SINAN preliminar da bruta com a mais recente. Precisa de duas ou mais cargas com conteúdo diferente; enquanto houver uma só, o relatório diz que não há o que medir.
- **R9:** `.github/workflows/atualizacao.yml` roda o pipeline todo dia (09:17 UTC) e pode ser disparado à mão. Código de saída: 0 certo, 1 etapa falhou, 2 fonte atrasada. O log fica em `data/logs/execucoes.jsonl` e na tabela `execucoes`, e sobe como artefato do fluxo. Alternativa em VPS (ADR-0003), a partir da pasta do projeto:
  `17 9 * * *  cd /caminho/dengue-mg && PYTHONPATH=src python -m dengue_mg.pipeline >> data/logs/cron.log 2>&1`
- **R10:** o painel não abre o DuckDB de trabalho (que fica travado durante a atualização): lê os Parquet que o pipeline publica em `data/publicacao/`. Expõe só agregados, com um botão "Como a pressão é calculada?" (texto em `src/dengue_mg/ajuda.py`) e uma seção de municípios mais afetados (por pico ou média da pressão, internações ou casos, com mínimo de internações ajustável). Capturas: `python scripts/capturar_painel.py` (requer Playwright) grava em `docs/evidencias/R10/`.

### Evidência da Sprint 3
- R7: `docs/dicionario_dados.md` e a tabela `final.indicadores_municipio_semana`. R8: `docs/evidencias/R8/relatorio_revisao.md`. R9: `.github/workflows/atualizacao.yml` e o log de execuções. R10: `docs/evidencias/R10/`.

### Análise exploratória das hipóteses (H1, H2 parcial e H3)
```
python -m dengue_mg.pipeline --sem-ingestao   # reprocessa e publica, incluindo o fluxo agregado de internações (apoio à H3)
python -m dengue_mg.hipoteses                 # lê data/publicacao/*.parquet e grava docs/evidencias/hipoteses/analise_hipoteses.md
```
- **H1:** correlação semanal entre casos e internações (estado e municípios, defasagem de 0 a 4 semanas) e semana do pico de casos x semana do pico de internações, por ano.
- **H2 (parcial):** ranking por pressão x ranking por volume de casos (sem população, a incidência fica pendente).
- **H3:** fluxo das internações entre município de residência e de ocorrência (`final.fluxo_internacoes_ano`, só agregados): quanto se fecha dentro da região de saúde e quais municípios funcionam como polo.
