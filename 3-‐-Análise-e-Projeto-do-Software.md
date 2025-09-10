## Projeto Arquitetural

O sistema do projeto TáFeito adota uma arquitetura baseada em Single Page Application (SPA). No sistema, tem-se a divisão entre backend (modelo, no qual há as regras de negócio) e frontend (visão e controle). Nesta arquitetura, a aplicação é mais independente do servidor, armazenando dados e permitindo manipular a interface, entretanto também pode acessar o servidor para buscar mais dados. Esta abordagem permite uma experiência mais fluida para o usuário. Uma vez que há a separação entre interface gráfica e regras do negócio, o desenvolvimento e a manutenção são facilitados, assim como a escalabilidade de cada componente de forma independente. A interação entre os componentes da arquitetura é representada na Figura 1.

<div align="center"> Figura 1 - Diagrama de Arquitetura  

<img width="469" height="433" alt="DiagramadeArquitetura" src="https://github.com/user-attachments/assets/0508446d-7c57-4b63-96ee-6f06907ddda6" /></div>


Como demonstrado na Figura 1, o usuário acessa a aplicação via navegador (browser), carregando a Single Page Application do Angular. O frontend então envia requisições HTTP para o backend (FastAPI), o que gera o consumo da API REST. O backend então processa a requisição, validando a autenticação/autorização, quando necessário, e interage com o Firebase Firestore para leitura/escrita de dados. Vale ressaltar que as respostas retornam ao frontend, como JSON, permitindo a atualização da interface dinamicamente.

Ou seja, como mencionado, tem-se uma aplicação constituída por:

- **Frontend**: responsável pela interface com usuário (visão e controle), implementada com Angular na arquitetura SPA.
- **Backend**: usa FastAPI e representa o modelo, ou seja, as regras de negócio, autorização, autenticação e integração com serviços externos.
- **Banco de dados**: Firebase Firestore, responsável pelo armazenamento persistente dos dados.

Dentre as justificativas para a escolha deste projeto arquitetural:

- SPA permite uma experiência mais fluída, evitando recarregamento de páginas.
- Angular fornece suporte robusto a componentes, injeção de dependências e testes.
- Backend desenvolvido em Python com FastAPI. A API RESTful permite que seja consumido não apenas pelo frontend web em Angular, mas também por futuras aplicações móveis (iOS/Android) ou outras integrações, sem necessidade de reescrever a lógica de negócios.
- Firebase Firestore simplifica a manutenção e oferece escalabilidade automática.
- Autenticação e autorização centralizadas no backend com JWT (JSON Web Tokens), garantindo acesso seguro.

Quanto às tecnologias utilizadas:

- **Backend (“backend-tf”)**: Python, FastAPI, JWT (`python-jose` e `passlib`), Firebase Firestore (via firebase admin), Pydantic.
- **Frontend**: TypeScript/JavaScript com Angular.

---

## Projeto de Componentes/ Módulos

O diagrama de pacotes apresentado na Figura 2 pode representar os módulos que constituem o sistema.

<div align="center"> Figura 2 - Diagrama de Pacotes  
<img width="1568" height="1023" alt="DiagramaPacotesFinal" src="https://github.com/user-attachments/assets/05395ae1-da7d-4f1a-94bf-80a087dbeb0b" /></div>

Pelo diagrama apresentado na Figura 2, o **Backend (`tf-backend`)**, construído com FastAPI, é organizado em módulos Python que representam diferentes responsabilidades:

- **main.py (API Principal e Rotas)**: define os endpoints da API RESTful para autenticação (`signup`, `login`, `auth/me`), gerenciamento de checklists (criação, leitura, atualização, exclusão) e gerenciamento de itens de checklist. Ele orquestra a interação entre os modelos de dados, o serviço de Firebase e a lógica de segurança.

- **models.py (Modelos de Dados)**: contém as definições dos modelos de dados Pydantic para as entidades do sistema, como `User`, `Checklist`, `ChecklistItem`, e seus respectivos esquemas de criação, atualização e resposta. Garante validação e serialização/desserialização dos dados que transitam pela API.

- **firebase_service.py (Serviço de Integração com Firebase)**: encapsula toda a lógica de inicialização e interação com o Firebase Firestore. Fornece uma interface para acessar o banco de dados, abstraindo os detalhes de implementação do Firebase do restante da aplicação.

- **config.py (Configurações da Aplicação)**: armazena as configurações globais da aplicação, como chaves secretas, algoritmos de criptografia, tempos de expiração de tokens e origens permitidas para CORS. A centralização facilita a gestão e adaptação do ambiente.

- **Testes (`test_api.py`, `test_checklist_robust.py`)**: módulos dedicados a testes unitários e de integração, garantindo a corretude e robustez das funcionalidades da API.

O **Frontend**, desenvolvido em Angular, segue a estrutura padrão de projetos Angular, com componentes, serviços e módulos que organizam a interface do usuário e a lógica de apresentação:

