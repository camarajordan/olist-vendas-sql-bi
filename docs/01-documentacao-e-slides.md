# 01 — Documentação Final e Apresentação (Etapas 1, 5 e 6)

> **Fontes originais (somente leitura):**
> - `t1_11703003_Etapa 5 e 6.docx` (relatório final do Grupo 1)
> - `t1_11703004_Apresentação1.pptx` (5 slides em formato de imagem)
> - `t1_10901985_Análise de Dados Mercadológicos como Ferramenta Organizacional.docx` (versão inicial da Etapa 1)

---

## Relatório Final (`t1_11703003_Etapa 5 e 6.docx`)

**Título:** Análise de Dados de Vendas da Olist como Ferramenta Organizacional
**Autores (Grupo 1, Tecnologia em Banco de Dados, PUC Minas):** Aricia Santos Oliveira, Danielli Modesto de Oliveira, Jordan Machado Câmara, Jorge Faria Lopes, Marfisa Gonçalves Coelho e Alisson Rabelo Arantes.

### Resumo e Introdução

O grupo escolheu os dados públicos de vendas nacionais disponibilizados pela Olist para apoiar diagnóstico e prognóstico comercial. A Olist atua como ponte entre pequenos lojistas e grandes marketplaces (como Amazon, Americanas e Magazine Luiza), criando lojas padronizadas com gestão de pedidos e pagamentos. O texto contextualiza que a empresa foi criada em 2007, atua no varejo e contava com cerca de 700 colaboradores e milhares de lojistas.

A motivação citada no documento parte do ritmo de crescimento do comércio eletrônico no Brasil entre 2015 e 2020 (taxa anualizada de 23,69%, segundo Rodrigues, 2021) e da necessidade de transformar grandes volumes de pedidos, preços, pagamentos e avaliações em informação compreensível. O recorte temporal trabalhado cobre vendas no Brasil de **2016 a 2018**.

### 2. Descrição das Bases de Dados Utilizadas

Os dados foram obtidos no Kaggle sob licença **CC BY-NC-SA 4.0**, em formato CSV. O documento apresenta duas referências visuais nessa seção:

- **Figura 1** (`word/media/image1.png`, extraída como `assets/olist-esquema-dados.png`): esquema relacional das 8 bases e suas chaves de junção (`order_id`, `customer_id`, `product_id`, `seller_id` e `zip_code_prefix`).
- **Tabela 1** (`word/media/image2.png`): amostra inicial de `olist_products_dataset.csv` com colunas de categoria, comprimento de nome/descrição, quantidade de fotos, peso em gramas e dimensões em centímetros.

### 3. Arquitetura e 4. Metodologia

A arquitetura definida pela equipe (Figura 3 do relatório, `word/media/image3.png`, já publicada em `assets/olist-arquitetura.png`) segue o fluxo:

1. **Origem dos dados:** banco de dados público no Kaggle.
2. **Ingestão de dados:** SQL.
3. **Armazenamento:** servidor Azure MySQL.
4. **Processamento:** SQL (limpeza e transformação).
5. **Visualização:** Power BI.
6. **Análise:** SQL.

### 5. Captura dos Dados

Dos nove arquivos disponíveis no download do Kaggle, oito foram carregados; o arquivo de tradução de categorias do português para o inglês foi desconsiderado na ingestão.

A equipe escolheu **MySQL** com **MySQL Workbench** por ser o SGBD usado nos tutoriais da disciplina. Como um servidor local não permitiria acesso simultâneo de todos os integrantes do grupo, optou-se por um servidor **Azure Database for MySQL 8.0** (configuração exibida na captura `word/media/image4.png`):

- **Configuração:** Intermitente, `B1ms`, 1 vCore, 2 GiB de RAM e 20 GiB de armazenamento.
- **Versão MySQL:** 8.0.
- **Zona de disponibilidade:** 3.
- **Criado em:** `2024-05-08 00:36:49 UTC`.

A primeira tentativa de carga usou o *Table Data Import Wizard* do MySQL Workbench, que se mostrou lento e gerou inúmeros erros de importação. A equipe pesquisou alternativas e passou a executar a captura manualmente via SQL:

- `CREATE TABLE` com tipos ajustados ao tamanho real dos campos (por exemplo, `CHAR(32)` para identificadores de 32 caracteres em vez de `VARCHAR(255)`).
- `LOAD DATA LOCAL INFILE` para inserir rapidamente cada CSV em sua tabela correspondente.
- **Chaves estrangeiras:** durante a criação inicial surgiram erros ao tentar referenciar tabelas ainda não criadas. A equipe optou por manter as chaves primárias na carga e deixar a atribuição de chaves estrangeiras para uma etapa posterior.

