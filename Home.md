# FlexGenPrompter

## Descrição
O FlexGenPrompter é uma aplicação web que atua como uma plataforma de benchmarking para técnicas de Engenharia de Prompt estruturadas em fluxos de grafo. Projetada para pesquisadores de IA e profissionais que buscam otimizar o uso de LLMs, a ferramenta permite avaliar e comparar a eficácia de instruções complexas em cenários reais. A plataforma se destaca pela flexibilidade: o usuário pode adicionar datasets de domínios específicos, selecionar qual modelo da família GPT será utilizado e definir o tamanho exato da amostra de teste. Além disso, o FlexGenPrompter oferece total liberdade para customizar as instruções textuais de cada técnica e escolher quais estratégias serão avaliadas, garantindo uma análise detalhada sobre o desempenho dos modelos frente a diferentes abordagens de prompting, seja para fins acadêmicos ou soluções corporativas.

## Visão do Projeto


### Cenário Positivo 1
A pesquisadora Ana está investigando como diferentes personas influenciam a qualidade de respostas em um dataset médico. Ela acessa o FlexGenPrompter e faz o upload de seu dataset específico de "Triagem de Sintomas". Ela seleciona a técnica de "Chain of Thought" (Cadeia de Pensamento) já disponível na biblioteca de fluxos da aplicação. Em seguida, ela configura o teste para rodar em uma amostra de 10% do dataset (para economizar tokens do GPT-4) e customiza as instruções textuais da técnica, alterando o comando do sistema para "Aja como um cardiologista sênior". Ao final, ela compara os resultados gerados com uma rodada anterior onde a instrução era "Aja como um clínico geral", validando sua hipótese rapidamente.

### Cenário Positivo 2
Roberto, um engenheiro de dados em uma empresa de varejo, precisa definir qual modelo é mais custo-efetivo para resumir reclamações de clientes: o GPT-3.5 ou o GPT-4. Ele usa o FlexGenPrompter para selecionar um fluxo de "Resumização" padrão. Ele executa o mesmo experimento duas vezes: na primeira, seleciona o modelo GPT-3.5; na segunda, o GPT-4, mantendo as instruções textuais idênticas. A ferramenta processa as filas e apresenta as saídas. Roberto exporta os resultados e percebe que, para essa tarefa simples, o modelo mais barato oferece desempenho equivalente, decidindo assim a estratégia da empresa.

### Cenário Negativo 1
Carla, uma desenvolvedora avançada de IA, leu um artigo recente sobre uma técnica nova chamada "Graph of Thoughts" que exige uma estrutura de grafo muito específica, com três nós de divergência seguidos de um nó de convergência e auto-crítica. Ela acessa o FlexGenPrompter esperando desenhar esse novo fluxo visualmente ou importá-lo facilmente. Ela consegue editar os textos das técnicas existentes (como "Tree of Thoughts"), mas percebe que a aplicação não oferece uma interface para adicionar novos nós estruturais ou alterar a topologia do grafo via frontend. Ela entende que, para implementar uma estrutura de fluxo inédita, precisaria atuar diretamente no código-fonte da aplicação, o que foge do escopo de uso rápido da ferramenta web.

### Cenário Negativo 2
O cientista de dados João executa um benchmark complexo comparando três técnicas de engenharia de prompt. Após a conclusão das gerações, ele busca na interface do FlexGenPrompter um painel com métricas automáticas detalhadas, como pontuação BLEU, ROUGE, Perplexidade ou Similaridade de Cosseno com o ground truth. Ele descobre que a ferramenta foca primordialmente na orquestração da geração e oferece uma quantidade reduzida de métricas nativas (talvez apenas a taxa de sucesso da execução ou contagem de tokens). Para realizar a análise estatística profunda que desejava, João precisa exportar os dados brutos e rodar um script externo de avaliação.

## Documentação Técnica do Projeto

### Especificação de Requisitos Funcionais

* [RF01] O sistema deve permitir que o usuário realize o upload e o gerenciamento de novos datasets de domínios específicos para uso nos testes.

