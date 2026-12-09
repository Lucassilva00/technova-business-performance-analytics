# TechNova Brasil
## Business Performance & Financial Planning

Projeto de Business Intelligence desenvolvido em Microsoft Excel 2021, com foco na análise integrada do desempenho comercial, rentabilidade de produtos, devoluções e controle financeiro de uma empresa fictícia do setor de tecnologia.

A solução utiliza uma base de dados sintética, modelagem dimensional e indicadores desenvolvidos com Power Pivot e DAX para transformar dados operacionais em informações gerenciais.

---

## 1. Visão geral do projeto

A TechNova Brasil é uma empresa fictícia de comercialização de produtos de tecnologia, com atuação nos segmentos B2B e B2C.

O objetivo foi desenvolver uma solução analítica capaz de responder a questões relevantes para a gestão do negócio:

- A empresa está atingindo suas metas comerciais?
- Quais segmentos e regiões concentram a geração de receita?
- Quais categorias apresentam maior rentabilidade?
- Qual é o impacto financeiro das devoluções?
- As despesas estão dentro do orçamento planejado?

O projeto contempla transações comerciais de 2024 e 2025 e planejamento de receita e orçamento de despesas para 2025.

**Importante:** os dados financeiros, comerciais e operacionais são sintéticos e não representam resultados de uma empresa real.

---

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

---

## 3. Principais indicadores

Uma visão resumida dos principais resultados simulados para 2025:

| Indicador | Resultado |
|---|---:|
| Receita Líquida | R$ 199,88 milhões |
| Cumprimento da Meta | 119,24% |
| Margem Bruta | 17,14% |
| Taxa de Recuperação do CMV | 87,01% |
| Desvio Orçamentário | +3,16% |

Esses indicadores oferecem uma visão inicial do desempenho comercial, da rentabilidade, das devoluções e da eficiência financeira.

---

## 4. Principais descobertas da análise

A análise dos resultados permitiu identificar cinco aspectos relevantes do desempenho da TechNova Brasil.

### 1. A empresa atingiu suas metas comerciais?

Sim. A receita líquida alcançou R$ 199,88 milhões, representando 119,24% da meta anual. Todas as regiões superaram suas metas, com destaque para o Centro-Oeste, que atingiu 127,03%.

### 2. Onde está concentrada a geração de receita?

O segmento de Revendedores representa aproximadamente 69,17% da receita líquida, enquanto a região Sudeste concentra 50,60% do faturamento. Os resultados evidenciam uma concentração relevante tanto por segmento quanto por região.

### 3. Quais categorias se destacam em receita e rentabilidade?

Informática representa aproximadamente 74,03% da receita líquida e lidera a geração de receita. Entretanto, Acessórios e Periféricos apresentam margens brutas superiores, de 30,92% e 28,54%, respectivamente, frente à margem consolidada de 17,14%.

### 4. Qual é o impacto financeiro das devoluções?

As devoluções representaram R$ 1,04 milhão em receita. A taxa estimada de recuperação do CMV foi de 87,01%, enquanto a redução do lucro bruto foi de aproximadamente R$ 281,49 mil.

A recuperação considera a premissa de aproveitamento integral do custo dos produtos classificados como aptos para revenda.

### 5. As despesas ficaram dentro do orçamento?

Não. As despesas realizadas totalizaram R$ 9,02 milhões, superando o orçamento de R$ 8,74 milhões em R$ 276,36 mil, equivalente a um desvio desfavorável de 3,16%.

Apesar de as despesas representarem 4,51% da receita líquida, o resultado indica a necessidade de atenção ao controle orçamentário.

---

## 5. Tecnologias e ferramentas

- Microsoft Excel 2021
- Power Query — extração, transformação e preparação dos dados
- Power Pivot — modelagem e relacionamentos no Modelo de Dados
- DAX — desenvolvimento de medidas e indicadores analíticos
- Tabelas Dinâmicas — agregação e análise dos indicadores
- Gráficos e recursos visuais nativos do Excel — construção dos dashboards

---

## 6. Arquitetura de dados

O projeto utiliza modelagem dimensional, organizada em dimensões e tabelas fato, com relacionamentos implementados no Modelo de Dados do Excel.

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

Consultas auxiliares de preparação (`stg_`) são mantidas como conexão, enquanto consultas de auditoria (`aud_`) apoiam verificações de integridade.

A tabela `fato_Vendas` contém exclusivamente itens faturados, enquanto `fato_Pedidos` mantém o histórico de pedidos faturados e cancelados.

