# Performance Comercial, Rentabilidade e Devoluções | ContosoRetailDW

Este projeto utiliza o banco de dados **ContosoRetailDW** (empresa fictícia global do setor varejista) para analisar a evolução comercial, a rentabilidade operacional e o comportamento das devoluções entre **2007 e 2009**. O objetivo principal é ir além da visão superficial de faturamento: entender onde a receita está concentrada, como cada canal e categoria se comporta ao longo do tempo e quais produtos geram impacto negativo na margem devido a devoluções.

Para reproduzir as consultas da etapa de banco de dados, basta fazer o download do arquivo `ContosoRetailDW.bak`, restaurá-lo no SQL Server e executar os scripts disponíveis neste repositório.

## Links do Projeto
- [Acessar o Dashboard Online (Power BI Service)](https://app.powerbi.com/view?r=eyJrIjoiYjNmZGMyM2UtYmRiZS00N2MwLWEyMmYtMzMwZTIyMDgyNmQ1IiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)
- [Baixar o arquivo .pbix](SalesContosoRetail.pbix)
- [Ver os scripts SQL](SQL/ContosoRetail_Validacao.sql)

---

## 1. Exploração e Validação no SQL Server

Antes de iniciar qualquer etapa visual no Power BI, o banco de dados foi mapeado para compreender a granularidade das tabelas, chaves primárias/estrangeiras e regras de negócio. Identificamos a tabela transacional de vendas (`FactSales`), que concentra mais de **3,4 milhões de registros**, e suas principais dimensões (`DimProduct`, `DimDate` e `DimChannel`).

Desenvolvemos consultas em SQL utilizando funções de agregação (`SUM`, `COUNT`), junções (`INNER JOIN`) e agrupamentos (`GROUP BY`) para auditar os totais diretamente na origem e criar um gabarito de validação para o relatório:

- Receita Bruta, Custo Total, Lucro Bruto e Margem Operacional
- Volume de vendas e devoluções consolidados por ano, trimestre e mês
- Participação e faturamento segmentados por canal de venda (Store, Online, Reseller e Catalog)
- Ranking de produtos com maior faturamento e maior volume devolvido
- Indicadores de eficiência, como Ticket Médio e percentual de perda por devolução

<p align="center">
  <img src="Imagens/10-SQLValidacao01.png" width="48%" alt="Validação de Dados no SQL Server - Parte 1" />
  <img src="Imagens/10-SQLValidacao02.png" width="48%" alt="Validação de Dados no SQL Server - Parte 2" />
</p>

---

## 2. Análise de Performance Comercial e Rentabilidade

Ao cruzar os indicadores financeiros e aplicar comparativos temporais (`YoY` - *Year over Year* e `MoM` - *Month over Month*), os dados revelaram o comportamento da operação ao longo dos três anos:

- **Resultado Consolidado:** A empresa acumulou **12,41 Bi** em Receita Bruta e **7,05 Bi** em Lucro Bruto, mantendo uma margem média de **56,8%** no período.
- **Dependência de Canais Físicos:** O canal **Store** responde por mais da metade do faturamento total (**6,9 Bi**), seguido pelo canal **Online** (**2,7 Bi**), **Reseller** (**1,7 Bi**) e **Catalog** (**1,1 Bi**).
- **Sazonalidade:** As vendas apresentam aceleração consistente a partir de abril e atingem o pico no último trimestre (**Q4**, com **3,4 Bi**), superando o resultado do ano anterior em todos os trimestres analisados.
- **Concentração por Categoria:** **Home Appliances** (**3,92 Bi**), **Computers** (**3,21 Bi**) e **Cameras and camcorders** (**2,56 Bi**) lideram o faturamento da companhia.

---

## 3. Diagnóstico de Devoluções e Qualidade

Olhar apenas para a receita bruta pode mascarar problemas operacionais. Por isso, cruzamos os registros de retorno (`ReturnAmount` e `ReturnQuantity`) para medir o impacto real das devoluções sobre o resultado:

- **Volume e Perda Financeira:** As devoluções somaram **156,84 Mi** (cerca de **494 mil unidades devolvidas**), o que representa **1,3%** de perda sobre a receita bruta total.
- **Comportamento por Canal e Período:** Acompanhando o volume de vendas, o canal **Store** concentra a maior parcela de devoluções (**91 Mi**), com pico sazonal registrado em outubro (**14,8 Mi**).
- **Ofensores de Margem:** A categoria **Home Appliances** registrou a maior taxa proporcional de devolução (**1,5%**). Já a linha de projetores (*Proseware Projector 1080p DLP86*) aparece simultaneamente entre os campeões de faturamento e no topo do ranking de devoluções - um indicativo claro de falha de qualidade ou desalinhamento de expectativa com o cliente.

---

## 4. Integração entre SQL e Power BI

O SQL é fundamental na etapa de engenharia e auditoria nos permitindo consultar milhões de linhas diretamente no servidor e garantir que nenhuma regra de negócio ou relacionamento distorça os números antes da modelagem. No entanto, para o usuário de negócio que precisa cruzar diferentes dimensões no dia a dia, reescrever consultas a cada nova pergunta torna a análise lenta.

A integração com o Power BI resolve essa limitação ao transformar os dados validados em um ambiente visual interativo, permitindo filtrar períodos, canais e produtos em segundos.

---

## 5. Arquitetura e Recursos do Dashboard no Power BI

No Power BI, os dados foram tratados via **Power Query (M)** - removendo colunas desnecessárias de alta cardinalidade (como `SalesKey`) para otimizar a compressão do motor VertiPaq - e modelados em **Star Schema**. A tabela fato (`fat_Vendas`) ficou conectada às dimensões `dim_Produto`, `dim_Calendario` e `dim_Canal` por relacionamentos de um-para-muitos (`1:*`), garantindo filtros rápidos e sem ambiguidade.

As medidas em **DAX** foram organizadas em tabelas dedicadas (`#Medidas` e `#Medidas_Inteligencia Temporal`), utilizando funções como `CALCULATE`, `SAMEPERIODLASTYEAR` e `DATEADD` para construir os comparativos temporais.

![Modelagem Star Schema e Grupos de Medidas](Imagens/12-StarSchema_Medidas.png)

O relatório foi dividido em duas páginas principais e recursos complementares de navegação:

### Performance Comercial & Rentabilidade
Apresenta os indicadores gerais de faturamento, custos, lucro e comparativos `YoY` mensais e trimestrais, além da quebra por canal, Treemap de categorias e ranking **Top 10 Produtos Vendidos**.

![Painel Principal - Performance Comercial & Rentabilidade](Imagens/01-PainelVendas.png)

### Qualidade & Análise de Devoluções
Dedicada ao monitoramento de perdas financeiras, taxas de retorno (`% Devoluções` e `Unidades Devolvidas %`) e ranking dos produtos mais devolvidos. A paleta visual em tons de âmbar e coral foi escolhida para diferenciar imediatamente a análise de risco da página comercial.

![Painel de Qualidade & Análise de Devoluções](Imagens/06-PainelDevolucao.png)

### Navegação e Interatividade
- **Tooltips Customizadas:** Páginas ocultas configuradas como dicas de ferramenta exibem indicadores complementares (`% Margem`, `Ticket Médio`, `Receita Líquida` e variações `YoY`) ao passar o mouse sobre os gráficos, mantendo o layout principal limpo.
- **Drill-Through de Auditoria:** Permite clicar com o botão direito em qualquer produto, categoria ou canal para abrir uma visão detalhada com o histórico mensal e a distribuição por canal daquele item específico.
- **Menu Retrátil de Filtros:** Construído com **Bookmarks** (Indicadores) e Painel de Seleção, permite abrir uma gaveta lateral com filtros hierárquicos (`Ano/Mês`, `Canal`, `Marca`, `Categoria` e `Produto`) e redefinir todas as seleções com um clique.
- **Controle de Interações:** As interações entre o Treemap de categorias e os gráficos de colunas/barras foram ajustadas de *Realçar* para *Filtrar*, garantindo que as escalas dos rótulos de dados se adaptem automaticamente de Bilhões para Milhões ao filtrar categorias menores.

| Tooltip Contextual | Detalhamento (Drill-Through) |
| :---: | :---: |
| ![Tooltip Vendas](Imagens/02-PainelVendasTooltip.png) | ![Drill-Through](Imagens/05-PainelVendasDrillThrough.png) |

---

## Ferramentas e Tecnologias Utilizadas
- **SQL Server (SQL):** Exploração, agregações e auditoria dos dados na base `ContosoRetailDW`
- **Power BI Desktop & Power Query (M):** ETL, otimização de modelo tabular e modelagem Star Schema
- **DAX:** Criação de medidas de rentabilidade, inteligência temporal (`YoY`, `MoM`, `LY`, `LM`) e títulos dinâmicos
- **Power BI Service:** Publicação na nuvem e compartilhamento via link público
- **Canva:** Prototipação dos layouts de fundo em Dark Mode e ícones

---
<div style="display: inline_block">
  <img align="center" alt="SQL" height="40" width="40" src="https://github.com/ArleyAlves/Portfolio/blob/main/linguagens/sql.png?raw=true">
  <img align="center" alt="Power BI" height="40" width="40" src="https://github.com/ArleyAlves/Portfolio/blob/main/linguagens/power%20bi.png?raw=true">
</div>
