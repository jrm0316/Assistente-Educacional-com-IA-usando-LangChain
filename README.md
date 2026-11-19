# Engenharia de Prompts com Controle de Saída — LLM + LangChain

Projeto desenvolvido em **Python**, utilizando **LangChain**, **PromptTemplate**, **LCEL (LangChain Expression Language)** e **Groq API** para gerar explicações educacionais organizadas a partir de instruções definidas pelo desenvolvedor.

O objetivo é demonstrar como a engenharia de prompts pode orientar o formato e o conteúdo das respostas de um modelo de linguagem (LLM), utilizando uma estrutura reutilizável.

## Objetivo do projeto

Demonstrar a construção de uma cadeia de execução com LangChain, conectando um prompt parametrizado a um modelo de linguagem.

A aplicação recebe um tema definido no código e solicita uma explicação organizada em quatro seções:

1. Definição simples
2. Para que serve
3. Exemplo prático
4. Quando usar

Essa abordagem facilita a padronização de respostas e pode servir como base para aplicações educacionais e sistemas que utilizam LLMs.

## Funcionalidades

- Geração de explicações educacionais com IA.
- Definição dinâmica do tema por meio de uma variável.
- Utilização de `PromptTemplate` para estruturar as instruções.
- Encadeamento de componentes utilizando LCEL.
- Integração com um modelo de linguagem disponibilizado pela Groq.
- Exibição das respostas diretamente no terminal.
- Configuração da chave de API por variável de ambiente.

## Tecnologias utilizadas

- Python 3.12
- LangChain Core
- LangChain Groq
- LCEL (LangChain Expression Language)
- PromptTemplate
- Groq API
- Modelo `openai/gpt-oss-120b`
- Python Dotenv
- Prompt Engineering

## Estrutura do projeto

```text
Engenharia-de-Prompts-com-Controle-de-Saida-LLM-LangChain/
│
├── nivel3_primeiroExemplo_OK.py    # Código principal
├── README.md                       # Documentação
└── .env                            # Chave da Groq (arquivo local)
```

O ambiente virtual `.venv` é criado localmente durante a configuração.

**Atenção:** o arquivo `.env` contém informações sensíveis e não deve ser enviado ao GitHub.

## Como funciona

A aplicação utiliza um `PromptTemplate` para definir as instruções que serão enviadas ao modelo.

### 1. Configuração do modelo

```python
from dotenv import load_dotenv
from langchain_groq import ChatGroq

load_dotenv()

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

O modelo é acessado por meio da Groq API, utilizando a chave carregada do arquivo `.env`.

### 2. Definição do PromptTemplate

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    input_variables=["tema"],
    template="""
Explique o tema abaixo seguindo esta estrutura:

- Definição simples
- Para que serve
- Exemplo prático
- Quando usar

Tema: {tema}
"""
)
```

A variável `{tema}` permite reutilizar o mesmo prompt para diferentes assuntos.

### 3. Construção da cadeia com LCEL

```python
chain = prompt | llm
```

O operador `|` conecta o `PromptTemplate` ao modelo de linguagem.

O LangChain executa os componentes em sequência:

1. Recebe os valores das variáveis.
2. Preenche o template.
3. Envia o prompt formatado ao modelo.
4. Retorna a resposta gerada.

### 4. Execução da cadeia

```python
resposta = chain.invoke({
    "tema": "Python"
})

print(resposta.content)
```

