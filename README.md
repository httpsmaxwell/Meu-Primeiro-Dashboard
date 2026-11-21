# Meu Primeiro Dashboard

Dashboard de vendas feito no Power BI, com base em uma planilha de pedidos. Este foi o meu primeiro projeto de visualização de dados.

## Conteúdo do projeto

| Arquivo | Descrição |
|---|---|
| `projeto.pbix` | Relatório do Power BI com o modelo de dados e as páginas do dashboard |
| `dataset.xlsx` | Base de dados de origem, com a aba **Vendas** |

## Base de dados

A aba **Vendas** tem cerca de 51 mil linhas e 14 colunas, com informações de pedidos:

- **Pedido e cliente:** `ID_Pedido`, `Data_Pedido`, `ID_Cliente`
- **Localização:** `Regiao`, `Pais`
- **Segmento:** `Segmento` (Consumidor, Corporativo, Home Office)
- **Produto:** `Product ID`, `Categoria`, `SubCategoria`
- **Métricas:** `Total_Vendas`, `Quantidade`, `Desconto`, `Lucro`
- **Prioridade:** `Prioridade`

## Páginas do dashboard

O relatório tem três páginas, com os seguintes elementos:

- **Gráficos de colunas e barras** para comparar vendas e lucro por categoria, subcategoria e período
- **Mapa** com a distribuição geográfica das vendas
- **Cartões** com os principais indicadores
- **Tabela detalhada** com os dados
- **Segmentação (slicer)** para filtrar o relatório
- **Caixa de texto** com títulos e instruções

## Como abrir

1. Instale o [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (somente para Windows).
2. Abra o arquivo `projeto.pbix`.
3. Se o Power BI pedir para atualizar a fonte de dados, aponte para o arquivo `dataset.xlsx` na pasta do projeto.

## Observações

- A coluna `Data_Pedido` está no formato `dd-mm-aaaa`. Se as datas não aparecerem corretamente no modelo, confira o tipo de dado no Power Query.
- O arquivo `.pbix` guarda o modelo e os visuais, mas os dados ficam no `dataset.xlsx`, então mantenha os dois arquivos juntos ao atualizar.

## Tecnologias

- Power BI Desktop
- Microsoft Excel (fonte de dados)

## Autor

Desenvolvido por **Maxwell** ([@httpsmaxwell](https://github.com/httpsmaxwell)).