- **`src/app/` (Módulos e Componentes da Aplicação)**: contém módulos e componentes Angular que constroem a interface do usuário. Inclui componentes para autenticação (login, registro), exibição e gerenciamento de checklists, e detalhes de itens de checklist.  

  Dentro do pacote `app`:
  - **pages**: telas principais.
  - **components**: blocos reutilizáveis de código.
  - **interceptors**: interceptação de requisições HTTP.
  - **guards**: controle de acesso às rotas com base nas regras de autenticação/autorização.
  - **services**: comunicação com o backend e integração com o Firebase.

- **`src/environments/` (Configurações de Ambiente)**: define variáveis de ambiente para diferentes contextos (desenvolvimento, produção), permitindo configurar a URL da API backend e outras configurações específicas do ambiente.

- **`src/assets/` (Recursos Estáticos)**: armazena imagens, ícones e outros recursos estáticos utilizados pela aplicação frontend.

---

## Projeto de Classes

O diagrama de classes é apresentado na Figura 3.

<div align="center"> Figura 3 - Diagrama de Classes
<img width="1491" height="658" alt="User_checklistpds_multiplicidade" src="https://github.com/user-attachments/assets/f20eaf9f-86a2-4665-8a9f-190dcb7ac949" /></div>


O diagrama de classes (Figura 3) foi elaborado a partir do modelo apresentado em `models.py`.  

Como apresentado no diagrama, tem-se a classe **UserBase**, que é uma classe base para usuário. Essa classe é criada usando um `BaseModel` oferecido pelo Pydantic. Seus atributos são:

- `name`: nome do usuário (string)
- `email`: email do usuário (`EmailStr` do Pydantic)
- `phone`: telefone (string opcional, padrão `None`)
- `password`: senha do usuário (string)

A partir dessa classe são criadas classes filhas que herdam os atributos de `UserBase`:

- **UserCreate**: usada para criação de usuários.
- **User**: usada para representação do usuário no sistema, com atributos adicionais:
  - `id`: identificador único (string)
  - `created_at`: data de criação
  - relação de dependência com o banco de dados Firebase

A classe **UserLogin** é criada a partir de `UserBase`, recebendo apenas os atributos `email` e `password`, sendo utilizada para autenticação no sistema.

Para o processo de geração e autenticação de tokens, temos:

- **Token**: atributos `access_token` e `token_type` (strings)
- **TokenData**: atributo `email`  
O relacionamento entre estas classes é de dependência.

**UserResponse** representa a resposta com dados autenticados do usuário, possuindo atributos de `User` e `UserBase`, além de uma composição com a classe `Token`.

Um lembrete é representado pela classe **ChecklistBase**, com diversos atributos (strings e opcionais). Assim como `UserBase`, utiliza `BaseModel` do Pydantic e é classe pai de:

- **ChecklistCreate**
- **ChecklistUpdate**: para alterações no lembrete
- **Checklist**: contém uma coleção de `ChecklistItemBase`, representando as tarefas de um lembrete

As classes relacionadas a itens de checklist:

- **ChecklistItem**
- **ChecklistItemCreate**
- **ChecklistItemUpdate**  

Todas herdam de `ChecklistItemBase` e se relacionam com o usuário através do `id`.

Vale ressaltar:

- Um **usuário (User)** pode possuir vários checklists
- Um **usuário** também pode possuir várias tarefas (ChecklistItem)
- Uma **checklist** é composta por um conjunto de tarefas

---

# Princípios e Propriedades do Projeto

O desenvolvimento do sistema TodoList demonstra a aplicação de diversos princípios e propriedades de projeto de software, visando a criação de um código mais robusto, manutenível, extensível e testável. Abaixo, destacamos alguns desses princípios com exemplos extraídos do código-fonte.

## Separação de Responsabilidades (Separation of Concerns)

Este princípio é fundamental na arquitetura do sistema, dividindo-o em frontend e backend, e dentro de cada um, em módulos com responsabilidades bem definidas. No backend, isso é evidente na forma como a lógica de autenticação, gerenciamento de dados e interação com o Firebase são segregadas. Como exemplo, tem-se que o arquivo `firebase_service.py` é o único local que lida diretamente com a inicialização e acesso ao Firebase, abstraindo esses detalhes do restante da aplicação. Segue o código abaixo:

```python
# tf-backend/firebase_service.py

import firebase_admin
from firebase_admin import credentials, firestore
from config import settings

class FirebaseService:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(FirebaseService, cls).__new__(cls)
            cls._instance._initialize_firebase()
        return cls._instance

    def _initialize_firebase(self):
        if not firebase_admin._apps:
            cred = credentials.Certificate(settings.firebase_credentials_path)
            firebase_admin.initialize_app(cred)
        self._db = firestore.client()

    def get_db(self):
        return self._db

firebase_service = FirebaseService()

No main.py, a interação com o Firebase é feita através da instância firebase_service, sem a necessidade de conhecer os detalhes de inicialização ou configuração do Firebase. Isso adere ao Princípio da Responsabilidade Única (SRP), onde o firebase_service.py tem a única responsabilidade de gerenciar a conexão com o Firebase.
# tf-backend/main.py (trecho)

from firebase_service import firebase_service

@app.post("/auth/signup", response_model=UserResponse)
async def signup(user: UserCreate):
    db = firebase_service.get_db()
    # ... lógica de negócio para signup ...
