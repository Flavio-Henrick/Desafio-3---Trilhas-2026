# Desafio 03 — Festival Ilha do Som

## Apresentação

Este projeto foi desenvolvido no contexto do Desafio 03, com o objetivo de integrar os registros de vendas do Festival Ilha do Som aos relatos do público, identificando gargalos operacionais e oportunidades de melhoria para futuras edições do evento. A análise considera os dias 14 e 15 de novembro de 2026 e compara quatro setores comerciais em quatro faixas horárias.

## 1. Squad

| Integrante | Trilha |
| --- | --- |
| Flávio Henrique Lima Carneiro dos Santos | DADOS |
| Giovanna Nunes Beserra | DADOS |
| Matheus Felipe Cavalcante Enes | DADOS |
| Nicolas Cristhian Lima Araujo | DADOS |
| Raynara dos Reis de Oliveira | DADOS |

> Confirmar a trilha de cada integrante (Ciência de Dados ou Automação).

## 2. Ferramentas utilizadas

A análise foi desenvolvida em **Python**, utilizando um Jupyter Notebook (`.ipynb`) e as seguintes bibliotecas:

- **Pandas:** tratamento, agrupamento e cruzamento dos dados;
- **Matplotlib:** construção e exibição dos gráficos;
- **Seaborn:** elaboração dos mapas de calor.

## 3. Planilha do squad

**Link da planilha:** [Inserir o link da cópia da planilha modelo do squad]

> Configurar o compartilhamento da planilha como “Qualquer pessoa com o link: Leitor”.

## 4. Como fizemos

### 4.1. Tratamento da base de vendas

A base original continha 134 registros. Foram removidos espaços excedentes e padronizados os nomes dos setores e as faixas horárias. Os valores monetários foram convertidos para o formato numérico e seis registros duplicados foram eliminados. Após o tratamento, a base passou a conter 128 registros, distribuídos em quatro setores e quatro faixas horárias, com um faturamento total de **R$ 225.993,47**. Seis registros permaneceram sem informação na coluna `qtd_vendas`; esses valores não foram imputados e não impediram a análise do faturamento.

### 4.2. Preparação dos relatos

A base de relatos continha 50 linhas, das quais uma estava completamente vazia. Após sua remoção, foram atribuídos identificadores aos 49 relatos válidos, convertidas as datas e horas e definidas as respectivas faixas horárias. Para o cruzamento, foram selecionadas as categorias Fila, Estoque e Pagamento, totalizando **39 relatos de problemas**. Elogios e relatos da categoria Outro não foram considerados nessa etapa.

### 4.3. Cruzamento das bases

Os dados de vendas e de relatos foram agrupados por setor e faixa horária. Para as vendas, foram calculados o faturamento e o número de transações recusadas. Para os relatos, foram calculados a quantidade de reclamações e a média de estrelas. As bases foram integradas por meio de uma junção à esquerda (`left merge`), preservando as 16 combinações de setor e faixa horária. Na ausência de relatos, o notebook registrou zero para os indicadores correspondentes; uma média de estrelas igual a zero nessas combinações representa ausência de avaliações de problemas, e não uma nota efetivamente atribuída pelo público.

### 4.4. Mapas de calor e variação das vendas

Foram construídos dois mapas de calor para comparar a distribuição do faturamento e dos relatos de problemas entre os setores e horários. Também foi calculada a variação percentual do faturamento de cada setor em relação à faixa horária anterior, permitindo identificar aumentos e quedas nas vendas.

## 5. Mapas de calor

### 5.1. Mapa de vendas

![Mapa de vendas](imagens/mapa_vendas.png)

A Praça de Alimentação apresentou o maior faturamento em uma combinação de setor e horário, registrando **R$ 33.803,26** entre 18h e 20h. Considerando todos os setores, o maior faturamento ocorreu entre 20h e 22h, com R$ 76.324,11.

### 5.2. Mapa de relatos

![Mapa de relatos](imagens/mapa_relatos.png)

A maior concentração de reclamações ocorreu na Praça de Alimentação, entre 20h e 22h, com **10 relatos de problemas** e média de 1,6 estrela. No mesmo intervalo, foram registradas 58 transações recusadas nesse setor.

