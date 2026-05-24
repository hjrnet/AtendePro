# ROADMAP_RELEASES — AtendePro

## R0 — Fundação técnica mínima

**Objetivo:** Criar a base técnica, local e arquitetural para o MVP sem acoplar o produto a uma profissão específica.

### Tasks

- **TASK-0001 — Configurar estrutura inicial do repositório:** Criar base de pastas, .gitignore, .editorconfig, README e validar que o blueprint está na raiz.
- **TASK-0002 — Validar Harness Profissional:** Garantir AGENTS.md, comandos curtos, protocolo de continuidade e checklist de revisão.
- **TASK-0003 — Configurar Docker Compose com PostgreSQL:** Subir PostgreSQL local com healthcheck, volume e variáveis via .env.
- **TASK-0004 — Criar backend Spring Boot base:** Inicializar backend Java 21 com Spring Boot, estrutura modular e testes básicos.
- **TASK-0005 — Criar frontend Next.js base:** Inicializar web com Next.js, TypeScript, Tailwind, shadcn/ui e layout mínimo.
- **TASK-0006 — Criar padrão de configuração .env:** Padronizar .env.example, variáveis de backend, web e banco.
- **TASK-0007 — Configurar Liquibase:** Criar changelog inicial e integração com PostgreSQL.
- **TASK-0008 — Configurar OpenAPI/Swagger:** Expor documentação da API e padrão de contratos.
- **TASK-0009 — Criar shared kernel do backend:** Criar exceções, paginação, auditoria, tenant context, Money e Percentual.
- **TASK-0010 — Criar padrão global de erros:** Implementar TratadorGlobalDeErros, ErroResponse e mensagens seguras.
- **TASK-0011 — Criar módulo de autenticação mínima:** Criar login básico com JWT para permitir acesso ao MVP.
- **TASK-0012 — Criar módulo de empresa/tenant mínimo:** Criar Empresa/Tenant para isolamento inicial do SaaS.
- **TASK-0013 — Criar usuário administrador da empresa:** Criar cadastro de usuário admin do tenant para operar o MVP.
- **TASK-0014 — Criar isolamento por tenant_id mínimo:** Garantir que dados do MVP sejam vinculados ao tenant.
- **TASK-0015 — Validar execução local completa:** Rodar Docker, backend, web, testes e documentar comandos de validação.

## R1 — MVP Custo Real e Precificação

**Objetivo:** Entregar a primeira versão vendável: cadastro de procedimento, custos, margem, preço mínimo/recomendado e relatório PDF.

### Tasks

- **TASK-1001 — Criar módulo Procedimentos:** Criar estrutura hexagonal para Procedimento, sem acoplar a uma profissão.
- **TASK-1002 — Criar cadastro de procedimento no backend:** Cadastrar nome, categoria, descrição, duração média e preço atual.
- **TASK-1003 — Criar tela de cadastro de procedimento:** Criar UI mobile-first para criar e listar procedimentos.
- **TASK-1004 — Criar módulo de insumos:** Criar domínio para insumos usados no procedimento.
- **TASK-1005 — Cadastrar insumo por procedimento:** Registrar produto, quantidade, unidade, valor de compra e custo proporcional.
- **TASK-1006 — Criar tela de insumos do procedimento:** Permitir adicionar/remover insumos e visualizar custo total dos insumos.
- **TASK-1007 — Criar custo de sala/espaço:** Calcular custo por hora e custo por procedimento com base em aluguel, condomínio e horas disponíveis.
- **TASK-1008 — Criar tempo total do procedimento:** Registrar atendimento, preparação, limpeza e tempo total ocupado.
- **TASK-1009 — Criar custos de deslocamento:** Registrar transporte, combustível, estacionamento, pedágio e transporte público.
- **TASK-1010 — Criar custos de alimentação:** Registrar alimentação por atendimento/procedimento.
- **TASK-1011 — Criar cálculo de custo total:** Somar insumos, sala, tempo, deslocamento, alimentação, taxas e custos rateados.
- **TASK-1012 — Criar margem desejada:** Permitir margem percentual configurável com Value Object Percentual.
- **TASK-1013 — Criar cálculo de preço mínimo:** Calcular preço mínimo para não operar no prejuízo.
- **TASK-1014 — Criar cálculo de preço recomendado:** Aplicar fórmula preço recomendado = custo total / (1 - margem desejada).
- **TASK-1015 — Criar cálculo de lucro estimado:** Comparar preço atual, preço mínimo, preço recomendado e lucro estimado.
- **TASK-1016 — Criar alertas de prejuízo e margem baixa:** Alertar procedimento abaixo do custo ou abaixo da margem desejada.
- **TASK-1017 — Criar endpoint de simulação de preço:** Expor API para simular preço de um procedimento.
- **TASK-1018 — Criar tela do simulador de preço:** Tela principal do MVP com composição de custos e resultado.
- **TASK-1019 — Criar histórico de simulações:** Salvar versões de simulação por procedimento e tenant.
- **TASK-1020 — Criar dashboard simples do MVP:** Mostrar total de procedimentos, margem média, serviços em prejuízo e custo médio.
- **TASK-1021 — Criar relatório imprimível HTML:** Gerar relatório visual da simulação para impressão.
- **TASK-1022 — Criar geração de PDF do relatório:** Gerar PDF com composição de custos, preço mínimo e recomendado.
- **TASK-1023 — Criar testes unitários financeiros:** Cobrir cálculos de custo total, margem, preço mínimo e recomendado.
- **TASK-1024 — Criar testes de integração do MVP:** Validar fluxo procedimento → custos → simulação → PDF.
- **TASK-1025 — Preparar demonstração do MVP:** Criar dados mockados/seeds e roteiro de apresentação.

