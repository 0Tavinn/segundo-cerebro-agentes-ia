# Segundo Cérebro — Agentes de IA

Um caderno de anotações com IA que estuda comigo o tema **agentes de IA**, a partir de fontes que eu mesmo selecionei, montado no Gemini Notebook (antes NotebookLM).

> **Status:** em construção. O objetivo, os critérios e as fontes já estão definidos e documentados neste repositório. O notebook, as respostas com citações e os materiais do Estúdio serão adicionados aqui assim que forem gerados.

## Tema e objetivo

Quero um segundo cérebro especialista em **agentes de IA** que me ajude a entender, com base em fontes confiáveis, como projetar, avaliar e colocar em produção agentes que usam ferramentas com segurança — para aplicar esse conhecimento nos bootcamps Accenture e Bradesco e nas vagas de desenvolvimento e dados que estou buscando.

Escolhi esse tema porque ele liga o que já concluí (Bootcamp Santander – Dados com Python e IA, com o projeto Data Pilot usando function calling), o que estou estudando agora (Accenture – Python para Análise e Automação de Dados) e o próximo passo já decidido (Bradesco – Agentes de IA).

## Critérios para uma fonte entrar

1. **Autoria reconhecível**: empresa ou pesquisador que constrói agentes de verdade, não conteúdo de opinião sem lastro.
2. **Fonte primária**: o artigo, guia, vídeo ou paper original — não resumo de terceiros.
3. **Mais de um formato**: vídeo para intuição, artigo/guia para método, paper para fundamento.
4. **Sem dado pessoal e compartilhável**: só material público, para o notebook poder ser compartilhado por link.
5. **Poucas e bem escolhidas**: seis fontes que se complementam valem mais que dezenas repetidas.

## Fontes selecionadas

| Fonte | Formato | Por que confio |
|-------|---------|----------------|
| [Andrew Ng on Building AI Agents — Stanford CS329Z](https://www.youtube.com/watch?v=aDHf1r6ZZRA) | Vídeo (YouTube) | Andrew Ng (DeepLearning.AI, Stanford) falando para uma turma de pós-graduação em engenharia de agentes; foco em evals e análise de erros. |
| [Andrew Ng on AI Agents, Coding, and What Developers Should Learn Next](https://www.youtube.com/watch?v=YJ3XMwafk0U) | Vídeo (YouTube) | Mesma autoridade, ângulo prático para desenvolvedores: o que funciona, o que é hype e o que aprender. |
| [Building effective agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) | Artigo | Guia de engenharia de quem constrói agentes em produção; define workflows x agentes e os padrões composáveis. |
| [A Practical Guide to Building AI Agents — OpenAI](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/) | Guia | Guia oficial da OpenAI destilado de implantações reais: quando construir um agente, orquestração e guardrails. |
| [What are AI agents? — Google Cloud](https://cloud.google.com/discover/what-are-ai-agents) | Artigo | Definição e taxonomia oficiais do Google Cloud, atualizadas; contraponto às visões de Anthropic e OpenAI. |
| [ReAct: Synergizing Reasoning and Acting in Language Models (arXiv:2210.03629)](https://arxiv.org/pdf/2210.03629) | PDF (paper) | Paper fundador do padrão raciocinar–agir–observar, de Princeton e Google Research, publicado na ICLR 2023. |

## Diretriz de comportamento do notebook

> Comporte-se como um especialista em agentes de IA que ensina um desenvolvedor júnior brasileiro. Responda sempre em português, de forma direta e prática, usando somente as fontes deste notebook. Em cada resposta, cite as fontes usadas e diferencie o que é consenso entre elas do que é opinião de uma só. Quando uma pergunta sair do escopo das fontes, diga isso claramente em vez de completar com conhecimento externo. Prefira exemplos ligados a Python, dados e automação, e termine respostas longas com um próximo passo de estudo ou de prática.

## Perguntas para conversar com as fontes

1. Qual é a diferença entre um workflow e um agente de verdade, e quando vale a pena usar cada um?
2. Quais são os componentes mínimos de um agente e quais padrões de orquestração as fontes recomendam para quem está começando?
3. Como avaliar se um agente está funcionando bem e quais guardrails devo colocar antes de ele agir sozinho?
4. Se eu for construir um agente de análise de dados em Python, qual seria um roteiro de estudos e de prática em 4 semanas, segundo as fontes?

As respostas, com as fontes citadas em cada uma, entram nesta seção quando o notebook for gerado.

## Materiais de estudo

Mapa mental, guia de estudos e slides gerados no Estúdio do Gemini Notebook serão publicados na pasta `materiais/`, junto com prints do chat mostrando as citações em `prints/`.

## Notebook compartilhado

O link do notebook no Gemini Notebook será adicionado aqui assim que ele for criado e compartilhado.

## Arquivos deste repositório

- `README.md` — este documento.
- `objetivo-e-fontes.md` — bloco de notas inicial do projeto: objetivo, critérios de seleção, fontes e diretriz, escritos antes de abrir a ferramenta.
