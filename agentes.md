# agentes.md — Guia de Contexto, Regras e Operação para Agentes de IA

Este documento orienta agentes de IA (e revisores humanos) que consultarem, mantiverem ou evoluírem o repositório **`operacao-carro-pipa-transicao-hidrica`**.

---

## 1. Objetivo do Projeto

Diagnosticar os últimos 10 anos da **Operação Carro-Pipa Federal (OCP)** no Semiárido brasileiro e estruturar uma proposta objetiva de **transição hídrica** voltada a:

1. **Reduzir custos orçamentários recorrentes** da União (Ação `22BO` / PO `0001`).
2. **Diminuir a dependência crônica** de caminhões-pipa por meio de infraestrutura hídrica permanente (cisternas de 16 mil L, dessalinizadores e poços solares/sistemas simplificados), preservando reserva emergencial para secas extremas.
3. Disponibilizar **apresentação executiva**, **programa interativo offline/online** e **bases de dados abertas auditáveis**.

---

## 2. Regras Invioláveis de Governança e Qualidade

Qualquer agente que atue neste repositório **deve** seguir estas regras:

* **Zero dados pessoais ou restritos:** Nunca inserir CPFs, nomes de beneficiários/motoristas, dados sigilosos ou informações internas sem transparência ativa. Todo o projeto usa **100% dados públicos abertos oficiais**.
* **Rastreabilidade obrigatória das fontes:** Todo número, custo unitário ou indicador incluído em texto, HTML ou CSV deve indicar explicitamente sua fonte oficial e data de referência.
* **Separação clara entre dado observado e estimativa:** No SIOP, o PO `0001` é alocado sob localizador nacional (`Subtítulo 0001`) e descentralizado via TED ao Exército Brasileiro. Valores financeiros por UF ou município são **rateios proporcionais estimados** e devem sempre permanecer identificados como tal.
* **Auditoria de outliers sem apagar dados brutos:** Em bases autodeclaradas por municípios (como o SISAGUA), anomalias de preenchimento (ex.: um único veículo declarando 300 mil habitantes) devem ser sinalizadas em coluna própria (`Alerta_Outlier_SISAGUA`) e tratadas nos cálculos agregados, mantendo o dado original para conferência.
* **Artefatos HTML 100% autocontidos:** `apresentacao.html`, `programa.html` e os arquivos em `tutoriais/` devem funcionar **offline** (sem depender de bibliotecas externas em CDN) e também online via **GitHub Pages**.

---

## 3. Estrutura do Repositório

```text
/
├── README.md                  # Documentação principal e links públicos
├── agentes.md                 # Este guia para agentes de IA
├── index.html                 # Portal inicial (GitHub Pages)
├── apresentacao.html          # Apresentação executiva de 5 min (8 slides com glossário, cronômetro e notas [N])
├── programa.html              # Aplicativo interativo (mapa 828 mun., SIOP, simulador e exportação CSV)
├── relatorio_executivo_midr.html # Relatório executivo completo ao Secretário Executivo do MIDR (5W2H + 2027–2036 + Cronograma 828 mun.)
├── infografico.html           # Infográfico visual com setas: fluxo, checagens, seguranças e quadro da IA
├── dados/
│   ├── 01_serie_historica_orcamento_siop_2015_2026.csv
│   ├── 02_resumo_por_uf_georreferenciado.csv
│   ├── 03_municipios_operacao_carro_pipa_georreferenciado.csv
│   ├── 04_microdados_sisagua_carro_pipa_2023_2026_georreferenciado.csv
│   ├── 05_plano_intervencao_priorizacao_municipios.csv
│   ├── 06_resumo_cenarios_intervencao.csv
│   ├── 07_cronograma_obras_por_municipio_2027_2030.csv
│   └── operacao_carro_pipa_completo_2016_2026.xlsx
└── tutoriais/
    ├── central_videos_tutoriais_ocp.html
    ├── video_01_tutorial_apresentacao.html
    ├── video_02_tutorial_programa.html
    └── video_03_tutorial_dados.html
```

**Padrões dos CSVs:**
* Codificação: **UTF-8 com BOM** (abertura direta no Excel em português sem corromper acentos).
* Delimitador: ponto e vírgula (`;`).
* Chave primária territorial: **`Codigo_IBGE_7`** (7 dígitos oficiais do IBGE; cruzamento com SISAGUA pelos 6 primeiros dígitos).
* Sistema de referência geográfica: **WGS84 (`EPSG:4326`)**, colunas `Latitude` e `Longitude`.

---

## 4. Fontes Públicas Oficiais e Endpoints

| Fonte | Escopo dos Dados | Endpoint / Referência Oficial |
| :--- | :--- | :--- |
| **SIOP / MPO** | Execução orçamentária oficial 2015–2026 (`Ação 22BO`, `PO 0001`) | `https://www1.siop.planejamento.gov.br/sparql/` |
| **ANA / SNIRH** | 828 municípios OCP Federal, beneficiários, carros-pipa, OMs do Exército (`OME_RESP`) e polígonos WGS84 | `https://www.snirh.gov.br/arcgis/rest/services/SPR/BOLETIM_SECA/MapServer/35` |
| **SISAGUA / MS** | 1.612 cadastros de veículos com `DS_TIPO_FINALIDADE = "Operação carro-pipa"` (2023–2026) | `https://dadosabertos.saude.gov.br/dataset/sisagua-cadastro-carro-pipa-populacao` |
| **IBGE (SIDRA)** | População municipal Censo 2022 (Tabela 4714, variável 93) e localidades | `https://apisidra.ibge.gov.br/values/t/4714/n6/all/v/93/p/2022?formato=json` |
| **CMAP / MPO** | Avaliação da Operação Carro-Pipa (Ciclo 2023): 57% crônicos (>70% do tempo) e custo-efetividade de cisternas | `https://www.gov.br/planejamento/pt-br/acesso-a-informacao/participacao-social/conselhos-e-orgaos-colegiados/cmap/politicas/2023/avaliacoes-conduzidas-pelo-cmag/operacao-carro-pipa` |
| **MDS / MIDR / PAC** | Custos unitários de referência para obras estruturantes | IN SESAN/MDS nº 51/2024 (Cisternas 16 mil L); Programa Água Doce/MIDR; Novo PAC/CODEVASF |

