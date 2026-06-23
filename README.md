# Diagnóstico de Transtorno do Espectro Autista (TEA) via fMRI e Redes Complexas

**Disciplina:** SME0130 - Redes Complexas  
**Instituição:** ICMC-USP  
**Docente:** Francisco A. Rodrigues  
**Alunos:** 
- Pedro Henrique de Sousa Prestes (15507819)
- Fernando Valentim Torres (15452340)

---

## 1. Motivação do Trabalho

O Transtorno do Espectro Autista (TEA) é uma condição complexa caracterizada por alterações no neurodesenvolvimento que afetam a comunicação e o comportamento social. O diagnóstico precoce e preciso é um desafio. 

Este projeto tem como objetivo principal explorar a aplicação da teoria de **Redes Complexas** e técnicas de **Machine Learning** no diagnóstico do TEA, utilizando exames de Ressonância Magnética Funcional (fMRI). O estudo baseou-se inicialmente no artigo *"Diagnosis of autism spectrum disorder based on functional brain networks and machine learning"* (Alves et al., 2023), buscando utilizar a conectividade cerebral (representada como um grafo) para extrair biomarcadores topológicos que auxiliem na classificação automática entre indivíduos com TEA e controles de desenvolvimento típico (TD).

## 2. Descrição dos Códigos

**Nota sobre Autoria e Repositório Original:** O código contido em `measures.py`, responsável pela extração das métricas de Redes Complexas, faz parte do repositório oficial da autora do artigo original, disponível em [github.com/Caroline070590/Paper-autism](https://github.com/Caroline070590/Paper-autism). Além disso, a pasta `Paper-autism` presente na raiz deste projeto é um clone direto desse mesmo repositório para fins de consulta e replicação metodológica.

O pipeline desenvolvido em nosso projeto, centralizado no Notebook `TEA_Diagnostico_Robust.ipynb`, segue as seguintes etapas principais:

1. **Leitura dos Dados:** Carregamento das séries temporais fMRI pré-processadas do banco de dados ABIDE para 500 pacientes (242 TEA e 258 Controles), divididas no Atlas BASC em 122 Regiões de Interesse (ROIs).
2. **Matrizes de Correlação:** Construção das matrizes de conectividade cerebral utilizando a correlação de Spearman, escolhida por ser mais robusta às dinâmicas cerebrais que frequentemente possuem relações não-lineares/monotônicas.
3. **Extração de Redes Complexas:** Transformação dessas matrizes numéricas em grafos utilizando a biblioteca `igraph`. Nessa representação, as ROIs são os "nós" e as correlações com valores absolutos significativos ($r > 0.5$) se tornam as "arestas".
4. **Extração de Features:** Cálculo das métricas topológicas globais da rede (como Grau Médio, Assortatividade, Transitividade, Caminho Mínimo Médio, Pagerank, entre outras) para cada paciente.
5. **Machine Learning:** Processamento seguro dos dados. Realizamos primeiro a separação entre treino e teste (`train_test_split`) e somente então aplicamos a padronização (`StandardScaler`) no conjunto de treino, replicando-a para o teste. A classificação final foi realizada treinando um modelo de Regressão Logística ajustado através de *GridSearchCV* e Validado de Forma Cruzada (Cross-Validation).

## 3. Apresentação e Discussão dos Resultados

Durante a fase de desenvolvimento, o nosso foco inicial foi tentar replicar os excelentes resultados reportados pelo artigo base (Alves et al., 2023), que afirmava alcançar acurácias na ordem de 99%. Contudo, na prática **não conseguimos replicar os resultados impressionantes do artigo**.

Ao analisar o código do repositório original para entender o motivo dessa discrepância, identificamos alguns problemas na implementação oficial. Entre eles, notamos a ocorrência de vazamento de dados (*Data Leakage*) — pois o escalonamento numérico estava sendo aplicado na base completa de pacientes ao mesmo tempo, em vez de isolar o teste do treino — e também um formato de extração arbitrário na matriz que causava uma perda substancial da informação neurológica.

Decidimos não elaborar uma crítica profunda e minuciosa quanto a esses aspectos, optando apenas por criar uma versão do código sem essas falhas em nosso projeto, ocasionando em resultados muito menos promissores.

Uma vez corrigidas as falhas e evitado o vazamento de dados, verificamos que os nossos modelos topológicos não atingem 99%, mas estabilizam em uma performance realista de **60-70% de acurácia**. Esta faixa de predição é estatisticamente sólida e se encontra absolutamente alinhada com as expectativas da literatura contemporânea de Machine Learning sobre o *dataset* ABIDE, haja vista que os dados provêm de múltiplos hospitais e máquinas de ressonância diferentes, sofrendo grande interferência de ruído (*site effect*).

## 4. Conclusão

A aplicação de Redes Complexas demonstrou-se uma ferramenta viável e robusta para modelar e resumir a interatividade do cérebro. As propriedades topológicas da rede cerebral são capazes de sintetizar uma rede massiva de milhares de conexões neurais em poucas dezenas de colunas, proporcionando *features* valiosas que ajudam a fornecer interpretabilidade biomédica ao aprendizado de máquina.

Por fim, embora tenhamos superado as limitações do material de referência implementando um pipeline matemático confiável, os resultados na casa de ~65% atestam que criar um classificador universal para o Autismo puramente por conectividade base do ABIDE ainda possui percalços significativos. Identificar com precisão marcadores de TEA que transpareçam os ruídos de equipamentos heterogêneos continua sendo um grande desafio do estado da arte em Neurociência Computacional e Machine Learning.
