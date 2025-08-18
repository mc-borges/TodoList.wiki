# Requisitos

### Histórias

#### H1: Ajustes iniciais do projeto
Primeira história para definir o sistema.  

#### Validação
* Validado ✅
* Entregue ✅

#### Done Criterias 
* Projeto definido; 
* Frameworks, linguagens de programação escolhidas;
* Repositório do github criado;
* Histórias definidas. 

#### Tarefas 
* Criação do repositório do github;
* Definição da linguagem e tecnologias (banco de dados, framework, …);
* Escrita e organização das histórias no backlog
* Definição final do que vai ser sistema

***

####  H2: Criar conta no sistema
Como usuário típico eu gostaria de realizar o cadastro no sistema do Tá Feito para criação de conta pessoal.

#### Validação
* Validado (Aguardando)
* Entregue ✅

#### Done Criterias 
* Formulário de cadastro deve conter campos obrigatórios: nome, e-mail e senha;
* E-mail deve ser único;
* Senha deve ter pelo menos 6 caracteres, presença de caracteres especiais (@, #, !, entre outros) e pelo menos um número;
* Dados devem ser armazenados com segurança (ex: senha criptografada);
* Após o cadastro, o usuário deve ser redirecionado à tela de login.

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) das páginas: inicial, criar conta.
* Tarefa Front-end: Validar campos do formulário; Criar página com formulário de cadastro.
* Tarefa Back-end: Criar rota POST /usuarios para registrar novo usuário; Implementar criptografia da senha. 
* Tarefa Banco: Criar tabela usuarios com campos id, nome, email, senha_hash.

***

####  H3: Login de usuário
Como usuário típico, eu gostaria de realizar o login na conta pessoal para acessar minhas tarefas com segurança.

#### Validação
* Validado (Aguardando)
* Entregue ✅

#### Done Criterias 
* Formulário de login com e-mail e senha obrigatórios;
* Autenticação deve validar credenciais e gerar sessão ou token;
* Em caso de erro, mensagem clara deve ser exibida;
* Após login, usuário é redirecionado à tela de tarefas.

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da página de login.
* Tarefa Front-end: Criar tela de login; Exibir mensagens de erro claras. 
* Tarefa Back-end: Criar rota POST /login com validação e geração de token.
* Tarefa Banco: Verificar credenciais na tabela usuários.

***

####  H4: Criar lembrete de tarefa
Como usuário típico, eu gostaria de criar lembretes de tarefas para organizar minhas pendências.

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* O lembrete deve conter título, descrição (opcional), prazo (cor) e status;
* Deve estar associado ao usuário que o criou;
* Deve aparecer na visualização principal;
* Lembrete pode ser movido para lista específica de lembretes.

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da página de criar tarefas.
* Tarefa Front-end: Criar formulário para adicionar tarefa.
* Tarefa Back-end: Criar rota POST /tarefas.
* Tarefa Banco: Criar tabela tarefas com campos id, titulo, descrição, prazo, status, usuário_id.

***

####  H5: Editar lembrete 
Como usuário típico, eu gostaria de editar um lembrete criado para corrigir ou atualizar informações.

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* A edição deve ser possível apenas para tarefas do usuário; 
* Campos editáveis: título, descrição e prazo;
* Edição deve ser concluída e resultado atualizado e persistente;

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) das ações de editar lembrete.
* Tarefa Front-end: Criar opção para editar tarefa. 
* Tarefa Back-end: Rota PUT /tarefas/:id. 
* Tarefa Banco: Atualizar entrada da tarefa no banco. 

***

####  H6: Deletar lembrete 
Como usuário típico, eu gostaria de realizar a deleção um lembrete previamente criado/editado. 

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* Confirmação deve ser exibida antes da exclusão; 
* Tarefa deve ser removida da visualização e do banco. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) das ações de excluir lembrete.
* Tarefa Front-end: Botão de excluir tarefa.
* Tarefa Back-end: Rota DELETE /tarefas/:id.
* Tarefa Banco: Remover registro da tabela tarefas. 

***

####  H7: Criar listas de lembretes para melhor organização 
Como usuário típico, eu gostaria de criar listas de lembretes com temas, tais como 'faculdade' ou 'trabalho', entre outras para organizar melhor minhas tarefas. 

#### Validação
* Validado (Aguardando)
* Entregue ✅

#### Done Criterias 
* Usuário pode criar listas com nome personalizado; 
* Tarefas podem ser associadas a uma lista; 
* Deve ser possível acesso de área para visualização de listas de lembretes;
* Tarefas podem ser filtradas por lista. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da página de criar checklists.
* Tarefa Front-end:  Interface para criação e seleção de listas. 
* Tarefa Back-end: Rota POST /listas e GET /listas/:id/tarefas. 
* Tarefa Banco: Tabela listas e campo lista_id em tarefas. 

***

####  H8:  Colorir tarefas por urgência 
Como usuário típico, eu gostaria de ver os lembretes com cores conforme a proximidade do prazo para saber quais devo priorizar. 

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* Vermelho: prazo até 24h; 
* Amarelo: prazo entre 1 e 3 dias; 
* Verde: prazo acima de 3 dias; 
* Cores devem ser aplicadas automaticamente. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) das ações de colorir lembrete.
* Tarefa Front-end: Calcular diferença de datas e aplicar estilos CSS. 
* Tarefa Back-end: Retornar metadado de urgência no JSON. 

***

####  H9:  Notificar tarefas próximas do vencimento 
Como usuário típico, eu gostaria de receber notificações de tarefas próximas para evitar perder prazos. 

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* Notificação visual (modal) ao acessar tarefas próximas; 
* Notificações geradas com base no prazo; 
* (Opcional) Suporte a e-mail ou push notification. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da notificação das tarefas.
* Tarefa Front-end: Mostrar notificação.
* Tarefa Back-end: Rota para buscar tarefas com prazo < 24h. 
* Tarefa Banco: Verificar prazo na tabela tarefas. 

***

####  H10:  Finalizar tarefa com mensagem personalizada 
Como usuário típico, eu gostaria de marcar lembrete como feito para receber uma mensagem engraçada de motivação. 

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* Tarefa pode ser marcada como concluída; 
* Mensagem engraçada é exibida (de forma aleatória); 
* Estado é salvo no banco. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) das mensagens personalizadas
* Tarefa Front-end: Botão ou checkbox “concluir”; Exibir modal/toast com mensagem.
* Tarefa Back-end: Rota PUT /tarefas/:id/concluir. 
* Tarefa Banco: Campo concluida na tabela tarefas. 

***

####  H11:  Personalizar visual do caderno de lembretes 
Como usuário, quero mudar o estilo visual do meu caderno de lembretes para ter uma experiência personalizada e mais agradável. 

#### Validação
* Validado (Aguardando)
* Entregue (Aguardando)

#### Done Criterias 
* Usuário pode escolher entre estilos (ex: ticketlist, diário, etc); 
* Preferência fica salva para o usuário; 
* Estilo se aplica a toda a interface de tarefas. 

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da personalização do caderno de lembretes
* Tarefa Front-end:  Menu de seleção de estilo; Aplicar CSS conforme estilo escolhido.
* Tarefa Back-end:  Rota PUT /usuarios/:id/tema. 
* Tarefa Banco: Campo tema_visual na tabela usuarios. 