* [RF02] O sistema deve permitir que o usuário selecione uma ou mais técnicas de engenharia de prompt (estruturadas previamente em fluxos de grafo) para serem avaliadas.

* [RF03] O sistema deve permitir que o usuário selecione o modelo de linguagem (LLM) alvo (ex: GPT-3.5, GPT-4) para a execução do experimento.

* [RF04] O sistema deve permitir que o usuário defina a quantidade exata de amostras (amostragem) do dataset que será processada no experimento.

* [RF05] O sistema deve permitir que o usuário customize as instruções textuais (conteúdo dos nós do grafo) das técnicas selecionadas, sem alterar a estrutura do fluxo.

* [RF06] O sistema deve permitir que o usuário inicie a execução dos experimentos, enviando o processamento para uma fila de tarefas assíncronas (background worker).

* [RF07] O sistema deve permitir que o usuário monitore o status do experimento em tempo real (ex: Pendente, Processando, Concluído, Falha).

* [RF08] O sistema deve permitir que o usuário visualize os textos gerados pelo modelo para cada entrada do dataset processada.

* [RF09] O sistema deve permitir que o usuário compare visualmente as saídas geradas por diferentes configurações (técnicas ou modelos) aplicadas ao mesmo dataset.

### Especificação de Requisitos Não Funcionais

* [RNF01] - Assincronismo: O sistema deve executar todas as tarefas de geração de texto e comunicação com APIs externas em segundo plano (background tasks), utilizando filas de mensagens (via Celery e Redis), para garantir que a interface do usuário permaneça responsiva durante o processamento de datasets longos.

* [RNF02] - Portabilidade: O sistema deve ser empacotável e executável através de containers (Docker e Docker Compose), garantindo que o ambiente de execução (dependências, banco de dados e broker) seja consistente entre diferentes sistemas operacionais (Windows, Linux, macOS).

* [RNF03] - Segurança de Credenciais: O sistema não deve armazenar chaves de acesso a APIs (ex: OpenAI API Key) diretamente no código-fonte. Estas devem ser gerenciadas através de variáveis de ambiente ou arquivos de configuração seguros (.env), garantindo que não sejam expostas em repositórios públicos.

* [RNF04] - Modularidade: A lógica de negócio principal (geração de prompts e grafos) deve estar desacoplada do framework web, residindo em uma biblioteca interna (flexgenprompterlib), facilitando a manutenção e permitindo o uso dos algoritmos via linha de comando (experiment.py) sem dependência direta da interface web.

* [RNF05] - Stack Tecnológico: O backend da aplicação deve ser desenvolvido em linguagem Python, utilizando o framework Django para a camada web e PostgreSQL (ou SQLite para desenvolvimento) para persistência de dados.

* [RNF06] - Tolerância a Falhas de Conexão: O sistema deve ser capaz de lidar com interrupções temporárias na conexão com o Message Broker (Redis) ou com as APIs de LLM, registrando o erro nos logs sem causar o fechamento abrupto (crash) da aplicação principal.

### Estrutura de Diretórios e arquivos

