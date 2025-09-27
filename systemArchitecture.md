Arquitetura Little Tool

Fluxo detalhado
Cadastro/Login


Usuário cria conta (e-mail + senha ou OAuth Google).


Recebe JWT para autenticação.


Conexão Notion


Usuário clica “Conectar Notion”.


Redirecionado pro OAuth do Notion → backend recebe access_token.


Token é salvo em notion_tokens ligado ao user_id.


Conexão Telegram


Usuário inicia conversa com bot do sistema.


Bot manda mensagem “/start”.


Backend captura chat_id e vincula ao user_id em telegram_accounts.


Upload de PDF


Usuário faz upload → Backend salva em ./storage e cria registro em uploads.


Criar job para Worker IA.


Extração IA


Worker abre o PDF, roda OCR/LLM, identifica datas e descrições.


Grava os eventos no DB (events).


Chama Notion API com token do usuário para criar páginas na Database vinculada.


Notificações


Scheduler roda periodicamente.


Se existir evento date = hoje ou date - 1 dia, cria notificação.


A notificação é enviada via Telegram Bot API para o chat_id do usuário dono do evento.



