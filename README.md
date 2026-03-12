# 🏦 Sistema de Previsão de Score de Crédito com IA

Este projeto foi desenvolvido para automatizar o processo de análise de crédito de uma instituição financeira. O objetivo é classificar novos clientes em três categorias de Score: **Poor** (Ruim), **Standard** (Médio) ou **Good** (Bom).

Utilizamos modelos de Aprendizado de Máquina (Machine Learning) para identificar padrões em dados históricos e replicar essa inteligência para novos cadastros.

---

## 🛠️ Tecnologias e Bibliotecas
* **Python**: Linguagem base do projeto.
* **Pandas**: Manipulação, limpeza e análise de dados tabulares.
* **Scikit-Learn**: Biblioteca principal para Machine Learning (modelagem e métricas).
* **PowerShell/VENV**: Gerenciamento de ambiente virtual e segurança de execução.

---

## 📊 O Ciclo do Projeto

O desenvolvimento foi dividido em 5 etapas principais seguindo o fluxo padrão de Ciência de Dados:

### 1. Coleta e Limpeza (Passo 1)
Importação da base de dados `clientes.csv`. Verificação de tipos de dados (`info()`) para garantir que as informações estão prontas para processamento.

### 2. Engenharia de Atributos - Label Encoding (Passo 2)
Modelos de IA não processam texto. Por isso, transformamos colunas categóricas (como *Profissão* e *Mix de Crédito*) em números usando o `LabelEncoder`.
> **Nota técnica:** No processo de previsão, utilizamos apenas o `.transform()` para manter a consistência numérica aprendida no treino.

### 3. Treinamento de Modelos (Passo 3)
Dividimos os dados em **Treino (70%)** e **Teste (30%)**. Testamos dois algoritmos distintos para encontrar a melhor performance:
* **Random Forest Classifier**: Baseado em múltiplas árvores de decisão.
* **K-Neighbors Classifier (KNN)**: Baseado em proximidade/similaridade entre clientes.

### 4. Avaliação de Performance (Passo 4)
Utilizamos a métrica de **Acurácia** para medir os acertos. No cenário atual, o modelo de **Árvore de Decisão** apresentou desempenho superior, sendo escolhido como o modelo final de produção.

### 5. Previsão em Lote (Passo 5)
Criação de um pipeline para receber o arquivo `novos_clientes.csv`, tratar os dados e gerar as classificações automáticas de crédito.

---

## 🚀 Como executar o projeto

1. **Configure o Ambiente Virtual:**
   ```powershell
   python -m venv .venv
   Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
   .\.venv\Scripts\Activate.ps1
Instale as dependências:

PowerShell
python -m pip install pandas scikit-learn
Execute o Jupyter Notebook:
Abra o arquivo Analise_Credito_IA.ipynb no VS Code e execute as células em ordem.

📄 Estrutura de Arquivos
Analise_Credito_IA.ipynb: Documentação viva do código e lógica da IA.

clientes.csv: Dados históricos (Gabarito da IA).

novos_clientes.csv: Dados de novos clientes para classificação.

README.md: Documentação do projeto.

Desenvolvido por Júnior Lopes 👨‍💻

Estudante de Análise e Desenvolvimento de Sistemas