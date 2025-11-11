#  Conclusão e Trabalhos Futuros

###  Navegação
[ Voltar à Home](./Home.md)  
[ Voltar a Resultados](./Resultados.md)  
[ Ir para Estrutura e Reprodutibilidade](./Estrutura_Reproducao.md)

---

##  Conclusão
O **Sistema de Recomendação de Médicos Especialistas** mostrou-se funcional e coerente com os objetivos propostos.  
O modelo **k-NN** apresentou **boas métricas de acurácia e F1-score**, especialmente nas doenças mais frequentes, e foi capaz de recomendar corretamente especialistas associados.

Entretanto, observou-se que:

- O desempenho em **classes raras** é inferior.  
- O **tempo de inferência** cresce com o tamanho do dataset.  
- O modelo é **sensível à escala e à qualidade** dos dados de entrada.

Mesmo assim, o sistema representa uma **base sólida** para aplicações práticas de triagem e recomendação médica automatizada.

---

##  Melhorias Futuras
- Testar **modelos alternativos** (Random Forest, XGBoost, Redes Neurais).  
- Aplicar **técnicas de balanceamento** de classes (SMOTE, undersampling).  
- Utilizar **representações semânticas de sintomas** (BERT, FastText).  
- Implementar uma **API Web (Flask / FastAPI)** para consultas em tempo real.  
- Adicionar **módulo de explicabilidade (SHAP/LIME)**.  

---


