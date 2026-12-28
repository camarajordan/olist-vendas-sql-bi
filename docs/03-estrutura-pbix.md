# 03 — Estrutura dos Arquivos PBIX

Esta documentação separa claramente o relatório **oficial entregue na Etapa 6** do **arquivo complementar** presente em `downloads/2024-1/PBIX-adicionais/`.

---

## 1) Entrega Oficial: `t1_11703006_DashboardOlistcsv.pbix`

- **Caminho:** `downloads/2024-1/177950_eixo_1_projeto_desenvolvimento_de_aplicação_para_tratamento_de_dados_turma_01_20/857052_entrega_da_tarefa_da_etapa_6/t1_11703006_DashboardOlistcsv.pbix`
- **Tamanho:** 198.478 bytes
- **Dimensão das páginas:** `1280 x 720`
- **Tema base:** `CY23SU11.json`
- **Recursos estáticos embutidos:** mapa `brazil.states.topo.json`, ícone `filtro-limpo48374584177014235.png` e logo `S_mbolo_Olist6368447567858271.png`.

### Tabelas no Modelo (`DiagramLayout`)

Em vez de importar as oito tabelas brutas do Azure MySQL para o Power BI, a equipe estruturou nove tabelas resumidas via consultas SQL:

1. `QtdPedidos`
2. `QtdTipoPagamento`
3. `QtdVendedores`
4. `TempoMédioEntrega`
5. `TicketMédio`
6. `QtdStatus`
7. `Titulo_comentario_da_revisao`
8. `QtdData`
9. `MédiaFrete` (presente no modelo, sem visual exibido nas duas páginas finais)

### Página 1 — `Análise Geral`

Captura original: `assets/olist-dashboard-original.jpeg` (extraída de `word/media/image8.jpeg` no `.docx` da Etapa 6).

| Visual (tipo no layout) | Tabela / Campos | Papel na página |
| :--- | :--- | :--- |
| `slicer` | `QtdPedidos.nome_categoria` | Filtro superior por categoria de produto ("Filtrar por categoria") |
| `areaChart` | `QtdData.data_hora_de_compra_pedido` (Mês) e `CountNonNull(QtdData.QtdData)` | "MÊS COM MAIOR ÍNDICE DE COMPRA" |
| `card` | `Sum(QtdVendedores.QtdVendedor)` | "Quantidade Vendedores" (exibe `3095`) |
| `card` | `Avg(TempoMédioEntrega.TempoMedioEntregaDias)` | "Tempo de Entrega" (exibe `17 Dias`) |
| `gauge` | `Sum(TicketMédio.TicketMedio)` | "TICKET MÉDIO" |
| `lineChart` | `QtdTipoPagamento.tipo_de_pagamento` e `Sum(QtdTipoPagamento.QtdPagamento)` | "FORMA DE PAGAMENTO MAIS UTILIZADA" (Cartão de Crédito, boleto, voucher e Cartão de Débito) |
| `shapeMap` | `QtdPedidos.Estado` e `Sum(QtdPedidos.QtdPedidos)` | "ESTADO COM MAIOR ÍNDICE DE COMPRA" (usando `brazil.states.topo.json`) |
| `pageNavigator` | Navegação nativa entre páginas | Menu lateral escuro alternando entre `Análise Geral` e `Feedback/Status` |

### Página 2 — `Feedback/Status`

Captura original: `assets/olist-dashboard-feedback.jpeg` (extraída de `word/media/image9.jpeg` no `.docx` da Etapa 6).

| Visual (tipo no layout) | Tabela / Campos | Papel na página |
| :--- | :--- | :--- |
| `slicer` | `QtdPedidos.nome_categoria` | Mesmo filtro superior por categoria de produto |
| `barChart` | `QtdStatus.status_pedido` e `Sum(QtdStatus.QtdStatus)` | "STATUS DOS PEDIDOS" (Entregue, Enviado, Cancelado, Facturado, Em processamento, Aprovado e Indisponível) |
| `shapeMap` | `QtdPedidos.Estado` e `Sum(QtdPedidos.QtdPedidos)` | "ESTADO COM MAIOR ÍNDICE DE COMPRA" |
| `WordCloud1447959067750` | `Titulo_comentario_da_revisao.Titulo_Comentario_da_Revisao` e `Sum(QuantidadePedidos)` | "FEEDBACK GERAL" (nuvem de palavras com destaque para termos como `recomendo`, `Ótimo`, `produto`, `bom` e `Excelente`) |
| `pageNavigator` | Navegação nativa entre páginas | Menu lateral escuro alternando entre `Feedback/Status` e `Análise Geral` |

---

## 2) Arquivo Complementar: `Brazilian E-Commerce Public Dataset by Olist.pbix`

- **Caminho:** `downloads/2024-1/PBIX-adicionais/Brazilian E-Commerce Public Dataset by Olist.pbix`
- **Tamanho:** 38.188.127 bytes
- **Tema base:** `CY20SU07.json` + tema registrado `Olist_Theme9575250650275091.json`
- **Visuais customizados:** `Histogram1445664487616`, `PBI_CV_25997FEB_F466_44FA_B562_AC4063283C4C` e `WordCloud1447959067750`.

Trata-se de um painel complementar em inglês mantido na pasta `PBIX-adicionais`, separado da entrega oficial de duas páginas. Ele carrega diretamente os nomes de tabelas originais do Kaggle (`olist_orders_dataset`, `olist_order_items_dataset`, `olist_customers_dataset`, `olist_sellers_dataset`, `olist_order_reviews_dataset`, `olist_geolocation_dataset`, `product_category_name_translation` e uma tabela `calculations`) em seis páginas:

| Página | Dimensão | Visuais principais |
| :--- | :--- | :--- |
| `Home` | `1280 x 720` | Cartões (`order_id`, `price`, `freight_value`), dois `ribbonChart`, dois `clusteredBarChart` por categoria em inglês e quatro slicers (categoria, estado do cliente, estado do vendedor e status) |
| `1` | `1280 x 720` | Cartões de estado/cidade, funil por `Order Status`, gráfico de pizza `On time?` e mapa `esriVisual` (`Total Orders by region`) |
| `2` | `1280 x 720` | Cartões de avaliação, preço e frete, `ribbonChart` (`Total Orders by Review Score`), `clusteredBarChart` Top 10 (notas 4 e 5) e Bottom 10 (notas 1 e 2) por categoria |
| `DF1` | `320 x 240` | Tooltips em barras de participação por estado e cidade do cliente |
| `DF2` | `320 x 240` | Tooltip com `WordCloud1447959067750` de `review_comment_title` |
| `DF3` | `320 x 240` | Tooltip em tabela com cidade e estado de `olist_geolocation_dataset` |
