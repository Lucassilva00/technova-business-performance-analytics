
<div align="center">

# TECHNOVA BRASIL

### Business Performance & Financial Planning

<p>
  Projeto de Business Intelligence desenvolvido no <strong>Microsoft Excel 2021</strong>, com foco na análise integrada do desempenho comercial, rentabilidade de produtos, devoluções e controle financeiro de uma empresa fictícia do setor de tecnologia.
</p>

<p>
  <img src="https://img.shields.io/badge/Excel-217346?style=flat-square" alt="Excel" />
  <img src="https://img.shields.io/badge/Power%20Query-0078D4?style=flat-square" alt="Power Query" />
  <img src="https://img.shields.io/badge/Power%20Pivot-193B5A?style=flat-square" alt="Power Pivot" />
  <img src="https://img.shields.io/badge/DAX-20A6A0?style=flat-square" alt="DAX" />
</p>

<p>
  <strong>EMPRESA FICTÍCIA · BASE DE DADOS SINTÉTICA</strong>
</p>

</div>

A solução utiliza modelagem dimensional e indicadores desenvolvidos com Power Pivot e DAX para transformar dados operacionais em informações gerenciais.

## 1. Visão geral do projeto


A TechNova Brasil é uma empresa fictícia de comercialização de produtos de tecnologia, com atuação nos segmentos B2B e B2C.

O objetivo foi desenvolver uma solução analítica capaz de responder a questões relevantes para a gestão do negócio:

- A empresa está atingindo suas metas comerciais?
- Quais segmentos e regiões concentram a geração de receita?
- Quais categorias apresentam maior rentabilidade?
- Qual é o impacto financeiro das devoluções?
- As despesas estão dentro do orçamento planejado?

O projeto contempla transações comerciais referentes a 2024 e 2025, além do planejamento de receitas e do orçamento de despesas para 2025.

**Importante:** os dados financeiros, comerciais e operacionais são sintéticos e não representam resultados de uma empresa real.

## 2. Dashboards desenvolvidos

A solução possui cinco painéis integrados. Cada dashboard explora uma perspectiva específica do negócio e combina indicadores, gráficos e comparações para apoiar a análise gerencial.

### Visão Executiva

![Dashboard Executivo](docs/images/dashboard-executivo.png)

Consolida o desempenho comercial, a rentabilidade ajustada pelas devoluções, o atingimento de metas, o desvio orçamentário e a taxa de cancelamento em uma visão geral da empresa.

### Visões complementares

| **Visão Comercial** | **Visão Portfólio** |
|---|---|
| ![Dashboard Comercial](docs/images/dashboard-comercial.png) | ![Dashboard Portfólio](docs/images/dashboard-portfolio.png) |
| Analisa receita, metas, pedidos faturados, ticket médio, clientes compradores e recorrência, com comparativos por segmento, região e mês. | Explora receita, CMV, lucro bruto e margem por categoria, além do volume comercializado e do ranking dos dez produtos com maior receita. |

| **Visão Devoluções** | **Visão Financeira** |
|---|---|
| ![Dashboard Devoluções](docs/images/dashboard-devolucoes.png) | ![Dashboard Financeiro](docs/images/dashboard-financeiro.png) |
| Apresenta os impactos financeiros e operacionais das devoluções, incluindo receita devolvida, unidades, recuperação do CMV, motivos e condições dos produtos retornados. | Compara despesas realizadas e orçadas, acompanha a execução orçamentária e evidencia desvios por departamento e categoria. |


## 3. Principais indicadores

Uma visão resumida dos principais resultados simulados para 2025:

| Indicador | Resultado |
|---|---:|
| Receita Líquida | R$ 199,88 milhões |
| Cumprimento da Meta | 119,24% |
| Lucro Bruto | R$ 34,27 milhões |
| Margem Bruta | 17,14% |
| Lucro Bruto Ajustado | R$ 33,98 milhões |
| Margem Bruta Ajustada | 17,09% |
| Taxa de Recuperação do CMV | 87,01% |
| Desvio Orçamentário | +3,16% |

A margem bruta representa o resultado antes dos ajustes relacionados às devoluções. A margem bruta ajustada considera os impactos financeiros dessas devoluções.

