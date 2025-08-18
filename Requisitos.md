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
* Entregue ✅

#### Done Criterias 
* O lembrete deve conter título, descrição (opcional), prazo (cor) e status;
* Deve estar associado ao usuário que o criou;
* Deve aparecer na visualização principal;
* Lembrete pode ser movido para lista específica de lembretes.

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da página de criar checklist.
* Tarefa Front-end: Criar formulário para adicionar tarefa.
* Tarefa Back-end: Criar rota POST /tarefas.
* Tarefa Banco: Criar tabela tarefas com campos id, titulo, descrição, prazo, status, usuário_id.

***

####  H7: Criar lembrete de tarefa
Como usuário típico, eu gostaria de criar lembretes de tarefas para organizar minhas pendências.

#### Validação
* Validado (Aguardando)
* Entregue ✅

#### Done Criterias 
* O lembrete deve conter título, descrição (opcional), prazo (cor) e status;
* Deve estar associado ao usuário que o criou;
* Deve aparecer na visualização principal;
* Lembrete pode ser movido para lista específica de lembretes.

#### Tarefas 
* Tarefa UX/UI: Criar telas (mockup de alta fidelidade responsivo) da página de criar checklist.
* Tarefa Front-end: Criar formulário para adicionar tarefa.
* Tarefa Back-end: Criar rota POST /tarefas.
* Tarefa Banco: Criar tabela tarefas com campos id, titulo, descrição, prazo, status, usuário_id.

***



