# RF-27 – Evidências

**Projeto:** +Alunos | **Data:** 04/12/2026

**Status:** planejamento concluído; implementação e homologação pendentes.

## Respostas da atividade

### Questão 1. Mostre o primeiro prompt usado para analisar o RF-27 e a resposta. Que suposições a IA fez sem avisar? O que você fez com cada uma: aceitou ou rejeitou?

O prompt e a resposta estão documentados na [seção E1](#e1-prompts-usados-para-detalhar-o-requisito). A IA presumiu tecnologias, infraestrutura e configurações do Clerk sem conhecer o projeto. Rejeitei as suposições incompatíveis e mantive as propostas de segurança, condicionadas à validação.

### Questão 2. Cite uma informação do projeto que a IA não tinha como saber. Como ela chegou ao contexto da IA: prompt, AGENTS.md ou skill? Se não chegou, que erro isso causou?

A IA desconhecia a arquitetura do projeto, baseada em React/Vite e FastAPI, e sugeriu Next.js. Essa informação foi obtida pela análise do código solicitada no segundo prompt, corrigindo a incompatibilidade.

### Questão 3. Mostre o prompt ou a skill que iniciou a implementação. Aponte um critério de aceite que a IA ignorou ou entendeu errado, e como você percebeu.

O prompt utilizado foi o `PROMPT_RF-27_mais_alunos.md`. Durante o detalhamento, a IA interpretou incorretamente o CA-19 ao propor a sincronização de logs pela Backend API do Clerk. Identifiquei o problema ao consultar a documentação oficial, que proíbe essa utilização. A correção foi registrada no prompt de implementação, cuja execução ainda não foi validada. [Documentação do Clerk sobre exportação de logs](https://clerk.com/docs/guides/dashboard/logs/application-logs#export-logs)

### Questão 4. Desenhe o caminho do RF-27, do requisito ao merge: quem fez cada etapa, onde a IA entrou e onde houve revisão humana ou teste automático. Em que etapa a IA trabalhou sem ninguém conferir depois?

```mermaid
flowchart TD
    A["Requisito original RF-27<br/>Humano: definição do requisito"]
    B["Análise e detalhamento<br/>IA: identificação de lacunas e especificação"]
    C["Revisão do requisito<br/>Humano: avaliação das suposições e decisões"]
    D["Refinamento do prompt<br/>IA: análise do código e adaptação ao projeto"]
    E["Implementação<br/>Execução e autoria não detalhadas"]
    F["Validação automática<br/>Execução dos testes não comprovada"]
    G["Commits<br/>Realizados com IA"]
    H["Revisão do código<br/>Humano: análise das alterações"]
    I["Merge<br/>Humano: decisão e integração após revisão"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef ia fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef humano fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef naoConfirmado fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:5 5,color:#374151;
    class A,C,H,I humano;
    class B,D,G ia;
    class E,F naoConfirmado;
```

O trecho sem conferência documentada começa após o refinamento do prompt. A execução da implementação e dos testes continua sem comprovação. O diagrama indica quem responde pela revisão do código e pelo merge.

## E1. Prompts usados para detalhar o requisito

| Prompt | Data | Modelo | Resposta gerada |
|---|---|---|---|
| [Primeiro prompt](#primeiro-prompt) | 04/12/2026 | Não registrado | [Especificação de recuperação de acesso com Clerk](./RF-27_recuperacao_de_acesso_Clerk.md) |
| [Segundo prompt](#segundo-prompt) | 04/12/2026 | Não registrado | Orientações para adaptar o RF-27 ao +Alunos, discutidas nas questões 2 e 3. |

### Primeiro prompt

```text
Você deve detalhar o processo de planejamento e implementação do requisito RF-27 no sistema
O requisito tem lacunas de propósito. Não resolvê-las e registrar as decisões é considerado erro grave.


REQUISITO
RF-27 – Recuperação de acesso
Como usuário que esqueceu a senha, quero recuperar o acesso à minha conta pelo e-mail
cadastrado, para não depender do suporte. O processo deve ser rápido e seguro. O link
enviado deve funcionar por um tempo limitado. Depois de trocar a senha, o usuário já deve
entrar direto no sistema. O administrador quer saber quem pediu recuperação de senha.


Preciso que você imagine, como um administrador de sistemas e desenvolvedor, sobre possíveis lacunas e pontos críticos na implementação. Seu objetivo é refatorar este quesisito de forma que ele esteja estável e resiliente.

Você deve me retornar a saída disso em .md e direcione isso para um sistema que usa o Clerk
```

### Segundo prompt

```text
Você deve criar um prompt seguindo os arquivo em /home/v0rtex/G2_DevSist/RF-27_recuperacao_de_acesso_Clerk.md para o sistema /home/v0rtex/G2_DevSist/mais-alunos-unstable, o prompt não deve fugir da ideia e do escopo do projeto, analise o código e grave um arquivo .md na pasta /home/v0rtex/G2_DevSist/
```

### Suposições da IA e tratamento

| Suposição | Decisão |
|---|---|
| Arquitetura Next.js/TypeScript | Next.js rejeitado; React/Vite e FastAPI adotados, mantendo TypeScript. |
| MFA, SSO, organizações, equipes e homologação disponíveis | Considerados condicionais; existência não comprovada. |
| Recursos do Clerk disponíveis no plano contratado | Rejeitada a garantia; verificar plano e configuração. |
| Limites, retenção e desempenho definidos antecipadamente | Mantidos como propostas a validar. |
| Filas, workers, SIEM e infraestrutura adicional | Rejeitada a adoção automática; manter somente o necessário, avaliando custos. |
| Substituição do link por OTP | Proposta mantida, pendente de aprovação. |
| Revogação de sessões e login condicionado | Propostas mantidas, pendentes de validação e aprovação aplicável. |
| Fatos e decisões pouco diferenciados | Separados no refinamento. |

A arquitetura de referência Next.js foi explicitada na primeira resposta, mas não correspondia ao projeto. O contexto real chegou pelo segundo prompt, que solicitou a análise do código. A integração existente foi identificada em `frontend/src/App.tsx`, `frontend/src/components/AuthGate.tsx`, `backend/app/auth.py`, `frontend/package-lock.json` e `backend/requirements.txt`.

## E2. Especificação final, critérios de aceite, regras e decisões

O usuário institucional com senha e e-mail verificado deve recuperar o acesso pelo login do +Alunos, utilizando código temporário do Clerk. Após a troca, poderá acessar a Visão Geral (`/`) se possuir sessão válida e autorização. O administrador poderá consultar as etapas comprovadas da recuperação, sem atribuir solicitações anônimas ao titular.

| Decisões | Regras consolidadas |
|---|---|
| D01, D05, D06 | OTP nativo, contas elegíveis e respostas que não revelem a existência da conta. |
| D03, D04, D07, D14 | Código de uso único; validade proposta de 10 min, reenvio após 30 s e proteção contra abuso. |
| D08 | Política de senha aplicada pelo Clerk; mínimo proposto de 15 caracteres, suporte a pelo menos 64 e rejeição de senhas comprometidas. |
| D02, D09, D10, D19 | Revogar demais sessões, preservar MFA e autorizar somente sessão válida, com redirecionamento interno. |
| D11–D13 | Auditoria confiável, dados mascarados, deduplicação, solicitante desconhecido e retenção proposta de 180 dias. |
| D15–D17 | Tratar falhas sem repetir trocas incertas; notificar o titular uma única vez e separar recuperação de e-mail/MFA. |
| D21 | Consulta administrativa com sessão Clerk e `app_role=administrador`; negar coordenador, API key técnica e modo sem chaves. Preservar vínculos e escopo institucional. |
| D18, D20, D22 | React/Vite e FastAPI; SDKs Clerk 6.14.7 e 7.0.0, respectivamente; segredos no servidor, armazenamento durável e p95 proposto de até 3 s por operação. |

### Critérios de aceite (todos pendentes)

| Critérios | Resultado esperado |
|---|---|
| CA-01–03 | Recuperação válida sem enumeração ou acesso de contas inelegíveis. |
| CA-04–09 | Rejeição de códigos inválidos, expirados ou reutilizados; reenvio e concorrência seguros. |
| CA-10–15 | Política de senha, invalidação da senha antiga, revogação de sessões, MFA e bloqueios preservados. |
| CA-16–18 | Tratamento seguro de limites, timeouts e indisponibilidade, sem bypass. |
| CA-19–22 | Retomada da auditoria após falha, deduplicação e atribuição baseada em evidências. |
| CA-23–27 | Autorização administrativa, isolamento institucional, ausência de credenciais nos registros, webhooks seguros quando utilizados e redirecionamento interno. |
| CA-28–32 | Notificação resiliente, acessibilidade, desempenho, descarte de dados e proteção contra abuso. |

**Pendências:** aprovar OTP em vez de link e login condicionado; validar parâmetros, plano do Clerk e fonte de auditoria. O refinamento corrige D12: a Backend API de Application Logs não deve ser utilizada para sincronização ou exportação de logs; a entrega contínua depende de fonte permitida, como log drains no Enterprise. Sem essa fonte, a auditoria permanece bloqueada.

A descrição integral das 22 decisões, 15 regras funcionais, 10 requisitos não funcionais e 32 critérios está na [especificação v2.0](./RF-27_recuperacao_de_acesso_Clerk.md), com a correção da decisão D12 registrada acima.

## E3. Prompts usados na implementação

- Documento publicado para orientar a implementação: [RF-27_recuperacao_de_acesso_Clerk.md](./RF-27_recuperacao_de_acesso_Clerk.md).
- Data: 04/12/2026. Modelo: não registrado.
- Objetivo: implementar recuperação, auditoria administrativa e testes na arquitetura existente.
- Situação: prompt elaborado; execução, prompts com falha, alterações de código e resultados de testes não comprovados.

## E4. Skills, subagentes e MCPs utilizados

Os recursos da tabela se referem ao planejamento do RF-27. A publicação desta documentação utilizou o conector GitHub.

| Recurso | Definição | Motivo |
|---|---|---|
| Skills | Nenhuma registrada | Não utilizadas. |
| Subagentes | Nenhum registrado | Trabalho atribuído ao agente principal. |
| MCPs | Nenhum registrado | Não utilizados. |
| Shell, Python, edição e web | Ferramentas nativas, sem definição no projeto | Inspeção do código, conferência, documentação e consulta anterior à documentação do Clerk. |

## E5. `AGENTS.md` / `CLAUDE.md` antes e depois do RF-27

O projeto da equipe é novo.

| Arquivo da equipe | Antes | Depois |
|---|---|---|
| `AGENTS.md` | Ausente | Ausente |
| `CLAUDE.md` | Ausente | Ausente |
