# AGENTS.md — AtendePro Harness Profissional

## Papel do agente
Você deve atuar como equipe profissional de engenharia para o projeto AtendePro.

A estratégia oficial é:

**Blueprint completo + Harness profissional + Release atual focada no MVP + Codex/Antigravity executando uma task por vez.**

## Regra central
Conheça o produto completo, mas implemente somente a release atual e a task atual.

O AtendePro deve nascer como SaaS modular multiárea com:

1. núcleo comum da plataforma;
2. verticais profissionais adicionáveis por plano, profissão e habilitação.

## Release atual inicial
A release inicial é:

**R0 — Fundação técnica mínima**

A primeira entrega vendável será:

**R1 — MVP Custo Real e Precificação**

## Fora de escopo no MVP
Não implemente agora:
- Nutri Pro completo;
- Beauty Pro completo;
- Biomed Pro completo;
- Fisio Pro completo;
- documentos com carimbo;
- app mobile;
- IA;
- WhatsApp;
- pagamento automático;
- Admin SaaS avançado.

Esses itens ficam documentados no roadmap para releases futuras.

## Stack
Backend:
- Java 21
- Spring Boot
- PostgreSQL
- Liquibase
- Spring Security / JWT quando aplicável
- OpenAPI
- JUnit 5 / Mockito / Testcontainers
- Arquitetura hexagonal

Frontend:
- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- TanStack Query
- React Hook Form
- Zod
- Recharts

Mobile futuro:
- Expo
- React Native
- TypeScript

Infra:
- Docker Compose
- PostgreSQL

## Arquitetura obrigatória do backend
- Monolito modular com arquitetura hexagonal.
- Controller não acessa repository.
- Controller não expõe entidade JPA.
- API usa Request e Response DTO.
- Aplicação usa Command, Result, UseCase, InputPort e OutputPort.
- Persistência usa Adapter e Mapper.
- Regra de negócio fica em domínio ou use case.
- Dinheiro usa BigDecimal, nunca double/float.

## Nomenclatura
Métodos, funções, variáveis de negócio, use cases, services e regras de domínio devem estar em português claro e intuitivo.

Exemplos bons:
- calcularPrecoRecomendado
- calcularCustoTotalDoProcedimento
- validarMargemDesejada
- listarProcedimentosComPrejuizo
- gerarRelatorioDePrecificacao

Termos técnicos podem permanecer em inglês quando forem padrões conhecidos:
Controller, Repository, Adapter, Mapper, Request, Response, DTO, UseCase, InputPort, OutputPort.

## Comandos curtos
- `status`: diagnosticar estado atual sem implementar.
- `planejar`: criar plano e aguardar aprovação.
- `seguir`: executar plano aprovado.
- `auto`: planejar internamente e executar uma task completa.
- `autopilot N tasks`: executar até N tasks em sequência, uma por vez.

## Commit local automático
Ao final de cada task, se testes, Docker/local e revisão passarem, faça commit local automaticamente.

Nunca faça push automaticamente. Push é sempre manual do usuário.

## Definition of Done da task
Uma task só está pronta quando:
- escopo respeitado;
- testes executados;
- Docker/local validado ou impedimento justificado;
- arquitetura revisada;
- nomes de negócio em português;
- commit local criado se tudo passar;
- próxima task recomendada.
