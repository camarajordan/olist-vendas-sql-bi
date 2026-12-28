# Plano de Narrativa e Embed — `olist`

Este documento registra a estrutura editorial adotada para reformular o estudo de caso `olist` em `scripts/app.js`, seguindo `.agents/skills/narrativa-case-dados/SKILL.md` e `docs/DESIGN_SYSTEM.md`.

---

## Diretrizes Aplicadas

1. **Fidelidade ao original:** descreve exatamente o que a equipe construiu e entregou em 2024/1, sem seções de auditoria, sem recálculos e sem o gráfico sintético `olist-status-pedidos.svg` (removido).
2. **Fluxo natural de artigo:** cinco seções numeradas (`1)` a `5)`) com títulos específicos do projeto, sem rótulos fixos como `The Brief` ou `The Result`.
3. **Zero ponto mediano (interpunct):** metadados e títulos usam vírgulas, barras e parênteses.
4. **Código real em `<pre><code>`:** substitui prints de editor por trechos reais de `query_captura_dados.sql` e `Query Alter Table.sql` do repositório `camarajordan/tratamento-de-dados-olist`.
5. **Layout editorial alternado:** largura total para os dois painéis completos do Power BI e 2 colunas para os blocos de ingestão e padronização SQL (texto + diagrama original à esquerda, código SQL real à direita), empilhando no mobile (`375px`).

---

## Mapa das 5 Seções

| Seção | Título | Layout | Mídia / Código |
| :--- | :--- | :--- | :--- |
| `sec-abertura` | `1) Por que analisar vendas de um marketplace brasileiro?` | Largura total | `assets/olist-dashboard-original.jpeg` (página `Análise Geral`) |
| `sec-ingestao` | `2) Da nuvem no Azure MySQL à carga manual dos oito CSVs` | 2 colunas | Esquerda: `assets/olist-arquitetura.png` / Direita: `<pre><code>` de `query_captura_dados.sql` |
| `sec-padronizacao` | `3) Padronização das oito tabelas e tradução de colunas em SQL` | 2 colunas | Esquerda: `assets/olist-esquema-dados.png` / Direita: `<pre><code>` de `Query Alter Table.sql` |
| `sec-painel` | `4) Duas páginas no Power BI alimentadas por consultas SQL` | Largura total | Bullets das duas páginas + `assets/olist-dashboard-feedback.jpeg` (página `Feedback/Status`) |
| `sec-proximos-passos` | `5) Próximos passos` | Largura total | Bullets + espaço reservado para embed Power BI + downloads |

---

## Estratégia de Embed Power BI

- **Status atual:** espaço reservado (`embedPowerBI.url = null`), no mesmo padrão visual de `combustiveis-anp`.
- **Caminho futuro:** publicar uma versão interativa via *Publish to web* usando a conta **Microsoft 365 E5 Developer**, mantendo carregamento sob demanda (`loading="lazy"` dentro de `<details>` recolhido por padrão).
- **Segurança e privacidade:** o conjunto público de e-commerce da Olist no Kaggle é licenciado sob CC BY-NC-SA 4.0 e não contém dados pessoais reais de pacientes ou credenciais. Mesmo assim, nenhuma string de conexão ou credencial do servidor Azure MySQL aparece no site ou no artigo.
