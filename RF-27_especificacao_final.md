# RF-27 — Especificação final de recuperação de acesso

| Campo | Informação |
|---|---|
| Projeto | +Alunos |
| Versão | 2.1 — especificação revisada para o projeto |
| Data | 04/12/2026 |
| Prioridade | Alta |
| Situação | Planejamento revisado; aprovações, implementação e resultados de homologação não comprovados |

Esta versão consolida as decisões da [especificação inicial](./RF-27_recuperacao_de_acesso_Clerk.md) e do refinamento realizado após a análise do código do +Alunos. Em caso de divergência técnica, prevalece esta versão. A especificação inicial é preservada como evidência da resposta original da IA.

## 1. Requisito refatorado

Como usuário institucional com conta elegível para autenticação por senha e e-mail cadastrado e verificado, quero recuperar o acesso à minha conta pelo login do +Alunos, comprovando o controle do e-mail por meio de um desafio temporário do Clerk, para cadastrar uma nova senha sem depender do suporte.

Após a troca, o usuário deve acessar a Visão Geral (/) quando houver sessão Clerk ativa, perfil autorizado e nenhuma verificação de segurança pendente. O administrador deve poder consultar as etapas comprovadas da recuperação, distinguindo a conta-alvo da identidade do solicitante, que é desconhecida no pedido inicial.

A substituição do link autenticador original pelo código de uso único (OTP) depende de aprovação de Produto. O ingresso automático condicionado depende de aprovação de Produto e Segurança. Se o link autenticador permanecer obrigatório, a proposta com OTP não satisfaz integralmente o requisito original.

## 2. Contexto e escopo

O refinamento identificou uma SPA React/TypeScript com Vite e um backend FastAPI. A integração existente usa Clerk, com versões registradas de @clerk/react 6.14.7 e clerk-backend-api 7.0.0, que devem ser reconfirmadas antes de implementar. O exemplo Next.js da versão inicial não se aplica ao projeto.

A recuperação destina-se às contas de acesso ao painel institucional, não aos registros acadêmicos dos alunos. Estão fora do escopo a criação de contas, a recuperação de caixas postais ou de fatores MFA, a alteração de e-mail, o desbloqueio administrativo e a redefinição de credenciais de provedores SSO externos.

## 3. Decisões e regras de negócio

| ID | Decisão revisada |
|---|---|
| D01 | Adotar OTP nativo do Clerk, condicionado à aprovação de Produto. Não criar tokens próprios de recuperação. |
| D02 | Ativar sessão somente após autenticação completa, autorização e verificações obrigatórias; recorrer ao login normal se a troca estiver confirmada e a sessão não puder ser concluída. |
| D03 | Validar em homologação a validade nominal proposta de 10 minutos, sem presumir que seja configurável. |
| D04 | Vincular o desafio à tentativa; validar uso único, reenvio e concorrência entre tentativas. |
| D05 | Limitar o fluxo a contas elegíveis com senha e e-mail verificado; preservar bloqueios e respeitar o provedor de origem das contas exclusivamente SSO. |
| D06 | Aplicar proteção contra enumeração, com respostas públicas equivalentes e verificação da proteção Strict no fluxo real do Clerk. |
| D07 | Respeitar controles antiabuso, quotas e Retry-After do provedor; intervalo proposto de 30 segundos para reenvio. |
| D08 | Aplicar a política efetiva do Clerk; validar mínimo proposto de 15 caracteres, suporte a pelo menos 64 caracteres, rejeição de senhas comprometidas, colagem e gerenciadores. |
| D09 | Solicitar revogação das demais sessões e comprovar seu efeito, considerando a validade residual de tokens já emitidos. |
| D10 | Preservar MFA, Device Trust e tarefas de sessão quando aplicáveis. Não redefinir fatores no fluxo de senha. |
| D11 | Diferenciar solicitante anônimo, conta-alvo confirmada, etapas observadas e resultados comprovados. |
| D12 | Usar apenas fonte de auditoria permitida pelo Clerk. A Backend API de Application Logs não deve ser utilizada para sincronização ou exportação. Avaliar log drains no Enterprise ou outra fonte oficialmente permitida com cobertura comprovada. Sem fonte adequada, a auditoria permanece bloqueada. |
| D13 | Minimizar dados, mascarar identificadores, controlar consultas e aprovar retenção proposta de 180 dias e descarte de backups. |
| D14 | Orientar sobre spam, atraso, reenvio e reinício seguro; nunca alterar o destino cadastrado. |
| D15 | Em timeout de resultado incerto, reconciliar o estado antes de repetir uma operação de troca de senha. |
| D16 | Notificar o titular após alteração confirmada, evitando duplicação e sem incluir credenciais. Verificar primeiro o aviso nativo do Clerk. |
| D17 | Tratar perda do e-mail ou do segundo fator por procedimento separado. |
| D18 | Manter TLS, segredos no servidor, ambientes isolados e armazenamento durável para auditoria. Não introduzir filas, workers ou SIEM sem necessidade comprovada. |
| D19 | Redirecionar somente para destino interno permitido, priorizando a Visão Geral (/). |
| D20 | Validar p95 de até 3 segundos para solicitação e troca de senha, separadamente da entrega do e-mail. |
| D21 | Preservar perfis e vínculos institucionais. Exigir sessão Clerk e app_role=administrador para consulta de auditoria; negar coordenador, API key técnica e modo local sem chaves. |
| D22 | Reutilizar a integração React/Vite e FastAPI, conferindo as versões reais dos SDKs e as capacidades da instância. |

