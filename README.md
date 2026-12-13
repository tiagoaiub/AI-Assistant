# 🤖 Assistente Virtual Multiagente — Industech

Projeto guiado da Formação em Inteligência Artificial da **Preditiva Analytics**. O app simula o atendimento de uma empresa de equipamentos industriais: recebe uma pergunta no chat e usa um agente supervisor para decidir se responde diretamente ou encaminha a consulta a um especialista. Os especialistas usam RAG (recuperação de informações para apoiar a resposta) com documentos em PDF e uma planilha de chamados.

---

## 🎯 Visão Geral

O projeto simula o atendimento virtual da **Industech**, uma empresa do setor de equipamentos e produtos industriais. Em vez de depender de um único prompt genérico, a solução divide responsabilidades entre agentes especializados:

1. **Triagem e Roteamento (`supervisor.py`):** Analisa a mensagem do cliente considerando o histórico recente. Caso seja uma saudação ou dúvida geral sobre o assistente, responde diretamente. Caso exija consulta técnica ou operacional, encaminha para a rota correspondente.
2. **Busca Semântica / RAG (`retriever.py`):** Converte manuais em PDF e registros de chamados em Excel em vetores semânticos utilizando embeddings do Hugging Face e índices locais **FAISS**, recuperando apenas os trechos relevantes para cada pergunta.
3. **Execução Especializada (`agents.py`):** Cada agente recebe instruções e trechos recuperados da base para elaborar a resposta.

---

## 🧠 Arquitetura do Fluxo (LangGraph)

O fluxo conversacional é orquestrado como uma máquina de estados (`StateGraph`) no **LangGraph**, compartilhando o estado (`query`, `route`, `answer` e `chat_history`) entre os nós:

```text
Pergunta no chat → Supervisor
                   ├─ Resposta direta
                   ├─ Detalhe técnico
                   ├─ Perguntas frequentes
                   ├─ Políticas e procedimentos
                   └─ Chamados

Cada rota especializada consulta sua base e devolve a resposta ao chat.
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
AI-Assistant/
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
├── pyproject.toml                       # Dependências do projeto
└── poetry.lock                          # Versões registradas das dependências
```

---

## 🚀 Como Executar Localmente

Pré-requisitos: Git, Python 3.12 ou superior (abaixo de 4.0), [Poetry](https://python-poetry.org/docs/#installation) e uma chave do Google AI Studio (Gemini).

Clone o repositório e instale as dependências:

```bash
git clone https://github.com/tiagoaiub/AI-Assistant.git
cd AI-Assistant
poetry install --no-root
```

Crie um arquivo `.env` na raiz do repositório e adicione sua chave:

```env
GOOGLE_API_KEY=sua_chave_api_do_google_aqui
```

Na mesma pasta, inicie o app:

```bash
poetry run streamlit run src/app.py
```

Abra `http://localhost:8501`. Na inicialização, o app processa as bases de `docs/` e grava os índices em `vectorstores/`. O `.env` e os índices ficam fora do Git.

---

## 💬 Como Demonstrar

Faça uma pergunta sobre manutenção preventiva e observe a legenda **Agente acionado** abaixo da resposta. A legenda mostra a rota escolhida pelo supervisor.

### Outras perguntas para experimentar

* **Saudação (Supervisor):** *"Olá! Tudo bem? Como você pode me ajudar?"*
* **FAQ (`perguntas_e_respostas`):** *"Por que o compressor está mais barulhento que o normal?"*
* **Manual Técnico (`detalhe_tecnico`):** *"Qual a frequência de manutenção preventiva do manômetro e do sensor de nível?"*
* **Políticas (`politicas_e_procedimentos`):** *"Quais são as condições de garantia e prazos de atendimento?"*
* **Chamados (`tickets`):** *"Qual o status atual do ticket 001?"*

---

## Limites do Projeto

A consulta de chamados usa similaridade entre a pergunta e as linhas da planilha. Ela não faz uma busca exata pelo número do chamado; por isso, confira o ID retornado antes de usar a resposta.

---

## 👨‍💻 Autor

Desenvolvido por **Tiago Aiub** — Projeto prático desenvolvido durante a trilha de formação em Inteligência Artificial (Preditiva Analytics).

* **LinkedIn:** [linkedin.com/in/tiago-aiub](https://www.linkedin.com/in/tiago-aiub/)
* **Portfólio:** [tiagoaiub.github.io](https://tiagoaiub.github.io/)
