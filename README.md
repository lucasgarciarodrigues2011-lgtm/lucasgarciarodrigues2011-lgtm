# Lucas Garcia Rodrigues Silva

**IA aplicada e marketing: agentes de IA, automação, produtos digitais e neuromarketing para comércio exterior e logística** · São Paulo, Brasil

Especialista em Neuromarketing e Experiência do Consumidor (MBA, São Judas) e pós-graduando em Inteligência Artificial e Data Science para Líderes (Mackenzie) e curso de Inteligência Artificial nos Negócios (São Judas). Mais de 100 repositórios no GitHub, a maioria privados por serem sistemas internos em produção.

Trabalho onde negócio, tecnologia e cliente se encontram: identifico gargalos da operação e do atendimento, construo a solução (agentes de IA, automações e apps internos) e cuido da adoção pelo time, da ideia à produção.

## Destaques

- 70% menos e-mails e WhatsApp pedindo status com um portal do cliente integrado ao banco operacional
- +50% na velocidade de resposta e +5% na chegada de leads com agentes de IA no WhatsApp oficial
- 30 linhas de celular corporativo desativadas ao centralizar o atendimento no número oficial

## Agentes de IA e atendimento

- **Atena SDR** · agente de IA de atendimento e prospecção multicanal:
  - **WhatsApp oficial** (Meta Cloud API): qualifica leads, agenda reuniões, consulta processos via API, transcreve áudios, responde por voz (ElevenLabs) e transfere para humanos.
  - **E-mail**: envio de campanhas e caixa de entrada integrada ao chat ao vivo, para ver e responder os clientes no mesmo lugar.
  - **Redes sociais**: responde Direct e comentários do Instagram com IA, e a equipe pode assumir a conversa a qualquer momento.
  - Campanhas multicanal (e-mail + WhatsApp) com prospects vindos de uma base de importadores, inbox em tempo real, kanban de negócios e funções de CRM centralizadas. React + TypeScript + Supabase (edge functions).
- **Atlas** · agente de triagem no WhatsApp: menu de 13 departamentos, identifica o cliente por razão social, apelido ou CNPJ e direciona ao responsável pela conta, com notificação em tempo real para o operador.
- **Gerenciador de conversas** · inbox de WhatsApp multi-número (Evolution API) com filas, departamentos, macros, análise de sentimento, resumos automáticos por IA e relatórios. React + TypeScript + Supabase.
- **Flow CRM** · CRM com pipeline kanban, contatos e atividades, sincronizado em tempo real com a plataforma de atendimento por webhook bidirecional (fila e retry).

## Comércio exterior e Portal Único Siscomex

- **Aduana** · sistema aduaneiro próprio para registro e acompanhamento de processos **direto no Portal Único Siscomex**, integrado às APIs oficiais sem software intermediário.
  - Autenticação por chave de acesso, com cache de token e controle dos limites de requisição e das paradas programadas do Portal.
  - Webhooks do Portal para acompanhar a parametrização (canal) e rotina automática que traz as DUIMPs registradas duas vezes por dia.
  - Módulos de processos, clientes, catálogo de produtos e operadores estrangeiros (com cadastro em lote), consultas de NCM e tabelas, DUIMP, LPCO, DU-E, pagamentos e relatórios.
  - Em evolução: abertura de processos pela leitura de documentos (fatura e BL) com IA.
  - Next.js 15 + Supabase, com perfis de acesso e log de todas as chamadas ao Portal.

## Plataformas e apps internos

- **Plataforma de Clientes** · portal do cliente integrado ao banco operacional, com linha do tempo do processo, documentos e dashboards gerenciais.
- **Hub de aplicações** · portal único com login que reúne todos os apps internos, com SSO feito do zero (chaves RSA, JWT RS256), permissões por app, favoritos e métricas de uso.
- **Fechamento de Importação** · interface web em que o usuário envia os documentos do processo e um backend Python com IA monta o PDF de fechamento e faz a conferência. Perfis admin/usuário com RLS.
- **Previsão de Chegadas** · painéis de chegadas de importação e status de containers marítimos exibidos na TV da operação, com sincronização automática e edge functions consultando armadoras.
- **Radar Comex** · agente que monitora fontes oficiais de comércio exterior (Secex, Siscomex, Receita Federal, Camex, DOU, Banco Central) e entrega boletins diários automáticos para a equipe.
- **Painel de métricas do Instagram** · integração com a Instagram Graph API: alcance, engajamento, posts, stories, público e exportação em CSV. Construído em um dia.
- **Implantação do sistema iData** · mapeamento de processos, configuração, treinamento e integração de fluxos entre as áreas operacional, comercial e financeira.

## Projetos pessoais e de estudo

- [comex-patterns-api](https://github.com/lucasgarciarodrigues2011-lgtm/comex-patterns-api) · API em Java 21 + Spring Boot que simula tributos de importação (II, IPI, PIS, COFINS, ICMS) em 4 regimes aduaneiros, com 10 padrões de projeto (GoF) e câmbio PTAX via API do Banco Central.
- [spring-ai-budgeting-assistant](https://github.com/lucasgarciarodrigues2011-lgtm/spring-ai-budgeting-assistant) · assistente financeiro por voz com Spring Boot 4 + Spring AI: Whisper, tool calling e resposta em áudio. Testes e CI no GitHub Actions.
- **BriefBot** · plataforma de reuniões com videochamada (LiveKit), transcrição em tempo real em português (Deepgram) e resumos, briefings e próximos passos gerados por IA (Gemini), enviados por e-mail e Slack.
- **Luvi** · interface web em português para uma assistente pessoal de IA que roda localmente (motor OpenJarvis): sem banco, sem login e sem nuvem.
- [hill-racer-gt](https://github.com/lucasgarciarodrigues2011-lgtm/hill-racer-gt) · jogo de corrida no estilo Hill Climb feito em HTML.

## Marketing, neuromarketing e growth

- Comunicação e experiência do cliente baseadas em neuromarketing e comportamento do consumidor
- Automação de conteúdo com n8n + IA generativa (Claude) para redes sociais e newsletter (beehiiv)
- Landing pages, incluindo a de expansão de empresas brasileiras para os EUA, com formulário integrado a agente de IA
- Mídia paga (Meta Ads e Google Ads), prospecção B2B (Sales Navigator), inbound e CRM (RD Station)
- Feiras e eventos de comércio exterior e logística de ponta a ponta, do planejamento ao follow-up de leads

## Stack

n8n · Python · Java/Spring Boot · Spring AI · React · TypeScript · Supabase · Claude e IA generativa · Lovable · Replit · Meta WhatsApp Cloud API · Evolution API · RD Station · beehiiv · Meta Ads · Google Ads · WordPress · Figma

## Formação

- Administração · Universidade São Judas Tadeu
- MBA em Neuromarketing e Experiência do Consumidor · São Judas
- Pós em Inteligência Artificial e Data Science para Líderes · Mackenzie (em andamento)
- Inteligência Artificial nos Negócios · São Judas
- Bootcamps DIO: Itaú (Java com IA), IBM (Confluent, dados em tempo real para agentes de IA) e Santander (Cibersegurança)
- Claude Academy (Anthropic): Claude API, Claude Code, MCP e AI Fluency

## Contato

[LinkedIn · Lucas Garcia Rodrigues Silva](https://www.linkedin.com/in/lucasgarciarodriguessilva/)
