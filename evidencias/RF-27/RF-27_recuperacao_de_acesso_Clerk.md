# RF-27 — Recuperação de acesso com Clerk

| Identificação | Informação |
|---|---|
| Versão | 2.0 — proposta de especificação técnica |
| Data | 04/12/2026 |
| Prioridade | Alta (autenticação e segurança) |
| Responsáveis | Desenvolvimento, Segurança da Informação, Infraestrutura e QA |
| Dependências | Clerk, serviço de e-mail transacional, armazenamento de auditoria e monitoramento |
| Status | Especificado; pendente de validação em homologação e aprovação das decisões de produto |

## 1. Contexto e objetivo

O RF-27 original estabelece que um usuário que esqueceu sua senha deve recuperar o acesso pelo e-mail cadastrado, utilizando um link temporário, com ingresso automático após a troca da senha e visibilidade administrativa sobre as solicitações.

O requisito não define a prova de identidade, o tempo de validade, o tratamento de contas inexistentes, a revogação de sessões, a autenticação multifator, os limites de tentativas, os eventos auditáveis nem a resposta a falhas de infraestrutura. A ausência dessas definições pode causar comprometimento de contas, exposição de dados pessoais, indisponibilidade e registros administrativos imprecisos.

O objetivo desta revisão é estabelecer um fluxo seguro, verificável, resiliente e compatível com o Clerk, evitando a criação de um segundo sistema de autenticação dentro da aplicação.

**Premissas:** aplicação web, Clerk como provedor de identidade e autenticação, e-mail como canal de recuperação, e Next.js/TypeScript como referência de integração. A versão instalada do SDK, o plano contratado, o repositório e as configurações reais da instância não foram inspecionados. As decisões abaixo são propostas normativas para implementação, não uma descrição de funcionalidades já entregues.

## 2. Requisito refatorado

**RF-27 — Recuperação segura de acesso por e-mail**

Como usuário que possui uma conta elegível para autenticação por senha e um endereço de e-mail cadastrado e verificado, quero solicitar a recuperação de acesso, comprovar o controle desse endereço por meio de um desafio temporário emitido pelo Clerk e cadastrar uma nova senha, para recuperar minha conta sem intervenção administrativa no cenário normal.

O sistema deverá preservar a confidencialidade da existência da conta, aplicar controles contra automação e abuso, exigir a conclusão das verificações de identidade aplicáveis, impedir a reutilização de desafios consumidos, revogar sessões anteriores após a alteração da senha e ativar uma nova sessão somente quando o Clerk confirmar a conclusão da autenticação e não houver pendências de segurança ou autorização.

A administração autorizada deverá consultar as solicitações observáveis, seus horários, as contas-alvo identificadas pelo provedor e os respectivos resultados, distinguindo intenção de recuperação, envio, verificação, alteração de senha e criação de sessão. O registro não deverá conter senhas, códigos ou credenciais de sessão.

### 2.1. Alteração explícita do requisito original: link versus código

A recuperação de senha documentada pelo Clerk utiliza um código temporário enviado por e-mail (OTP). Os links de autenticação por e-mail do Clerk pertencem a outro fluxo; não constituem, por si só, um mecanismo nativo de redefinição de senha.

**Decisão D01:** adotar o OTP nativo, com validade nominal de 10 minutos conforme a documentação de códigos por e-mail do provedor, a confirmar especificamente no fluxo de recuperação em homologação. Não emitir tokens próprios nem utilizar tickets de login para contornar as verificações do Clerk. Um eventual botão no e-mail para abrir a aplicação será apenas navegacional, sem credencial na URL, se o template suportar sua inclusão.

A troca de link autenticador por código modifica a experiência prevista originalmente e requer aprovação formal do responsável pelo produto. Se um link autenticador for obrigatório, a implementação aqui especificada não satisfaz essa exigência literal: a entrega deve ser bloqueada até que uma alternativa oficialmente suportada e revisada pela segurança seja definida.

### 2.2. Alteração explícita: login automático condicionado

A OWASP recomenda um novo login convencional após redefinir a senha, reduzindo a complexidade de gerenciamento de sessões. Entretanto, o requisito solicita ingresso direto, e o Clerk oferece continuidade da autenticação no próprio fluxo de recuperação.

**Decisão D02:** manter o ingresso automático apenas mediante sessão legítima emitida pelo Clerk, após conclusão de MFA e tarefas de sessão quando aplicáveis. Não solicitar novamente a senha se a autenticação já estiver completa. Se não for possível concluir a sessão, direcionar o usuário ao login convencional sem desfazer a alteração de senha confirmada. Para contas privilegiadas, exigir MFA forte conforme a política de acesso administrativo e verificação recente para operações sensíveis; o acesso não pode ocorrer apenas pelo controle do e-mail quando um fator adicional for exigido.

O risco residual de comprometimento da caixa postal deve ser aceito pelo responsável de segurança antes da publicação.

## 3. Registro das lacunas e decisões (ADR)

Os valores numéricos propostos são parâmetros iniciais de projeto, não garantias nem configurações necessariamente disponíveis no Clerk. Os limites efetivamente aplicados pelo provedor prevalecem quando mais restritivos. Qualquer divergência entre a política proposta e o comportamento verificável será registrada como impedimento de entrega ou alteração aprovada.

| ID | Lacuna original | Decisão técnica e justificativa |
|---|---|---|
| D01 | Natureza da credencial de recuperação | OTP nativo em vez de link autenticador; reduz código sensível próprio. |
| D02 | Ingresso automático sem condições | Ativar apenas sessão autenticada e autorizada; manter MFA e tarefas pendentes. |
| D03 | Validade indefinida | Validade nominal de 10 min do OTP; confirmar expiração e comportamento após verificação. Não prometer TTL configurável. |
| D04 | Reutilização e concorrência | Desafio de uso único vinculado à tentativa do Clerk; iniciar novo fluxo quando expirado. Testar reenvio, duas abas e duas tentativas simultâneas. |
| D05 | Quem pode recuperar | Contas elegíveis por senha e e-mail verificado. Contas exclusivamente federadas seguem o provedor de origem; contas bloqueadas ou banidas não ganham acesso por recuperação. |
| D06 | Enumeração de usuários | Habilitar proteção Strict no Clerk; respostas públicas uniformes e teste direto da API pública. |
| D07 | Spam, força bruta e automação | Controles nativos do Clerk, proteção contra bots e limitação de reenvio. Respeitar 429 e Retry-After. |
| D08 | Política de senha | Mínimo proposto de 15 caracteres, aceitar senhas longas (pelo menos 64 caracteres dentro do limite suportado), bloquear senhas comprometidas, permitir gerenciadores e colagem. Não impor troca periódica sem motivo. |
| D09 | Sessões existentes | Solicitar revogação das demais sessões na troca; verificar sessões em operações críticas e respeitar a janela residual de JWT. |
| D10 | MFA e recuperação de MFA | Recuperar senha não redefine MFA. Sem acesso ao segundo fator, utilizar códigos de recuperação já emitidos ou processo separado. |
| D11 | Auditoria e autoria | Registrar conta-alvo e evidência da etapa. Não atribuir a solicitação inicial ao titular sem prova de identidade. |
| D12 | Persistência de auditoria | Coleta de logs oficiais do Clerk em armazenamento próprio, com deduplicação e reconciliação; retenção proposta de 180 dias. |
| D13 | Privacidade | Minimização de dados, RBAC, proteção de logs e política de descarte; e-mail mascarado na consulta padrão. |
| D14 | E-mail não recebido | Orientar verificação de spam, reenvio após cooldown e diagnóstico de entrega. Não alterar o destino informado pelo cadastro. |
| D15 | Falhas distribuídas | Não repetir automaticamente operações de redefinição com resultado desconhecido; consultar estado e orientar login quando necessário. |
| D16 | Alerta ao titular | Notificar alteração de senha confirmada por fonte confiável, com instruções para atividade não reconhecida; sem senha ou OTP. |
| D17 | Perda do e-mail | Fora do autosserviço. Atendimento excepcional com verificação de identidade e procedimento independente. |
| D18 | Infraestrutura | TLS, segredos no servidor, isolamento de ambientes, monitoramento e contingência sem autenticação alternativa insegura. |
| D19 | Redirecionamento | Destino interno fixo ou lista permitida; sem retorno para URL externa controlada pelo usuário. |
| D20 | Metas de desempenho | p95 de resposta de solicitação ≤ 3 s e de processamento da troca ≤ 3 s, sob carga nominal; entrega de e-mail medida separadamente. |
| D21 | Administradores e organizações | A recuperação não muda papéis, permissões, organização ou titularidade; consultas administrativas isoladas por escopo. |
| D22 | SDK e configuração | Usar APIs compatíveis com a versão instalada; versão fixada no lockfile e regressão de segurança a cada atualização. |