## R2 — SaaS comercial básico

**Objetivo:** Transformar o MVP em produto vendável com planos, trial, admin básico e chamados.

### Tasks

- **TASK-2001 — Criar módulo de planos:** Modelar planos Start, Estudante e MVP Custo Real.
- **TASK-2002 — Criar trial de 30 dias:** Permitir teste grátis com controle de vencimento.
- **TASK-2003 — Criar plano estudante com limites:** Limitar procedimentos, simulações e PDFs com marca d'água acadêmica.
- **TASK-2004 — Criar módulo de assinaturas:** Controlar status TRIAL, ATIVA, INADIMPLENTE, SUSPENSA, CANCELADA.
- **TASK-2005 — Criar Admin SaaS básico:** Listar empresas, planos, status e uso do MVP.
- **TASK-2006 — Criar dashboard de vendas básico:** Exibir trials, empresas ativas, cancelamentos e MRR manual.
- **TASK-2007 — Criar chamados básicos:** Permitir cliente abrir dúvida, bug, melhoria ou reclamação.
- **TASK-2008 — Criar landing page comercial do MVP:** Página pública com proposta: você sabe quanto cobra, mas sabe quanto sobra?
- **TASK-2009 — Criar calculadora gratuita de lead:** Simulação simples pública para captar interesse.
- **TASK-2010 — Criar controle manual de ativação de plano:** Admin ativa, bloqueia, prorroga trial e altera plano manualmente.

## R3 — Gestão operacional

**Objetivo:** Evoluir o MVP para gestão do dia a dia: clientes, agenda, estoque, equipamentos e sublocação.

### Tasks

- **TASK-3001 — Criar clientes/pacientes:** Cadastro genérico de ClientePaciente com LGPD e tenant.
- **TASK-3002 — Vincular procedimento ao cliente:** Registrar simulação ou atendimento associado ao cliente.
- **TASK-3003 — Criar agenda básica:** Agenda por profissional e sala, sem regras avançadas.
- **TASK-3004 — Criar estoque básico:** Produtos, entrada, saída, validade e custo unitário.
- **TASK-3005 — Vincular estoque ao insumo:** Baixar quantidade usada por procedimento, quando ativado.
- **TASK-3006 — Criar equipamentos:** Cadastro de equipamento, valor de compra, vida útil e manutenção.
- **TASK-3007 — Calcular custo por uso de equipamento:** Ratear equipamento por uso/minuto/procedimento.
- **TASK-3008 — Criar sublocação simples:** Cadastrar sala/cadeira/cabine e calcular valor por hora/turno/diária.
- **TASK-3009 — Criar simulação do parceiro:** Mostrar custo, valor cobrado e resultado do profissional parceiro.
- **TASK-3010 — Criar relatório operacional:** Custos, procedimentos, agenda, estoque e sublocação em resumo.

## R4 — Verticais profissionais

**Objetivo:** Adicionar módulos profissionais sobre o núcleo comum sem acoplar o sistema a uma profissão.

### Tasks

