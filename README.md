# Radar da Saúde Suplementar

Projeto em andamento para analisar a evolução, a cobertura e a concentração dos beneficiários de planos de saúde no Brasil entre 2021 e 2026, usando dados públicos da ANS e do IBGE.

## Case

Uma consultoria de inteligência de mercado em saúde suplementar precisa apoiar operadoras, corretoras e investidores a decidir onde e como crescer.

## Perguntas de negócio

1. Como evoluiu o total de beneficiários entre maio de 2021 e agosto de 2026?
2. Qual é a cobertura por UF e município? Onde estão os espaços de mercado?
3. Quanto do mercado as maiores operadoras dominam, usando CR4, CR10 e HHI?
4. Planos individuais ou coletivos: qual segmento cresce mais?
5. A carteira está envelhecendo, considerando o mix de faixas etárias?
6. Quantas operadoras ativas existem por modalidade e como isso se relaciona com a concentração?

## Fontes públicas

- [ANS — Informações Consolidadas de Beneficiários](https://dadosabertos.ans.gov.br/FTP/PDA/informacoes_consolidadas_de_beneficiarios-024/)
- [ANS — Operadoras de Plano de Saúde Ativas](https://dadosabertos.ans.gov.br/FTP/PDA/operadoras_de_plano_de_saude_ativas/)
- [IBGE — Estimativas de População](https://www.ibge.gov.br/estatisticas/sociais/populacao/9103-estimativas-de-populacao.html)

## Stack planejada

Python, pandas, DuckDB, SQL Server, Power BI, Excel, Figma e Git/GitHub.

## Roadmap

| Etapa | Entrega | Status |
|---|---|---|
| S0 | Setup do ambiente e do repositório | Em andamento |
| S1 | Dicionário de dados e profiling | A fazer |
| S2 | Download incremental dos CSVs | A fazer |
| S3 | Staging no SQL Server | A fazer |
| S4 | Modelagem dimensional em Star Schema | A fazer |
| S5 | Carga incremental e qualidade de dados | A fazer |
| S6 | Análises SQL com CTEs e window functions | A fazer |
| S7 | Estatística aplicada: HHI e CAGR | A fazer |
| S8 | Wireframes no Figma | A fazer |
| S9 | Dashboard Power BI com DAX | A fazer |
| S10 | Módulo Excel com Power Query | A fazer |
| S11 | QA final e documentação | A fazer |
| S12 | Insights e retrospectiva | A fazer |

## Status

Este repositório ainda está na fase de setup. Os resultados serão publicados somente depois da validação das fontes, da modelagem e das análises.
