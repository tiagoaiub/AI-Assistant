# 🤖 Assistente Virtual Multiagente — Industech

Sistema de atendimento ao cliente inteligente desenvolvido com arquitetura **Multiagente** e **RAG (Retrieval-Augmented Generation)**. O assistente utiliza um agente supervisor para interpretar a intenção do usuário, manter o contexto da conversa e direcionar cada solicitação ao agente especialista mais adequado, consultando bases de conhecimento em PDF e planilhas Excel.

---

## 🎯 Visão Geral

O projeto simula o atendimento virtual da **Industech**, uma empresa do setor de equipamentos e produtos industriais. Em vez de depender de um único prompt genérico, a solução divide responsabilidades entre agentes especializados:

1. **Triagem e Roteamento (`supervisor.py`):** Analisa a mensagem do cliente considerando o histórico recente. Caso seja uma saudação ou dúvida geral sobre o assistente, responde diretamente. Caso exija consulta técnica ou operacional, encaminha para a rota correspondente.
2. **Busca Semântica / RAG (`retriever.py`):** Converte manuais em PDF e registros de chamados em Excel em vetores semânticos utilizando embeddings do Hugging Face e índices locais **FAISS**, recuperando apenas os trechos relevantes para cada pergunta.
3. **Execução Especializada (`agents.py`):** Cada agente possui instruções específicas para responder estritamente com base no contexto recuperado, evitando alucinações.

---

## 🧠 Arquitetura do Fluxo (LangGraph)

O fluxo conversacional é orquestrado como uma máquina de estados (`StateGraph`) no **LangGraph**, compartilhando o estado (`query`, `route`, `answer` e `chat_history`) entre os nós:

```text
                    ┌───────────────────┐
                    │   Usuário (UI)    │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │  Supervisor Node  │
                    └─────────┬─────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │ (Saudação/Geral)  │ (Roteamento)      │
          ▼                   ▼                   ▼
     ┌─────────┐    ┌──────────────────┐   ┌───────────────────────┐
     │   END   │    │  Detalhe Técnico │   │ Perguntas e Respostas │
     └─────────┘    └────────┬─────────┘   └───────────┬───────────┘
                             │                         │
                    ┌────────┴─────────┐   ┌───────────┴───────────┐
                    │    Políticas e   │   │        Tickets        │
                    │  Procedimentos   │   │     (Atendimento)     │
                    └────────┬─────────┘   └───────────┬───────────┘
                             │                         │
                             └────────────┬────────────┘
                                          ▼
                                     ┌─────────┐
                                     │   END   │
                                     └─────────┘
```

### Agentes e Bases de Conhecimento

| Rota / Nó | Especialidade | Fonte de Dados (`docs/`) |
| :--- | :--- | :--- |
| `supervisor_node` | Triagem de intenção, saudações e respostas diretas | Contexto da conversa |
| `detalhe_tecnico_node` | Especificações técnicas, instalação, manutenção e falhas | `Manual Tecnico de Produtos.pdf` |
| `perguntas_e_respostas_node` | Dúvidas operacionais comuns e perguntas frequentes | `Perguntas Frequentes.pdf` |
| `politicas_e_procedimentos_node` | Garantia, horários de atendimento, prazos de SLA e regras | `Politicas e Procedimentos.pdf` |
| `tickets_node` | Status, responsável e detalhes de chamados abertos | `Tickets.xlsx` |

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python 3.12+
* **Orquestração de Agentes:** LangGraph & LangChain (`langchain-core`, `langchain-community`)
* **Modelo de Linguagem (LLM):** Google Gemini (`langchain-google-genai`)
* **Embeddings & Vector Store:** Hugging Face (`langchain-huggingface` / `sentence-transformers`) e FAISS (`faiss-cpu`)
* **Processamento de Documentos:** PyPDF e Pandas / OpenPyXL
* **Interface Web:** Streamlit

---

## 📂 Estrutura do Projeto

```text
IA_Assistant/
├── docs/                                # Bases de conhecimento originais
│   ├── Manual Tecnico de Produtos.pdf
│   ├── Perguntas Frequentes.pdf
│   ├── Politicas e Procedimentos.pdf
│   └── Tickets.xlsx
├── src/                                 # Código-fonte da aplicação
│   ├── agents.py                        # Definição do State e dos agentes especialistas
│   ├── app.py                           # Interface de chat em Streamlit
│   ├── config.py                        # Configuração do LLM (Gemini) e utilitários
│   ├── retriever.py                     # Pipeline de leitura, chunking e indexação FAISS
│   ├── supervisor.py                    # Agente roteador de intenções
│   └── workflow.py                      # Construção e compilação do grafo no LangGraph
├── vectorstores/                        # Índices FAISS gerados localmente
├── .env                                 # Variáveis de ambiente (não versionado)
└── pyproject.toml                       # Dependências do projeto
```

---

## 🚀 Como Executar Localmente

### 1. Pré-requisitos
* Python 3.12 ou superior instalado
* Uma chave de API válida do **Google AI Studio (Gemini)**

### 2. Clonar o repositório e ativar o ambiente virtual

```bash
git clone <url-do-seu-repositorio>
cd IA_Assistant

# Criar e ativar o ambiente virtual (Windows PowerShell)
python -m venv .venv
.\.venv\Scripts\activate
```

### 3. Instalar as dependências

```bash
pip install streamlit langgraph langchain-core langchain-community langchain-google-genai langchain-huggingface langchain-text-splitters sentence-transformers faiss-cpu pypdf pandas openpyxl python-dotenv
```
*(Caso utilize Poetry, basta rodar `poetry install` na raiz do projeto).*

### 4. Configurar variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto (`IA_Assistant/.env`) e adicione sua chave da API do Google:

```env
GOOGLE_API_KEY=sua_chave_api_do_google_aqui
```

### 5. Iniciar a aplicação Streamlit

A partir da pasta raiz do projeto, execute:

```bash
streamlit run src/app.py
```

A interface ficará disponível no navegador em `http://localhost:8501`. Na primeira execução, os documentos da pasta `docs/` serão processados e salvos automaticamente em `vectorstores/`.

---

## 💬 Exemplos de Perguntas para Teste

* **Saudação (Supervisor):** *"Olá! Tudo bem? Como você pode me ajudar?"*
* **FAQ (`perguntas_e_respostas`):** *"Por que o compressor está mais barulhento que o normal?"*
* **Manual Técnico (`detalhe_tecnico`):** *"Qual a frequência de manutenção preventiva do manômetro e do sensor de nível?"*
* **Políticas (`politicas_e_procedimentos`):** *"Quais são as condições de garantia e prazos de atendimento?"*
* **Chamados (`tickets`):** *"Qual o status atual do ticket 001?"*

---

## 👨‍💻 Autor

Desenvolvido por **Tiago Aiub** — Projeto prático desenvolvido durante a trilha de formação em Inteligência Artificial (Preditiva Analytics).

* **LinkedIn:** [linkedin.com/in/tiago-aiub](https://www.linkedin.com/in/tiago-aiub/)
* **Portfólio:** [tiagoaiub.github.io](https://tiagoaiub.github.io/)