O programa gera uma explicação sobre Python e exibe o conteúdo no terminal.

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/jrm0316/Engenharia-de-Prompts-com-Controle-de-Saida-LLM-LangChain.git
```

Entre na pasta:

```bash
cd Engenharia-de-Prompts-com-Controle-de-Saida-LLM-LangChain
```

### 2. Criar o ambiente virtual

Recomenda-se utilizar Python 3.12.

No Windows, execute:

```powershell
py -3.12 -m venv .venv
```

Ative o ambiente virtual:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Instalar as dependências

```powershell
python -m pip install langchain-groq langchain-core python-dotenv
```

### 4. Configurar a chave da Groq

Crie um arquivo `.env` na raiz do projeto:

```env
GROQ_API_KEY=sua_chave_da_api_aqui
```

A chave pode ser obtida no [Groq Console](https://console.groq.com/).

### 5. Executar o programa

```powershell
python .\nivel3_primeiroExemplo_OK.py
```

O programa enviará o prompt ao modelo de linguagem e exibirá a explicação no terminal.

É necessária uma conexão com a internet e uma chave válida para acessar a Groq API.

## Testes realizados

Foram realizados dois testes de execução do projeto.

### Teste 1 — Prompt original

**Tema:** Python

A IA gerou uma resposta contendo as quatro seções solicitadas:

- Definição simples
- Para que serve
- Exemplo prático
- Quando usar

Entretanto, também reproduziu comentários explicativos que estavam inseridos no texto do prompt.

**Resultado:** execução bem-sucedida, com necessidade de ajuste na formatação do prompt.

### Teste 2 — Prompt revisado

Os comentários desnecessários foram removidos do `PromptTemplate`, mantendo a estrutura original.

A IA gerou uma explicação sobre Python com:

- Definição da linguagem.
- Exemplos de aplicações.
- Código Python demonstrando o cálculo de fatorial.
- Orientações sobre quando utilizar a linguagem.

A resposta manteve as quatro seções solicitadas e não reproduziu os comentários indesejados.

**Resultado:** execução bem-sucedida.

Os testes demonstraram que alterações nas instruções do prompt influenciam diretamente a organização do conteúdo gerado.

## Alterando o tema

Para gerar explicações sobre outros assuntos, basta modificar o valor enviado à cadeia:

```python
resposta = chain.invoke({
    "tema": "APIs REST"
})
```

Outros exemplos de temas:

- Programação Orientada a Objetos
- SQL
- Docker
- Inteligência Artificial
- Estruturas de Dados
- FastAPI

A estrutura do `PromptTemplate` pode ser reutilizada sem necessidade de modificar a lógica da cadeia.

## Conceitos demonstrados

### Prompt Engineering

Definição de instruções que orientam o comportamento do modelo de linguagem, incluindo o conteúdo e a organização esperada da resposta.

### PromptTemplate

Componente do LangChain que permite criar prompts parametrizados e reutilizáveis.

### LCEL

Sintaxe do LangChain utilizada para conectar componentes em uma sequência de execução.

Neste projeto:

```python
chain = prompt | llm
```

### Controle de saída

A aplicação utiliza instruções para orientar a organização da resposta em quatro seções.

Esse controle é baseado no prompt e **não representa uma garantia absoluta de formato**. O projeto ainda não implementa validação estruturada da resposta.

## Limitações atuais

- O tema é definido diretamente no código.
- Não existe entrada interativa pelo terminal.
- A aplicação não possui interface gráfica ou web.
- As respostas não são armazenadas automaticamente.
- Não há validação rígida do formato retornado.
- O sistema depende da disponibilidade da Groq API.
- O conteúdo gerado pelo modelo pode conter imprecisões.

## Possíveis melhorias futuras

- Entrada interativa de temas pelo terminal.
- Salvamento automático das respostas em arquivos.
- Geração de respostas estruturadas em JSON.
- Validação de saída com Pydantic.
- Exposição das funcionalidades por meio de uma API FastAPI.
- Desenvolvimento de uma interface web.
- Implementação de testes automatizados.

Essas funcionalidades são possibilidades de evolução e não fazem parte da implementação atual.

## Relevância técnica

Este projeto demonstra conhecimentos práticos em:

- Integração de aplicações Python com modelos de linguagem.
- Construção de prompts parametrizados.
- Utilização de LCEL para composição de componentes.
- Organização de respostas por meio de instruções.
- Configuração de credenciais por variáveis de ambiente.

Esses conceitos podem ser aplicados como fundamentos para o desenvolvimento de sistemas backend com Inteligência Artificial.

## Autor

**Juliano Rodrigues Madeira**

Projeto desenvolvido para estudo e aplicação prática de Python, LangChain, LCEL e Engenharia de Prompts.

GitHub: [jrm0316](https://github.com/jrm0316)
