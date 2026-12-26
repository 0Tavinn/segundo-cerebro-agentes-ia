# Segundo Cérebro — Agentes de IA

Um caderno de anotações com IA que estuda comigo o tema **agentes de IA**, a partir de fontes que eu mesmo selecionei, montado no Gemini Notebook (antes NotebookLM).

**Notebook compartilhado:** https://notebook.google.com/notebook/1236f752-1558-4a48-8e32-ae7ccbf6f632

Qualquer pessoa com o link pode ver as fontes, fazer perguntas e ver os resultados.

## Tema e objetivo

Quero um segundo cérebro especialista em **agentes de IA** que me ajude a entender, com base em fontes confiáveis, como projetar, avaliar e colocar em produção agentes que usam ferramentas com segurança — para aplicar esse conhecimento nos bootcamps Accenture e Bradesco e nas vagas de desenvolvimento e dados que estou buscando.

Escolhi esse tema porque ele liga o que já concluí (Bootcamp Santander – Dados com Python e IA, com o projeto Data Pilot usando function calling), o que estou estudando agora (Accenture – Python para Análise e Automação de Dados) e o próximo passo já decidido (Bradesco – Agentes de IA).

## Critérios para uma fonte entrar

1. **Autoria reconhecível**: empresa ou pesquisador que constrói agentes de verdade, não conteúdo de opinião sem lastro.
2. **Fonte primária**: o artigo, guia, vídeo ou paper original — não resumo de terceiros.
3. **Mais de um formato**: vídeo para intuição, artigo/guia para método, paper para fundamento.
4. **Sem dado pessoal e compartilhável**: só material público, para o notebook poder ser compartilhado por link.
5. **Poucas e bem escolhidas**: seis fontes que se complementam valem mais que dezenas repetidas.

## Fontes que entraram

As 6 fontes foram adicionadas e processadas no notebook, em três formatos: vídeo, artigo/guia e PDF.