Os nomes originais das tabelas e colunas foram mantidos na ingestão para serem renomeados na etapa seguinte.

### 6. Limpeza e Transformação

Por avaliar que o conjunto da Olist já estava organizado e normalizado, a equipe concentrou a etapa de limpeza e transformação na tradução e padronização dos nomes de tabelas e colunas para português por meio de comandos `RENAME TABLE` e `ALTER TABLE ... RENAME COLUMN` (registrados no repositório do GitHub).

### 7. Visualização dos Dados

A etapa no **Power BI** foi o primeiro contato dos integrantes com a ferramenta. Após resolver a autenticação e instalar o **MySQL Connector** para acessar o servidor em nuvem, o grupo optou por gerar tabelas resumidas via consultas SQL antes de levá-las ao relatório, em vez de importar o banco bruto completo.

O painel entregue apresenta duas páginas:

- **Análise Geral** (`word/media/image8.jpeg`, publicada em `assets/olist-dashboard-original.jpeg`): destaca estados com maior volume de compras (São Paulo, Minas Gerais e Paraná), formas de pagamento (cartão de crédito, boleto, voucher e cartão de débito), ticket médio com filtro por categoria de produto, quantidade de vendedores ativos, tempo médio de entrega e meses com maior índice de compra.
- **Feedback/Status** (`word/media/image9.jpeg`, extraída como `assets/olist-dashboard-feedback.jpeg`): apresenta a distribuição dos status de pedidos, o mapa estadual e uma nuvem de palavras com os títulos das avaliações dos clientes.

### 8. Apresentação e Conclusão

Na conclusão, a equipe avalia que os objetivos foram alcançados, destacando a construção do dashboard interativo em uma ferramenta até então desconhecida pelo grupo. Também registra desafios de comunicação e organização interna, além da limitação de escopo do trabalho: por retratar um panorama macro do e-commerce brasileiro, o estudo não aprofunda segmentos específicos.

Como sugestões para trabalhos futuros, o relatório cita recortes micro em nichos como cosméticos, vestuário e eletrônicos.

### Referências Bibliográficas (originais do documento)

- OLIST. (2023) "Brazilian Comércio eletrônico Public Dataset". Kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce. Acesso em 18 de março de 2024.
- RODRIGUES, Thoran. (2021) "Perfil do Comércio eletrônico Brasileiro". Flourish: https://public.flourish.studio/story/947803/. Acesso em 18 de março de 2024.
- RIVERO, Ilo. (2023) "Oficina de Extensão: Computação em Nuvem e Banco de Dados." Material interno da PUC Minas. Acesso em 15 de maio de 2024.

---

## Apresentação Final (`t1_11703004_Apresentação1.pptx`)

A apresentação tem 5 slides, cada um composto por uma única imagem em tela cheia:

| Slide | Imagem interna | Conteúdo visual |
| :--- | :--- | :--- |
| 1 | `ppt/media/image1.png` (4.624.297 bytes) | Capa com título "Análise de Dados de Vendas da Olist como Ferramenta Organizacional", nomes dos seis integrantes e brasão da PUC Minas. |
| 2 | `ppt/media/image2.png` (304.968 bytes) | Sumário dividido em 1 Introdução, 2 Execução e 3 Produto. |
| 3 | `ppt/media/image3.png` (207.575 bytes) | Introdução: tema (análise de dados de vendas), determinação, motivo (crescimento do e-commerce) e objetivo (analisar, explorar e fomentar diagnóstico e prognóstico). |
| 4 | `ppt/media/image4.png` (204.547 bytes) | Execução: linha do tempo com as etapas Base de Dados Utilizada, Arquitetura, Metodologia, Captura dos Dados, Limpeza e Transformação e Visualização (ícones de Olist, Kaggle, MySQL e Power BI). |
| 5 | `ppt/media/image5.png` (321.797 bytes) | Referências bibliográficas (as mesmas três fontes do relatório final). |

---

## Nota sobre a Etapa 1

Os quatro arquivos da pasta `857055_entrega_da_tarefa_da_etapa_1` registram a primeira versão do documento, ainda com o título *"Análise de Dados Mercadológicos como Ferramenta Organizacional"*. Contêm a introdução inicial, a contextualização do crescimento do e-commerce brasileiro, a descrição das bases do Kaggle sob licença CC BY-NC-SA 4.0 e as primeiras figuras do esquema e da tabela de produtos. Os dados foram posteriormente consolidados e expandidos em `t1_11703003_Etapa 5 e 6.docx`.