---

## 5. Metodologia e Parâmetros do Modelo de Intervenção

Ao recalcular ou atualizar projeções, preserve ou documente qualquer alteração nestas premissas:

* **Base Orçamentária (SIOP PO `0001`):**
  * Série exclusiva 2017–2026: **R$ 5,97 bilhões empenhados** (média **R$ 597,45 milhões/ano**).
  * Referência atual (2026): **R$ 693,16 milhões empenhados** (dotação atualizada R$ 772,49 milhões).
* **Índice Objetivo de Prioridade Municipal (0–100) — Montagem e Uso:**
  * **Fórmula normalizada:**
    `Índice = 40 × [ln(1 + Beneficiários_ANA) / ln(1 + Máx_Benef)] + 30 × [min(%Pop_Atendida, 100) / 100] + 20 × [ln(1 + Carros_Pipa) / ln(1 + Máx_Carros)] + 10 × I(SISAGUA_2023_2026 > 0)`
  * **Por que escala logarítmica em Beneficiários e Carros-Pipa?** Evita distorção por concentração extrema: impede que poucos municípios muito populosos dominem o topo do ranking enquanto cidades menores, porém com 80%–100% da população dependente de carro-pipa, ficariam sub-representadas.
  * **Justificativa dos pesos:** `40%` escala de demanda atendida + `30%` vulnerabilidade/dependência relativa da população + `20%` esforço logístico de frota + `10%` confirmação empírica de recorrência recente no SISAGUA (2023–2026).
  * **Uso operacional:** ranqueia os 828 municípios da OCP Federal em ordem decrescente (`#1` a `#828`) sem subjetividade, definindo automaticamente os cortes alinhados ao achado do **CMAP/MPO (57% crônicos)**:
    * **P1 — Crítica (`#1` a `#120`, 120 mun.):** 50% sistemas coletivos (PAD/Poço Solar) + 50% cisternas 16 mil L (redução alvo OCP: 75%).
    * **P2 — Alta (`#121` a `#320`, 200 mun.):** 40% sistemas coletivos + 60% cisternas 16 mil L (redução alvo OCP: 75%).
    * **P3 — Média (`#321` a `#472`, 152 mun.):** 30% poços solares + 70% cisternas 16 mil L (redução alvo OCP: 70%).
    * **P4 — Emergencial Residual (`#473` a `#828`, 356 mun.):** sem CAPEX pesado; mantém OCP sazonal com monitoramento satelital/telemetria (otimização logística de 15%).
* **Decisão Arquitetural de IA (1 Agente Principal / 0 Subagentes):**
  * O projeto foi executado integralmente por **1 único agente coordenador (Google Antigravity / modelo Gemini)** devido à forte interdependência sequencial entre etapas (coleta → auditoria → modelagem → geração de CSV/HTML), à necessidade de consistência numérica absoluta entre todos os artefatos e à facilidade de supervisão e governança humana direta em cada acesso externo. Múltiplos subagentes só devem ser acionados em evoluções futuras com frentes independentes paralelizáveis.
* **Custos Unitários Oficiais:**
  * **Cisterna de placas 16 mil L (IN SESAN/MDS nº 51/2024):** CE R$ 6.922,14; PE R$ 7.114,31; BA R$ 7.134,28; MG R$ 7.246,79; demais UFs do NE R$ 7.080,00 (família média rural: 3,5 pessoas; OPEX: 1,5%/ano).
  * **Sistema Dessalinizador (Programa Água Doce / MIDR):** R$ 253.000/unidade (~100 famílias; OPEX: R$ 18.000/ano).
  * **Poço Tubular com Bombeamento Solar / Sistema Simplificado (CODEVASF/PAC):** R$ 200.000/unidade (~90 famílias; OPEX: R$ 12.000/ano).
* **Demanda Hídrica Padrão Federal:** `20 litros / habitante / dia`.

---

## 6. Checklist Antes de Publicar Alterações no GitHub

1. Conferir se os totais de `05_plano_intervencao_priorizacao_municipios.csv` e `06_resumo_cenarios_intervencao.csv` batem com os números exibidos em `programa.html`, `apresentacao.html` e `README.md`.
2. Verificar que não há placeholders não substituídos (`__...__`) nem coordenadas `Latitude`/`Longitude` nulas nos municípios.
3. Confirmar que os links públicos do **GitHub Pages** permanecem íntegros:
   * Portal: `https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/`
   * Apresentação: `https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/apresentacao.html`
   * Programa: `https://welles-abreu.github.io/operacao-carro-pipa-transicao-hidrica/programa.html`
   * Dados: `https://github.com/welles-abreu/operacao-carro-pipa-transicao-hidrica/tree/main/dados`
4. Publicar na branch `main` e validar retorno `HTTP 200` no GitHub Pages após o build.
