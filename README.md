# Análise de Desempenho dos Estudantes

## 1. A base escolhida
Utilizamos a base StudentsPerformance.csv, que contém informações de 1.000 estudantes, incluindo gênero, nível de escolaridade dos pais, tipo de almoço, preparação para prova e notas de matemática, leitura e escrita.

Escolhemos essa base porque permite analisar os fatores relacionados ao desempenho escolar.

## 2. As perguntas
- Existe diferença nas notas entre homens e mulheres?
- O curso de preparação para provas influencia o desempenho?
- O tipo de almoço está relacionado às notas?
- Existe correlação entre matemática, leitura e escrita?

Essas perguntas são importantes para identificar fatores que podem influenciar o desempenho dos estudantes.

## 3. Preparação dos dados
Utilizamos Python e a biblioteca Pandas para importar e analisar os dados.

A base possui 1.000 linhas e 8 colunas. Não foram encontrados valores ausentes.

## 4. Análise
Agrupamos os dados por gênero, preparação para provas e tipo de almoço, calculando as médias das notas.

Resultados:
- Mulheres tiveram médias maiores em leitura e escrita.
- Homens tiveram média maior em matemática.
- Estudantes que fizeram preparação para provas apresentaram médias maiores nas três disciplinas.
- Estudantes com almoço padrão apresentaram médias maiores.

## 5. Estatística e visualizações
As médias gerais foram:
- Matemática: 66,09
- Leitura: 69,17
- Escrita: 68,05

A correlação entre leitura e escrita foi de aproximadamente 0,95, indicando uma forte relação positiva.

## 6. Teste de hipótese

Investigamos se existe diferença no desempenho dos estudantes que realizaram o curso de preparação para provas e daqueles que não realizaram.

- Média com preparação: 72,67.
- Média sem preparação: 65,04.
- Estatística do teste: 8,59.
- Valor-p: 4,43 × 10⁻¹⁷.

Como o valor-p foi menor que 0,05, concluímos que existe diferença estatisticamente significativa entre os grupos.

Os resultados indicam que os estudantes que realizaram a preparação apresentaram melhor desempenho médio.

## 7. Conclusões
Os resultados indicam diferenças de desempenho entre os grupos analisados. A preparação para provas e o tipo de almoço também apresentaram associação com notas mais altas.

## 8. Reflexão
O Python facilitou a organização, análise e visualização de grandes quantidades de dados. Com Pandas e Matplotlib, conseguimos calcular médias, identificar correlações e criar gráficos de maneira rápida.