## 6. Respostas às três perguntas

> Análises propostas com base nos resultados do notebook. Conferir os enunciados oficiais do desafio antes da submissão.

### 1. Qual setor e faixa horária apresentaram o maior faturamento?

A Praça de Alimentação, entre 18h e 20h, com **R$ 33.803,26** em vendas. Considerando todas as faixas horárias, esse setor também liderou o faturamento acumulado, com R$ 97.455,65.

### 2. Qual setor e faixa horária concentraram mais reclamações?

A Praça de Alimentação, entre 20h e 22h, com **10 reclamações**, média de 1,6 estrela e 58 transações recusadas. Esse intervalo representa o principal ponto crítico identificado no cruzamento dos dados.

### 3. Onde ocorreu a maior queda percentual de vendas entre faixas consecutivas?

No Bar Central, entre a faixa de 20h a 22h e a de 22h a 00h, o faturamento caiu de R$ 17.282,04 para R$ 11.424,12, uma redução de **33,9%**. Na Praça de Alimentação, a transição de 18h–20h para 20h–22h também merece atenção: o faturamento caiu 18,5% ao mesmo tempo em que os relatos de problemas passaram de zero para dez. A coincidência indica uma possível relação a investigar, mas não comprova causalidade.

## 7. Resumo

> Indicadores sugeridos, extraídos da análise. Substituir os nomes dos campos e, se necessário, os valores pelos cinco campos exatos da aba Resumo da planilha do squad, que não foi incluída nos arquivos recebidos.

| Indicador | Resultado |
| --- | --- |
| Faturamento total | R$ 225.993,47 |
| Maior faturamento por setor e faixa horária | Praça de Alimentação — 18h–20h — R$ 33.803,26 |
| Total de relatos de problemas | 39 |
| Maior concentração de reclamações | Praça de Alimentação — 20h–22h — 10 relatos |
| Maior queda percentual entre faixas consecutivas | Bar Central — 22h–00h — −33,9% |

## 8. Recomendações para a diretoria

1. **Reforçar o atendimento nos horários de pico:** dimensionar a equipe e a quantidade de caixas de acordo com a demanda, priorizando o período de 20h a 22h e a Praça de Alimentação, que concentrou 10 reclamações nesse intervalo.
2. **Aprimorar o controle e a reposição de estoque:** implementar monitoramento de disponibilidade e reposição preventiva, principalmente na Praça de Alimentação e no Bar Central. Na Praça de Alimentação, todos os oito registros de venda de cada faixa entre 20h e 00h indicaram estoque zerado; no Bar Central, seis dos oito registros entre 22h e 00h apresentaram essa condição.
3. **Melhorar a infraestrutura de pagamentos:** testar previamente os terminais, monitorar as falhas e disponibilizar alternativas de pagamento em caso de indisponibilidade. Foram identificadas 339 transações recusadas no festival, das quais 176 ocorreram entre 20h e 22h, incluindo 58 na Praça de Alimentação e 51 no Bar Palco Principal.

## Estrutura do repositório

```text
desafio03-festival-ilha-do-som/
├── README.md
├── dados/
│   ├── vendas_original.csv
│   ├── relatos.csv
│   └── vendas_tratadas.csv
├── analise/
│   └── analise.ipynb
└── imagens/
    ├── mapa_vendas.png
    └── mapa_relatos.png
```

## Como executar a análise

Clone ou baixe este repositório, instale as dependências com `pip install pandas matplotlib seaborn` e abra o arquivo [`analise/analise.ipynb`](analise/analise.ipynb) em um ambiente compatível com Jupyter Notebook, usando a pasta `analise/` como diretório de trabalho para que os caminhos relativos dos arquivos CSV sejam encontrados corretamente. As células podem ser executadas na ordem apresentada no notebook.

## Conclusão

A integração das bases permitiu identificar padrões de vendas e pontos críticos de atendimento. Os resultados destacam a Praça de Alimentação como setor prioritário para melhorias, especialmente no período de maior concentração de reclamações. As recomendações propostas visam orientar a organização de futuras edições do Festival Ilha do Som com base nos indicadores obtidos.
