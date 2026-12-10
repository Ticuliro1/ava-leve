# Ava Leve

Um painel mais limpo para o AVA (Moodle) do IFMG Campus Bambuí — `https://ead5.ifmg.edu.br/bambui`.
**Aplicativo não oficial**, sem vínculo com a instituição.

👉 **Abrir:** https://ticuliro1.github.io/ava-leve/

## O que faz

- **Início:** suas disciplinas como capas coloridas, com progresso, último acesso, busca, ordenação e favoritas.
- **Próximos prazos:** tarefas e questionários com data de entrega (calendário do AVA).
- **Disciplina:** tópicos/semanas, atividades, arquivos para baixar, pastas, links, datas de entrega e marcação de concluído; busca dentro da disciplina.
- **Arquivos:** todos os arquivos de todas as disciplinas numa tabela, do mais novo ao mais antigo, com filtro por tipo (PDF, documentos, slides…).
- **Notas:** nota geral por disciplina e notas de cada atividade.
- **Demonstração:** botão “Ver demonstração” com dados de exemplo.

## Como se conecta

É uma página estática (um único `index.html`, sem servidor próprio). O navegador fala direto com a
API oficial de Web Services do Moodle — a mesma usada pelo aplicativo **Moodle Mobile**:

1. `POST /login/token.php` com usuário e senha (`service=moodle_mobile_app`) → recebe um token.
2. `POST /webservice/rest/server.php` com o token, chamando:
   `core_webservice_get_site_info`, `core_enrol_get_users_courses`, `core_course_get_contents`,
   `core_calendar_get_action_events_by_timesort`, `gradereport_overview_get_course_grades`,
   `gradereport_user_get_grade_items`.
3. Downloads usam `webservice/pluginfile.php?...&token=...`.

### Segurança

- Usuário e senha vão **somente** para o servidor do AVA; não existe backend intermediário.
- A senha não é guardada. Só o token fica no navegador (`localStorage` se “Manter conectado”
  estiver marcado, senão `sessionStorage`). **Sair** apaga o token.
- Para revogar o token: no AVA, *Preferências › Chaves de segurança › Redefinir*.

### Se o login não funcionar

- **“Este AVA não libera acesso por aplicativo”**: o serviço móvel está desligado no servidor.
- **Login único (gov.br/Google)**: use o campo *Token* (em “Servidor e entrada por token”), com a
  chave “Moodle mobile web service” de *Preferências › Chaves de segurança* no AVA.
- **Erro de conexão**: o servidor precisa responder com CORS (`Access-Control-Allow-Origin`), o que o
  Moodle faz por padrão nessas duas rotas. Firewalls ou proxies da instituição podem mudar isso.

## Rodar localmente

Abra `index.html` no navegador, ou sirva a pasta: `python3 -m http.server`.