## 4. Escopo e atores

**Dentro do escopo:** solicitação, verificação por e-mail, definição de senha, revogação de sessões, conclusão da autenticação, notificação de segurança, auditoria e consulta administrativa.

**Fora do escopo:** recuperar caixas postais, alterar endereço de e-mail sem sessão verificada, recuperar MFA por meio do mesmo OTP, desbloquear contas administrativamente, redefinir credenciais de provedores externos e criar contas novas.

| Ator | Responsabilidade |
|---|---|
| Solicitante não autenticado | Informa o e-mail e inicia uma tentativa. Pode não ser o titular. |
| Titular verificado | Comprova controle do e-mail e realiza etapas adicionais exigidas. |
| Clerk | Valida identidade, emite e verifica desafios, aplica política de senha e gerencia sessões. |
| Aplicação | Orquestra interface, autorização, auditoria complementar, telemetria e consulta administrativa. |
| Administrador autorizado | Consulta eventos conforme permissões, sem acesso a credenciais ou capacidade de alterar senha pelo painel RF-27. |
| Operações/SecOps | Monitora anomalias, falhas de entrega, lacunas de auditoria e incidentes. |

## 5. Regras de negócio e requisitos funcionais derivados

| ID | Regra obrigatória |
|---|---|
| RF-27.01 | Disponibilizar opção “Esqueci minha senha” na autenticação. |
| RF-27.02 | Receber e-mail válido sintaticamente, sem revelar se pertence a uma conta. Não criar conta nesse fluxo. |
| RF-27.03 | Utilizar exclusivamente o endereço elegível associado à conta pelo Clerk. |
| RF-27.04 | Enviar o desafio pelo Clerk e informar prazo de validade; abrir a etapa de código sem confirmar a existência da conta. |
| RF-27.05 | Exigir desafio válido, vinculado à tentativa e não consumido, antes de aceitar nova senha. |
| RF-27.06 | Validar a nova senha segundo a política efetiva do Clerk; confirmar digitação na interface e jamais persistir a senha na aplicação. |
| RF-27.07 | Invalidar a senha anterior e solicitar revogação das demais sessões após a mudança bem-sucedida. |
| RF-27.08 | Completar MFA, Device Trust e tarefas de sessão quando exigidos pelo provedor; não simular estados autenticados. |
| RF-27.09 | Ativar a sessão retornada pelo Clerk e navegar para rota interna permitida somente quando autorizada. |
| RF-27.10 | Permitir reenvio controlado e reinício do processo após expiração ou perda do contexto. |
| RF-27.11 | Produzir evidências de solicitação, envio, verificação, troca e sessão, conforme capacidade e confirmação da fonte; distinguir estados desconhecidos. |
| RF-27.12 | Disponibilizar consulta administrativa protegida, paginada, filtrável por período, usuário e resultado. |
| RF-27.13 | Notificar o titular após alteração confirmada, de forma idempotente e independente da sessão. |
| RF-27.14 | Tratar contas inelegíveis, bloqueadas e exclusivamente SSO sem expor sua condição publicamente ou criar um caminho alternativo de acesso. |
| RF-27.15 | Preservar papéis, permissões, vínculos organizacionais, MFA e demais dados da conta. |

## 6. Fluxo de funcionamento e estados

### 6.1. Fluxo principal

1. Usuário abre a recuperação, informa o e-mail e envia o formulário.
2. A interface valida somente a sintaxe; controles de abuso do provedor são aplicados. A aplicação não faz busca pública de existência de usuário.
3. O SDK inicia uma tentativa de autenticação no Clerk e solicita o código de recuperação. O usuário recebe uma resposta pública genérica: “Se o endereço estiver apto à recuperação, você receberá as instruções por e-mail.”
4. O usuário consulta o e-mail e informa o código na mesma tentativa. Se usar outro dispositivo, poderá ler o e-mail nele e digitar o código no navegador original; abrir a aplicação em outro navegador não transfere automaticamente a tentativa.
5. O Clerk verifica o código. Somente um estado que autoriza a nova senha permite avançar.
6. O usuário informa e confirma a nova senha. O SDK solicita a redefinição com revogação das outras sessões.
7. O Clerk valida a senha, altera a credencial e avança a autenticação. Se exigir segundo fator, o usuário o conclui; tarefas pendentes também são resolvidas.
8. A sessão legítima é ativada e a aplicação valida autenticação e autorização no servidor. O usuário é direcionado à página inicial ou painel.
9. A coleta de auditoria reconcilia os eventos e dispara notificação pós-alteração quando houver evidência confiável.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Frontend
    participant C as Clerk
    participant E as E-mail
    participant B as Backend da aplicação
    participant A as Auditoria
    U->>F: Informar e-mail
    F->>C: Criar tentativa e solicitar OTP
    C->>E: Enviar desafio quando aplicável
    F-->>U: Resposta pública genérica
    U->>F: Informar OTP
    F->>C: Verificar desafio
    C-->>F: Estado autorizado ou falha
    U->>F: Nova senha e confirmação
    F->>C: Redefinir senha e revogar outras sessões
    C-->>F: Estado da autenticação
    opt MFA ou tarefa pendente
        U->>C: Concluir verificações exigidas
    end
    F->>C: Finalizar sessão quando complete
    F->>B: Solicitar recurso protegido
    B->>B: Validar sessão e autorização
    B-->>U: Acesso permitido ou bloqueado
    A->>C: Consultar logs oficiais
    C-->>A: Eventos disponíveis
    A->>A: Correlacionar e persistir evidências
