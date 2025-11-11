
###  Navegação
[Voltar à Home](./Home.md)  
[Ir para Resultados](./Resultados.md)

---

##  Etapas Principais

### Carregamento dos Dados
- `Final_Augmented_dataset_Diseases_and_Symptoms.csv`  
- `Sintomas - Especialidade.csv`  
- Identificação das colunas de sintomas e da variável alvo (`diseases`).

###  Preparação dos Dados
- **Imputação de valores ausentes:** `SimpleImputer(strategy='mean')`  
- **Normalização:** `StandardScaler()`  
- **Codificação:** `LabelEncoder()`  
- **Remoção de classes raras:** doenças com menos de 2 ocorrências.

###  Otimização do Hiperparâmetro `k`
- Avaliação de valores ímpares de 3 a 15.  
- **Validação cruzada (CV = 3)** para encontrar o melhor desempenho médio.  
- Plotagem de gráfico: *Acurácia vs K*.

###  Treinamento e Avaliação
- Modelo: `KNeighborsClassifier(weights='distance')`  
- Métricas: **Acurácia**, **Precisão (weighted)**, **Recall (weighted)** e **F1-Score (weighted)**.  
- Visualização: **Matriz de Confusão** e **Distribuição de Especialidades**.

###  Predição
- Função `prever_por_nomes_sintomas(lista_sintomas)`:
  - Entrada: lista de sintomas (strings).
  - Saída: doença provável, especialista recomendado, confiança e doenças similares.

---

##  Tecnologias Envolvidas
| Biblioteca | Função Principal |
|-------------|------------------|
| **pandas / numpy** | Manipulação de dados |
| **scikit-learn** | Treinamento e avaliação de modelo |
| **matplotlib / seaborn** | Geração de gráficos |
| **difflib** | Similaridade textual de doenças e sintomas |

---

## Fluxo Geral do Sistema
Carregar Dados → Preparar → Otimizar K → Treinar → Avaliar → Prever

---

##  Exemplo
```python
sistema = SistemaRecomendacaoMedica()
sistema.carregar_dados('Final_Augmented_dataset_Diseases_and_Symptoms.csv',
                       'Sintomas - Especialidade.csv')

X_train, X_test, y_train, y_test = sistema.preparar_dados()
sistema.otimizar_k(X_train, y_train)
sistema.treinar(X_train, y_train)
y_pred = sistema.avaliar(X_test, y_test)
sistema.plotar_matriz_confusao(y_test, y_pred)
