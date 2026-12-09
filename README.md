# Fabio Borges

## Sobre Mim
Arquiteto de Soluções, estudando e construindo sistemas com agentes de IA. Me interessam arquiteturas com decisões documentadas, controle de acesso e intervenção humana onde o risco pede.

## Projetos em Destaque

### [Políticas Bytebank: atendimento com agentes de IA](https://github.com/fabiopborges/lab-bytebank)

**Motivação:** respostas bancárias rápidas e consistentes, sem o risco de um LLM inventar regras.

**Problema resolvido:** responde pelas políticas de um banco fictício citando a fonte, respeita o nível de acesso e não aprova crédito nem fraude sem uma pessoa.

**Desafios técnicos:**
- Dizer "não encontrei" quando a busca sempre devolve algum trecho.
- Filtrar o que cada perfil pode ver antes de qualquer envio ao LLM.
- Perceber que palavras-chave sozinhas não detectam pedidos sensíveis.

**Resultado preliminar:** 8 de 8 respostas corretas com RAG, contra 2 de 8 sem ele (uma rodada, amostra pequena, com um LLM como juiz).

**Tecnologias:** Python, LangGraph, LangChain, ChromaDB, Gemini, Gradio.

## Contato
- GitHub: [github.com/fabiopborges](https://github.com/fabiopborges)