```

### 6.2. Máquina de estados da aplicação

Estados internos de UX/auditoria, não nomes de estados oficiais do Clerk:

| Estado | Transição ou condição |
|---|---|
| INICIADO | E-mail submetido, identidade ainda não comprovada. |
| AGUARDANDO_CODIGO | Interface pronta para receber o código; não implica entrega nem existência da conta. |
| CODIGO_VERIFICADO | Clerk autoriza a etapa de nova senha (`needs_new_password`, na API de referência). |
| SENHA_ALTERADA | Alteração confirmada; não implica sessão ativa. |
| MFA_PENDENTE | Clerk informa `needs_second_factor` ou outra verificação necessária. |
| TAREFA_PENDENTE | Sessão possui tarefa obrigatória; acesso protegido indisponível. |
| CONCLUIDO | Sessão ativa confirmada e autorização concedida. |
| EXPIRADO | Desafio ou contexto expirou segundo o provedor. Reiniciar. |
| LIMITADO | Proteção antiabuso impede temporariamente a operação. |
| INDETERMINADO | Timeout ou perda de resposta sem evidência do resultado. Reconciliar. |
| INTERROMPIDO | Abandono ou falha definitiva da tentativa. |

A interface deriva o estado de segurança do Clerk. O estado local não serve como autorização e não permite avançar por manipulação do navegador.

## 7. Arquitetura de implementação

### 7.1. Divisão de responsabilidades

```mermaid
flowchart LR
    U[Usuário] --> F[Frontend Next.js]
    F --> C[Clerk Frontend API]
    C --> M[Serviço de e-mail]
    F --> B[Backend Next.js]
    B --> C
    W[Coletor de auditoria] --> C
    W --> D[(Banco de auditoria)]
    D --> P[Painel administrativo]
    W --> N[Fila de notificações]
    W --> S[Monitoramento / SIEM]
```

- **Clerk:** única autoridade sobre autenticação, códigos, senha e sessões. Não manter tabela local de hashes de senhas ou tokens de recuperação.
- **Frontend:** componentes acessíveis, mensagens públicas uniformes, controle de estado, reenvio e integração oficial com o SDK.
- **Backend:** validação de sessão e permissões em cada recurso protegido, endpoints administrativos, integração server-side com logs e serviços de segurança.
- **Coletor:** worker agendado para importar evidências do Clerk e produzir registros normalizados. Não participa da autorização da sessão.
- **Banco de auditoria:** armazenamento separado logicamente das credenciais e dos dados operacionais, acesso mínimo, criptografia e retenção controlada.

### 7.2. Configuração do Clerk

No Dashboard, em instâncias separadas de desenvolvimento/homologação e produção:

1. Habilitar autenticação por senha e e-mail, e exigir verificação de e-mail na criação de conta conforme política.
2. Habilitar Strict user enumeration protection e as proteções de bots/CAPTCHA disponíveis. Testar cobertura específica da estratégia de recuperação, não apenas do login comum.
3. Configurar política de senha e rejeição de senhas comprometidas conforme capacidades do plano. Validar os limites reais de comprimento.
4. Habilitar MFA e Device Trust de acordo com a política; exigir MFA forte para administradores por controles de acesso aplicáveis.
5. Revisar duração de sessão, tarefas pendentes e comportamento de revogação. Não desativar controles para facilitar recuperação.
6. Configurar domínio, remetente, templates em português e autenticação de e-mail conforme as instruções do provedor (DNS/SPF/DKIM/DMARC conforme responsabilidade e suporte do serviço).
7. Verificar acesso aos Application Logs e Email Logs, prazo de retenção, disponibilidade da Backend API de logs e eventuais limitações do plano.
8. Fixar a versão do SDK e da API utilizada pelo coletor. Registrar configuração efetiva e evidências no ambiente de homologação.

### 7.3. Estrutura sugerida de código (Next.js App Router)

```text
src/
  app/
    (auth)/forgot-password/page.tsx
    (auth)/sign-in/[[...sign-in]]/page.tsx
    (protected)/dashboard/page.tsx
    (protected)/admin/security/recovery/page.tsx
    api/admin/security/recovery/route.ts
    api/webhooks/clerk/route.ts        # opcional, eventos complementares
  features/auth/recovery/
    recovery-form.tsx
    recovery-flow.ts
    recovery-messages.ts
    recovery-validation.ts
  server/security/
    authorization.ts
    session-verification.ts
    audit-repository.ts
    clerk-log-collector.ts
    recovery-event-mapper.ts
    notification-outbox.ts
  tests/
    unit/recovery/
    integration/clerk/
    e2e/recovery/
```

O caminho e a nomenclatura são sugestões; devem ser adaptados à estrutura real do projeto. Não é necessário criar endpoints próprios que recebam a senha ou o OTP para encaminhá-los ao Clerk.

### 7.4. Integração com o SDK

Referência para `@clerk/nextjs` v7 ou superior, conforme o guia atual de recuperação. Em versões anteriores, o fluxo utiliza a API legada (`reset_password_email_code`, `attemptFirstFactor`, `resetPassword`, `setActive`), que não deve ser misturada com a API atual.

| Etapa | API atual de referência |
|---|---|
| Inicializar | `signIn.create({ identifier: email })` |
| Enviar código | `signIn.resetPasswordEmailCode.sendCode()` |
| Verificar código | `signIn.resetPasswordEmailCode.verifyCode({ code })` |
| Alterar senha | `signIn.resetPasswordEmailCode.submitPassword({ password, signOutOfOtherSessions: true })` |
| Concluir autenticação | `signIn.finalize(...)` após status `complete` |
| MFA | Fluxo oficial correspondente aos fatores disponíveis na tentativa |
| Tarefa pendente | Fluxo oficial de session tasks; não liberar recursos protegidos enquanto pendente |

Pseudocódigo de orquestração (não é um componente executável completo):

```ts
// signIn vem de useSignIn() no componente cliente.
// Funções de UX, tratamento de erro e MFA abaixo são abstrações da aplicação.

async function solicitar(email: string) {
  const inicio = await signIn.create({ identifier: email });
  if (inicio.error) return tratarInicioSemEnumeracao(inicio.error);

  const envio = await signIn.resetPasswordEmailCode.sendCode();
  if (envio.error) return tratarEnvioSemEnumeracao(envio.error);
  mostrarEtapaCodigo(); // Nunca afirmar entrega confirmada.
}

async function verificar(code: string) {
  const resultado = await signIn.resetPasswordEmailCode.verifyCode({ code });
  if (resultado.error) return tratarErroPublico(resultado.error);
  if (signIn.status === 'needs_new_password') mostrarEtapaSenha();
  else reconciliarEstadoClerk();
}

async function redefinir(password: string) {
  const resultado = await signIn.resetPasswordEmailCode.submitPassword({
    password,
    signOutOfOtherSessions: true,
  });
  if (resultado.error) return tratarErroPublico(resultado.error);
  await continuarAutenticacao();
}