Os valores numéricos são propostas de projeto, não garantias do provedor. As decisões que dependem de plano, configuração ou aprovação permanecem pendentes.

## 4. Requisitos funcionais derivados

| ID | Requisito |
|---|---|
| RF-27.01 | Disponibilizar Esqueci minha senha no login existente. |
| RF-27.02 | Validar a sintaxe do e-mail sem revelar se existe uma conta. |
| RF-27.03 | Utilizar exclusivamente o endereço elegível associado à conta pelo Clerk. |
| RF-27.04 | Solicitar desafio temporário ao Clerk e informar o prazo efetivo. |
| RF-27.05 | Aceitar nova senha somente após validação do desafio pelo Clerk. |
| RF-27.06 | Confirmar a digitação e aplicar a política de senha do Clerk, sem persistir a senha na aplicação. |
| RF-27.07 | Invalidar a senha antiga e solicitar revogação das outras sessões. |
| RF-27.08 | Exigir MFA, Device Trust e tarefas de sessão quando aplicáveis. |
| RF-27.09 | Ativar a sessão legítima e encaminhar à Visão Geral após autorização. |
| RF-27.10 | Permitir reenvio controlado e reinício após expiração ou perda da tentativa. |
| RF-27.11 | Registrar etapas observáveis conforme fonte confiável, sinalizando resultados desconhecidos. |
| RF-27.12 | Disponibilizar consulta administrativa autorizada, paginada e filtrável. |
| RF-27.13 | Notificar o titular de alteração confirmada, sem duplicação. |
| RF-27.14 | Impedir acesso indevido de contas inelegíveis, bloqueadas ou exclusivamente SSO. |
| RF-27.15 | Preservar papéis, permissões, vínculos e fatores de autenticação. |

## 5. Integração com a arquitetura existente

| Componente | Orientação |
|---|---|
| frontend/src/App.tsx e frontend/src/components/AuthGate.tsx | Verificar se o modal nativo de login atende aos critérios. Complementar apenas o necessário. Caso exista tela própria, garantir acesso público mesmo após atualizar a página. |
| frontend/package-lock.json e backend/requirements.txt | Conferir versões e assinaturas reais dos SDKs antes de utilizar os métodos de recuperação. |
| frontend/src/lib/authToken.ts, api.ts, queries.ts e frontend/src/types.ts | Reutilizar o cliente autenticado, os hooks de consulta e os tipos existentes; separar o cache por identidade e escopo autorizado. |
| backend/app/auth.py e backend/app/main.py | Validar sessão Clerk e claim assinado app_role no servidor. A consulta administrativa não pode aproveitar a liberação do modo de desenvolvimento sem chaves. |
| Dockerfile, render.yaml e docs/deploy.md | Verificar persistência de auditoria, checkpoints e notificações. O blueprint identificado no refinamento não declarava disco persistente; não depender do sistema de arquivos efêmero do serviço. |

A emissão e verificação do OTP, a alteração da senha e a emissão da sessão pertencem ao Clerk. A aplicação não deve receber senhas ou códigos em endpoints próprios, nem emitir sessões alternativas. A chave VITE_CLERK_PUBLISHABLE_KEY é pública; CLERK_SECRET_KEY permanece no servidor. Conferir CLERK_AUTHORIZED_PARTIES e CORS_ORIGINS.

### Fluxo previsto

