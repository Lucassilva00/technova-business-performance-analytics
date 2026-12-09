# TechNova Brasil — Base Sintética v0.1

## Conteúdo
- `TechNova_Dicionario_e_Modelo_v0_2.xlsx`: dicionário, premissas, modelo analítico planejado, relacionamentos propostos, medidas DAX de referência e validações.
- `CSV_PowerQuery/`: 36 arquivos CSV com cadastros, transações, planejamento e fatos enriquecidos.

## Escopo
- Transações: 01/01/2024 a 31/12/2025.
- Cadastro de clientes: 2022 a 2025.
- Devoluções: podem ser concluídas até fevereiro de 2026 para capturar retornos de vendas do fim de 2025.
- Catálogo: 73 SKUs de referência.
- Geração determinística: semente 23112026.
- Dados financeiros e transacionais são sintéticos. Marcas/modelos são referências reais; fornecedores, vínculos comerciais, preços, custos, vendas, despesas, metas e orçamentos são fictícios.
- As variantes técnicas regionais dos modelos ainda devem ser validadas antes de publicar a versão final do catálogo.

## Como importar no Excel 2021
1. Extraia a pasta `CSV_PowerQuery` para um local estável.
2. Importe cada CSV por **Dados > Obter Dados > De Arquivo > De Texto/CSV**. Como os arquivos têm estruturas diferentes, não combine todos em uma única tabela.
3. Se preferir **De Pasta**, crie consultas individuais filtrando o nome do arquivo; não use a opção de combinar esquemas diferentes.
4. Para cada arquivo, selecione codificação UTF-8 e delimitador `;`.
5. Configure a localidade **Português (Brasil)** para reconhecer decimais com vírgula e datas ISO `AAAA-MM-DD`.
6. Use o Power Query para conferir tipos e chaves. Ao montar o modelo, mantenha as consultas auxiliares como conexão e carregue as dimensões e fatos finais no Modelo de Dados, conforme a arquitetura documentada.
7. Utilize `tb_Modelo_Alvo` e `tb_Relacionamentos` no workbook como guia para criar os relacionamentos no Power Pivot.
8. Crie as medidas DAX documentadas em `tb_Medidas_DAX`. As expressões são referências de implementação, não medidas já instaladas neste arquivo de dicionário e documentação.

## Como atualizar a planilha principal do projeto
A planilha integrada `TechNova_Analise_2025.xlsx`, localizada na pasta principal do projeto, já contém as consultas do Power Query e o Modelo de Dados configurados.

1. Abra a planilha no Excel 2021.
2. No Editor do Power Query, acesse **Gerenciar Parâmetros** e selecione `pPastaDados`.
3. Informe o caminho completo da pasta `CSV_PowerQuery`, incluindo a barra invertida (`\`) no final. Exemplo: `C:\Projetos\TechNova\TechNova_Bases_Sinteticas_v0_1\CSV_PowerQuery\`.
4. Confirme o parâmetro e, no Excel, execute **Dados > Atualizar Tudo**.

O parâmetro `pPastaDados` centraliza o caminho das fontes CSV utilizadas pelas consultas, evitando a edição individual da origem em cada consulta.

## Tabelas CSV e quantidade de registros
- `tb_Segmentos.csv`: 3 linhas de dados.
- `tb_Regioes.csv`: 5 linhas de dados.
- `tb_Localidades.csv`: 34 linhas de dados.
- `tb_Setores_Atividade.csv`: 8 linhas de dados.
- `tb_Portes_Empresa.csv`: 3 linhas de dados.
- `tb_Perfis_Comerciais.csv`: 5 linhas de dados.
- `tb_Clientes.csv`: 13.067 linhas de dados.
- `tb_Marcas.csv`: 20 linhas de dados.
- `tb_Categorias.csv`: 5 linhas de dados.
- `tb_Subcategorias.csv`: 20 linhas de dados.
- `tb_Posicionamentos.csv`: 3 linhas de dados.
- `tb_Produtos.csv`: 73 linhas de dados.
- `tb_Fornecedores.csv`: 4 linhas de dados.
- `tb_Produtos_Fornecedores.csv`: 73 linhas de dados.
- `tb_Precos_Referencia.csv`: 217 linhas de dados.
- `tb_Custos_Produtos.csv`: 217 linhas de dados.
- `tb_Campanhas.csv`: 12 linhas de dados.
- `tb_Motivos_Cancelamento.csv`: 7 linhas de dados.
- `tb_Motivos_Devolucao.csv`: 8 linhas de dados.
- `tb_Pedidos.csv`: 39.928 linhas de dados.
- `tb_Itens_Pedido.csv`: 105.233 linhas de dados.
- `fato_Vendas.csv`: 101.868 linhas de dados.
- `tb_Devolucoes.csv`: 903 linhas de dados.
- `fato_Devolucoes.csv`: 903 linhas de dados.
- `tb_Departamentos.csv`: 5 linhas de dados.
- `tb_Categorias_Despesas.csv`: 15 linhas de dados.
- `tb_Despesas.csv`: 2.281 linhas de dados.
- `tb_Orcamento_Despesas.csv`: 180 linhas de dados.
- `tb_Metas_Receita.csv`: 180 linhas de dados.
- `tb_Premissas_Sazonais.csv`: 360 linhas de dados.
- `tb_Calendario.csv`: 1.520 linhas de dados.
- `tb_Dicionario.csv`: 200 linhas de dados.
- `tb_Modelo_Alvo.csv`: 18 linhas de dados.
- `tb_Relacionamentos.csv`: 28 linhas de dados.
- `tb_Medidas_DAX.csv`: 23 linhas de dados.
- `tb_Validacao.csv`: 19 linhas de dados.

## Regras importantes
- `tb_Pedidos` mantém faturados e cancelados; `fato_Vendas` contém somente itens faturados.
- `tb_Itens_Pedido` mantém itens de pedidos cancelados para preservar o histórico comercial.
- `tb_Devolucoes` registra eventos; `fato_Devolucoes` contém snapshots de preço líquido e custo original para análise gerencial.
- `tb_Metas_Receita` contém metas de 2025 por mês, segmento e região.
- `tb_Orcamento_Despesas` contém orçamento mensal de 2025 por departamento e categoria.
- `tb_Premissas_Sazonais` contém fatores normalizados: média anual de 1,00 para cada ano/segmento/categoria.
- Receita comercial é uma medida gerencial antes dos tributos sobre vendas; não é apuração fiscal ou contábil.
- `Custo_Unitario` é custo gerencial sintético. Não representa FIFO, custo médio contábil ou uma nota fiscal de compra.