async function continuarAutenticacao() {
  if (signIn.status === 'needs_second_factor') {
    return concluirMfaPeloClerk(); // Depois, reavaliar o status.
  }
  if (signIn.status !== 'complete') return reconciliarEstadoClerk();

  const resultado = await signIn.finalize({
    navigate: async ({ session, decorateUrl }) => {
      if (session?.currentTask) return encaminharTarefaClerk(session.currentTask);
      if (!session) return mostrarLoginConvencional();
      navegarDestinoConfiavel(decorateUrl('/dashboard'));
    },
  });
  if (resultado.error) reconciliarEstadoClerk();
}
```

O código real deverá tratar exceções de transporte e resultados retornados, desabilitar submissões concorrentes na interface, implementar MFA e CAPTCHA conforme o SDK, e mapear erros sem retornar mensagens internas, objetos completos do SDK ou informações de conta ao solicitante. O redirecionamento decorado deve permanecer nos domínios oficiais permitidos pela configuração do Clerk. O backend é responsável por verificar que a sessão está ativa e que o usuário pode acessar o recurso.

### 7.5. Segredos e proteção de rotas

- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`: chave pública da instância correta.
- `CLERK_SECRET_KEY`: exclusivamente servidor/worker; armazenar em gerenciador de segredos, nunca em código, bundle cliente ou logs.
- `CLERK_WEBHOOK_SIGNING_SECRET`: apenas se houver consumo de webhooks; segregado por ambiente.
- Credenciais do banco, da fila e do e-mail de notificação: escopo mínimo e rotação controlada.
- Rotas de recuperação e login são públicas; painel e APIs administrativas exigem autenticação e autorização server-side. Middleware/proxy não substitui controles nos handlers e serviços de dados.
- Para mutações próprias, validar origem/CSRF quando aplicável; proibir CORS permissivo com credenciais. Usar HTTPS, CSP compatível com Clerk, proteção contra XSS e `Cache-Control: no-store` nas páginas/respostas sensíveis.
- Não armazenar código ou senha em `localStorage`, URL, ferramentas de analytics, logs de erro ou gravação de sessões. Desabilitar captura de formulários sensíveis por observabilidade.

## 8. Controles de segurança e limites operacionais

| Controle | Política proposta | Camada e observação |
|---|---|---|
| Validade do código | 10 minutos nominais | Clerk; confirmar no reset real. Relógio do cliente é apenas informativo. |
| Reenvio | Aguardar pelo menos 30 s | UX e limites efetivos do Clerk; respeitar maior tempo indicado em Retry-After. |
| Solicitações repetidas | Alerta a partir de 5 em 15 min por conta-alvo | Auditoria/monitoramento; ajustar com tráfego real. Não alegar bloqueio nativo com esse valor. |
| Volume por origem | Alerta inicial de 30 solicitações em 15 min por origem, se metadado confiável disponível | Monitoramento, sem depender só de IP (NAT e VPN). |
| Tentativas de código | Desejável no máximo 5 inválidas por desafio | Verificar o limite nativo efetivo; se diferente, segurança deve aprovar o limite demonstrado ou bloquear a entrega. |
| Automação | Proteção anti-bot e desafios do provedor | Clerk; testar a API diretamente. |
| Senhas | Política D08 | Clerk como autoridade; validação UX não é controle de segurança. |
| Revogação | Demais sessões após troca | Clerk; confirmar no SDK e plano contratados. |
| Operações sensíveis | Verificação de sessão em tempo real e reverificação conforme política | Backend; falhar de forma segura quando não puder confirmar. |

Limites implementados somente no frontend podem ser contornados por chamadas diretas à Frontend API do Clerk. Um endpoint intermediário ou rate limiter na aplicação não controla necessariamente esse canal. Portanto, não serão apresentados como garantias controles que não possam ser impostos pelo provedor ou por uma arquitetura comprovadamente obrigatória. A ausência de uma configuração necessária deve ser resolvida antes do go-live, com teste adversarial autorizado e registro da decisão.

### 8.1. Enumeração de usuários

A interface deve apresentar a mesma mensagem, etapa e comportamento observável para e-mail cadastrado, desconhecido, inelegível ou bloqueado, quando aplicável, sem diferenças reveladoras em status, corpo, tamanho ou tempo de resposta. Erros globais de indisponibilidade ou limitação podem ser comunicados sem indicar o estado da conta.

Configurar Strict e executar testes comparativos no navegador e nas respostas da API do Clerk. A documentação de Strict não demonstra isoladamente todos os casos do reset; por isso, a equivalência deverá ser verificada em homologação. Caso a API exponha diferenças exploráveis, mascarar a mensagem no frontend não resolve a lacuna. Não publicar até obter mitigação adequada ou revisão formal do fluxo. Uma notificação que o próprio provedor eventualmente envie a um endereço inexistente deve ser considerada na análise de privacidade; não prometer silêncio absoluto do provedor.

### 8.2. Sessões, concorrência e replay

Após alteração da senha, solicitar `signOutOfOtherSessions: true`. Validar que a senha anterior deixa de autenticar e que sessões anteriores não conseguem renovar seus tokens. Um JWT emitido antes da revogação pode continuar válido até expirar; o prazo padrão documentado é de aproximadamente 60 segundos. Não afirmar revogação instantânea de todo token já emitido.

Para operações de alto impacto (alterar e-mail/MFA, privilégios, exportar dados), validar o estado atual da sessão no provedor, além da verificação local e autorização. Se a revogação não estiver disponível no plano ou não for efetiva no reset, não entregar o RF-27 como concluído.

A aplicação não deve emitir uma segunda sessão própria, nem oferecer troca de senha por API administrativa a um solicitante anônimo. Testar uso duplo do OTP, reenvio, corrida entre abas e tentativas em dispositivos distintos. O objetivo é garantir que apenas desafios válidos e contextos autorizados pelo Clerk possam alterar a senha. Se tentativas paralelas distintas permanecerem válidas após um reset, registrar o risco e resolver com o provedor ou adotar alteração formal da arquitetura; não simular invalidação global apenas na UI.

## 9. Auditoria e observabilidade

### 9.1. Significado de “quem pediu recuperação”

Uma solicitação anônima com e-mail de terceiro não prova quem a realizou. O registro deve distinguir:

- **Conta-alvo:** usuário Clerk associado ao identificador, quando confirmado pelo provedor.
- **Solicitante:** não autenticado na etapa inicial; identidade humana desconhecida.
- **Controle do e-mail verificado:** evidência de posse do canal, não prova absoluta da identidade civil.
- **Sessão concluída:** autenticação confirmada, correlacionada à tentativa quando houver identificadores confiáveis.

O painel não deve apresentar uma solicitação inicial como se tivesse sido feita comprovadamente pelo titular.

### 9.2. Fontes de evidência

O fluxo do SDK comunica-se diretamente com o Clerk. Eventos enviados pelo browser são manipuláveis e não bastam como evidência de envio ou alteração. A fonte primária será a coleta server-side dos Application Logs oficiais pela Backend API de logs, com análise da estratégia e do identificador da tentativa. Email Logs são fonte complementar de entrega.