```
flex-gen-prompter/
├── core/
│   ├── migrations/         # Histórico de alterações do esquema do banco de dados (Django)
│   ├── admin.py            # Configuração da interface administrativa do Django
│   ├── apps.py             # Configuração da aplicação 'core'
│   ├── models.py           # Definição das classes de dados (Experimentos, Datasets, Prompts)
│   ├── tasks.py            # Definição das tarefas assíncronas executadas pelo Celery
│   ├── views.py            # Lógica das requisições Web e renderização de templates
│   └── ...
│
├── examples/               # Exemplos de uso e scripts de demonstração
│   └── ...                 # Scripts auxiliares para entender o funcionamento da lib
│
├── flexgenprompter/        # Diretório de configuração principal do projeto Django
│   ├── __init__.py         # Inicializador do pacote
│   ├── asgi.py             # Configuração para servidores assíncronos
│   ├── celery.py           # Configuração da instância e broker do Celery
│   ├── settings.py         # Configurações globais (DB, Apps instalados, Variáveis de ambiente)
│   ├── urls.py             # Roteamento de URLs do projeto
│   └── wsgi.py             # Configuração para servidores WSGI (implantação padrão)
│
├── flexgenprompterlib/     # Biblioteca interna com a lógica de negócio ("Core Logic")
│   ├── datasets/           # Lógica de processamento e normalização de datasets para entrada
│   ├── interfaces/         # Contratos e classes abstratas que definem a estrutura dos componentes
│   ├── metrics/            # Implementação dos algoritmos de avaliação e métricas de desempenho
│   ├── techniques/         # Implementação das técnicas de prompting e estruturas de grafos
│   └── __init__.py         # Inicializador do pacote da biblioteca
│
├── static/                 # Arquivos estáticos servidos pelo Frontend
│   ├── css/                # Folhas de estilo
│   ├── js/                 # Scripts JavaScript para interatividade no navegador
│   └── img/                # Imagens e ícones
│
├── .gitignore              # Arquivos ignorados pelo controle de versão Git
├── Dockerfile              # Receita para construção da imagem Docker da aplicação
├── docker-compose.yaml     # Orquestração dos serviços (App Web + Redis + Banco de Dados)
├── experiment.py           # Script para execução de experimentos via linha de comando (CLI)
├── manage.py               # Utilitário de linha de comando do Django (ponto de entrada)
├── pyproject.toml          # Configuração de ferramentas de build (ex: Black, Ruff)
├── requirements.txt        # Lista de dependências Python necessárias para o projeto
└── uv.lock                 # Arquivo de bloqueio de versões (gerenciado pelo UV/Pip)
```

## Manual de Utilização para Usuários Contemplados


```
{ 
  Guia de Instruções:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para [Tarefa 1: Execução Simplificada com Docker] faça:
  
  Passo 1: Inicie o ambiente.
      >>> Se for a primeira execução (construção dos containers):
      Comando: docker compose up --build -d
      
      >>> Se já houver executado anteriormente (apenas iniciar):
      Comando: docker compose up -d

  Exceções ou potenciais problemas:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Se [O Docker não estiver ativo]
     {
     É porque: O serviço do Docker Desktop ou Engine não foi iniciado no sistema operacional. Inicie-o antes de rodar os comandos.
     } 
}
```


```
{ 
  Guia de Instruções:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para [Tarefa 2: Execução Manual sem Docker (Ambiente Local)] faça:
  
  Passo 1: Crie um ambiente virtual Python (venv).
      Comando: python -m venv env

  Passo 2: Inicialize o ambiente venv.
      Comando: source ./env/bin/activate

  Passo 3: Instale as dependências do projeto.
      Comando: pip install -r requirements.txt

  Passo 4: Crie as tabelas do banco de dados.
      Comando: python manage.py migrate

  Passo 5: Instale e inicie o servidor Redis.
      >>> Opção A: Windows (via WSL) ou Linux
          1. Atualize os pacotes: sudo apt update
          2. Instale o Redis: sudo apt install redis-server
          3. Verifique a instalação: redis-server --version
          4. Inicie o servidor: sudo service redis-server start
      
      >>> Opção B: macOS
          1. Instale o Redis: brew install redis
          2. Inicie o servidor: brew services start redis

  Passo 6: Execute o worker do Celery (em um terminal separado com a venv ativa).
      Comando: celery -A flexgenprompter.celery worker -l info -P gevent

  Passo 7: Execute a aplicação web (em um terminal separado com a venv ativa).
      Comando: python manage.py runserver

  Exceções ou potenciais problemas:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Se [Você estiver no Windows e o comando do Redis não funcionar]
     {
     É porque: O Redis nativo não suporta Windows diretamente. É estritamente necessário utilizar o WSL (Windows Subsystem for Linux) para seguir os passos da Opção A.
     } 
}
```
