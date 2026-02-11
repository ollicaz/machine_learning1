# Churn Clientes - Machine Learning

Nessa atividade o foco foi na construção de uma base de machine learning, onde foram respondidas perguntas sobre o tema com base em um dataset de churn de 
clientes, para verificar se o churn seria alto e se seria possível reproduzir os teses em um usuário novo (novo dado).

1/3 - As primeiras questões focaram na obtençãod os dados para construir um modelo, onde foi verificada a presença de dados nulos, remoção da coluna 'id_cliente' 
e análise exploratória das variáveis numéricas e categóricas, através de histogramas e boxplots com a biblioteca Plotly.
  - Não foram encontrados dados nulos
  - Variáveis numéricas: score_credito, idade, anos_cliente, saldo, servicos_adquiridos, salario_estimado
  - Variáveis categóricas: pais, sexo_biológico, tem_cartao_credito, membro_ativo, churn

4 -  Identificando a variável alvo (churn), foi separada das demais colunas. Sendo que a variável alvo ficou em uma variável y e as demais em uma x.

5 - Na quinta questão era preciso transformar as variáveis categóricas, para que cada elemento de coluna pudesse sair do estado de texto para um posição binária, para assim
ser lida no programa.

6 - Finalizando as transformações de variáveis, restou a variável alvo através do LabelEncoder.

7 - Nessa questão entramos na biblioteca do Scikit Learning, onde se preparou os dados entre treinamento e teste, através do train_test_split. Utilizado também o stratfy para
manter a proporção dos dados da variável alvo.

8 - O DummyClassifier ajuda a gerar o modelo de base. Ele ajusta os dados e depois avalia o desempenho com o método score.
   - Aqui obtemos um resultado de 79%

9 - Aqui é construído um modelo de árvore de decisão, com uma profundidade máxima de 4.
   - O resultado da taxa de acerto fica em 84%

10 - Essa normalização se dá pelo MinMaxScaler e em seguida é gerada uma tabela novamente com o Pandas.

11 - O KNN surge após a normalização, aqui basicamente a inicialização do modelo com os dados de treinamento normalizados.
   - O resultado obtido é de 81%.

12 - Comparados os resultados é observado que a acurácia da árvore de decisão obteve o melhor desempenho (84%) e por isso será o modelo selecionado.
   - Utilização do Pickle para armazenar e ler os arquivos .pkl.

13 - Por fim, foram utilizados os modelos para prever se um novo dado estaria propenso a cancelar o serviço.
   - O resultado foi 0, ou seja, o cliente não abandonaria o serviço.

### OBS: os números são referentes as questões, para melhor visualização do código: 
[ChurnClientes](https://github.com/ollicaz/machine_learning1/blob/main/churn_clientes.ipynb
