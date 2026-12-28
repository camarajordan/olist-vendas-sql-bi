# Olist — Análise de Vendas com SQL e Power BI

> **Status:** Estudo de caso implementado no portfólio (`scripts/app.js` e prancha `004` em `index.html`). Artigo consolidado em [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md).
> **Imagens em `assets/`:** `olist-arquitetura.png` (extraída de `word/media/image3.png` do `.docx` da Etapa 6), `olist-esquema-dados.png` (Figura 1, `word/media/image1.png`), `olist-dashboard-original.jpeg` (página `Análise Geral`, `word/media/image8.jpeg`) e `olist-dashboard-feedback.jpeg` (página `Feedback/Status`, `word/media/image9.jpeg`).
> **Origem:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Curso de Tecnologia em Banco de Dados, Eixo 1, 2024/1).

---

## Metadados do Projeto

| Campo | Valor |
| :--- | :--- |
| **ID no portfólio** | `olist` |
| **Título** | Olist — Análise de Vendas com SQL e Power BI |
| **Período** | `2024/1` (Eixo 1: Projeto de Desenvolvimento de Aplicação para Tratamento de Dados, PUC Minas) |
| **Área** | `Dados & SQL` |
| **Stack** | `SQL, MySQL na Azure, Power BI, CSV` |
| **Status** | Concluído (entregue em 2024/1) |
| **Tipo de dados** | 100% públicos (Olist / Kaggle, licença CC BY-NC-SA 4.0) |
| **Repositório público** | https://github.com/camarajordan/tratamento-de-dados-olist |

---

## Arquivos-Fonte Originais (somente referência, sem cópia binária)

Nenhum arquivo binário (`.docx`, `.pptx`, `.pbix`) foi copiado para esta pasta. Todos permanecem nos caminhos originais abaixo:

| Artefato | Caminho relativo no repositório | Tamanho | Papel no projeto |
| :--- | :--- | :--- | :--- |
| **Documentação final (Etapa 5 e 6)** | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857052_entrega_da_tarefa_da_etapa_6/t1_11703003_Etapa 5 e 6.docx` | 979.276 bytes | Relatório completo do Grupo 1: contexto, bases, arquitetura, captura em Azure MySQL, transformação SQL, visualização no Power BI e conclusão |
| **Apresentação final (Etapa 6)** | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857052_entrega_da_tarefa_da_etapa_6/t1_11703004_Apresentação1.pptx` | 5.711.366 bytes (5 slides) | Capa, sumário, introdução, linha do tempo de execução e referências (em formato de imagem por slide) |
| **Dashboard Power BI oficial (Etapa 6)** | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857052_entrega_da_tarefa_da_etapa_6/t1_11703006_DashboardOlistcsv.pbix` | 198.478 bytes | Relatório entregue com 2 páginas (`Análise Geral` e `Feedback/Status`) e 9 tabelas resumidas geradas via SQL |
| **Entregas da Etapa 1 (evolução inicial)** | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857055_entrega_da_tarefa_da_etapa_1/t1_10901985_Análise de Dados Mercadológicos como Ferramenta Organizacional.docx` | 222.465 bytes | Versão inicial da introdução e descrição das bases (Grupo 1) |
| | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857055_entrega_da_tarefa_da_etapa_1/t2_10902039_Análise de Dados Mercadológicos como Ferramenta Organizacional-1.docx` | 222.561 bytes | Cópia enviada por integrante na Etapa 1 |
| | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857055_entrega_da_tarefa_da_etapa_1/t3_10902067_Análise de Dados Mercadológicos como Ferramenta Organizacional-2.docx` | 222.542 bytes | Cópia enviada por integrante na Etapa 1 |
| | `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857055_entrega_da_tarefa_da_etapa_1/t4_10902095_Análise de Dados Mercadológicos como Ferramenta Organizacional-3.docx` | 222.581 bytes | Cópia enviada por integrante na Etapa 1 |
| **PBIX complementar (pasta adicional)** | `downloads/2024-1/PBIX-adicionais/Brazilian E-Commerce Public Dataset by Olist.pbix` | 38.188.127 bytes | Arquivo complementar em inglês com 6 páginas conectadas diretamente aos CSVs do Kaggle (não faz parte da entrega oficial de duas páginas) |

---

## Resumo da Entrega

No Eixo 1 de 2024/1, o Grupo 1 construiu uma aplicação de tratamento e visualização de dados sobre o conjunto público de e-commerce da Olist (2016 a 2018), publicado no Kaggle. O trabalho reuniu oito bases CSV em um servidor Azure Database for MySQL 8.0 (`olistcsv`), substituindo o assistente gráfico de importação por scripts SQL manuais (`CREATE TABLE` e `LOAD DATA LOCAL INFILE`). Depois da padronização de nomes de tabelas e colunas para português (`RENAME TABLE` e `ALTER TABLE ... RENAME COLUMN`), a equipe criou tabelas resumidas em SQL e montou um painel de duas páginas no Power BI (`Análise Geral` e `Feedback/Status`).

---

## Documentos desta Pasta

1. [`01-documentacao-e-slides.md`](./01-documentacao-e-slides.md): síntese fiel do relatório final (`t1_11703003_Etapa 5 e 6.docx`), dos 5 slides da apresentação (`t1_11703004_Apresentação1.pptx`) e nota sobre a Etapa 1.
2. [`02-scripts-sql-github.md`](./02-scripts-sql-github.md): documentação do repositório público `camarajordan/tratamento-de-dados-olist`, com estrutura das 8 tabelas em `query_captura_dados.sql` e mapeamento de renomeação em `Query Alter Table.sql`.
3. [`03-estrutura-pbix.md`](./03-estrutura-pbix.md): raio-X estrutural do painel oficial `t1_11703006_DashboardOlistcsv.pbix` e descrição separada do arquivo complementar `Brazilian E-Commerce Public Dataset by Olist.pbix`.
4. [`PLANO_NARRATIVA_E_EMBED.md`](./PLANO_NARRATIVA_E_EMBED.md): plano editorial em fluxo natural de artigo (`1)` a `5)`), layout alternado em 2 colunas e largura total, mapa de imagens e diretriz de futuro embed Power BI.
5. [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md): versão consolidada do artigo publicado na entrada `olist` do site.
