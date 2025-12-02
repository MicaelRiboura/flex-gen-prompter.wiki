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

## Manual de Utilização para Usuários Contemplados