| Evento normalizado interno | Fonte e condição de confirmação |
|---|---|
| `RECOVERY_REQUEST_OBSERVED` | Evidência de preparação da estratégia de recuperação nos logs do Clerk; preservar resultado e conta-alvo quando disponível. Telemetria de UI é marcada como não verificada. |
| `RECOVERY_CODE_REQUEST_ACCEPTED` | `sign_in.prepare_first_factor.passed` com estratégia de reset comprovada em homologação; não implica e-mail entregue. |
| `RECOVERY_CODE_REQUEST_FAILED` | `sign_in.prepare_first_factor.failed`, quando correlacionável à estratégia de recuperação. |
| `RECOVERY_EMAIL_DELIVERED` / `DELIVERY_FAILED` | Evento de entrega do provedor com correlação inequívoca à mensagem de recuperação; se ausente, estado desconhecido. |
| `RECOVERY_CODE_VERIFIED` | `sign_in.attempt_first_factor.passed` quando estratégia e tentativa forem de recuperação. |
| `RECOVERY_CODE_REJECTED` | Evento de falha de primeira verificação, com estratégia compatível. |
| `RECOVERY_PASSWORD_CHANGED` | `user.password.changed` se emitido pelo reset e correlacionado inequivocamente, ou outro evento oficial comprovado no teste do fluxo. Não inferir somente de `user.updated`. |
| `RECOVERY_SESSION_COMPLETED` | Evidência de conclusão de sign-in e sessão correlacionada à tentativa de recuperação; sessão criada não implica ausência de tarefas pendentes. |
| `RECOVERY_RATE_LIMITED` | Fonte oficial se registrada; caso contrário, telemetria agregada marcada como parcial. |
| `RECOVERY_OUTCOME_UNKNOWN` | Falta de evidência, falha de coleta ou impossibilidade de correlacionar resultados. |
| `RECOVERY_NOTICE_SENT` | Aceite confirmado do serviço de notificação pós-troca, com idempotência. |

Os nomes `RECOVERY_*` pertencem à aplicação, não são nomes de webhooks do Clerk. Os eventos oficiais de preparação, tentativa e alteração existem no catálogo de logs, mas a estratégia exata, o payload emitido pelo reset e a possibilidade de correlacioná-los devem ser comprovados com uma recuperação real em homologação. A presença de um log genérico de mudança de senha não prova que se trata de recuperação. Sem essa comprovação, o painel exibirá resultado desconhecido e o requisito de auditoria não será considerado aprovado.

### 9.3. Coleta confiável e persistência

1. Worker consulta a Backend API de Application Logs a cada 1 minuto (meta inicial), usando filtros e paginação documentados para a versão adotada. Não expor a credencial ao navegador.
2. Processar eventos em lotes com cursor/checkpoint persistente e janela de sobreposição inicial de 15 minutos para eventos tardios; deduplicar por identificador estável do evento e instância.
3. Persistir evento normalizado e checkpoint de modo transacional; preservar correlação por identificador de tentativa e verificação, mensagem e sessão quando realmente disponíveis. Não correlacionar apenas por e-mail e proximidade temporal.
4. Em falhas temporárias, repetir a leitura com backoff exponencial e jitter (limite inicial de 5 minutos entre tentativas); obedecer `Retry-After` e alertar sobre atrasos.
5. Reconciliar periodicamente uma janela maior que a sobreposição, dentro da retenção do plano. Exibir lacunas de coleta explicitamente.
6. Armazenar apenas campos permitidos. Não copiar payloads integrais de autenticação para o SIEM. Usar índices, RBAC, backups criptografados e controle de alterações.

A retenção nativa documentada é de 1 dia no Hobby, 7 dias no Pro e 30 dias no Business; Enterprise tem política personalizada. A coleta precisa operar antes que os eventos expirem. Log drains podem ser avaliados em Enterprise. O plano e as permissões reais precisam ser confirmados. O provedor não registra necessariamente operações bloqueadas antes de chegar ao seu processamento; portanto não há promessa de auditoria universal de cada clique ou tentativa bloqueada na borda. Registrar telemetria complementar como não verificada quando pertinente.

### 9.4. Modelo lógico de armazenamento

Exemplo independente de banco; tipos adaptáveis a PostgreSQL ou tecnologia equivalente.

| Campo | Tipo | Finalidade |
|---|---|---|
| id | UUID | Identificador interno imutável |
| instance_id | texto | Instância Clerk e segregação de ambiente |
| source | enum | clerk_log, clerk_email_log, webhook, app_telemetry, notification |
| source_event_id | texto | Identificador de deduplicação da fonte |
| event_type | enum | Evento normalizado |
| provider_event_type | texto opcional | Evento original, sem payload sensível |
| occurred_at / ingested_at | timestamp UTC | Horário do evento e da ingestão |
| clerk_user_id | texto opcional | Conta-alvo confirmada, se disponível |
| sign_in_id | texto opcional | Correlação da tentativa |
| verification_id | texto opcional | Correlação técnica, não armazenar código |
| session_id | texto opcional | Identificador de sessão, não o token JWT |
| identifier_hmac | texto opcional | Correlação pseudonimizada de e-mail com chave secreta do servidor |
| organization_scope | texto opcional | Escopo organizacional validado; nunca derivado de input não confiável |
| result | enum | accepted, rejected, confirmed, unknown |
| assurance | enum | provider_verified, app_observed, unverified |
| reason_category | texto opcional | Categoria sanitizada, sem mensagem bruta |
| origin_pseudonym | texto opcional | Origem pseudonimizada, apenas se justificada e disponível |

Restrição única proposta: `(instance_id, source, source_event_id)`. Índices: `(occurred_at)`, `(clerk_user_id, occurred_at)`, `(sign_in_id, occurred_at)`, `(event_type, occurred_at)`. A ausência de dados de correlação deve ser representada por NULL, nunca preenchida por suposição.

A pseudonimização com HMAC não torna dados pessoais anônimos. A chave deverá ser protegida e versionada para permitir rotação controlada. A consulta administrativa pode resolver o e-mail atual da conta no Clerk sob autorização; não precisa armazenar o e-mail integral em cada evento.

### 9.5. Webhooks complementares

Webhooks podem auxiliar na sincronização de usuários e eventos de sessão, mas não substituem os logs de recuperação. Consumir apenas tipos de evento efetivamente disponíveis no Dashboard e necessários ao projeto. Validar assinatura via `verifyWebhook`, utilizar `svix-id` para deduplicação, persistir antes de responder 2xx e suportar eventos fora de ordem. Se a persistência falhar, retornar erro para permitir nova entrega. Nunca confiar em webhook sem assinatura nem conceder acesso em função de webhook assíncrono.

### 9.6. Painel administrativo

Rota proposta: `/admin/security/recovery`. API de leitura: `GET /api/admin/security/recovery?from=...&to=...&status=...&cursor=...`.

Exigir permissões server-side como `security:recovery:read`, com MFA e reverificação quando aplicável. Consultas paginadas (50 registros por padrão, máximo 100) devem aceitar somente filtros validados; acesso por organização requer vínculo inequívoco, e eventos sem escopo ficam restritos à equipe global de segurança. A consulta deverá informar data/hora, conta-alvo mascarada ou ID, origem da evidência, resultado, identificador de correlação e saúde da coleta. Exportações, se implementadas, exigem permissão distinta, justificativa e auditoria de acesso.

