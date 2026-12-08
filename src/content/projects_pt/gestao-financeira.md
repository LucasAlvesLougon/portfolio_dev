---
title: "Gestão Financeira Pessoal"
status: "in-development"
featured: true
date: "2026-12"
summary: "MVP funcional para lançar receitas e despesas em segundos: valores precisos ao centavo, importação de extrato CSV, controle de dívidas e painel com a saúde financeira do mês."
technologies:
  - "Python 3.12 / FastAPI"
  - "SQLAlchemy 2 / Alembic"
  - "React 19 / TypeScript"
  - "Vite / TanStack Query"
  - "PostgreSQL / SQLite"
  - "Docker / Railway"
  - "pytest / Vitest"
skills:
  - "UX Fast-Input"
  - "Precisão Monetária (centavos inteiros)"
  - "Importação de CSV com deduplicação"
  - "Visualização de Dados (Charts)"
  - "Isolamento de Dados por Usuário"
  - "Testes Automatizados (169 backend + 30 frontend)"
links:
  demo: "https://gestaofinanceira-production-7dc36770.up.railway.app/"
  repository: "https://github.com/LucasAlvesLougon/gestao_financeira"
---

## 1. Problema

Muita gente abandona planilhas e aplicativos financeiros porque registrar é lento e burocrático. Os pequenos gastos ficam sem registro e o retrato do mês fica difícil de ler.

## 2. Público-Alvo

Pessoas que querem lançar receitas e despesas rapidamente e entender, de relance, quanto entrou, quanto saiu, qual o saldo e para onde o dinheiro está indo.

## 3. Solução

Uma aplicação web com API REST e interface de página única. O formulário de lançamento lembra a última conta e categoria de cada tipo, então repetir uma despesa é **valor + Enter**. O painel resume o mês em uma única tela.

## 4. Funcionalidades Principais

- **Lançamento rápido:** O campo de valor funciona como o de um caixa eletrônico (digitar `1050` vira `10,50`), e o foco volta a ele após cada lançamento.
- **Contas e categorias:** Várias contas com saldo inicial, conjunto padrão de categorias criado no cadastro e categorias personalizadas.
- **Lançamentos:** CRUD de receitas e despesas, filtros por período e exclusão, troca de categoria e troca de conta em lote.
- **Painel:** Saldo total, receitas × despesas × saldo do mês, evolução de seis meses, despesas por categoria e saldo por conta.
- **Recorrentes:** Aluguel, assinaturas e salário lançados na data do vencimento; os próximos aparecem em "A vencer" com o saldo previsto do mês.
- **Importação de CSV:** Fatura e extrato Nubank, além de CSV genérico, com prévia, categoria sugerida pelo histórico e **deduplicação**: reenviar o arquivo não duplica lançamentos.
- **Dívidas:** Valor total, quanto foi pago, prazo, progresso e parcela mensal sugerida; cada pagamento vira uma despesa.
- **Exportação:** Extrato em CSV no formato pt-BR para Excel, com proteção contra injeção de fórmula.

## 5. Arquitetura e decisões técnicas

```mermaid
flowchart LR
   U([Usuário])

   UI["Interface<br/>React + TypeScript + Vite<br/>Lançamento rápido, painel, importação"]

   API["API<br/>FastAPI + Pydantic<br/>Autenticação JWT e regras de negócio"]

   SVC["Serviços<br/>Relatórios, importação,<br/>recorrentes, dívidas"]

   DB[("Dados<br/>PostgreSQL (produção)<br/>SQLite (desenvolvimento)")]

   U --> UI
   UI -->|"/api"| API
   API --> SVC
   SVC --> DB
   DB --> SVC
   SVC --> API
   API --> UI
```

<br>

- **Centavos inteiros:** Todo valor monetário é guardado como inteiro (R$ 10,50 = `1050`), do banco até a interface. As somas rodam no banco com `SUM` sobre inteiros, e o frontend formata valores apenas com aritmética inteira.
- **Datas como texto `AAAA-MM-DD`:** Evita o desvio de fuso (UTC) de `new Date("AAAA-MM-DD")` no Brasil.
- **Dívida como despesa:** Cada pagamento é uma transação ligada à dívida, então saldo, relatórios e progresso nunca divergem.
- **Recorrentes idempotentes:** Uma restrição única em (`recurring_rule_id`, `date`) impede lançamentos duplicados, mesmo com o app aberto em duas abas.
- **Importação de CSV sem integração bancária:** Upload manual em duas etapas (prévia e confirmação), com deduplicação pelo identificador do banco ou por um hash de data, valor, descrição e ocorrência.
- **Deploy em serviço único:** Uma imagem Docker multi-estágio constrói o frontend e o serve junto com a API em `/api`, no Railway com PostgreSQL gerenciado. Uma origem só significa sem CORS.
- **Portabilidade de banco:** Enums guardados como `VARCHAR` e Alembic em modo batch mantêm as migrações idênticas em SQLite e PostgreSQL.

## 6. Segurança e privacidade

- Senhas com hash argon2; tokens JWT com expiração.
- Toda consulta filtra por `user_id`, e o recurso de outro usuário responde `404`, coberto por testes dedicados de isolamento.
- Limite de tentativas de login (`429` com `Retry-After`), `/docs` desligado em produção e recusa de subir em produção com chave fraca.
- Novos cadastros podem ser desativados para uso pessoal (`ALLOW_REGISTRATION`).

## 7. Desafios de implementação

- **Recorrentes futuros contados antes da hora:** A primeira versão lançava todas as ocorrências do mês, inclusive as futuras, descontando-as do saldo cedo demais. A geração agora cria só as ocorrências até hoje.
- **Geração duplicada no StrictMode:** A segunda chamada batia na restrição única e virava erro 500. O conflito agora é tratado desfazendo, recalculando e tentando de novo.
- **Formato real do extrato:** Uma fatura real mostrou que o Nubank usa vírgula decimal e aspas (`"1.234,56"`), e o formato real virou teste.

## 8. Resultado

O repositório documenta a API, o frontend e as decisões (ADRs). A suíte tem **169 testes no backend** e **30 no frontend**, cobrindo o isolamento entre usuários e os cálculos financeiros. A aplicação está publicada no Railway; as conferências pós-deploy (backup do banco e checagem contra os dados locais) ainda estão em andamento.

## 9. Próximos Passos

- Configurar backup do banco de dados.
- Impedir que um lançamento gerado por recorrente e excluído seja recriado ao abrir o app.
- Adicionar relatórios de comparação de orçamento previsto vs. realizado por categoria.
