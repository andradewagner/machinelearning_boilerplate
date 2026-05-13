### 🚀 Machine Learning Project Boilerplate

Este repositório contém uma estrutura padronizada e modular para projetos de Machine Learning. O objetivo é reduzir o tempo de configuração inicial e garantir que o código seja escalável, testável e fácil de levar para produção.

### 💡 Por que usar este boilerplate?

Muitos projetos de ML começam e terminam dentro de um único Jupyter Notebook. Este boilerplate força a separação de preocupações, facilitando a colaboração e o deploy.

    Imutabilidade de Dados: Divisão clara entre dados brutos e processados.

    Modularidade: O pipeline é quebrado em etapas lógicas (ingest, preprocess, train).

    Configuração Centralizada: Nada de hiperparâmetros "hardcoded" no meio do código; tudo fica no config.yaml.

    Production-Ready: Estrutura pronta para ser empacotada ou servida via API.

### 🏗️ Estrutura do Projeto

```├── data/
│   ├── raw/            # Dados originais (nunca editados)
│   └── processed/      # Dados prontos para o modelo
├── models/             # Artefatos binários (.pkl, .h5, etc.)
├── notebooks/          # Exploração (EDA) e prototipagem rápida
├── src/                # O "coração" do projeto
│   ├── ingest.py       # Extração de dados (SQL, CSV, APIs)
│   ├── preprocess.py   # Feature engineering e limpeza
│   ├── train.py        # Script de treino e validação
│   └── predict.py      # Lógica de inferência
├── tests/              # Testes para garantir a integridade dos dados
└── config.yaml         # Onde a mágica (parâmetros) acontece
```

### ⚙️ Como Utilizar

    Instale as dependências:
    Bash

    pip install -r requirements.txt

    Configure o projeto: Altere o config.yaml para definir caminhos de pastas e parâmetros do modelo.

    Execute o Pipeline:

        Para processar: python src/preprocess.py

        Para treinar: python src/train.py

        Para prever: python src/predict.py --input data/sample.csv
