# Projeto de Classificação com Redes Convolucionais (CNNs)

A detecção e classificação de leucócitos imaturos em lâminas de sangue é uma tarefa essencial no apoio ao diagnóstico de doenças hematológicas, como a leucemia mieloide aguda (LMA). Esses tipos celulares, quando presentes em quantidade elevada no sangue periférico, podem indicar alterações graves na produção e maturação das células da medula óssea. A análise manual, feita por especialistas em microscopia, é um processo demorado, sujeito a variações humanas e que demanda alta experiência. Assim, o uso de **redes neurais convolucionais (CNNs)** para automatizar essa classificação pode aumentar a precisão, reduzir o tempo de diagnóstico e auxiliar médicos e laboratórios no monitoramento de pacientes de forma mais eficiente.

Este projeto tem como objetivo treinar e avaliar diferentes arquiteturas de Redes Neurais Convolucionais (CNNs) aplicadas a um problema de classificação de imagens voltada para a área da saúde, mais especificamente detecção de leucócitos imaturos em imagens de lâminas de sangue. Foram utilizadas arquiteturas conhecidas como **Xception, ResNet (50 e 101), VGG (16 e 19), EfficientNetB3, DenseNet (121 e 201), MobileNet e MobileNetV2**.

---

## 📊 Funcionalidades

* **Treinamento de Modelos:** Treina e avalia 10 arquiteturas de CNN pré-treinadas (`MobileNet`, `Vgg19`, `ResNet50`, `ResNet101`, `DenseNet121`, `EfficientNetB3`, `DenseNet201`, `MobileNetV2`) utilizando `TensorFlow` e `Keras` ao longo de um total de **65 épocas**.
* **Validação Cruzada:** Aplica a técnica de validação cruzada K-Fold (com K=5) estratificada para garantir a robustez e generalização das métricas de desempenho.
* **Aumento de Dados (*Data Augmentation*):** Utiliza aumento de dados `online` para expandir o conjunto de treinamento e melhorar a performance dos modelos.
* **Métricas de Avaliação:** Calcula e salva métricas de desempenho como acurácia, precisão, recall, F1-score e Kappa de Cohen para cada fold e para a média geral.
* **Comitê de Voto Majoritário:** Implementa um comitê de voto majoritário com as 3 CNNs de melhor desempenho individual para obter previsões mais robustas.
* **Visualização de Resultados:** Gera e plota matrizes de confusão para cada fold e uma matriz de confusão combinada, permitindo a análise visual do desempenho do modelo e do comitê.

---

## 🛠 Tecnologias Utilizadas

O projeto faz uso das seguintes bibliotecas e frameworks:

* `Python`
* `TensorFlow` e `Keras`
* `Pandas`
* `NumPy`
* `Scikit-learn`
* `Seaborn`
* `Matplotlib`

---

## 📂 Estrutura do Projeto

O código foi projetado para ser executado no Google Colab, com a seguinte estrutura lógica:

1.  **Imports:** Carrega todas as bibliotecas necessárias.
2.  **Configuração:** Define diretórios para logs e arquivos de saída.
3.  **Carregamento dos Dados:** As imagens são carregadas a partir de diretórios locais (é necessário adaptar os caminhos `link_drive_barcelona` e `link_drive_munique` para o seu contexto). As classes válidas são `ERB`, `MY`, `MMY`, e `PMY`.
4.  **Função de Treinamento (`train_model_with_stratified_kfold`):** Encapsula a lógica de carregamento de dados, construção e compilação do modelo, treinamento e avaliação de cada fold.
5.  **Função do Comitê (`comite_voto_majoritario`):** Combina as previsões dos modelos com melhor desempenho.
6.  **Execução:** As funções de treinamento e comitê são chamadas em laços para iterar sobre os modelos e datasets (`barcelona`, `munique` e `both`).

---

## 📈 Resultados Esperados

- Relatórios de métricas de desempenho para cada arquitetura;
- Gráficos de treino/validação;
- Matriz de confusão para análise detalhada.