Nenhum operador poderá consultar OTPs, senhas, JWTs, cookies ou URLs autenticadoras. O painel não permite redefinir senhas em nome do usuário.

### 9.7. Notificação de segurança

Após confirmar a alteração de senha por evento oficial, verificar se o Clerk já envia notificação correspondente na instância. Se não enviar, criar notificação transacional própria por meio de outbox, acionada por evidência confiável de alteração. A chave de idempotência deve referenciar o evento de origem; retentativas não podem produzir notificações em massa. Usar apenas destinatário confirmado no Clerk, avaliar corrida com alteração de e-mail e nunca aceitar um destinatário fornecido pelo navegador. O e-mail deverá informar que houve alteração e indicar o canal oficial para reportar atividade desconhecida, sem incluir credenciais. A falha no envio não deve reverter a senha nem conceder acesso indevido; gerar alerta e retentar conforme política.

## 10. Tratamento de falhas e resiliência

| Cenário | Resposta esperada |
|---|---|
| E-mail inválido sintaticamente | Indicar formato inválido sem consulta pública de existência. |
| Conta desconhecida, inelegível ou bloqueada | Resposta pública não enumerável; sem sessão indevida. |
| Código incorreto | Mensagem genérica de código inválido ou expirado; respeitar limite do provedor. |
| Código expirado ou consumido | Não aceitar troca; solicitar novo desafio conforme estado oficial. |
| Senha fora da política | Informar requisitos de senha sem registrar o valor; permitir correção enquanto o contexto for válido. |
| E-mail atrasado, spam ou bounce | Orientar spam e reenvio controlado; usar logs de entrega para diagnóstico interno. |
| Perda do navegador ou tentativa | Reiniciar recuperação quando não houver estado retomável; não transportar OTP em URL. |
| 429 | Respeitar Retry-After; não enviar repetidamente nem criar outra tentativa automática. |
| Timeout ao solicitar OTP | Estado indeterminado; não reenviar automaticamente; oferecer reenvio após cooldown. |
| Timeout após envio da nova senha | Não repetir automaticamente a mutação; consultar estado atual, tentar concluir sessão se confirmado ou orientar login convencional. |
| Troca confirmada, sessão falhou | Senha permanece alterada; concluir autenticação pelo login normal. Nunca voltar à senha anterior. |
| MFA indisponível | Manter acesso bloqueado; oferecer recuperação de MFA separada. |
| Clerk indisponível | Mensagem de indisponibilidade e retentativa manual; jamais autenticar por bypass ou banco local. |
| Banco/worker de auditoria indisponível | Recuperação nativa continua sob controles do Clerk; preservar fonte, alertar, reconciliar e indicar lacuna no painel. Se retenção estiver em risco, escalar incidente. |
| Notificação falhou | Repetir pela outbox com idempotência e alertar após falhas persistentes. |
| Webhook duplicado ou atrasado | Deduplicar e processar sem pressupor ordenação. |
| Conta banida ou permissões alteradas durante o reset | Revalidar autorização no servidor antes do acesso; não remover restrições. |
| Suspeita de comprometimento da conta | Orientar canal de segurança e revogar sessões conforme runbook; não ignorar MFA. |

## 11. Requisitos não funcionais e operação

| ID | Requisito / critério mensurável |
|---|---|
| RNF-27.01 | Confidencialidade: zero senha, OTP ou token de sessão nos logs, URLs e armazenamento próprio. |
| RNF-27.02 | Integridade: toda mudança de senha autorizada exclusivamente pelo Clerk; nenhuma alteração baseada em estado local. |
| RNF-27.03 | Desempenho: p95 ≤ 3 s para resposta de solicitação e p95 ≤ 3 s para resposta de alteração, excluindo entrada humana, MFA e entrega de e-mail. |
| RNF-27.04 | Entrega: objetivo inicial de 95% dos e-mails aceitos para destinatários de teste válidos e entregáveis em até 60 s, medido pelos eventos de entrega disponíveis; não garante chegada à caixa de entrada. |
| RNF-27.05 | Disponibilidade: meta de 99,9% mensal do fluxo técnico em condições normais, dependente do SLA do Clerk e demais serviços; medir por testes sintéticos autorizados e controlados. |
| RNF-27.06 | Auditoria: p95 de ingestão ≤ 5 min após disponibilização do evento pela fonte; alerta se atraso ultrapassar 10 min. |
| RNF-27.07 | Recuperação de auditoria: RPO proposto de 5 min para dados persistidos e RTO de 4 h; reconciliar pelo provedor enquanto houver retenção disponível. |
| RNF-27.08 | Retenção: 180 dias para auditoria normalizada como proposta; descarte automatizado, incluindo política de expiração de backups e exceções legais autorizadas. |
| RNF-27.09 | Acessibilidade: navegação por teclado, foco visível, labels, mensagens associadas aos campos e compatibilidade com leitores de tela; meta WCAG 2.2 AA. |
| RNF-27.10 | Escalabilidade: suportar carga nominal inicial de 10 solicitações/s no conjunto do sistema, condicionada a quotas do provedor; confirmar dimensionamento por teste controlado, sem disparo massivo real de e-mails. |

Metas são propostas para validação pelo produto e infraestrutura, não SLAs contratados do fornecedor. Avaliar base de usuários, tráfego esperado e capacidade do plano antes de ratificar os números.

### 11.1. Monitoramento e alertas

Métricas: solicitações observadas, preparação aceita/rejeitada, códigos verificados, trocas confirmadas, sessões concluídas, 429, latência p95, falhas de entrega, atraso de ingestão, duplicidades e notificações pendentes. Separar denominadores e estados desconhecidos; não confundir taxa de sucesso técnico com abandono humano. Não usar e-mails ou IDs individuais como labels de métricas de alta cardinalidade.

Alertas iniciais: 5 solicitações por conta-alvo em 15 min; volume atípico por origem; taxa de 429 acima da linha de base; 5xx acima de 5% por 5 min (com volume mínimo de 20 operações); atraso de auditoria acima de 10 min; fila de notificações atrasada por mais de 10 min. Revisar falsos positivos após homologação e após a primeira semana de produção.

### 11.2. Privacidade e LGPD

Documentar finalidade dos logs, base legal aplicável e responsabilidades entre controlador e operador, com validação jurídica. Minimizar e proteger identificadores e endereços de origem, limitar acesso por necessidade, registrar consultas administrativas, definir retenção e descarte, avaliar subprocessadores e transferências internacionais. Não usar logs de recuperação para finalidades incompatíveis. O prazo de 180 dias é uma decisão operacional proposta, não uma afirmação de obrigação legal.

## 12. Análise de ameaças

