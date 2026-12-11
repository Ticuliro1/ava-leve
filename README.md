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
- **Leitor de PDF:** abre os PDFs das disciplinas dentro do app (com zoom), continua da última página lida e marca como lido ao chegar ao fim. Usa o PDF.js (Apache 2.0), incluído em `vendor/pdfjs`.
- **Faltas:** quantas aulas ainda dá para faltar em cada disciplina do período (estimativa: 25% da carga horária, com aulas de 60 ou 50 minutos, escolhido nas Configurações), no Início, no Boletim e na Situação.
- **Notas › Curso:** progresso até a formatura (carga horária aprovada somando todos os boletins, o que está em curso, o que falta e quantos períodos faltam no seu ritmo), disciplinas para refazer, gráfico da média por período e requisitos que você marca à mão (estágio, TCC, horas complementares).
- **Plano de estudo automático:** para cada prova ou trabalho das próximas três semanas, monta sessões de revisão antes (até duas por dia, com uma a mais nas disciplinas que pedem foco). Aparece no Início (“Estudar hoje”), no calendário e em Prazos; você marca o que fez. Pode ser desligado nas Configurações.
- **Horário de aulas:** “Aulas de hoje” no Início e a semana em Prazos, a partir do horário das turmas no SUAP (formato `2M12`: dia, turno e aulas). Você pode dizer a que horas começa cada aula e adicionar aulas à mão.
- **Participantes:** na página da disciplina, os professores com e-mail (quando o AVA mostra) e botão de mensagem no AVA, e a lista de colegas com busca.
- **Estudo (Pomodoro):** cronômetro de foco e pausas (25/5/15 minutos, ajustáveis) com a disciplina que você está estudando, aviso com som, vibração e notificação, e os minutos da semana por dia e por disciplina. Continua certo mesmo trocando de aba.
- **Instalar como app e usar sem internet:** dá para instalar na tela inicial (Android, computador e iPhone pelo “Adicionar à Tela de Início”). Sem internet, o app abre com os últimos dados salvos e avisa de quando são.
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
   `mod_assign_save_submission`, `mod_assign_submit_for_grading`, `core_files_get_unused_draft_itemid`,
   `mod_resource_view_resource` (ao abrir um PDF) e `core_enrol_get_enrolled_users` (participantes).
3. Downloads usam `webservice/pluginfile.php?...&token=...`.
4. Envios de arquivo vão para a área de rascunho por `POST /webservice/upload.php` (multipart, com o token)
   e depois são ligados à tarefa por `mod_assign_save_submission`.

A API do SUAP não informa a média da turma nem a nota de cada avaliação dentro da etapa; por isso a
comparação com a turma e as notas por atividade vêm do AVA.

### SUAP

Usa a API REST oficial do SUAP, com CORS liberado para o GitHub Pages:

- `POST /api/v2/autenticacao/token/` (matrícula e senha) → token JWT; renovado com `/api/v2/autenticacao/token/refresh/`.
- `GET /api/v2/minhas-informacoes/meus-dados/`, `.../meus-periodos-letivos/` e `.../boletim/{ano}/{periodo}/`.
- Horário das turmas: `GET /api/v2/minhas-informacoes/turmas-virtuais/{ano}/{periodo}/` (campos `horarios_de_aula` e `locais_de_aula`).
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

### Limitações

- O limite de faltas é uma estimativa (25% da carga horária); o regulamento do seu curso manda.
- O SUAP do IFMG não tem rota para os requisitos de conclusão, então a carga horária total do curso e os outros requisitos são informados por você.
- O formato do horário das turmas e das avaliações no SUAP foi testado só com dados de exemplo; se algo não aparecer, adicione à mão.
- Avisos fora do app (com o app fechado) precisariam de um servidor, que este projeto não tem.

## Rodar localmente

Sirva a pasta: `python3 -m http.server` e abra `http://localhost:8000`. O leitor de PDF e a instalação como app não funcionam abrindo o arquivo direto (`file://`).
