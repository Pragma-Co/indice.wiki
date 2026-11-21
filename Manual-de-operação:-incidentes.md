# Manual de operação: incidentes de dados pessoais e backups

Atualizado em 20/11/2026. Para quem vai tratar um incidente no Índice sem ter experiência com programação. O que o sistema faz e por quê está em [plan.md](https://github.com/Pragma-Co/backend-indice/blob/develop/docs/incident-response/plan.md); o roteiro curto para apresentar o fluxo está em [demo.md](https://github.com/Pragma-Co/backend-indice/blob/develop/docs/incident-response/demo.md). Este manual é o passo a passo completo: cada etapa diz o que digitar, o que vai aparecer e o que fazer se der errado.

## Como funciona, em uma página

Um incidente de dados pessoais é qualquer situação em que dados de pessoas (nome, e-mail, cargo, senha, histórico de acesso, conteúdo de documentos) vazaram, foram acessados por quem não devia ou se perderam. A LGPD exige que a empresa registre o que aconteceu, contenha o problema, avise a ANPD (Autoridade Nacional de Proteção de Dados) quando o caso for relevante e avise as pessoas afetadas.

O Índice guarda tudo isso em um registro próprio, que só administradores (perfil ADMIN) operam. Não existe tela para isso no site: o registro é operado por comandos digitados em um terminal, e consultado no painel administrativo do Django. Cada incidente passa por cinco etapas, sempre nesta ordem:

| Etapa | Nome no sistema | O que acontece |
| --- | --- | --- |
| 1. Registro | `REPORTED` | O administrador abre o incidente. O sistema gera a referência (`INC-2026-0001`) e calcula o prazo da ANPD: 3 dias úteis depois da detecção. |
| 2. Contenção | `CONTAINMENT` | As medidas para parar o problema são registradas como ações. |
| 3. Análise | `ANALYSIS` | A causa raiz é identificada e registrada. |
| 4. Resolução | `RESOLVED` | As medidas foram concluídas. |
| 5. Encerramento | `CLOSED` | Só é aceito com pelo menos uma ação registrada, as pessoas afetadas comunicadas e a ANPD comunicada quando exigido. Depois disso nada mais pode ser alterado. |

Duas voltas são permitidas: da análise para a contenção (a contenção não bastou) e da resolução para a análise (o problema voltou). Qualquer outro salto o sistema recusa.

A comunicação às pessoas afetadas é feita pelo próprio sistema, por e-mail, para os usuários listados no incidente. A comunicação à ANPD é feita fora do sistema, no canal da própria ANPD, e o administrador registra a data. Toda consulta e toda alteração ficam na trilha de auditoria, que não pode ser editada nem apagada.

Em paralelo, o servidor gera cópias de segurança (snapshots) criptografadas dos dois bancos de dados: PostgreSQL a cada 4 horas, guardado por 7 dias; MongoDB uma vez por dia, guardado por 30 dias. A seção [Backups](#backups) explica como conferir e como abrir uma cópia.

## Antes de começar

Você vai precisar de:

- **O Índice em funcionamento.** Na máquina onde ele está instalado, a pasta `backend` contém o arquivo `docker-compose.yml`. Se o sistema roda em um servidor, peça ao responsável pela infraestrutura o endereço de acesso e, para os comandos que começam com `docker compose`, acesso a esse servidor (ou peça que ele os execute).
- **Um terminal.** No Linux e no macOS, o aplicativo Terminal. No Windows, o terminal do Ubuntu (WSL), que é o mesmo usado para instalar o sistema. Os comandos deste manual não funcionam no PowerShell nem no Prompt de Comando.
- **Uma conta de administrador.** Seu e-mail e senha de login no Índice, com perfil ADMIN. Qualquer outro perfil recebe "sem permissão" em todas as operações deste manual. No ambiente de demonstração a administradora é `marina.duarte@akaer.local`, com a senha definida por quem carregou os dados de exemplo (`SEED_PASSWORD` no arquivo `.env`).
- **O contato da infraestrutura.** Só ele tem a chave que abre os backups (`BACKUP_ENCRYPTION_KEY`), configurada no arquivo `.env` do servidor. Você não precisa dela para tratar um incidente, só para os backups.

Como ler os comandos: tudo o que está em caixa cinza é para copiar e colar no terminal, uma caixa por vez, e apertar Enter. O que estiver entre `<` e `>` você substitui pelo seu valor, sem os sinais. Os comandos devem ser digitados sempre na mesma janela do terminal: ao fechar a janela, a sessão acaba e é preciso entrar de novo (seção 1).

Confira que o sistema está de pé. Na pasta `backend` da máquina onde ele está instalado:

```bash
docker compose ps
```

Deve aparecer uma linha por serviço (`api6-django`, `api6-postgres`, `api6-mongodb`, `api6-mailpit`) com `Up` na coluna de status. Se não aparecer nada, ou aparecer `Exit`, inicie o sistema com `docker compose up -d` e espere um minuto. Se continuar fora, chame a infraestrutura.

Confira também pelo navegador: `http://127.0.0.1:8000/health/` (ou o endereço do servidor seguido de `/health/`) deve mostrar `"status": "ok"` com os dois bancos `"connected": true`.

## 1. Entrar no sistema pelo terminal

O sistema exige, além do login, um código de segurança em toda operação que altera dados (o token CSRF). O bloco abaixo pede esse código, faz o login, lê o código novo que o login gera e cria o atalho `api`, que daqui em diante cuida disso sozinho. Troque o endereço se o sistema não estiver na sua máquina, e o e-mail e a senha pelos seus.

```bash
BASE=http://127.0.0.1:8000
curl -s -c cookies.txt "$BASE/auth/csrf"
CSRF=$(grep csrftoken cookies.txt | awk '{print $7}')
curl -s -b cookies.txt -c cookies.txt -H "X-CSRFToken: $CSRF" -H "Content-Type: application/json" \
  -X POST "$BASE/auth/login" -d '{"email": "<seu e-mail>", "password": "<sua senha>"}'
CSRF=$(grep csrftoken cookies.txt | awk '{print $7}')
api() { curl -s -b cookies.txt -c cookies.txt -H "X-CSRFToken: $CSRF" -H "Content-Type: application/json" "$@"; }
```

O login responde com seus dados em uma linha longa que começa com `{"id":`. Confirme que deu certo:

```bash
api "$BASE/users/me"
```

Deve aparecer seu nome e `"role": "ADMIN"`.

Se der errado:

| O que apareceu | O que significa | O que fazer |
| --- | --- | --- |
| `{"error": "InvalidCredentials"}` | E-mail ou senha errados, ou conta desativada | Confira os dados e repita o bloco inteiro |
| `{"error": "LegalAcceptanceRequired"}` | Sua conta ainda não aceitou o termo de tratamento de dados | Entre uma vez pelo site do Índice e aceite o termo na tela, ou use o bloco abaixo |
| `{"error": "AuthenticationRequired"}` | A sessão não foi criada ou a janela foi fechada | Repita o bloco inteiro |
| `Connection refused` ou nada aparece | O sistema não está de pé ou o endereço está errado | Veja "Antes de começar" |

Para aceitar o termo pelo terminal (ele aceita todas as cláusulas da versão vigente, o mesmo que a tela faz):

```bash
api -X POST "$BASE/users/me/legal-acceptances" -d "$(api "$BASE/users/me/legal-pending" | python3 -c "
import sys, json
v = json.load(sys.stdin)['results'][0]['current_version']
print(json.dumps({'version_id': v['id'], 'consents': [{'clause_id': c['id'], 'accepted': True} for c in v['clauses']]}))")"
```

A sessão dura enquanto a janela do terminal estiver aberta. Para sair: `api -X POST "$BASE/auth/logout"` e apague o arquivo `cookies.txt`, que guarda a sessão (`rm cookies.txt`).

## 2. Registrar o incidente

Antes de digitar, reúna as informações. A tabela diz o que o sistema pede, em que campo e quais valores aceita.

| O que informar | Campo | Valores aceitos |
| --- | --- | --- |
| Um título curto | `title` | Texto livre, até 200 caracteres |
| O que aconteceu, com detalhes (uso interno, nunca enviado aos afetados) | `description` | Texto livre |
| Tipo do incidente | `incident_type` | `UNAUTHORIZED_ACCESS` acesso não autorizado · `IMPROPER_DISCLOSURE` divulgação indevida · `DATA_LOSS` perda ou destruição de dados · `CREDENTIAL_EXPOSURE` exposição de senhas ou credenciais · `MISDIRECTED_DELIVERY` envio ao destinatário errado · `MALICIOUS_SOFTWARE` software malicioso · `OTHER` outro |
| Gravidade | `severity` | `LOW` · `MEDIUM` · `HIGH` · `CRITICAL`. De `MEDIUM` para cima o sistema já marca a ANPD como obrigatória |
| Quando aconteceu | `occurred_at` | Data e hora no formato `2026-11-16T14:00:00-03:00` (ano-mês-dia, a letra T, hora:minuto:segundo e o fuso de Brasília, `-03:00`). Não pode estar no futuro |
| Quando foi percebido | `detected_at` | Mesmo formato. Não pode ser antes de `occurred_at`. Se omitir, vale o momento do registro |
| Quais dados pessoais estão envolvidos | `affected_data_categories` | Lista com um ou mais de: `IDENTIFICATION` nome e e-mail · `CREDENTIALS` senhas · `PROFESSIONAL` cargo e área · `ACCESS_HISTORY` histórico de acesso e auditoria · `DOCUMENT_CONTENT` conteúdo de documentos técnicos · `OTHER` |
| Quantas pessoas foram afetadas | `affected_subjects_count` | Número inteiro. Opcional |
| Quem foi afetado (usuários do Índice) | `affected_user_ids` | Lista de números de usuário. São essas pessoas que receberão o e-mail da seção 6 |
| Quais documentos foram envolvidos | `affected_document_ids` | Lista de números de documento. Opcional |
| Quem vai conduzir o tratamento | `assigned_to_id` | Número de um usuário administrador. Opcional; pode ser definido depois |

Para descobrir o número de um usuário, liste todos os usuários ativos (número, nome, e-mail):

```bash
api "$BASE/users" | python3 -c "import sys, json; [print(u['id'], u['name'], u['email']) for u in json.load(sys.stdin)]"
```

O número de um documento é o que aparece no endereço da página dele no site (`/documents/57` é o documento 57). Também dá para procurar pelo terminal, trocando a palavra da busca:

```bash
api "$BASE/documents?q=<palavra do título>" | python3 -c "import sys, json; [print(d['id'], d['code'], d['title']) for d in json.load(sys.stdin)['results']]"
```

Agora o registro. Edite os valores antes de colar; mantenha as aspas e as vírgulas como estão.

```bash
api -X POST "$BASE/security/incidents" -d '{
  "title": "Planilha enviada ao fornecedor errado",
  "description": "Planilha com nome, e-mail e cargo de 12 colaboradores anexada ao e-mail errado",
  "incident_type": "MISDIRECTED_DELIVERY",
  "severity": "HIGH",
  "occurred_at": "2026-11-16T14:00:00-03:00",
  "detected_at": "2026-11-17T09:30:00-03:00",
  "affected_data_categories": ["IDENTIFICATION", "PROFESSIONAL"],
  "affected_subjects_count": 12,
  "affected_user_ids": [3, 13],
  "affected_document_ids": [57]
}'
```

O que você vai ver: uma resposta longa com o incidente completo. Localize nela:

- `"id": 1`: o número do incidente. **Anote: ele entra em todos os comandos seguintes** (neste manual, `<N>`).
- `"reference": "INC-2026-0001"`: a referência para citar em e-mails e relatórios.
- `"status": "REPORTED"`: etapa 1.
- `"authority_notification": {"required": true, "due_at": "2026-11-20T..."}`: se a ANPD precisa ser comunicada e até quando (3 dias úteis depois de `detected_at`).

Se der errado: uma resposta que começa com `{"errors":` lista os campos com problema e um código. `required` falta o campo; `invalid` o valor está no formato errado (confira datas e listas); `invalid_choice` o valor não está entre os aceitos (confira maiúsculas); `in_the_future` a data está no futuro; `before_occurrence` a detecção é anterior à ocorrência; `not_found` um número de usuário ou documento não existe; `not_security_officer` o `assigned_to_id` não é administrador. `{"error": "InvalidJSON"}` significa aspas ou vírgulas faltando no bloco: copie de novo e edite com cuidado.

## 3. Registrar as medidas tomadas

Cada medida vira uma ação no incidente, com tipo, descrição, quem fez e quando. Registre as medidas conforme forem acontecendo; o encerramento exige pelo menos uma.

| Tipo | Quando usar |
| --- | --- |
| `CONTAINMENT` | Parar o problema: revogar um acesso, pedir a exclusão do e-mail enviado por engano, bloquear uma conta |
| `ERADICATION` | Eliminar a causa: corrigir a configuração, remover o software malicioso |
| `RECOVERY` | Voltar ao normal: restaurar dados, reativar o serviço |
| `COMMUNICATION` | Avisos feitos fora do sistema: reunião com a diretoria, nota ao cliente |
| `OTHER` | Qualquer outra |

```bash
api -X POST "$BASE/security/incidents/<N>/actions" -d '{"kind": "CONTAINMENT", "description": "Pedido de exclusão do e-mail ao fornecedor, confirmado por telefone"}'
```

Se omitir `performed_at`, vale o momento do registro; para registrar uma medida feita antes, acrescente `"performed_at": "2026-11-17T10:15:00-03:00"`. Se outra pessoa executou, acrescente `"performed_by_id": <número do usuário>`; sem isso, fica registrado você.

O que você vai ver: a ação criada, com `"id"`, `"kind"`, `"performed_by"` e `"recorded_by"`. Se aparecer `{"error": "IncidentClosed"}`, o incidente já foi encerrado e não aceita mais nada.

## 4. Avançar de etapa

A mudança de etapa é registrada com uma observação opcional. O caminho é `REPORTED` → `CONTAINMENT` → `ANALYSIS` → `RESOLVED` → `CLOSED`; um incidente simples pode ir de `REPORTED` direto para `ANALYSIS`.

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CONTAINMENT", "note": "Fornecedor confirmou a exclusão"}'
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "ANALYSIS"}'
```

Na análise, registre a causa raiz no incidente (e, se quiser, quem conduz o tratamento, a gravidade revista ou a obrigação de comunicar a ANPD):

```bash
api -X PATCH "$BASE/security/incidents/<N>" -d '{"root_cause": "Autocompletar do cliente de e-mail", "assigned_to_id": 1}'
```

Os campos que podem ser alterados assim são `severity`, `root_cause`, `assigned_to_id` (`null` para tirar o responsável), `affected_subjects_count`, `affected_data_categories` e `authority_notification_required`. Mudar a gravidade ou a obrigação recalcula o prazo da ANPD. Título, descrição, datas e listas de afetados não mudam depois do registro; se algo foi registrado errado, anote a correção em uma ação do tipo `OTHER`.

Quando as medidas estiverem concluídas:

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "RESOLVED"}'
```

O que você vai ver: o incidente completo com o novo `"status"` e, em `"status_changes"`, o histórico de etapas com autor e data. Se aparecer `{"error": "InvalidStatusTransition", "status": "REPORTED"}`, o salto pedido não é permitido a partir da etapa atual (que vem em `status`); siga a ordem. Voltar é permitido só de `ANALYSIS` para `CONTAINMENT` e de `RESOLVED` para `ANALYSIS`.

## 5. Tentar encerrar antes da hora (para entender o bloqueio)

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'
```

Enquanto faltar algo, a resposta é `{"error": "IncidentClosureBlocked", "reasons": [...]}`. Cada motivo diz o que falta:

| Motivo | O que falta | Onde resolver |
| --- | --- | --- |
| `no_actions_recorded` | Nenhuma ação registrada | Seção 3 |
| `data_subjects_not_notified` | As pessoas afetadas ainda não foram comunicadas | Seção 6 |
| `authority_not_notified` | A ANPD é obrigatória e ainda não foi registrada | Seção 7 |

## 6. Comunicar as pessoas afetadas por e-mail

O sistema envia um e-mail oficial para cada usuário listado em `affected_user_ids`. Antes de enviar, veja quem vai receber e leia a mensagem exata:

```bash
api "$BASE/security/incidents/<N>/subject-notifications"
```

O que você vai ver: `"recipients"` com uma linha por pessoa (nome e `"status": "PENDING"`) e `"preview"` com o assunto e o texto completo do e-mail. O texto traz o que aconteceu (título, tipo, datas), quais categorias de dados podem ter sido afetadas, as ações já registradas, se a ANPD foi ou será comunicada, orientações por tipo de dado (trocar a senha quando há `CREDENTIALS`, atenção a golpes quando há `IDENTIFICATION`) e o e-mail do encarregado de dados para dúvidas. A descrição interna e a causa raiz nunca saem. A lista de afetados não muda depois do registro: quem ficou de fora é comunicado por fora (final desta seção). Se faltar uma ação na mensagem, registre-a (seção 3) e peça a prévia de novo.

Satisfeito com a prévia, envie:

```bash
api -X POST "$BASE/security/incidents/<N>/subject-notifications"
```

O que você vai ver: `"result": {"sent": 2, "failed": 0, "skipped": 0}`, cada destinatário com `"status": "SENT"` e `"sent_at"`, e o incidente com `"subjects_notified_at"` preenchido. Isso libera o encerramento. Enviar de novo não repete e-mail para quem já recebeu (`skipped`).

Em ambiente de demonstração, os e-mails não saem de verdade: ficam no Mailpit, uma caixa de entrada de teste em `http://127.0.0.1:8025`. Abra-a no navegador para ver a mensagem como o destinatário veria. Em produção, o e-mail sai pelo serviço de e-mail do cliente configurado pela infraestrutura.

Se der errado: um destinatário com `"status": "FAILED"` e `"last_error"` não recebeu (endereço inválido, servidor de e-mail fora). Nada é perdido: repita o `POST`, que reenvia só para quem falhou, até três tentativas por pessoa. Se a infraestrutura agendou a rotina `send_incident_notifications` no servidor (linha pronta no README, a cada 30 minutos), ela também reenvia sozinha. Depois de três falhas a pessoa aparece em `"summary"` como `exhausted`: corrija o endereço com a infraestrutura ou comunique-a por fora. `{"error": "NoAffectedUsers"}` significa que o incidente não lista nenhum usuário ativo.

Se a comunicação foi feita fora do sistema (carta, reunião, e-mail manual), registre a data para liberar o encerramento:

```bash
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "DATA_SUBJECTS", "notified_at": "2026-11-18T16:00:00-03:00"}'
```

## 7. Comunicar a ANPD

A comunicação à ANPD é feita fora do Índice, pelo formulário da própria autoridade, pelo encarregado de dados da empresa. O prazo é de 3 dias úteis a partir da detecção; o incidente mostra a data limite em `authority_notification.due_at`. Feita a comunicação, registre-a (sem `notified_at`, vale o momento do comando):

```bash
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "AUTHORITY"}'
```

O que você vai ver: `"authority_notification"` com `"notified_at"` preenchido e `"overdue": false`. Para ver os incidentes que estouraram o prazo sem registro:

```bash
api "$BASE/security/incidents?overdue=true"
```

Se a gravidade era `LOW` e a ANPD não é obrigatória, pule esta seção. Se a avaliação mudar, ligue a obrigação com `api -X PATCH "$BASE/security/incidents/<N>" -d '{"authority_notification_required": true}'`.

## 8. Encerrar

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'
```

O que você vai ver: o incidente com `"status": "CLOSED"` e `"closed_at"`. A partir daí ele fica congelado: qualquer tentativa de registrar ação, mudar etapa ou alterar campos responde `{"error": "IncidentClosed"}`. O histórico completo continua disponível para consulta (seção 9).

## 9. Consultar

Lista dos incidentes, do mais recente para o mais antigo. Os filtros são opcionais e podem ser combinados com `&`:

```bash
api "$BASE/security/incidents"
api "$BASE/security/incidents?status=REPORTED"
api "$BASE/security/incidents?severity=HIGH&type=MISDIRECTED_DELIVERY"
api "$BASE/security/incidents?overdue=true"
```

Detalhe de um incidente, com descrição, causa raiz, afetados, ações e histórico de etapas:

```bash
api "$BASE/security/incidents/<N>"
```

Para ler as respostas com mais conforto, acrescente ` | python3 -m json.tool` ao final de qualquer comando `api`: o texto sai organizado em linhas.

Pelo navegador: o painel administrativo em `http://127.0.0.1:8000/admin/` (mesmo e-mail e senha) mostra, em modo somente leitura, "Data incidents" com ações e histórico, "Backup runs" com os snapshots e "Audit log" com a trilha completa (`INCIDENT_REGISTERED`, `INCIDENT_STATUS_CHANGED`, `INCIDENT_SUBJECTS_NOTIFIED`...). Toda consulta pelo terminal também entra na trilha.

## Backups

Os snapshots são gerados automaticamente por um agendamento (cron) no servidor, configurado pela infraestrutura. Cada execução fica registrada com status, arquivo, tamanho, assinatura SHA-256 e quantidade de registros. Os arquivos são criptografados: sem a chave `BACKUP_ENCRYPTION_KEY`, que fica no `.env` do servidor e no gerenciador de senhas da equipe, eles são ilegíveis.

Conferir se os backups estão sendo feitos (pelo terminal, com a sessão da seção 1, ou em "Backup runs" no painel administrativo):

```bash
api "$BASE/security/backups"
api "$BASE/security/backups?target=postgres"
```

O que você vai ver: uma lista com `"target"` (`POSTGRES` ou `MONGODB`), `"status"` (`SUCCEEDED` ou `FAILED`), `"started_at"`, `"file_name"`, `"size_bytes"`, `"record_count"` e, quando falhou, `"error"` com o nome do problema. Se o último PostgreSQL tem mais de 4 horas ou o último MongoDB mais de 24 horas, o agendamento parou: avise a infraestrutura.

Gerar um snapshot agora (na máquina do sistema, pasta `backend`):

```bash
docker compose exec api python manage.py backup_snapshot
docker compose exec api python manage.py backup_snapshot --target postgres
docker compose exec api python manage.py backup_snapshot --target mongodb
```

O que você vai ver: uma linha por banco, `POSTGRES: SUCCEEDED <arquivo>` e `MONGODB: SUCCEEDED <arquivo>`. Os arquivos ficam em `backups/postgres/` e `backups/mongodb/`, com nomes como `postgres-20261117T153325Z-7.json.gz.enc` (data e hora em UTC e o número da execução). Os mais antigos são apagados automaticamente: ficam 42 arquivos do PostgreSQL (7 dias) e 30 do MongoDB (30 dias).

Se der errado: `POSTGRES: FAILED BackupConfigurationError` significa que a chave não está configurada ou não tem 64 caracteres hexadecimais; a infraestrutura precisa corrigir o `.env` e reiniciar a api. Até lá o comando aceita a chave na própria linha: `docker compose exec -e BACKUP_ENCRYPTION_KEY=<chave> api python manage.py backup_snapshot`.

Abrir um snapshot (só quando for necessário ler o conteúdo, por exemplo antes de uma restauração):

```bash
docker compose exec api python manage.py backup_decrypt backups/postgres/<arquivo>.json.gz.enc
```

O que você vai ver: `Decrypted to backups/postgres/<arquivo>.json`, um arquivo em texto legível ao lado do original. **Ele contém dados pessoais sem proteção: apague-o assim que terminar** (`rm backups/postgres/<arquivo>.json`). Com a chave errada o comando falha com `Could not decrypt the snapshot: InvalidTag`; um arquivo de antes de uma troca de chave abre passando a chave antiga: `docker compose exec -e BACKUP_ENCRYPTION_KEY=<chave anterior> api python manage.py backup_decrypt ...`.

## Restaurar um backup

Restauração é um procedimento raro, feito junto com a infraestrutura, de preferência ensaiado antes em um ambiente de teste. A ordem importa por causa da LGPD: um snapshot antigo ainda contém, com nome e e-mail, as pessoas que pediram exclusão da conta depois dele. O passo 3 as remove de novo e é obrigatório.

1. Descriptografe o snapshot escolhido (seção anterior).
2. Carregue os dados. PostgreSQL, em um banco vazio e já migrado:

   ```bash
   docker compose exec api python manage.py migrate
   docker compose exec api python manage.py loaddata backups/postgres/<arquivo>.json
   ```

   MongoDB: um `mongoimport` por coleção do arquivo descriptografado, feito pela infraestrutura.
3. Reaplique as exclusões, apontando o snapshot **mais recente** do PostgreSQL, que traz o registro de exclusões atualizado:

   ```bash
   docker compose exec api python manage.py reapply_user_erasures --from-snapshot backups/postgres/<arquivo mais recente>.json.gz.enc
   ```

   O que você vai ver: `Register entries merged from the snapshot: <quantidade>` e `Anonymized <a>, deleted <b>, failed <c>.` Cada pessoa anonimizada ou apagada de novo ganha uma entrada `USER_ERASURE_REAPPLIED` na trilha de auditoria. Se `failed` for maior que zero, o comando termina com erro listando os usuários que não puderam ser tratados porque não há outro gestor para receber o trabalho deles: resolva com um administrador e repita o comando.
4. Apague o arquivo `.json` descriptografado.

## Problemas comuns

| O que apareceu | O que significa | O que fazer |
| --- | --- | --- |
| `{"error": "AuthenticationRequired"}` | Sem sessão: a janela foi fechada, o login falhou ou o atalho `api` não existe nesta janela | Repita a seção 1 |
| `{"error": "PermissionDenied"}` | Sua conta não é ADMIN | Peça a um administrador |
| `{"error": "LegalAcceptanceRequired"}` | Termo de tratamento de dados não aceito | Seção 1 |
| Uma página com `CSRF verification failed` | O código de segurança não foi enviado (comando digitado sem o atalho `api`) | Use sempre `api ...`; se persistir, repita a seção 1 |
| `{"error": "InvalidJSON"}` | O texto entre `-d '{ ... }'` está malformado | Confira aspas, vírgulas e colchetes; copie o bloco de novo |
| `{"errors": {...}}` | Um ou mais campos inválidos; o código diz qual regra falhou | Tabela da seção 2 |
| `{"error": "IncidentNotFound"}` | O número `<N>` não existe | `api "$BASE/security/incidents"` para achar o número |
| `{"error": "InvalidStatusTransition", "status": ...}` | Salto de etapa não permitido | Seção 4 |
| `{"error": "IncidentClosureBlocked", "reasons": [...]}` | Falta algo para encerrar | Seção 5 |
| `{"error": "IncidentClosed"}` | O incidente já foi encerrado | Nada pode ser alterado; registre um novo incidente se for outro fato |
| `{"error": "NoAffectedUsers"}` | Nenhum usuário ativo listado no incidente | Comunique por fora e registre com `DATA_SUBJECTS` (seção 6) |
| `{"error": "AuditUnavailable"}` | A trilha de auditoria não pôde ser gravada; nada foi alterado | Chame a infraestrutura; o banco pode estar fora |
| `POSTGRES: FAILED BackupConfigurationError` | Chave de backup ausente ou inválida | Infraestrutura corrige o `.env` |
| `Could not decrypt the snapshot: InvalidTag` | Chave errada para este arquivo | Use a chave do período do arquivo |

## Glossário

- **ANPD**: Autoridade Nacional de Proteção de Dados, órgão que fiscaliza a LGPD e recebe a comunicação de incidentes.
- **LGPD**: Lei Geral de Proteção de Dados Pessoais (Lei 13.709/2018).
- **Titular**: a pessoa a quem os dados pessoais se referem. Neste manual, "pessoa afetada".
- **Encarregado de dados**: a pessoa da empresa responsável pela comunicação com a ANPD e com os titulares; seu e-mail aparece nas mensagens enviadas (`INCIDENT_CONTACT_EMAIL`).
- **Terminal**: programa onde comandos são digitados em texto. Os comandos deste manual são para o terminal do Linux, do macOS ou do Ubuntu no Windows (WSL).
- **API**: a forma como programas conversam com o Índice. Os comandos `api ...` deste manual falam direto com ela, no lugar de uma tela.
- **Token CSRF**: código de segurança exigido em toda operação que altera dados; o atalho `api` o envia automaticamente.
- **Sessão**: o período em que você está autenticado. Fica guardada no arquivo `cookies.txt` da pasta onde você rodou a seção 1.
- **Snapshot**: cópia de segurança do banco de dados em um momento, comprimida e criptografada.
- **Cron**: agendador do servidor que executa os backups nos horários combinados.
- **Trilha de auditoria**: registro de quem fez o quê e quando, que o banco de dados impede de editar ou apagar.
- **Mailpit**: caixa de entrada de teste do ambiente de demonstração, que captura os e-mails em vez de enviá-los.

## Resumo dos comandos

Depois da seção 1 (login e atalho `api`), na ordem de um incidente real:

```bash
api -X POST "$BASE/security/incidents" -d '{ ...dados do incidente... }'                         # registrar (anote o id)
api -X POST "$BASE/security/incidents/<N>/actions" -d '{"kind": "CONTAINMENT", "description": "..."}'   # medidas
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CONTAINMENT"}'                # etapas, em ordem
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "ANALYSIS"}'
api -X PATCH "$BASE/security/incidents/<N>" -d '{"root_cause": "..."}'                            # causa raiz
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "RESOLVED"}'
api "$BASE/security/incidents/<N>/subject-notifications"                                          # prévia do e-mail
api -X POST "$BASE/security/incidents/<N>/subject-notifications"                                  # enviar aos afetados
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "AUTHORITY"}'          # ANPD comunicada
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'                      # encerrar
api "$BASE/security/incidents/<N>"                                                                # consultar
api "$BASE/security/backups"                                                                      # histórico de backups
```