---

## 7. Regras de negócio e premissas

Algumas definições são fundamentais para interpretar corretamente os indicadores.

**Receita comercial:** representa uma medida gerencial antes dos tributos sobre vendas. Não corresponde a uma apuração fiscal ou contábil.

**CMV:** os custos unitários são sintéticos e gerenciais. Não representam métodos contábeis de avaliação de estoque, como FIFO ou custo médio.

**Devoluções:** `fato_Devolucoes` contém snapshots de preços líquidos e custos originais para análise gerencial.

**Recuperação do CMV:** considera recuperação integral do custo dos itens devolvidos classificados como aptos para revenda. Essa é uma premissa da simulação, não uma comprovação de recuperação física ou contábil do estoque.

**Metas de receita:** planejamento mensal de 2025 por segmento e região.

**Orçamento de despesas:** planejamento mensal de 2025 por departamento e categoria.

---

## 8. Estrutura do projeto

```text
TechNova/
│
├── TechNova_Analise_2025.xlsx
│
├── TechNova_Bases_Sinteticas_v0_1/
│   ├── CSV_PowerQuery/
│   ├── README.md
│   └── TechNova_Dicionario_e_Modelo_v0_2.xlsx
│
├── docs/
│   └── images/
│       ├── dashboard-executivo.png
│       ├── dashboard-comercial.png
│       ├── dashboard-portfolio.png
│       ├── dashboard-devolucoes.png
│       └── dashboard-financeiro.png
│
└── README.md
```

---

## 9. Como abrir e atualizar o projeto

1. Baixe ou clone o repositório completo.
2. Extraia os arquivos preservando a estrutura de pastas.
3. Abra `TechNova_Analise_2025.xlsx` no Excel 2021.
4. Acesse o Editor do Power Query e abra **Gerenciar Parâmetros**.
5. Edite o parâmetro `pPastaDados`, informando o caminho completo da pasta `CSV_PowerQuery`, incluindo a barra invertida final (`\`).
6. Confirme a configuração e utilize **Dados → Atualizar Tudo**.
7. Aguarde a atualização das consultas e do Modelo de Dados.

O parâmetro centraliza a localização dos arquivos CSV, evitando a necessidade de editar individualmente o caminho de origem em cada consulta.

---

## 10. Qualidade e validação

Durante o desenvolvimento foram realizadas verificações de:

- Integridade das dimensões e tabelas fato.
- Relacionamentos do Modelo de Dados.
- Consistência matemática das medidas DAX.
- Comparação de indicadores entre dashboards.
- Conferência de resultados por segmento, região, categoria e período.
- Auditoria de devoluções sem correspondência na tabela de vendas.
- Atualização das consultas do Power Query e do Modelo de Dados.

Os principais indicadores foram conferidos por Tabelas Dinâmicas e os testes de atualização foram executados no ambiente de desenvolvimento.

---

## 11. Limitações e transparência

Os dados financeiros e transacionais são sintéticos. Marcas e modelos de produtos utilizam referências reais, mas fornecedores, vínculos comerciais, preços, custos, vendas, despesas, metas e orçamentos são fictícios.

As variantes técnicas regionais dos modelos do catálogo ainda precisam ser verificadas antes de uma publicação definitiva como catálogo de referência.

O projeto tem finalidade educacional e de demonstração de competências em análise de dados, modelagem dimensional, preparação de dados e Business Intelligence.

---

## Sobre o autor

Olá! Me chamo **Lucas Ferreira da Silva**. 🧑‍💻

Sou estudante de Tecnologia para Negócios na FATEC Mauá e venho direcionando minha formação para **Dados, BI & Analytics**. Tenho interesse em transformar dados em informações que apoiem a tomada de decisão, por meio de análise, modelagem e visualização.

<p>
  <a href="https://www.linkedin.com/in/luuucasferreira/">
    <img src="https://img.shields.io/badge/LinkedIn-Conecte--se-0A66C2?style=for-the-badge" alt="LinkedIn — Conecte-se" />
  </a>
  <a href="https://github.com/Lucassilva00">
    <img src="https://img.shields.io/badge/GitHub-Ver%20projetos-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub — Ver projetos" />
  </a>
  <a href="mailto:luuucas.ferreirasilva@gmail.com">
    <img src="https://img.shields.io/badge/E--mail-Contato-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail — Contato" />
  </a>
</p>