Esses indicadores oferecem uma visão inicial do desempenho comercial, da rentabilidade, do impacto das devoluções e da eficiência financeira.


## 4. Principais descobertas da análise

A análise dos resultados permitiu identificar cinco aspectos relevantes do desempenho da TechNova Brasil.

### 1. A empresa atingiu suas metas comerciais?

Sim. A receita líquida alcançou **R$ 199,88 milhões**, representando **119,24% da meta anual**. Todas as regiões superaram suas metas, com destaque para o Centro-Oeste, que atingiu 127,03%.

### 2. Onde está concentrada a geração de receita?

O segmento de Revendedores representa aproximadamente **69,17% da receita líquida**, enquanto a região Sudeste concentra **50,60% da receita**. Os resultados evidenciam uma concentração relevante tanto por segmento quanto por região.

### 3. Quais categorias se destacam em receita e rentabilidade?

Informática representa aproximadamente **74,03% da receita líquida** e lidera a geração de receita. Entretanto, Acessórios e Periféricos apresentam margens brutas superiores, de **30,92% e 28,54%**, respectivamente, frente à margem consolidada de 17,14%.

### 4. Qual é o impacto financeiro das devoluções?

As devoluções representaram **R$ 1,04 milhão em receita devolvida**. A taxa estimada de recuperação do CMV foi de **87,01%**, enquanto a redução do lucro bruto foi de aproximadamente **R$ 281,49 mil**.

A recuperação considera a premissa de aproveitamento integral do custo dos produtos classificados como aptos para revenda.

### 5. As despesas ficaram dentro do orçamento?

Não. As despesas realizadas totalizaram **R$ 9,02 milhões**, superando o orçamento de R$ 8,74 milhões em **R$ 276,36 mil**, equivalente a um desvio orçamentário desfavorável de **3,16%**.

Apesar de as despesas representarem 4,51% da receita líquida, o resultado indica a necessidade de atenção ao controle orçamentário.


## 5. Tecnologias e ferramentas

- **Plataforma:** Microsoft Excel 2021.
- **Preparação de dados:** Power Query — extração, transformação e preparação dos dados.
- **Modelagem:** Power Pivot — relacionamentos e gerenciamento do Modelo de Dados.
- **Indicadores:** DAX — desenvolvimento de medidas e cálculos analíticos.
- **Análise:** Tabelas Dinâmicas — agregação e exploração dos indicadores.
- **Visualização:** gráficos e recursos visuais nativos do Excel — construção dos dashboards.


## 6. Arquitetura de dados

O projeto utiliza modelagem dimensional no Modelo de Dados do Excel, organizada em dimensões e tabelas fato relacionadas para apoiar as análises e os indicadores dos dashboards.

### Principais dimensões

- `dim_Data`
- `dim_Cliente`
- `dim_Produto`
- `dim_Segmento`
- `dim_Regiao`
- `dim_Localidade_Entrega`
- `dim_Motivo_Cancelamento`
- `dim_Motivo_Devolucao`
- `dim_Departamento`
- `dim_Categoria_Despesa`

### Principais tabelas fato

- `fato_Pedidos`
- `fato_Vendas`
- `fato_Devolucoes`
- `fato_Despesas`
- `fato_Orcamento_Despesas`
- `fato_Metas_Receita`

As consultas auxiliares de preparação (`stg_`) são mantidas apenas como conexão, enquanto as consultas de auditoria (`aud_`) apoiam as verificações de integridade dos dados.

Uma distinção importante do modelo: a tabela `fato_Vendas` contém exclusivamente itens faturados, enquanto `fato_Pedidos` mantém o histórico de pedidos faturados e cancelados.

## 7. Regras de negócio e premissas

As definições abaixo delimitam os critérios gerenciais utilizados no modelo e devem ser consideradas na interpretação dos indicadores.

**Receita comercial:** medida gerencial calculada antes dos tributos sobre vendas. Não corresponde a uma apuração fiscal ou contábil.

**CMV (Custo das Mercadorias Vendidas):** os custos unitários são sintéticos e gerenciais. Não representam métodos contábeis de avaliação de estoque, como FIFO ou custo médio.

