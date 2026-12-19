<div align="center">

<img src="https://avatars.githubusercontent.com/u/291628305?v=4&s=208" alt="Micro SaaS de Sucesso" width="104" />

# Micro SaaS de Sucesso

**71 micro-SaaS brasileiros, cada um resolvendo um problema só, bem resolvido.** Educação, saúde, finanças, CRM, jurídico, ferramentas para devs e IA. Todos são construídos com o mesmo método: spec antes do código, cobrança real na Stripe, login e dados no Supabase, segurança desde o primeiro deploy e pt-BR em tudo.

[![Destaque](https://img.shields.io/badge/Destaque-pytrack.com.br-3776AB?style=for-the-badge)](https://www.pytrack.com.br)
[![Destaque](https://img.shields.io/badge/Destaque-linkium.me-111827?style=for-the-badge)](https://www.linkium.me)
[![Destaque](https://img.shields.io/badge/Destaque-matrizjarvis.com.br-D97757?style=for-the-badge)](https://www.matrizjarvis.com.br)
[![Teste grátis](https://img.shields.io/badge/Teste_gr%C3%A1tis-7_dias_em_todos-4f7872?style=for-the-badge)](#planos-padrão)

[No ar](#no-ar) · [Em números](#em-números) · [Arquitetura](#arquitetura-padrão) · [Planos](#planos-padrão) · [Stack](#stack) · [Repositórios](#repositórios) · [Como um micro-SaaS nasce aqui](#como-um-micro-saas-nasce-aqui) · [Segurança](#segurança)

</div>

---

### No ar

| Produto | O que faz | Endereço |
|---|---|---|
| **PyTrack** | ensino de Python e dados com IDE no navegador, trilhas, exercícios corrigidos por IA e carreira | [pytrack.com.br](https://www.pytrack.com.br) |
| **JARVIS** | assistente de IA por voz para o Mac que fala, entende e age no computador | [matrizjarvis.com.br](https://www.matrizjarvis.com.br) |
| **Linkium** | página de links (link in bio) rápida e personalizável | [linkium.me](https://www.linkium.me) |
| **BizAnalyticsAI** | planos de negócio orientados a dados, gerados e validados com IA | [bizanalyticsai.com.br](https://bizanalyticsai.com.br) |
| **Cliste** | automação com IA para barbearias, salões e negócios de serviço | [cliste-five.vercel.app](https://cliste-five.vercel.app) |
| **Gestão de Equipe** | colaboradores, salários e RH num painel simples | [funcionarios.restpedacinhodoceu.com.br](https://funcionarios.restpedacinhodoceu.com.br) |

### Em números

| | |
|---|---|
| **71** micro-SaaS no portfólio | **66** em TypeScript, todos sobre Next.js |
| **12** verticais, de clínica veterinária a nota fiscal | **5** planos padrão, com anual 20% mais barato |
| **7 dias** de teste grátis e reembolso em até 7 dias como padrão | **1** painel central que acompanha MRR, churn e campanhas de todos |

| Vertical | Produtos |
|---|---|
| Educação | 4 |
| Saúde, bem-estar e clínicas | 8 |
| Finanças, contabilidade e fiscal | 10 |
| Vendas, CRM e atendimento | 7 |
| Marketing e presença digital | 8 |
| Negócios locais e gestão | 7 |
| Jurídico | 3 |
| Produtividade e conhecimento | 6 |
| Desenvolvedores, dados e TI | 11 |
| Segurança | 2 |
| IA e assistentes | 3 |
| Operação do portfólio | 2 |

### Arquitetura padrão

Todo produto segue o mesmo desenho, o que permite manter dezenas deles com o mesmo cuidado:

```mermaid
flowchart LR
  U["Usuário"] --> N["Next.js na Vercel<br/>site, app e API"]
  N --> SA[("Supabase<br/>Postgres + RLS, login, arquivos")]
  N --> ST["Stripe Checkout<br/>trial de 7 dias"]
  ST -- "webhook assinado e idempotente" --> N
  N --> SUB[("plans · subscriptions<br/>payment_events · feedback")]
  N --> AI["IA quando faz sentido<br/>Claude, Gemini, Groq"]
  CR["pg_cron<br/>backup, métricas, limpeza"] --> SA
  N --> M["SaaS Manager<br/>MRR, churn, campanhas"]
```

### Planos padrão

| Plano | Para quem | Regra |
|---|---|---|
| **Inicial** | experimentar | grátis, com limites claros |
| **Starter** | uso individual | mensal ou anual |
| **Pro** | o plano em destaque | mensal ou anual, recursos completos |
| **Enterprise** | equipes | mensal ou anual, limites altos e suporte |
| **Vitalício** | quem prefere pagar uma vez | pagamento único |

Anual = mensal × 12 × 0,8. Nada é cobrado por GB. Upgrade com proração, downgrade agendado para o fim do ciclo,
cancelamento com tela de feedback e reembolso em até 7 dias.

### Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Upstash Redis](https://img.shields.io/badge/Upstash_Redis-00E9A3?style=flat-square&logo=upstash&logoColor=black)
![Resend](https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logo=groq&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

### Repositórios

Os repositórios são privados: esta página existe para apresentar o portfólio. Cada um traz README com a spec, os
planos, as variáveis de ambiente necessárias (sem valores) e o roteiro de deploy.

#### Educação

| Repositório | O que tem | Acesso |
|---|---|---|
| [pytrack](https://github.com/micro-saas-de-sucesso/pytrack) | PyTrack é uma plataforma de ensino de Python e análise de dados com IDE no navegador (Pyodide), trilhas de cursos, exercícios, biblioteca de livros e assistente de IA. | privado · [site](https://www.pytrack.com.br) |
| [prepara-enem](https://github.com/micro-saas-de-sucesso/prepara-enem) | PreparaAI: plataforma de preparação para o ENEM com simulados, correção de redação por IA, plano de estudos, guia do ENEM e acompanhamento de desempenho. Next.js e TypeScript. | privado |
| [concurso-publico](https://github.com/micro-saas-de-sucesso/concurso-publico) | Plataforma de preparação para concursos públicos com videoaulas, provas anteriores, questões comentadas e acompanhamento de desempenho por matéria e cargo. | privado |
| [Study-saas](https://github.com/micro-saas-de-sucesso/Study-saas) | StudyFlow: plataforma de gestão de estudos com IA para montar cronogramas, organizar matérias, revisar com flashcards e acompanhar o progresso. Next.js, TypeScript, Tailwind CSS e shadcn/ui. | privado |

#### Saúde, bem-estar e clínicas

| Repositório | O que tem | Acesso |
|---|---|---|
| [vetcrm-veterinary-dashboard](https://github.com/micro-saas-de-sucesso/vetcrm-veterinary-dashboard) | VetCRM é um sistema de gestão para clínicas veterinárias: prontuários, agendamentos, tutores e pets, financeiro e relatórios. | privado |
| [vetflow-saas](https://github.com/micro-saas-de-sucesso/vetflow-saas) | VetFlow é a gestão para clínicas e petshops veterinários: agenda, prontuário, tutores e financeiro. | privado |
| [dr-schedule-saas](https://github.com/micro-saas-de-sucesso/dr-schedule-saas) | Dr. Schedule organiza a agenda de consultórios médicos com marcação online, pacientes e histórico de atendimentos. | privado |
| [agendamento-clinicas-saas](https://github.com/micro-saas-de-sucesso/agendamento-clinicas-saas) | Doutor Agenda é o sistema de agendamento para clínicas: agenda de profissionais, pacientes, confirmações e lembretes. | privado |
| [physioflow-micro-saas](https://github.com/micro-saas-de-sucesso/physioflow-micro-saas) | PhysioFlow: SaaS de gestão clínica para fisioterapeutas, com CRM, evolução SOAP, agenda com logística de atendimento domiciliar, documentos em PDF, financeiro e integração com Gmail e Google Calendar. | privado |
| [psychologist-saas](https://github.com/micro-saas-de-sucesso/psychologist-saas) | Psi: sistema para psicólogos com agenda, prontuário eletrônico, controle financeiro e gestão de pacientes, com site de apresentação. Next.js, TypeScript e Tailwind CSS. | privado |
| [saas-academia](https://github.com/micro-saas-de-sucesso/saas-academia) | Plataforma de gestão inteligente para academias, estúdios fitness e boxes de CrossFit: alunos, planos, cobranças, aplicativo, treinos, IA, calculadora de ROI e integrações por API e webhooks. | privado |
| [habit-tracker-saas](https://github.com/micro-saas-de-sucesso/habit-tracker-saas) | Rhythm: gerenciador de rotinas e hábitos com metas, sequências, lembretes, estatísticas e modelos prontos de rotina. Next.js, TypeScript, Tailwind CSS e shadcn/ui. | privado |

#### Finanças, contabilidade e fiscal

| Repositório | O que tem | Acesso |
|---|---|---|
| [financas-pessoais-saas](https://github.com/micro-saas-de-sucesso/financas-pessoais-saas) | FinControl é o controle de finanças pessoais: receitas, despesas, categorias, metas e relatórios do seu dinheiro. | privado |
| [whatsmoney](https://github.com/micro-saas-de-sucesso/whatsmoney) | WhatsMoney controla suas finanças pelo WhatsApp: registre gastos por mensagem e acompanhe relatórios automáticos. | privado |
| [controle-investimentos](https://github.com/micro-saas-de-sucesso/controle-investimentos) | Controle de Investimentos: plataforma para acompanhar o patrimônio em ações, FIIs, ETFs, renda fixa, criptomoedas e ativos internacionais, com rentabilidade, proventos e relatórios. Next.js e TypeScript. | privado |
| [Financial-new-saas](https://github.com/micro-saas-de-sucesso/Financial-new-saas) | FinFlow: gestão financeira corporativa para empresas, com contas a pagar e receber, fluxo de caixa, orçamentos, conciliação e relatórios em dashboard. Next.js, TypeScript, Tailwind CSS e shadcn/ui. | privado |
| [financial-analytics-saas](https://github.com/micro-saas-de-sucesso/financial-analytics-saas) | Financial Analytics é um dashboard de análise financeira com indicadores, gráficos e acompanhamento de receitas e despesas. | privado |
| [extrator-bancario-saas](https://github.com/micro-saas-de-sucesso/extrator-bancario-saas) | BankFlow extrai e organiza dados de extratos bancários (PDF/OFX) em tabelas e relatórios prontos para conciliação financeira. | privado |
| [contta-accounting-saas](https://github.com/micro-saas-de-sucesso/contta-accounting-saas) | Contta é um SaaS de contabilidade e gestão contábil: lançamentos, relatórios e organização fiscal para pequenas empresas e contadores. | privado |
| [shiftnfe-micro-saas](https://github.com/micro-saas-de-sucesso/shiftnfe-micro-saas) | ShiftNFe emite e gerencia notas fiscais eletrônicas (NF-e) de forma simples, com controle e histórico. | privado |
| [caixachef-restaurante-financeiro](https://github.com/micro-saas-de-sucesso/caixachef-restaurante-financeiro) | CaixaChef é a gestão financeira para restaurantes: fluxo de caixa, custos, faturamento e relatórios do negócio em um painel simples. | privado |
| [precifiq-calculadora-ti](https://github.com/micro-saas-de-sucesso/precifiq-calculadora-ti) | Precifiq calcula o preço ideal de serviços de TI e freelancers, considerando custos, horas e margem. | privado |

#### Vendas, CRM e atendimento

| Repositório | O que tem | Acesso |
|---|---|---|
| [zentrya-crm](https://github.com/micro-saas-de-sucesso/zentrya-crm) | Zentrya CRM é um CRM completo para gestão de clientes, atendimentos e vendas, com painel intuitivo e recursos de automação. | privado |
| [crm-whatsapp-saas](https://github.com/micro-saas-de-sucesso/crm-whatsapp-saas) | ZapFunil é um CRM de vendas via WhatsApp com funil visual, contatos e acompanhamento de negociações. | privado |
| [zaplead-crm-whatsapp](https://github.com/micro-saas-de-sucesso/zaplead-crm-whatsapp) | Zaplead é um CRM de captação e gestão de leads via WhatsApp, com funil e organização de contatos. | privado |
| [zapfunnel-crm-saas](https://github.com/micro-saas-de-sucesso/zapfunnel-crm-saas) | ZapFunnel é um CRM para WhatsApp: gestão de leads, funil de vendas e integração de atendimento. | público |
| [sistema-chat-b2b-saas](https://github.com/micro-saas-de-sucesso/sistema-chat-b2b-saas) | Atendi é um chat de atendimento B2B: widget de suporte, conversas em tempo real e painel do agente com IA para centralizar o atendimento ao cliente. | privado |
| [Propostas-comerciais-saas](https://github.com/micro-saas-de-sucesso/Propostas-comerciais-saas) | Propostas.ai: gera propostas comerciais profissionais com IA em minutos, com modelos, personalização da marca, envio, acompanhamento de visualizações e aceite, painel admin, blog e documentação da API. | privado |
| [freelancer-saas](https://github.com/micro-saas-de-sucesso/freelancer-saas) | FreelancerPro: plataforma para freelancers gerenciarem clientes, propostas, contratos, horas trabalhadas e faturamento num só lugar, com guias, integrações e API. Next.js e TypeScript. | privado |

#### Marketing e presença digital

| Repositório | O que tem | Acesso |
|---|---|---|
| [email-marketing-saas](https://github.com/micro-saas-de-sucesso/email-marketing-saas) | Plataforma de e-mail marketing com IA: campanhas, listas e segmentação, automações avançadas, editor de e-mails e analytics completo de aberturas e cliques. Next.js, TypeScript e Tailwind CSS. | privado |
| [linkedin-saas](https://github.com/micro-saas-de-sucesso/linkedin-saas) | LinkedinPro: otimiza o perfil do LinkedIn com IA para aumentar a visibilidade, com calculadora de SSI, sugestões de títulos e resumo, guia do LinkedIn e planejamento de conteúdo. Next.js e TypeScript. | privado |
| [auditseo-micro-saas](https://github.com/micro-saas-de-sucesso/auditseo-micro-saas) | AuditSEO faz auditoria técnica de SEO de qualquer site: análise on-page, performance, meta tags e sugestões de melhoria em um relatório claro. | privado |
| [Linkium](https://github.com/micro-saas-de-sucesso/Linkium) | Linkium é uma página de links pessoais (link-in-bio) rápida, responsiva e personalizável, feita com Next.js e Supabase. Centraliza todos os seus links importantes em um único endereço bonito. | privado · [site](https://www.linkium.me) |
| [custom-esignature-saas](https://github.com/micro-saas-de-sucesso/custom-esignature-saas) | Custom Esignature cria e gerencia assinaturas de e-mail profissionais e padronizadas para toda a equipe. | privado |
| [clonify](https://github.com/micro-saas-de-sucesso/clonify) | Clonify clona páginas e landing pages a partir de uma URL, gerando um ponto de partida editável para o seu próprio site. | privado |
| [shiftform-micro-saas](https://github.com/micro-saas-de-sucesso/shiftform-micro-saas) | ShiftForm é um construtor de formulários e pesquisas online, com respostas em tempo real e relatórios. | privado |
| [qrcode-micro-saas](https://github.com/micro-saas-de-sucesso/qrcode-micro-saas) | Qriar gera QR Codes personalizados (links, Wi-Fi, contatos e mais) com estilos e download em alta resolução. | privado |

#### Negócios locais e gestão

| Repositório | O que tem | Acesso |
|---|---|---|
| [cliste](https://github.com/micro-saas-de-sucesso/cliste) | Cliste: SaaS de automação com IA para atendimento e gestão de barbearias, salões de beleza e outros negócios de serviço, com agendamento, atendimento automático e painel de gestão. | privado · [site](https://cliste-five.vercel.app) |
| [gestaoze](https://github.com/micro-saas-de-sucesso/gestaoze) | GestãoZe é um sistema de gestão empresarial para pequenos negócios: clientes, produtos, vendas e financeiro em um só lugar. | privado |
| [coffee-micro-saas](https://github.com/micro-saas-de-sucesso/coffee-micro-saas) | Côra é o SaaS de gestão para cafeterias: pedidos, cardápio, estoque e caixa em um painel enxuto. | privado |
| [smartagenda-micro-saas](https://github.com/micro-saas-de-sucesso/smartagenda-micro-saas) | SmartAgenda é um sistema de agendamento inteligente para profissionais e serviços, com agenda online e lembretes. | privado |
| [salario-funcionarios](https://github.com/micro-saas-de-sucesso/salario-funcionarios) | Gestão de Equipe organiza colaboradores, salários e informações de RH em um painel simples para pequenas empresas. | privado · [site](https://funcionarios.restpedacinhodoceu.com.br) |
| [ltd-Analise-de-Business-Plans](https://github.com/micro-saas-de-sucesso/ltd-Analise-de-Business-Plans) | BizAnalyticsAI: SaaS que usa inteligência artificial para gerar planos de negócios orientados a dados, validar ideias, calcular viabilidade financeira e dar uma nota de probabilidade de sucesso com base em dados de mercado. | privado · [site](https://bizanalyticsai.com.br) |
| [shiftbi-micro-saas](https://github.com/micro-saas-de-sucesso/shiftbi-micro-saas) | ShiftBI é uma plataforma de Business Intelligence: conecte dados, monte painéis e acompanhe indicadores. | privado |

#### Jurídico

| Repositório | O que tem | Acesso |
|---|---|---|
| [jurisia-saas](https://github.com/micro-saas-de-sucesso/jurisia-saas) | JurisIA é um assistente jurídico com IA para advogados: pesquisa, geração de peças e análise de documentos. | privado |
| [jus-chat-saas](https://github.com/micro-saas-de-sucesso/jus-chat-saas) | JusChat é um chat jurídico com IA que responde dúvidas e apoia o atendimento de escritórios de advocacia. | privado |
| [legal-saas](https://github.com/micro-saas-de-sucesso/legal-saas) | Lexia: ecossistema jurídico completo para escritórios de advocacia, com processos, prazos, clientes, documentos, financeiro, compliance e integrações. Next.js, TypeScript e Tailwind CSS. | privado |

#### Produtividade e conhecimento

| Repositório | O que tem | Acesso |
|---|---|---|
| [modern-task-management](https://github.com/micro-saas-de-sucesso/modern-task-management) | Donezo é um gerenciador de tarefas moderno com quadros Kanban, listas e colaboração, focado em produtividade. | privado |
| [taskflow-saas](https://github.com/micro-saas-de-sucesso/taskflow-saas) | TaskFlow é um gerenciador de tarefas e projetos com quadros, prazos e colaboração para times. | privado |
| [scrum-master](https://github.com/micro-saas-de-sucesso/scrum-master) | Scrum Master SaaS: gestão ágil de projetos com Scrum e Kanban, sprints, backlog, quadro com arrastar e soltar, equipe e relatórios. Fonte de produção na Vercel. | privado |
| [pomodoro-saas](https://github.com/micro-saas-de-sucesso/pomodoro-saas) | FocusTimer é um cronômetro Pomodoro focado em produtividade: sessões, estatísticas e histórico para manter a concentração. | público |
| [saas-notas](https://github.com/micro-saas-de-sucesso/saas-notas) | SaaS Notas: anotações e gestão de conhecimento com IA, com editor em Markdown, KaTeX e Mermaid, workspaces, busca rápida, tarefas, calendário e assistente que responde sobre as suas notas. | privado |
| [kindle](https://github.com/micro-saas-de-sucesso/kindle) | Kindel envia artigos, documentos e conteúdos direto para o seu Kindle, organizando sua leitura em um só fluxo. | privado |

#### Desenvolvedores, dados e TI

| Repositório | O que tem | Acesso |
|---|---|---|
| [commitforge](https://github.com/micro-saas-de-sucesso/commitforge) | CommitForge gera mensagens de commit claras no padrão Conventional Commits a partir do seu diff, com apoio de IA. | privado |
| [readme-saas](https://github.com/micro-saas-de-sucesso/readme-saas) | ReadmeGen: gerador inteligente de README.md com IA que analisa o repositório e cria documentação completa com badges, instalação, uso e seções personalizáveis. Next.js e TypeScript. | privado |
| [synthax-analyzer](https://github.com/micro-saas-de-sucesso/synthax-analyzer) | Synthax Analyzer analisa código-fonte, destacando estrutura, métricas e possíveis problemas de sintaxe e qualidade. | privado |
| [sql-studio-pro-saas](https://github.com/micro-saas-de-sucesso/sql-studio-pro-saas) | SQL Studio Pro é um editor SQL no navegador: conecte bancos, rode queries e visualize resultados com produtividade. | privado |
| [supadash-pro](https://github.com/micro-saas-de-sucesso/supadash-pro) | SupaDash Pro é um painel de administração para projetos Supabase: tabelas, dados, autenticação e métricas em um dashboard. | privado |
| [github-analyse-saas](https://github.com/micro-saas-de-sucesso/github-analyse-saas) | GitAnalytica analisa perfis e repositórios do GitHub, gerando métricas, gráficos e insights sobre atividade e linguagens. | privado |
| [ferramentas-ti](https://github.com/micro-saas-de-sucesso/ferramentas-ti) | Toolzz reúne ferramentas essenciais de TI em um só lugar: conversores, geradores, utilitários de rede e do dia a dia. | privado |
| [vps-dashboard](https://github.com/micro-saas-de-sucesso/vps-dashboard) | VPS Dashboard é um painel de monitoramento e administração de servidores VPS: serviços, recursos, logs e cofre de credenciais. | privado |
| [it-inventory-saas](https://github.com/micro-saas-de-sucesso/it-inventory-saas) | InventárioTI: controle de inventário de TI para empresas, com ativos de hardware e software, licenças, responsáveis, movimentações, integrações e relatórios. Next.js e TypeScript. | privado |
| [it-governance-saas](https://github.com/micro-saas-de-sucesso/it-governance-saas) | GovTI: sistema de governança de TI corporativa com processos ITIL e COBIT, gestão de riscos, conformidade com LGPD, indicadores e auditoria. Next.js, TypeScript e Tailwind CSS. | privado |
| [arduino-iot-saas](https://github.com/micro-saas-de-sucesso/arduino-iot-saas) | Arduino IoT Dashboard: plataforma profissional para monitorar e gerenciar dispositivos Arduino e ESP32, com telemetria, alertas, automações e soluções para empresas. Next.js, TypeScript e Tailwind CSS. | privado |

#### Segurança

| Repositório | O que tem | Acesso |
|---|---|---|
| [gerenciador-senhas](https://github.com/micro-saas-de-sucesso/gerenciador-senhas) | SecureVault é um gerenciador de senhas seguro: cofre criptografado, gerador de senhas e organização de credenciais. | privado |
| [pentester-saas](https://github.com/micro-saas-de-sucesso/pentester-saas) | Pentester executa testes de segurança assistidos por IA, com varreduras, análise de vulnerabilidades e relatórios. | privado |

#### IA e assistentes

| Repositório | O que tem | Acesso |
|---|---|---|
| [jarvis](https://github.com/micro-saas-de-sucesso/jarvis) | JARVIS: assistente pessoal de IA por voz para o Mac que fala, entende e age no computador, do terminal ao navegador, do GitHub ao Spotify. Este repositório é o SaaS: site, painel, licenciamento e billing. | privado · [site](https://www.matrizjarvis.com.br) |
| [claude-prompt-builder](https://github.com/micro-saas-de-sucesso/claude-prompt-builder) | PromptForge AI é um gerador de prompts profissionais para Claude Code e outras IAs, com formatos prontos e biblioteca de modelos. | privado |
| [documentation-saas-claude](https://github.com/micro-saas-de-sucesso/documentation-saas-claude) | SaaS com Claude é um boilerplate e documentação para criar micro-SaaS rapidamente com Next.js, Supabase e Stripe. | privado |

#### Operação do portfólio

| Repositório | O que tem | Acesso |
|---|---|---|
| [saas-manager-dashboard](https://github.com/micro-saas-de-sucesso/saas-manager-dashboard) | SaaS Manager: dashboard e vitrine do portfólio de micro-SaaS, fonte de produção de saas-manager-three.vercel.app, com métricas, catálogo, campanhas e gestão dos produtos. | privado |
| [saas-dashboard-micro](https://github.com/micro-saas-de-sucesso/saas-dashboard-micro) | SaaSBoard é um dashboard de métricas para SaaS: MRR, churn, assinantes e crescimento em gráficos claros. | privado |

### Como um micro-SaaS nasce aqui

1. **Spec antes do código**: problema, público, entidades, o que é real e o que é roadmap.
2. **Plano de preço** com análise de mercado em BRL e os cinco planos acima.
3. **Billing de verdade**: produtos e preços na Stripe, webhook idempotente, schema de assinaturas com RLS no Supabase.
4. **Fluxo do usuário**: cadastro, painel, banner de plano com mensal/anual, checkout com trial, gating do plano grátis.
5. **Segurança** (abaixo) antes do primeiro cliente.
6. **Site e SEO**: home, preços, changelog, contato, Open Graph, sitemap e robots.
7. **Admin**: MRR, ARR, ARPU, LTV, churn, conversão, usuários, assinaturas, cupons, logs e suporte.
8. **Cron**: backups, agregação de métricas, limpeza de logs e reset de cotas com pg_cron.
9. **Deploy e conferência**: build, commit por etapa, push e produção na Vercel; local, GitHub e deploy precisam ser o mesmo.
10. **Acabamento**: revisão de interface em 375, 768 e 1440 px para tirar a "cara de IA" antes de publicar.

### Segurança

- Segredos (`service_role`, chaves `sk_` e `rk_` da Stripe) só no servidor, nunca no bundle nem no Git.
- Rate limit, CORS, cabeçalhos (HSTS, CSP), checagem de cadastro e bloqueio após tentativas de login.
- RBAC: usuário comum não chega ao `/admin`; 2FA no login do admin.
- Webhooks validados por assinatura; RLS em todas as tabelas do Supabase.
- Smoke test em todo deploy: site 200, checkout sem login 401, admin sem permissão 403, webhook sem assinatura 400.
- Checklist OWASP, NIST e LGPD.

### Contato

[PyTrack](https://www.pytrack.com.br) · [JARVIS](https://www.matrizjarvis.com.br) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · Micro SaaS de Sucesso</sub>