| Fonte | Formato | Por que confio |
|-------|---------|----------------|
| [Andrew Ng on Building AI Agents — Stanford CS329Z](https://www.youtube.com/watch?v=aDHf1r6ZZRA) | Vídeo (YouTube) | Andrew Ng (DeepLearning.AI, Stanford) falando para uma turma de pós-graduação em engenharia de agentes; foco em evals e análise de erros. |
| [Andrew Ng on AI Agents, Coding, and What Developers Should Learn Next](https://www.youtube.com/watch?v=YJ3XMwafk0U) | Vídeo (YouTube) | Mesma autoridade, ângulo prático para desenvolvedores: o que funciona, o que é hype e o que aprender. |
| [Building effective agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) | Artigo | Guia de engenharia de quem constrói agentes em produção; define workflows x agentes e os padrões composáveis. |
| [A Practical Guide to Building AI Agents — OpenAI](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) | Guia | Guia oficial da OpenAI destilado de implantações reais: quando construir um agente, orquestração e guardrails. |
| [What are AI agents? — Google Cloud](https://cloud.google.com/discover/what-are-ai-agents) | Artigo | Definição e taxonomia oficiais do Google Cloud, atualizadas; contraponto às visões de Anthropic e OpenAI. |
| [ReAct: Synergizing Reasoning and Acting in Language Models (arXiv:2210.03629)](https://arxiv.org/pdf/2210.03629) | PDF (paper) | Paper fundador do padrão raciocinar–agir–observar, de Princeton e Google Research, publicado na ICLR 2023. |

## Diretriz de comportamento do notebook

Salva em **Configuração do notebook → Configurar conversas → Personalizado**:

> Comporte-se como um especialista em agentes de IA que ensina um desenvolvedor júnior brasileiro. Responda sempre em português, de forma direta e prática, usando somente as fontes deste notebook. Em cada resposta, cite as fontes usadas e diferencie o que é consenso entre elas do que é opinião de uma só. Quando uma pergunta sair do escopo das fontes, diga isso claramente em vez de completar com conhecimento externo. Prefira exemplos ligados a Python, dados e automação, e termine respostas longas com um próximo passo de estudo ou de prática.

## Conversando com as fontes

Fiz 4 perguntas no chat do notebook. Abaixo, o resumo de cada resposta e as fontes citadas nela — em cada resposta, pelo menos uma citação foi aberta para conferir de qual fonte ela vinha.

### 1. Qual é a diferença entre um workflow e um agente de verdade, e quando vale a pena usar cada um?

Num **workflow**, o desenvolvedor predefine o caminho no código: o LLM e as ferramentas executam os passos e o controle continua com o desenvolvedor. Num **agente de verdade**, o LLM direciona dinamicamente o próprio processo e o uso de ferramentas, num ciclo de raciocínio, ação e feedback do ambiente. Workflows servem para processos previsíveis, estruturados e que exigem consistência, com menor custo e latência e análise de erros mais fácil. Agentes servem para problemas abertos, com passos imprevisíveis, regras manuais impraticáveis ou dados não estruturados e ambíguos. A Anthropic reforça começar simples — chamadas diretas à API, depois workflows — e alerta que agentes trocam custo e latência por desempenho e podem acumular erros em cadeia.

**Fontes citadas:** Anthropic, OpenAI, Google Cloud, Andrew Ng (Stanford) e ReAct (arXiv).

### 2. Quais são os componentes mínimos de um agente e quais padrões de orquestração as fontes recomendam para quem está começando?

O mínimo, segundo a OpenAI, é **Modelo + Ferramentas + Instruções/guardrails**. O Google Cloud acrescenta **Memória** explícita (curta, longa e episódica) e **Persona**; a Anthropic enquadra a base como o **LLM aumentado** (recuperação, ferramentas e memória); e o ReAct adiciona o ciclo pensar–agir–observar. A progressão recomendada para quem começa: começar simples com chamadas diretas à API; um único agente em loop, adicionando ferramentas aos poucos; workflows sequenciais (encadeamento de prompts, roteamento) antes de pensar em multiagentes; só depois padrões como Manager/Orchestrator-Workers ou Triage & Handoffs.

**Fontes citadas:** OpenAI, Google Cloud e Anthropic. O ReAct foi mencionado no texto da resposta, mas o marcador de citação daquele trecho apontava para o Google Cloud — registrado aqui como apareceu.

### 3. Como avaliar se um agente está funcionando bem e quais guardrails devo colocar antes de ele agir sozinho?

Avaliar é contínuo, não um teste estático único: análise de erros disciplinada (Andrew Ng), protótipos rápidos primeiro e depois conjuntos dourados e evals formais, tarefas verificáveis (como código que passa em testes), intervenção humana no início para capturar casos extremos, e só adicionar complexidade se os testes mostrarem ganho real. Guardrails em camadas: classificadores de relevância, segurança e moderação, filtro de dados pessoais, classificação de risco das ferramentas, sandbox determinístico no código (não só instrução no prompt), limite de iterações e condições de parada, e escalonamento para um humano em falhas repetidas ou ações irreversíveis e de alto impacto. A edição de trajetórias do ReAct também foi citada.

**Fontes citadas:** OpenAI, Anthropic, Andrew Ng (Stanford) e ReAct (arXiv).

### 4. Se eu for construir um agente de análise de dados em Python, qual seria um roteiro de estudos e de prática em 4 semanas, segundo as fontes?

A resposta deixou claro que as fontes não trazem um calendário rígido de 30 dias e montou o plano a partir delas: **Semana 1** — LLM aumentado (modelo + instruções + ferramentas, chamadas diretas à API em Python, uma função de consulta de dados como ferramenta); **Semana 2** — workflows estruturados (encadeamento de prompts com validações programáticas); **Semana 3** — loop autônomo ReAct (pensar–agir–observar, com o agente decidindo quando parar); **Semana 4** — guardrails, evals e intervenção humana (limite de iterações, classificador de relevância, gatilhos de escalonamento). Também esclareceu que as fontes não especificam bibliotecas Python de dados como Pandas ou SQLAlchemy — ou seja, não completou com conhecimento externo, como pede a diretriz.

**Fontes citadas:** OpenAI, Anthropic, ReAct (arXiv) e Google Cloud.

## Materiais de estudo gerados no Estúdio

- **Mapa mental** — "Sistemas de Agentes de IA", com os ramos Fundamentos de Design, Padrões de Orquestrações, Abordagem ReAct (Reason + Act), Estrutura de Memória Cognitiva e Segurança e Intervenção Humana: [`materiais/mapa-mental-sistemas-de-agentes-de-ia.png`](materiais/mapa-mental-sistemas-de-agentes-de-ia.png)

![Mapa mental — Sistemas de Agentes de IA](materiais/mapa-mental-sistemas-de-agentes-de-ia.png)

- **Guia de estudos** — "Guia de Estudo: Arquitetura, Desenvolvimento e Avaliação de Agentes de IA", com questionário de avaliação, perguntas de ensaio e glossário: [`materiais/guia-de-estudo-agentes-de-ia.pdf`](materiais/guia-de-estudo-agentes-de-ia.pdf)
- **Slides** — "Arquitetura de Sistemas Agentivos", apresentação de 15 páginas gerada no Estúdio e baixada em PDF: [`materiais/slides-arquitetura-de-sistemas-agentivos.pdf`](materiais/slides-arquitetura-de-sistemas-agentivos.pdf)
- **Evidência do chat com citações** — capturas das 4 respostas no chat do notebook, com os marcadores de citação visíveis, em [`prints/`](prints/): [resposta 1](prints/chat-resposta-1-workflow-vs-agente.pdf), [resposta 2](prints/chat-resposta-2-componentes-e-orquestracao.pdf), [resposta 3](prints/chat-resposta-3-avaliacao-e-guardrails.pdf) e [resposta 4](prints/chat-resposta-4-roteiro-4-semanas.pdf).

## O que aprendi com o segundo cérebro

A lição que atravessa as fontes é começar simples e só adicionar autonomia quando ela se paga: primeiro uma chamada direta à API, depois um workflow previsível, e agente de verdade só quando o problema é aberto demais para um caminho fixo. A segunda lição é que avaliar não é uma etapa final: análise de erros e evals são o que separa um agente que funciona de uma demonstração bonita. E guardrail de verdade mora no código — limite de iterações, sandbox, escalonamento para humano —, não só numa instrução bem escrita no prompt.

## Arquivos deste repositório

- `README.md` — este documento.
- `objetivo-e-fontes.md` — bloco de notas inicial do projeto: objetivo, critérios de seleção, fontes e diretriz, escritos antes de abrir a ferramenta.
- `materiais/` — mapa mental em PNG, guia de estudos e slides em PDF, baixados do Estúdio do Gemini Notebook.
- `prints/` — evidência do chat do notebook com os marcadores de citação.