**Devoluções:** `fato_Devolucoes` contém snapshots de preços líquidos e custos originais, utilizados para análise gerencial.

**Recuperação do CMV:** considera a recuperação integral do custo dos itens devolvidos classificados como aptos para revenda. Trata-se de uma premissa da simulação, não de uma comprovação de recuperação física ou contábil do estoque.

**Metas de receita:** planejamento mensal de 2025 por segmento e região.

**Orçamento de despesas:** planejamento mensal de 2025 por departamento e categoria.

## 8. Estrutura do projeto

```text
TechNova/
│
├── TechNova_Bases_Sinteticas_v0_1/
│   ├── CSV_PowerQuery/
│   ├── README.md
│   └── TechNova_Dicionario_e_Modelo_v0_2.xlsx
│
├── docs/
│   └── images/
│       ├── dashboard-comercial.png
│       ├── dashboard-devolucoes.png
│       ├── dashboard-executivo.png
│       ├── dashboard-financeiro.png
│       └── dashboard-portfolio.png
│
├── .gitattributes
├── .gitignore
├── README.md
└── TechNova_Analise_2025.xlsx
```
## 9. Como abrir e atualizar o projeto

1. Baixe ou clone o repositório completo.
2. Extraia os arquivos preservando a estrutura de pastas.
3. Abra `TechNova_Analise_2025.xlsx` no Microsoft Excel 2021 (versão desktop).
4. Acesse o Editor do Power Query e abra **Gerenciar Parâmetros**.
5. Edite o parâmetro `pPastaDados`, informando o caminho completo da pasta `CSV_PowerQuery`, incluindo a barra invertida final (`\`).
6. Confirme a configuração e utilize **Dados → Atualizar Tudo**.
7. Aguarde a atualização das consultas e do Modelo de Dados.

O parâmetro centraliza a localização dos arquivos CSV, evitando a necessidade de editar individualmente o caminho de origem em cada consulta.

## 10. Qualidade e validação

Durante o desenvolvimento foram realizadas verificações de:

- Integridade das dimensões e tabelas fato.
- Relacionamentos do Modelo de Dados.
- Consistência matemática das medidas DAX.
- Comparação de indicadores entre dashboards.
- Conferência de resultados por segmento, região, categoria e período.
- Auditoria de devoluções sem correspondência na tabela de vendas.
- Atualização das consultas do Power Query e do Modelo de Dados.

Os principais indicadores foram conferidos por meio de Tabelas Dinâmicas, enquanto os testes de atualização foram realizados no ambiente de desenvolvimento.

## 11. Limitações e transparência

Os dados financeiros, comerciais e operacionais são sintéticos. Embora o catálogo utilize referências de marcas e modelos reais, fornecedores, vínculos comerciais, preços, custos, vendas, despesas, metas e orçamentos são fictícios.

As variantes e especificações técnicas regionais dos modelos utilizados ainda não foram verificadas individualmente. Portanto, o catálogo possui finalidade ilustrativa e não deve ser considerado uma referência técnica de produtos.

O projeto tem finalidade educacional e de demonstração de competências em análise de dados, modelagem dimensional, preparação de dados e Business Intelligence.

## Sobre o autor

Olá! Me chamo **Lucas Ferreira da Silva**. 🧑‍💻

Sou estudante de Tecnologia para Negócios na FATEC Mauá e venho direcionando minha formação para **Dados, BI & Analytics**. Tenho interesse em transformar dados em informações que apoiem a tomada de decisão, por meio de análise, modelagem e visualização.

<p align="left">
  <a href="https://www.linkedin.com/in/luuucasferreira/">
    <img src="https://img.shields.io/badge/LinkedIn-Conecte--se-0A66C2?style=for-the-badge&amp;logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYgMi4wNiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NW0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHoiLz48L3N2Zz4=" alt="LinkedIn — Conecte-se" />
  </a>
  <a href="https://github.com/Lucassilva00">
    <img src="https://img.shields.io/badge/GitHub-Ver%20projetos-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub — Ver projetos" />
  </a>
  <a href="mailto:luuucas.ferreirasilva@gmail.com">
    <img src="https://img.shields.io/badge/E--mail-Contato-0F766E?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="E-mail — Contato" />
  </a>
</p>

