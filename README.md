# Observabilidade-Inteligente-Monitoramento-com-RAG-MCP-e-Agente-de-IA

## Sumário
- [1.1 Descrição do Problema e da Solução](#11-descrição-do-problema-e-da-solução)
- [1.2 Arquitetura e Principais Nós](#12-arquitetura-e-principais-nós)
- [1.3 Tecnologias, Modelos de IA, Integrações e Fontes de Conhecimento](#13-tecnologias-modelos-de-ia-integrações-e-fontes-de-conhecimento)
- [1.4 Instruções de Configuração e Execução do Workflow](#14-instruções-de-configuração-e-execução-do-workflow)
- [2.0 Evidências de Funcionamento](#20-evidências-de-funcionamento)
  - [2.1 Roteiro de Testes](#21-roteiro-de-testes)
  - [2.2 Indicadores para Avaliar o Funcionamento](#22-indicadores-para-avaliar-o-funcionamento)
  - [2.3 Orientações de Segurança para Credenciais, Dados e Integrações](#23-orientações-de-segurança-para-credenciais-dados-e-integrações)
  - [2.4 Fontes de Pesquisa](#24-fontes-de-pesquisa)

## 1.1 Descrição do Problema e da Solução
As informações de RH ficam espalhadas entre planilhas, documentos e agenda, e consultar cada uma depende do atendimento manual. A solução é um agente no Telegram que confere o ID do colaborador, consulta as planilhas e a base vetorial de normas, agenda reuniões depois da confirmação do usuário, classifica cada atendimento, grava um registro da execução e envia as falhas para um fluxo de erro separado.

Link Youtube: https://youtu.be/9uI0SF0ldjE

## 1.2 Arquitetura e Principais Nós
O workflow tem quatro blocos: Automação n8n RH (atendimento), RAG + Embeddings (ingestão do PDF), MCP Servidor RH (busca publicada por MCP) e Fluxo de Erro RH (workflow separado, definido em Settings, Error Workflow). Os nós e suas configurações estão no Quadro 1. O caminho de uma pergunta é: Telegram Trigger, AI Agent, ferramenta escolhida (Sheets, Calendar, Supabase ou MCP Client), Create a row para o log e Send a text message para a resposta.

## 1.3 Tecnologias, Modelos de IA, Integrações e Fontes de Conhecimento
• Orquestração: n8n em Docker, com ngrok para expor o webhook do Telegram.
• Modelos de IA: Google Gemini como modelo de chat do agente e gemini-embedding-001 para embeddings (3072 dimensões).
• Base vetorial e banco: Supabase (PostgreSQL com pgvector) para a tabela de conhecimento e a tabela de logs; PostgreSQL para a memória do agente.
• Protocolo: Model Context Protocol, com servidor e cliente no n8n.
• Integrações: Telegram Bot API, Google Sheets, Google Calendar e Gmail.
• Fonte de conhecimento: documento corporativo fictício Código de Conduta e Normas Internas (GS Observability & RH), em PDF, que cobre regime presencial, vestimenta, crachá e equipamentos de proteção.

## 1.4 Instruções de Configuração e Execução do Workflow
• Passo 1: subir o ambiente Docker com n8n, PostgreSQL e ngrok e abrir o n8n em http://localhost:5678 ou pela URL HTTPS https://prompter-chatroom-moisture.ngrok-free.dev do ngrok.
• Passo 2: no Supabase, ativar a extensão vector e criar a tabela rh_knowledge_documents com a coluna embedding vector(3072), a função match_documents e a tabela rag_query_logs.
• Passo 3: importar os dois arquivos JSON (workflow principal e Fluxo de Erro RH) em Workflows, Import from File.
• Passo 4: abrir cada nó e ligar as credenciais: Telegram, Google Gemini, Google Sheets, Google Calendar, Gmail, Postgres e Supabase. O JSON exportado não traz os segredos.
• Passo 5: publicar o Fluxo de Erro RH e, em Settings, Error Workflow do workflow principal, selecionar esse fluxo. É preciso apontar de novo depois de importar, porque o JSON guarda só o identificador.
• Passo 6: publicar o workflow do MCP Server Trigger, copiar a Production URL e colar no nó MCP Client do agente.
• Passo 7: enviar o PDF pelo formulário de envio de documentos, que alimenta o webhook de ingestão, e conferir no Supabase se a coluna content tem trechos do texto, e não metadados do arquivo.
• Passo 8: publicar o workflow principal. Para testar, usar Execute Workflow e mandar a mensagem no Telegram; cada execução manual atende uma mensagem.

## 2.0 Evidências de Funcionamento

### 2.1 Roteiro de Testes
Os testes abaixo seguem o roteiro do projeto. Cada item descreve a entrada e o comportamento do agente, e as figuras mostram os passos correspondentes.
• Teste 1 – Sem ID: ao receber "Olá, quero ver minha escala" sem ID, o agente pede o ID e não segue com o atendimento.
• Teste 2 – ID e escala: com um ID válido e o pedido da Equipe A, o agente apresenta o nome do colaborador e os turnos completos da equipe.
• Teste 3 – Base de normas: na pergunta "Qual a regra de vestimenta para visitar a área operacional?", o agente buscou no Supabase e respondeu com base na seção 2.2 do Código de Conduta, citando calçado de segurança com biqueira, óculos de proteção e capacete.
• Teste 4 – Agendamento: ao pedir uma reunião com o RH, o agente propõe dia, horário e duração de até 30 minutos, espera a confirmação e só então cria o evento e avisa no Telegram.
• Teste 5 – Sem resposta no documento: quando a pergunta não está no PDF, o agente informa que não encontrou a informação e sugere falar com o RH.
• Teste 6 – Fluxo de erro: com o fluxo publicado e uma credencial invalidada, o Fluxo de Erro RH é acionado, registra a falha e envia o alerta.
• Teste 7 – Classificação: em uma pergunta de rotina e em um relato de situação grave, o tipo e a gravidade ficam gravados em rag_query_logs e não aparecem no Telegram.

### 2.2 Indicadores para Avaliar o Funcionamento
Quadro 3 – Indicadores de monitoramento e origem dos dados

| Indicador | Origem do dado | Uso |
| :--- | :--- | :--- |
| Total de atendimentos | Contagem de linhas em rag_query_logs | Medir a demanda. |
| Execuções com sucesso | Linhas com status sucesso | Taxa de sucesso do fluxo. |
| Falhas | Aba Erros do Google Sheets e status de erro | Frequência e causa das falhas. |
| Tempo de processamento | Coluna latency_ms (hora de saída menos hora do gatilho) | Acompanhar a velocidade de resposta. |
| Distribuição por tipo | Coluna tipo | Saber quais assuntos mais geram demanda. |
| Distribuição por gravidade | Coluna gravidade | Priorizar casos de gravidade alta. |
| Qualidade das respostas | Revisão por amostragem e similaridade (top_similarity) | Avaliar se o RAG recupera o trecho certo. |

Fonte: Elaborado pelo autor (2026).

### 2.3 Orientações de Segurança para Credenciais, Dados e Integrações
• Credenciais: usar só o gerenciador de credenciais do n8n, nunca escrever chaves nos nós, no README ou em capturas de tela, e trocar qualquer chave que tenha sido exposta.
• Exportação: antes de subir os JSONs para o GitHub, conferir que não há segredos. O arquivo guarda só o nome e o identificador das credenciais.
• Banco de dados: ativar RLS no Supabase, limitar a service role ao n8n e manter PostgreSQL e Redis na rede interna do Docker.
• MCP: o protótipo usa o servidor sem autenticação. Em uso real, configurar Bearer Auth no MCP Server Trigger.
• Dados pessoais e LGPD: o agente só exibe dados de escala após validar o ID do colaborador, e as planilhas de identificação e de erros têm acesso restrito.
• IA generativa: o prompt proíbe revelar as próprias instruções e dados de outros usuários e manda não inventar regras, prazos ou valores. Como evolução, aplicar as recomendações da OWASP contra injeção de prompt.
• Supervisão humana: nenhuma ação relevante, como criar um evento, acontece sem a confirmação do usuário.

### 2.4 Fontes de Pesquisa
• Material da disciplina e aulas práticas.
• Documentação oficial do n8n e n8n AI e LangChain.
• Model Context Protocol, documentação oficial.
• Documentação de APIs da OpenAI e do Google Gemini.
• Supabase, documentação de banco de dados e vetores.
• PostgreSQL, documentação oficial.
• OWASP, segurança em aplicações de IA generativa.
```
