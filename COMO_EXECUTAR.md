# Como executar os códigos Jupyter

A aplicação pública pode ser usada sem instalação:

**https://adm-multivariada.streamlit.app/**

As instruções abaixo são apenas para quem deseja abrir e executar os códigos originais.

## 1. Requisitos

- Python 3.11 ou superior;
- acesso a um terminal;
- conexão com a internet durante a instalação inicial das bibliotecas.

## 2. Baixar o repositório

No GitHub, use **Code → Download ZIP** e extraia o arquivo, ou clone o repositório com Git.

## 3. Criar um ambiente virtual

No Windows:

```bat
python -m venv .venv
.venv\Scripts\activate
```

No Linux ou macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 4. Instalar as bibliotecas

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 5. Abrir o JupyterLab

```bash
jupyter lab
```

Abra a pasta `codigos_jupyter`, selecione o capítulo desejado e execute o arquivo `.ipynb`. A planilha-base correspondente está na mesma pasta.

## Observações

- Os códigos solicitam ao usuário os dados e as configurações necessárias ao longo da execução.
- Use planilhas sem informações pessoais, sigilosas ou empresariais quando os resultados forem compartilhados publicamente.
- Os checkpoints automáticos do Jupyter não foram incluídos porque são arquivos temporários e não fazem parte dos códigos principais.