- **TASK-4001 — Criar estrutura de verticais profissionais:** Criar ModuloProfissional, Profissao, ConselhoProfissional e HabilitacaoProfissional.
- **TASK-4002 — Criar Beauty Pro inicial:** Anamnese estética, protocolos, fotos antes/depois e orientações.
- **TASK-4003 — Criar Nutri Pro inicial:** Anamnese nutricional, antropometria, plano alimentar simples e evolução.
- **TASK-4004 — Criar Biomed Pro inicial:** Habilitação CRBM, protocolos biomédicos estéticos e rastreabilidade de produto/lote.
- **TASK-4005 — Criar Fisio Pro inicial:** Avaliação fisioterapêutica, plano terapêutico e evolução por sessão.
- **TASK-4006 — Criar Spaces avançado:** Sublocação por sala, cadeira, cabine, equipamento e agenda de ocupação.
- **TASK-4007 — Criar salões/barbearias:** Histórico do cliente, fórmula de cor, comissão e aluguel de cadeira.
- **TASK-4008 — Criar Terapias e Saúde Integrativa futuro:** Base documental e de acompanhamento para terapeutas.
- **TASK-4009 — Criar Psico/Fono/Farmácia/Odonto como backlog futuro:** Documentar limites e requisitos antes de implementar.

## R5 — Documentos profissionais, carimbo e PDF avançado

**Objetivo:** Emitir documentos profissionais com carimbo, QR Code, marca d'água e histórico, respeitando profissão/habilitação.

### Tasks

- **TASK-5001 — Criar DocumentoProfissional genérico:** Modelo base de documento por tenant, profissional, cliente e tipo.
- **TASK-5002 — Criar CarimboProfissional:** Nome, profissão, conselho, UF, registro, assinatura visual e clínica.
- **TASK-5003 — Criar QR Code de validação:** Código público limitado para validação de autenticidade.
- **TASK-5004 — Criar marca d'água Plano Estudante:** Documento acadêmico sem validade profissional/comercial.
- **TASK-5005 — Criar solicitação de exames Nutri Pro:** Documento com carimbo CRN e responsabilidade do profissional.
- **TASK-5006 — Criar prescrição dietética:** Documento com plano e orientações alimentares.
- **TASK-5007 — Criar prescrição de suplementação:** Documento de suplemento com dose, horário, tempo e observações.
- **TASK-5008 — Criar relatório fisioterapêutico:** Documento Fisio Pro com CREFITO e evolução.
- **TASK-5009 — Criar documentos Biomed Pro:** Termos, rastreabilidade, intercorrência e orientações pré/pós.
- **TASK-5010 — Criar central de documentos:** Listagem, filtros, preview, download e histórico por cliente.

## R6 — Mobile, app do cliente/profissional e notificações

**Objetivo:** Criar app Expo e experiências mobile depois do núcleo validado.

### Tasks

- **TASK-6001 — Criar app Expo base:** Estrutura React Native/Expo com TypeScript.
- **TASK-6002 — Criar login mobile:** Autenticação compartilhada com backend.
- **TASK-6003 — Criar app do cliente/paciente:** Agenda, documentos, mensagens e evolução.
- **TASK-6004 — Criar app do profissional:** Agenda do dia, clientes, mensagens e documentos recentes.
- **TASK-6005 — Criar notificações push:** Lembretes de agenda, documentos e mensagens.
- **TASK-6006 — Criar diário alimentar/fotos futuro:** Recursos Nutri Pro mobile.
- **TASK-6007 — Preparar build Android:** Configurar EAS/Android conforme necessidade futura.
- **TASK-6008 — Preparar build iOS:** Configurar EAS/iOS conforme necessidade futura.

## R7 — IA, integrações e escala

**Objetivo:** Adicionar automações e recursos avançados depois de validar o produto comercialmente.

### Tasks

- **TASK-7001 — Criar assistente de precificação com IA:** Explicar composição de preço sem decidir pelo profissional.
- **TASK-7002 — Criar sugestões de economia:** Analisar custos altos e sugerir pontos de atenção.
- **TASK-7003 — Criar automações de suporte:** Triagem de chamados e central de ajuda.
- **TASK-7004 — Criar integração WhatsApp futura:** Mensagens e lembretes respeitando planos.
- **TASK-7005 — Criar gateway de pagamento:** Integração futura com Asaas, Mercado Pago, Stripe ou Pagar.me.
- **TASK-7006 — Criar relatórios avançados:** PDF/CSV e indicadores gerenciais por vertical.
- **TASK-7007 — Criar auditoria avançada:** Logs de alterações, documentos e ações administrativas.
- **TASK-7008 — Criar multiunidade:** Empresas com mais de uma unidade e dashboards consolidados.