| Ameaça | Impacto | Mitigação / risco residual |
|---|---|---|
| Enumeração de usuários | Exposição de cadastros | Strict, resposta uniforme e verificação direta da API. |
| Força bruta de OTP | Tomada de conta | Verificação nativa, expiração, limites e proteção anti-bot; validar limites efetivos. |
| Flood de e-mails | Abuso, custo, indisponibilidade | Cooldown, limites nativos e alertas; evitar bloqueio permanente induzido por terceiros. |
| Reutilização ou corrida de desafios | Alterações indevidas | Estado e consumo no provedor; testes de concorrência. |
| Caixa postal comprometida | Controle do canal de recuperação | MFA preservado, notificações e reverificação de operações sensíveis; risco residual para contas sem MFA. |
| Sessão anterior comprometida | Continuidade de acesso do invasor | Revogação, JWT curto e consulta live para ações críticas. |
| Redirecionamento aberto | Phishing e vazamento de contexto | Destino fixo ou allowlist de origens oficiais. |
| XSS ou captura de formulário | Roubo de OTP/senha | CSP, dependências revisadas, sem captura de formulário ou logs sensíveis. |
| Webhook falso ou repetido | Auditoria fraudulenta | Assinatura, idempotência e fonte autoritativa. |
| Escalada administrativa / IDOR | Exposição de auditoria | RBAC server-side, escopo por organização, testes de acesso cruzado. |
| Perda de logs | Falta de rastreabilidade | Coleta persistente, reconciliação, alertas e monitoramento de retenção. |
| Vazamento de chave Clerk | Controle de identidade | Secret manager, segregação, privilégio mínimo possível, rotação e resposta a incidente. |
| Dependência externa indisponível | Recuperação inacessível | Falha segura, feedback, monitoramento e runbook. |

## 13. Plano de implementação

| Fase | Tarefas | Entregável / responsável |
|---|---|---|
| 1. Descoberta e aprovação | Levantar SDK, plano, regras de conta e MFA; ratificar OTP versus link, retenção e ingresso automático. | ADRs aprovados / Produto + Segurança |
| 2. Prova de conceito | Executar reset real em homologação; coletar estados, validade, reenvio, enumeração, revogação e logs. | Matriz de capacidades e evidências / Dev + QA |
| 3. Configuração | Ajustar Dashboard, domínio de e-mail, proteção, chaves e ambientes. | Checklist de configuração reproduzível / Infra |
| 4. Fluxo de interface | Implementar etapas, estados, MFA, mensagens, acessibilidade e fallback de login. | PR de recuperação / Dev |
| 5. Backend e auditoria | Implementar autorização, coletor, persistência, reconciliação, notificações e painel. | PRs e migrações / Dev + Infra |
| 6. Segurança e QA | Testes unitários, integração, E2E, concorrência, falhas, privacidade e isolamento. | Relatório com evidências / QA + Segurança |
| 7. Publicação | Deploy controlado, smoke tests, alertas, dashboards e rollback ensaiado. | Release e runbook / Infra + Dev |
| 8. Operação | Acompanhar métricas e incidentes; revisar limites, custos, SLA e falsos positivos. | Relatório operacional / SecOps |

Dependência crítica: a fase 2 deve preceder o desenvolvimento definitivo da auditoria e dos controles de sessão. Não assumir que o catálogo de logs demonstra automaticamente a emissão e correlação de todos os eventos do reset.

## 14. Critérios de aceitação e plano de testes

Executar em instância exclusiva de teste, com contas e caixas postais autorizadas. Testes de abuso e concorrência não devem disparar e-mails para usuários reais. Automatizar testes de lógica própria; usar testes de integração reais para garantias dependentes do Clerk. Não substituir estes últimos por mocks como evidência de segurança.

| ID | Cenário / entrada | Resultado esperado | Tipo |
|---|---|---|---|
| CA-01 | Conta elegível, OTP correto e senha válida | Troca confirmada, nova sessão ativa se sem pendências, acesso autorizado. | E2E |
| CA-02 | E-mail desconhecido versus cadastrado | Respostas públicas equivalentes; nenhuma conta criada. | Segurança/API |
| CA-03 | Conta exclusivamente SSO ou e-mail não verificado | Recuperação não concede acesso nem cria senha por bypass. | Integração |
| CA-04 | Código inválido | Troca não ocorre, sessão não é emitida. | E2E |
| CA-05 | Código após prazo efetivo | Rejeição pelo provedor; reinício permitido. | Integração |
| CA-06 | Reutilizar código consumido | Nenhuma segunda alteração autorizada com o mesmo desafio. | Segurança |
| CA-07 | Reenviar código durante cooldown e após cooldown | Limites efetivos obedecidos; comportamento de validade do código anterior documentado e seguro. | Integração |
| CA-08 | Dois envios simultâneos de nova senha na mesma tentativa | Não realizar duas alterações com o mesmo desafio consumido; resultado reconciliado. | Concorrência |
| CA-09 | Duas tentativas independentes de recuperação | Comportamento pós-reset validado; nenhuma tentativa antiga pode ser usada indevidamente, conforme D04. | Segurança |
| CA-10 | Senha fraca/comprometida | Rejeição pelo Clerk conforme política, sem persistência local. | Integração |
| CA-11 | Login com senha anterior e nova após reset | Senha anterior falha; nova funciona mediante demais verificações. | E2E |
| CA-12 | Sessões anteriores em dois navegadores | Revogadas; tokens deixam de renovar e recursos sensíveis rejeitam sessões revogadas. | Segurança |
| CA-13 | Conta com MFA habilitado | Desafio adicional exigido; sem acesso antes da conclusão. | E2E |
| CA-14 | Sessão com tarefa obrigatória | Encaminhamento correto; APIs protegidas inacessíveis até ativação. | E2E |
| CA-15 | Conta bloqueada/banida | Sem acesso indevido ou remoção da restrição. | Segurança |
| CA-16 | API responde 429 ou erro de transporte | Feedback seguro, respeito ao cooldown, sem retry destrutivo. | Resiliência |
| CA-17 | Resposta de mudança de senha perdida | Estado reconciliado ou login convencional; senha nunca revertida. | Resiliência |
| CA-18 | Clerk indisponível | Sem bypass; erro de disponibilidade sem enumeração. | Resiliência |
| CA-19 | Falha do worker por 20 min | Alerta, retomada com deduplicação e recuperação dos eventos ainda retidos. | Integração |
| CA-20 | Evento duplicado e fora de ordem | Um registro lógico por evento; resultado não regride erroneamente. | Integração |
| CA-21 | Reset versus alteração comum de senha | Painel distingue as origens quando evidência suficiente; não inventa correlação. | Auditoria |
| CA-22 | Solicitação anônima para conta de terceiro | Conta-alvo identificada quando disponível; solicitante não atribuído ao titular. | Auditoria |
| CA-23 | Usuário comum acessa API administrativa diretamente | 401/403 conforme estado; nenhum dado retornado. | Segurança |
| CA-24 | Administrador de outra organização | Nenhum evento fora do escopo autorizado. | Segurança |
| CA-25 | Inspecionar logs, URLs, analytics e banco | Ausência de senha, OTP, cookies e JWT. | Segurança |
| CA-26 | Webhook com assinatura inválida/replay | Inválido rejeitado; replay não duplica processamento. | Segurança |
| CA-27 | Destino externo informado pelo usuário | Redirecionamento externo não permitido. | Segurança |
| CA-28 | Troca de senha confirmada e falha de notificação | Troca preservada; alerta e recuperação idempotente da notificação. | Integração |
| CA-29 | Fluxo com leitor de tela e teclado | Etapas compreensíveis e utilizáveis, sem captura indevida de formulário. | Acessibilidade |
| CA-30 | Carga nominal e latência | Metas de RNF verificadas e quotas documentadas. | Performance |
| CA-31 | Expiração da retenção definida | Dados eliminados conforme política e exceções legais documentadas. | Privacidade |
| CA-32 | Proteção direta contra abuso no Clerk | Limites e anti-enumeração demonstrados sem depender de JavaScript da aplicação. | Segurança/API |