```mermaid
flowchart TD
    A["Login: Esqueci minha senha"] --> B["E-mail e solicitação ao Clerk"]
    B --> C["Mensagem pública genérica"]
    C --> D["Verificação do OTP pelo Clerk"]
    D --> E{"Desafio válido?"}
    E -->|Não| F["Orientar correção ou reinício"]
    E -->|Sim| G["Nova senha e confirmação"]
    G --> H["Clerk altera senha e revoga outras sessões"]
    H --> I{"Sessão completa e perfil autorizado?"}
    I -->|Sim| J["Visão Geral"]
    I -->|Não| K["Concluir verificações ou retornar ao login"]
    B -.-> L["Auditoria: eventos comprovados"]
    H -.-> L
    J -.-> L
```

Em indisponibilidade do Clerk, não oferecer bypass de autenticação. Se a troca estiver confirmada, não revertê-la por falha de sessão, auditoria ou notificação.

## 6. Auditoria e consulta administrativa

A origem de cada evidência deve ser registrada. Telemetria do navegador é apenas observação não verificada. Distinguir pedido observado, envio aceito, entrega comprovada, código verificado, senha alterada e sessão concluída; quando faltar correlação, exibir resultado desconhecido.

A decisão D12 corrige as seções 9.2 e 9.3 da especificação inicial: não implementar polling para sincronizar ou exportar Application Logs pela Backend API. Antes de construir a ingestão, comprovar plano, fonte permitida, cobertura e identificadores em homologação. Referência: [Application Logs — exportação](https://clerk.com/docs/guides/dashboard/logs/application-logs#export-logs).

Com uma fonte aprovada, persistir identificador da instância, fonte, ID do evento, horário UTC, etapa, resultado e correlação disponível. Deduplicar por instância, fonte e ID; persistir checkpoints, tratar eventos atrasados e sinalizar lacunas. Não armazenar senhas, OTPs, JWTs ou cookies. Webhooks complementares, se utilizados, devem ter assinatura validada e processamento idempotente.

A consulta administrativa pode ser integrada em /administracao/recuperacoes e GET /api/administracao/recuperacoes. Os caminhos são propostas, sujeitos à integração real. Aplicar filtros por período, conta-alvo e resultado; paginação proposta de 50 registros, máximo de 100; registrar consultas administrativas. Acesso exclusivamente por sessão Clerk com app_role=administrador e escopo institucional comprovado. Sem comprovação de escopo, negar acesso aos eventos afetados.

## 7. Requisitos não funcionais

| ID | Requisito ou meta proposta |
|---|---|
| RNF-27.01 | Ausência de senha, OTP e credenciais de sessão nos registros, URLs e armazenamento da aplicação. |
| RNF-27.02 | Integridade: alteração de senha autorizada exclusivamente pelo Clerk. |
| RNF-27.03 | p95 de até 3 s para cada operação de solicitação e alteração, excluindo interação humana e entrega. |
| RNF-27.04 | 95% dos e-mails de teste aceitos em até 60 s, quando mensurável; não confundir aceite com entrega à caixa de entrada. |
| RNF-27.05 | Disponibilidade mensal proposta de 99,9%, condicionada aos serviços e SLA aplicáveis. |
| RNF-27.06 | p95 de ingestão de até 5 min após disponibilização pela fonte; alerta após 10 min de atraso. |
| RNF-27.07 | RPO proposto de 5 min e RTO de 4 h para auditoria, condicionados à fonte e infraestrutura. |
| RNF-27.08 | Retenção proposta de 180 dias, descarte automatizado e aprovação da política de privacidade. |
| RNF-27.09 | Acessibilidade por teclado e leitor de tela; meta WCAG 2.2 AA. |
| RNF-27.10 | Carga nominal inicial proposta de 10 solicitações/s, condicionada às quotas do provedor e testes controlados. |

## 8. Critérios de aceite

Todos os critérios abaixo estão pendentes de evidências de homologação nesta documentação. Testes locais não substituem a validação do comportamento real do Clerk.

| ID | Cenário | Resultado esperado |
|---|---|---|
| CA-01 | Conta elegível e OTP válido | Senha alterada e sessão autorizada se não houver pendências. |
| CA-02 | E-mail conhecido e desconhecido | Respostas públicas equivalentes; nenhuma conta criada. |
| CA-03 | Conta exclusivamente SSO ou e-mail não verificado | Não adquirir senha ou acesso indevido pelo fluxo. |
| CA-04 | OTP inválido | Rejeitar troca e não emitir sessão. |
| CA-05 | OTP expirado | Rejeitar pelo provedor e permitir reinício. |
| CA-06 | OTP já consumido | Não permitir nova alteração com o mesmo desafio. |
| CA-07 | Reenvio antes e depois do intervalo | Respeitar limites e documentar a validade do desafio anterior. |
| CA-08 | Submissões simultâneas na mesma tentativa | Não autorizar duas alterações com o mesmo desafio consumido. |
| CA-09 | Tentativas independentes concorrentes | Comprovar comportamento pós-reset e impedir uso indevido de tentativa antiga. |
| CA-10 | Senha fora da política | Rejeitar pelo Clerk, sem persistência local. |
| CA-11 | Login após a troca | Senha anterior falha; nova funciona após verificações exigidas. |
| CA-12 | Sessões anteriores em outros navegadores | Revogação comprovada, sem renovação de tokens; ações sensíveis rejeitam sessões revogadas. |
| CA-13 | Conta com MFA | Sem acesso antes de concluir o fator adicional obrigatório. |
| CA-14 | Tarefa obrigatória da sessão | Bloquear recursos protegidos até sua conclusão. |
| CA-15 | Conta bloqueada ou banida | Manter restrição. |
| CA-16 | Limitação ou falha de transporte | Feedback seguro, respeitar cooldown e não repetir mutações incertas. |
| CA-17 | Resposta da troca perdida | Reconciliar estado ou orientar login convencional; preservar troca confirmada. |
| CA-18 | Clerk indisponível | Não conceder acesso alternativo; informar falha sem enumeração. |
| CA-19 | Interrupção da coleta por 20 min | Alertar e recuperar eventos ainda disponíveis pela fonte permitida, sem duplicação; sinalizar lacunas. |
| CA-20 | Eventos duplicados ou fora de ordem | Um registro lógico por evento, sem regressão indevida do resultado. |
| CA-21 | Recuperação versus troca comum | Distinguir somente mediante evidência confiável. |
| CA-22 | Pedido anônimo para terceiro | Conta-alvo identificada quando confirmada; solicitante desconhecido. |
| CA-23 | Consulta administrativa sem autorização | Negar visitante, coordenador, API key técnica e modo sem chaves; nenhum dado exposto. |
| CA-24 | Consulta fora do escopo institucional | Não retornar eventos de outra instituição ou de vínculo não comprovado. |
| CA-25 | Inspeção de registros e URLs | Ausência de senhas, códigos e credenciais de sessão. |
| CA-26 | Webhook inválido ou repetido, se utilizado | Rejeitar assinatura inválida; não duplicar eventos. Se não utilizado, registrar não aplicabilidade. |
| CA-27 | Destino externo | Recusar redirecionamento externo não permitido. |
| CA-28 | Falha de notificação após troca | Preservar a senha alterada, alertar e retomar aviso sem duplicação. |
| CA-29 | Teclado e leitor de tela | Fluxo acessível e compreensível. |
| CA-30 | Carga e latência | Medir metas propostas e registrar quotas reais. |
| CA-31 | Expiração da retenção | Descartar dados conforme política aprovada. |
| CA-32 | Controles antiabuso na API pública do Clerk | Demonstrar proteção com contas de teste autorizadas, sem depender apenas do frontend. |

## 9. Implementação, validação e liberação

1. Confirmar SDK, plano, configuração e aprovação das decisões D01 e D02.
2. Validar o fluxo nativo do Clerk em homologação antes de acrescentar componentes próprios.
3. Implementar somente as lacunas necessárias no login e na autorização existente.
4. Confirmar a fonte permitida de auditoria antes de implementar persistência e consulta administrativa.
5. Ampliar os testes de frontend/src/components/AuthGate.test.tsx e backend/tests/test_auth.py. Executar npm test, npm run lint e npm run build no frontend e python -m pytest no backend, com ambiente de teste preparado.
6. Registrar para CA-01 a CA-32 o cenário, resultado esperado, evidência e situação. Executar testes reais do provedor com contas de teste autorizadas.
7. Submeter as alterações à revisão humana antes do merge; registrar decisões, testes e evidências.
8. Liberar gradualmente após aprovação dos critérios críticos. Em rollback, preservar senhas já alteradas e trilhas de auditoria; não desativar controles obrigatórios do Clerk.

## 10. Pendências e bloqueadores

- Aprovação de Produto para a substituição do link por OTP e do ingresso condicionado, com avaliação de Segurança.
- Confirmação do plano e configurações do Clerk, dos limites efetivos e da política de senha.
- Fonte permitida e cobertura comprovada de auditoria, armazenamento durável e escopo institucional.
- Aprovação de retenção, metas operacionais e controles administrativos.
- Evidências dos testes, revisão humana e liberação.

Esta especificação registra o resultado do refinamento do requisito. Não constitui comprovação de implementação, execução de testes, aprovação de decisões ou merge. Os bloqueadores devem permanecer explícitos até a apresentação das respectivas evidências.
