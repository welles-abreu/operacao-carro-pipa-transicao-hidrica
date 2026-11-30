# Transição Hídrica — Operação Carro-Pipa (2016–2026)

Diagnóstico georreferenciado de 10 anos e plano de intervenção estruturante para redução de custos orçamentários e dependência da **Operação Carro-Pipa Federal (OCP)** no Semiárido brasileiro.

> **Conformidade e Transparência:** 100% construído com **dados públicos abertos oficiais** (SIOP/MPO, ANA/SNIRH, SISAGUA/MS, IBGE Censo 2022, CMAP/MPO e normas MDS/MIDR). Nenhum dado pessoal ou com restrição de acesso foi utilizado.

---

## Links Públicos de Acesso Online

| Artefato | Acesso Direto na Internet | Descrição |
| :--- | :--- | :--- |
| **Apresentação (5 min)** | [Acessar Apresentação Online](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/apresentacao.html) | 8 slides executivos (com glossário), cronômetro de 5 min, notas de fala (`N`) e acesso direto ao Relatório MIDR. |
| **Programa Interativo** | [Abrir Programa Interativo](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/programa.html) | Mapa clicável (828 mun.), série SIOP (2015–2026), simulador de economia ao vivo e exportação CSV. |
| **Base de Dados (CSVs)** | [Explorar Pasta de Dados](https://github.com/welles-abreu/operacao-carro-pipa-transicao-hidrica/tree/main/dados) | 7 arquivos CSV auditáveis (UTF-8) + planilha completa `.xlsx` (5 abas). |
| **Relatório Executivo (MIDR)** | [Abrir Relatório Completo](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/relatorio_executivo_midr.html) | Nota técnica/relatório ao Secretário Executivo do MIDR com Matriz 5W2H, comparativo anual 2027–2036 e cronograma completo de obras dos 828 municípios (2027–2030). |
| **Infográfico do Processo** | [Abrir Infográfico Visual](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/infografico.html) | Fluxograma ilustrativo com setas: fontes, checagens, seguranças e quadro resumo da IA usada. |
| **Vídeos-Tutoriais** | [Central](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/tutoriais/central_videos_tutoriais_ocp.html) · [Vídeo 1](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/tutoriais/video_01_tutorial_apresentacao.html) · [Vídeo 2](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/tutoriais/video_02_tutorial_programa.html) · [Vídeo 3](https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/tutoriais/video_03_tutorial_dados.html) | 3 vídeos-tutoriais narrados (pt-BR) explicando a apresentação, o programa e os dados. |
| **Guia para Agentes** | [`agentes.md`](agentes.md) | Regras de governança, endpoints oficiais, metodologia e checklist de manutenção por agentes de IA. |

---

## Síntese dos Resultados Principais

* **Problema (SIOP — Ação `22BO` / PO `0001`):** **R$ 5,97 bilhões** empenhados em 10 anos (2017–2026), atingindo **R$ 693,2 milhões** em 2026 (+27,8% vs. 2023), com 97,3% de execução anual. Segundo o **CMAP/MPO (2023)**, **57%** dos municípios dependeram do carro-pipa por mais de 70% do tempo.
* **Diagnóstico Georreferenciado:** 828 municípios da OCP Federal (968 integrados com SISAGUA 2023–2026), com **80,2%** dos beneficiários concentrados em 4 estados (**BA, CE, PE e PB**).
* **Proposta de Intervenção (P1–P4):** Investimento (CAPEX) de **R$ 2,12 bilhões** em 234.527 cisternas de 16 mil L (IN SESAN/MDS nº 51/2024), 850 dessalinizadores (Programa Água Doce/MIDR) e 1.218 poços solares nos 472 municípios crônicos (P1–P3), mantendo telemetria satelital e OCP sazonal nos 356 municípios residuais (P4) e 25%–30% de reserva para secas extremas.
* **Retorno Fiscal:** Redução líquida de **57,3% no gasto anual** (**R$ 397,3 milhões/ano**), **Payback em 5,33 anos** e **+R$ 1,46 bilhão** de economia líquida acumulada em 10 anos.

---

## Arquivos de Dados (`dados/`)

* [`01_serie_historica_orcamento_siop_2015_2026.csv`](dados/01_serie_historica_orcamento_siop_2015_2026.csv) — Execução orçamentária oficial SIOP (Ação 22BO / PO 0001).
* [`02_resumo_por_uf_georreferenciado.csv`](dados/02_resumo_por_uf_georreferenciado.csv) — Consolidado estadual georreferenciado.
* [`03_municipios_operacao_carro_pipa_georreferenciado.csv`](dados/03_municipios_operacao_carro_pipa_georreferenciado.csv) — 968 municípios com latitude/longitude WGS84, Censo 2022 e dados ANA + SISAGUA.
* [`04_microdados_sisagua_carro_pipa_2023_2026_georreferenciado.csv`](dados/04_microdados_sisagua_carro_pipa_2023_2026_georreferenciado.csv) — 1.612 cadastros de carros-pipa (2023–2026) com alerta de outliers.
* [`05_plano_intervencao_priorizacao_municipios.csv`](dados/05_plano_intervencao_priorizacao_municipios.csv) — Ranqueamento P1–P4 dos 828 municípios com obras, CAPEX, OPEX, Payback e Economia em 10 anos.
* [`06_resumo_cenarios_intervencao.csv`](dados/06_resumo_cenarios_intervencao.csv) — Resumo consolidado por nível de prioridade.
* [`07_cronograma_obras_por_municipio_2027_2030.csv`](dados/07_cronograma_obras_por_municipio_2027_2030.csv) — Cronograma anual de sugestão de obras (2027–2030) para os 828 municípios com CAPEX, OPEX, gasto OCP e retorno líquido.
* [`operacao_carro_pipa_completo_2016_2026.xlsx`](dados/operacao_carro_pipa_completo_2016_2026.xlsx) — Planilha Excel consolidada (5 abas).

## Fontes Oficiais

1. **SIOP / MPO:** `https://www1.siop.planejamento.gov.br/sparql/` (Ação `22BO`, PO `0001`, 2015–2026)
2. **ANA / SNIRH:** `https://www.snirh.gov.br/arcgis/rest/services/SPR/BOLETIM_SECA/MapServer/35`
3. **SISAGUA / Ministério da Saúde:** `https://dadosabertos.saude.gov.br/dataset/sisagua-cadastro-carro-pipa-populacao`
4. **IBGE (SIDRA — Censo 2022):** `https://apisidra.ibge.gov.br/values/t/4714/n6/all/v/93/p/2022?formato=json`
5. **CMAP / MPO (2023):** Relatório de Avaliação da Operação Carro-Pipa (`gov.br/planejamento`)
6. **MDS / MIDR / Novo PAC:** IN SESAN/MDS nº 51/2024 (Cisternas 16 mil L) e Programa Água Doce (MIDR)