### 14.1. Exemplos de aceitação em Gherkin

```gherkin
Funcionalidade: Recuperação de acesso com Clerk

  Cenário: Recuperação válida sem pendências de segurança
    Dado que existe uma conta elegível com e-mail verificado
    E que o titular possui um desafio de recuperação válido
    Quando comprovar o controle do e-mail e cadastrar uma senha válida
    Então o Clerk deverá confirmar a troca da senha
    E as demais sessões deverão ser revogadas conforme a política
    E uma nova sessão autorizada deverá ser ativada
    E a auditoria deverá registrar o resultado confirmado

  Cenário: Recuperação de conta com MFA
    Dado que a conta exige um segundo fator
    Quando o titular comprovar o controle do e-mail e redefinir a senha
    Então o acesso aos recursos protegidos deverá permanecer bloqueado
    Até que as verificações exigidas pelo Clerk sejam concluídas

  Cenário: Solicitação para uma conta inexistente
    Dado um endereço de e-mail válido sintaticamente sem conta elegível
    Quando uma recuperação for solicitada
    Então a resposta pública não deverá revelar a existência da conta
    E nenhuma conta ou sessão deverá ser criada indevidamente

  Cenário: Falha de auditoria após a redefinição
    Dado que a alteração de senha foi confirmada pelo Clerk
    E que o coletor de logs está temporariamente indisponível
    Quando o coletor retornar à operação dentro da retenção da fonte
    Então os eventos recuperáveis deverão ser persistidos sem duplicidade
    E qualquer lacuna irrecuperável deverá ser sinalizada
```

## 15. Deploy, contingência e rollback

1. Aplicar configuração em homologação e executar os critérios de aceitação bloqueantes. Fazer backup da configuração e exportar evidências sem dados sensíveis.
2. Publicar migrações de auditoria compatíveis com a versão anterior, habilitar worker e alertas antes de expor o novo fluxo.
3. Liberar gradualmente a interface por feature flag, mantendo os controles obrigatórios no Clerk. Verificar que rotas alternativas já existentes não contradizem a política; ocultar botão não desativa a estratégia na API do provedor.
4. Executar smoke test de recuperação com conta técnica controlada e validar e-mail, troca, sessões, MFA, logs e painel.
5. Em regressão, desabilitar a nova interface e retornar à versão segura previamente aprovada do fluxo, inclusive componente nativo se atender aos controles. Preservar alterações de senha já realizadas e trilhas de auditoria. Não restaurar senhas antigas ou remover controles de proteção.
6. Em incidente crítico sem fallback seguro, suspender o fluxo afetado no limite efetivamente controlável pelo provedor, comunicar indisponibilidade e acionar suporte Clerk/SecOps. Não expor rota administrativa para recuperação anônima.

**Runbook mínimo:** verificar saúde da instância e do serviço de e-mail; avaliar erros e 429; consultar atraso do coletor e retenção restante; investigar eventos correlacionados sem acessar segredos; em comprometimento, revogar sessões e rotacionar chaves afetadas conforme escopo; comunicar responsáveis e documentar linha do tempo e resolução.

## 16. Definition of Done e bloqueadores de publicação

- [ ] Aprovação formal do OTP no lugar do link autenticador e do login automático condicionado.
- [ ] Versão real do SDK, plano, quotas e configurações do Clerk verificados.
- [ ] Validade, consumo, concorrência, limites e proteção contra enumeração demonstrados no fluxo real.
- [ ] Política de elegibilidade, senha, MFA e contas privilegiadas aplicada e testada.
- [ ] Revogação de sessões comprovada, inclusive janela residual de JWT e ações sensíveis.
- [ ] Eventos oficiais de recuperação identificados, correlacionados e persistidos; limites de cobertura e lacunas conhecidos.
- [ ] Consulta administrativa autorizada, com isolamento, retenção e proteção de dados aprovados.
- [ ] Notificação pós-troca comprovada; retry seguro e deduplicação validados.
- [ ] Todos os critérios críticos aprovados, sem vulnerabilidades impeditivas abertas.
- [ ] Monitoramento, alertas, runbook e rollback ensaiados; configuração e decisões versionadas.

**Situação desta entrega:** o documento resolve as ambiguidades por meio de decisões explícitas e define como verificar cada garantia. Não houve implementação, inspeção do ambiente, execução de testes ou confirmação do plano contratado. As pendências acima são condições objetivas de liberação, não lacunas a serem ignoradas pelo desenvolvedor. Se o Clerk não oferecer uma capacidade obrigatória, a decisão deve ser revista e registrada formalmente antes da publicação; não criar bypass de autenticação para satisfazer artificialmente o requisito.

## 17. Referências técnicas

Documentação consultada em 04/12/2026. Os detalhes devem ser confrontados com a versão fixada do SDK e a instância utilizada.

1. Clerk — [Custom forgot password flow](https://clerk.com/docs/guides/development/custom-flows/authentication/forgot-password).
2. Clerk — [Legacy forgot password flow](https://clerk.com/docs/guides/development/custom-flows/authentication/legacy/forgot-password).
3. Clerk — [Email links](https://clerk.com/docs/guides/development/custom-flows/authentication/email-links).
4. Clerk — [Sign-up and sign-in options](https://clerk.com/docs/guides/configure/auth-strategies/sign-up-sign-in-options).
5. Clerk — [User enumeration protection](https://clerk.com/docs/guides/protect/user-enumeration-protection).
6. Clerk — [Password protection and rules](https://clerk.com/docs/guides/secure/password-protection-and-rules).
7. Clerk — [Rate limits](https://clerk.com/docs/guides/how-clerk-works/system-limits).
8. Clerk — [Session tasks](https://clerk.com/docs/guides/development/custom-flows/authentication/session-tasks).
9. Clerk — [MFA account recovery](https://clerk.com/docs/guides/secure/mfa-recovery).
10. Clerk — [Session security and revocation](https://clerk.com/articles/how-to-secure-monitor-and-revoke-user-sessions-with-clerk).
11. Clerk — [Application Logs](https://clerk.com/docs/guides/dashboard/logs/application-logs).
12. Clerk — [Dashboard Logs: retenção e planos](https://clerk.com/docs/guides/dashboard/logs/overview).
13. Clerk — [Backend API: logs](https://clerk.com/changelog/2026-10-30-application-logs-backend-api).
14. Clerk — [Email Logs](https://clerk.com/docs/guides/dashboard/logs/email-logs).
15. Clerk — [Webhooks overview](https://clerk.com/docs/guides/development/webhooks/overview).
16. Clerk — [Email deliverability](https://clerk.com/docs/guides/development/troubleshooting/email-deliverability).
17. Clerk — [Reverification for sensitive actions](https://clerk.com/docs/guides/secure/reverification).
18. OWASP — [Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html).
19. OWASP — [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
