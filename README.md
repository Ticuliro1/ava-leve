# Ava Leve

Um painel mais limpo para o AVA (Moodle) do IFMG Campus Bambuí — `https://ead5.ifmg.edu.br/bambui`.
**Aplicativo não oficial**, sem vínculo com a instituição.

👉 **Abrir:** https://ticuliro1.github.io/ava-leve/

## O que faz

- **Início:** suas disciplinas como capas coloridas, com progresso, último acesso, busca, ordenação e favoritas.
- **Prazos e agenda:** semana, calendário do mês e painel do dia. Junta os prazos do AVA com provas, trabalhos e lembretes que você mesmo cria, edita, move (botão ou arrastando no calendário) e exclui. Cada prova ou trabalho pode ter quanto vale e a nota que você tirou. Com o SUAP conectado, as avaliações cadastradas lá (data e valor) aparecem no calendário. A agenda pessoal fica só neste navegador.
- **Disciplina:** tópicos/semanas, atividades, arquivos para baixar, pastas, links, datas de entrega e marcação de concluído; busca dentro da disciplina.
- **Arquivos:** todos os arquivos de todas as disciplinas numa tabela, do mais novo ao mais antigo, com filtro por tipo (PDF, documentos, slides…).
- **Enviar tarefas:** o botão de envio nas tarefas da disciplina e nos prazos abre a tarefa com as instruções, o status, os arquivos já enviados e o texto online; dá para anexar arquivos, escrever o texto, salvar rascunho e enviar para avaliação sem abrir o AVA.
- **Notas › Situação:** você define uma meta (padrão 60/100) e o app mostra, por disciplina, a média atual, quanto precisa tirar nas próximas etapas (SUAP) ou atividades sem nota (AVA), quais disciplinas pedem mais foco, alerta de frequência abaixo de 75% e a comparação da sua média com a da turma. Com o valor de cada avaliação (lançado por você ou vindo do SUAP), calcula quantos pontos faltam e quanto mirar em cada prova.
- **Notas › Boletim (SUAP):** conecta ao SUAP (suap.ifmg.edu.br) e mostra o boletim de cada período ou de todos: notas por etapa (N1–N4), avaliação final, média, situação, faltas e frequência.
- **Notas › Atividades (AVA):** a nota de cada atividade, com peso, posição na turma, comentário do professor e a média da turma (quando o professor libera a média no relatório de notas).
- **Configurações** (engrenagem no topo de cada tela e na tela de entrada): tema automático, claro ou escuro; cor principal (8 opções ou qualquer cor); fundo com degradê ou liso; tamanho do texto de 85% a 150%; fonte (Nunito, Atkinson Hyperlegible, Lexend ou a do aparelho); alto contraste; mais espaço entre letras e linhas; reduzir animações; foco do teclado reforçado; e a tela que abre primeiro. Fica salvo neste aparelho.
- **Demonstração:** botão “Ver demonstração” com dados de exemplo.

## Como se conecta

É uma página estática (um único `index.html`, sem servidor próprio). O navegador fala direto com a
API oficial de Web Services do Moodle — a mesma usada pelo aplicativo **Moodle Mobile**:

1. `POST /login/token.php` com usuário e senha (`service=moodle_mobile_app`) → recebe um token.
2. `POST /webservice/rest/server.php` com o token, chamando:
   `core_webservice_get_site_info`, `core_enrol_get_users_courses`, `core_course_get_contents`,
   `core_calendar_get_action_events_by_timesort`, `gradereport_overview_get_course_grades`,
   `gradereport_user_get_grade_items`, `mod_assign_get_assignments`, `mod_assign_get_submission_status`,
   `mod_assign_save_submission`, `mod_assign_submit_for_grading`, `core_files_get_unused_draft_itemid`.
3. Downloads usam `webservice/pluginfile.php?...&token=...`.
4. Envios de arquivo vão para a área de rascunho por `POST /webservice/upload.php` (multipart, com o token)
   e depois são ligados à tarefa por `mod_assign_save_submission`.

A API do SUAP não informa a média da turma nem a nota de cada avaliação dentro da etapa; por isso a
comparação com a turma e as notas por atividade vêm do AVA.

### SUAP

Usa a API REST oficial do SUAP, com CORS liberado para o GitHub Pages:

- `POST /api/v2/autenticacao/token/` (matrícula e senha) → token JWT; renovado com `/api/v2/autenticacao/token/refresh/`.
- `GET /api/v2/minhas-informacoes/meus-dados/`, `.../meus-periodos-letivos/` e `.../boletim/{ano}/{periodo}/`.
- Avaliações cadastradas: `GET /api/v2/minhas-informacoes/proximas-avaliacoes/` (ou `/api/ensino/minhas-proximas-avaliacoes/` em versões mais novas). O formato varia entre versões, então o app procura data, disciplina, descrição e valor de forma flexível.

A senha do SUAP não é guardada; só o token, apagado em **Desconectar** ou **Sair**.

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
