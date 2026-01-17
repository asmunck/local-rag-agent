# Agente RAG Local

Este projeto implementa um sistema de Retrieval-Augmented Generation (RAG) totalmente local para responder perguntas sobre documentos PDF, utilizando apenas recursos da sua máquina.

## 🤖 Tecnologias Utilizadas
- **Sentence Transformers** (embeddings locais)
- **ChromaDB** (banco vetorial)
- **Llama.cpp** (inferência de LLM local - Mistral-7B-Instruct)
- **Streamlit** (interface web)
- **Python**

## ⚙️ Funcionalidades

- Busca semântica em documentos PDF
- Respostas factuais baseadas exclusivamente no conteúdo fornecido
- Processamento 100% local: embeddings, banco vetorial e LLM rodam em sua máquina
- Interface web intuitiva para interação

## 🧐 Como Funciona

1. **Extração de texto** dos PDFs (pasta `src/data/pdfs/`)
2. **Chunking**: divisão do texto em partes menores com referência ao arquivo original
3. **Geração de embeddings** locais com Sentence Transformers
4. **Indexação** dos embeddings em ChromaDB
5. **LLM local** (modelo GGUF) responde perguntas usando apenas o contexto recuperado
6. **Interface web** via Streamlit para interação com o sistema

## 📋 Requisitos

- Python 3.10+
- GPU NVIDIA recomendada (para acelerar inferência do LLM)
- Modelo GGUF (ex: Mistral-7B-Instruct-v0.2.Q4_K_M.gguf) - baixar do Hugging Face
- Dependências listadas em `src/requirements.txt`

## 🚀 Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/asmunck/lab-natty-or-not.git
   cd lab-natty-or-not
   ```

2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   # source .venv/bin/activate  # Linux/Mac
   ```

3. Instale as dependências:
   ```bash
   cd src
   pip install -r requirements.txt
   ```

4. Adicione seus PDFs na pasta `src/data/pdfs/`

5. Baixe o modelo GGUF e coloque em `src/data/models/`

## 💻 Uso

1. Gere os embeddings:
   ```bash
   python rag/generate_embeddings.py
   ```

2. Construa o banco vetorial:
   ```bash
   python rag/build_chroma_index.py
   ```

3. Execute a interface web:
   ```bash
   streamlit run app.py
   ```

4. Acesse `http://localhost:8501` e faça perguntas sobre seus documentos

## 📂 Estrutura do Projeto

```
lab-natty-or-not/
├── src/
│   ├── app.py
│   ├── requirements.txt
│   ├── data/
│   │   ├── pdfs/          # Seus PDFs (não versionado)
│   │   ├── models/        # Modelo GGUF (não versionado)
│   │   └── chroma_db/     # Banco vetorial (não versionado)
│   ├── rag/
│   │   ├── pdf_processor.py
│   │   ├── chunk_texts.py
│   │   ├── generate_embeddings.py
│   │   ├── build_chroma_index.py
│   │   └── rag_agent.py
│   ├── utils/
│   │   └── md_to_pdf.py
│   └── outputs/
└── README.md
```

## 📝 Licença

Este projeto é para fins educacionais e de pesquisa. Consulte a licença dos modelos utilizados.
