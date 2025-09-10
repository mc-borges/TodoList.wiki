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

Este princípio é fundamental na arquitetura do sistema, dividindo-o em frontend e backend, e dentro de cada um, em módulos com responsabilidades bem definidas. No backend, isso é evidente na forma como a lógica de autenticação, gerenciamento de dados e interação com o Firebase são segregadas. Como exemplo, tem-se que o arquivo `firebase_service.py` é o único local que lida diretamente com a inicialização e acesso ao Firebase, abstraindo esses detalhes do restante da aplicação.

### Exemplo de `firebase_service.py`

```python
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

```
No main.py, a interação com o Firebase é feita através da instância firebase_service, sem a necessidade de conhecer os detalhes de inicialização ou configuração do Firebase. Isso adere ao Princípio da Responsabilidade Única (SRP), onde o firebase_service.py tem a única responsabilidade de gerenciar a conexão com o Firebase.

```python
from firebase_service import firebase_service

@app.post("/auth/signup", response_model=UserResponse)
async def signup(user: UserCreate):
    db = firebase_service.get_db()
    # ... lógica de negócio para signup ...
```

---


### Reuso de Código (DRY - Don't Repeat Yourself)

O princípio DRY é aplicado através da criação de funções e classes utilitárias que encapsulam lógicas comuns, evitando a duplicação de código. As funções de hash de senha (get_password_hash) e verificação de senha (verify_password), por exemplo, são centralizadas em main.py e reutilizadas em diferentes endpoints de autenticação, como signup e login.

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def verify_password(plain_password, hashed_password):
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password):
    return pwd_context.hash(password)

@app.post("/auth/signup", response_model=UserResponse)
async def signup(user: UserCreate):
    hashed_password = get_password_hash(user.password)
    # ...

@app.post("/auth/login", response_model=UserResponse)
async def login(user_credentials: UserLogin):
    if not verify_password(user_credentials.password, user_data["password"]):
        # ...
```

---

### Inversão de Dependência (DIP - Dependency Inversion Principle)

Embora não haja interfaces explícitas em Python como em linguagens estaticamente tipadas, o uso de injeção de dependência implícita via Depends do FastAPI e a abstração de serviços demonstram este princípio. Isso pode ser exemplificado pela função get_current_user, a qual é injetada como uma dependência em várias rotas que exigem autenticação.

```python
async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    # ... lógica para obter o usuário atual ...
    return user_data

@app.get("/auth/me", response_model=dict)
async def get_current_user_info(current_user: dict = Depends(get_current_user)):
    return {
        "id": current_user["id"],
        "email": current_user["email"],
        "name": current_user["name"],
        "phone": current_user.get("phone")
    }
```
---

### Aberto/Fechado (OCP - Open/Closed Principle)

O código é aberto para extensão, mas fechado para modificação. Novos endpoints ou funcionalidades podem ser adicionados sem alterar o código existente de outras funcionalidades. Por exemplo, a estrutura de rotas do FastAPI permite adicionar novas operações (@app.post, @app.get, etc.) sem modificar a estrutura central da aplicação. Se uma nova entidade for adicionada (ex: Tags), novos endpoints podem ser criados sem impactar Checklists ou Users.

Validação de Dados e Tipagem (Pydantic)

O uso de Pydantic para definir os modelos de dados (models.py) e validação de entrada e saída da API (response_model) garante que os dados que entram e saem da API estejam sempre no formato esperado, aumentando a robustez.

```python
from pydantic import BaseModel, EmailStr
from typing import Optional, List
from datetime import datetime

class UserCreate(BaseModel):
    email: EmailStr
    password: str
    name: str
    phone: Optional[str] = None

class UserResponse(BaseModel):
    id: str
    email: EmailStr
    name: str
    phone: Optional[str] = None
    access_token: str
    token_type: str = "bearer"

# ... outros modelos ...
```
---
# Métricas do Código-Fonte

Para avaliar a qualidade do código-fonte do backend (`tf-backend`), foram calculadas métricas de tamanho e complexidade ciclomática utilizando a ferramenta `radon`. As métricas de coesão e acoplamento foram analisadas qualitativamente com base na estrutura do projeto. Como mencionado, a ferramenta utilizada foi a Radon, uma ferramenta Python para calcular métricas de código, incluindo complexidade ciclomática (CC) e linhas de código (LOC, LLOC, SLOC).

## Métricas de Tamanho

As métricas de tamanho fornecem uma visão da quantidade de código presente no projeto. Foram analisados os arquivos Python do backend, gerando a tabela abaixo:

| Arquivo                  | LOC (Lines of Code) | LLOC (Logical Lines of Code) | SLOC (Source Lines of Code) |
| :----------------------- | :----------------- | :-------------------------- | :------------------------- |
| `config.py`              | 29                 | 24                           | 20                          |
| `firebase_service.py`    | 35                 | 24                           | 22                          |
| `main.py`                | 486                | 242                          | 357                         |
| `models.py`              | 95                 | 119                          | 73                          |
| `test_api.py`            | 513                | 250                          | 416                         |
| `test_checklist_robust.py`| 671               | 310                          | 530                         |
| **Total do Backend**     | **1829**           | **969**                      | **1418**                    |

- **LOC (Lines of Code):** contagem total de linhas, incluindo comentários e linhas em branco.  
- **LLOC (Logical Lines of Code):** contagem de linhas lógicas de código, excluindo comentários e linhas em branco.  
- **SLOC (Source Lines of Code):** contagem de linhas de código-fonte, excluindo comentários e linhas em branco, mas incluindo linhas com apenas chaves ou parênteses.  

Ao analisar a tabela, percebe-se que o backend possui um tamanho moderado, com `main.py` e os arquivos de teste sendo os maiores em termos de linhas de código. Isso é esperado, pois `main.py` concentra a lógica das rotas e os arquivos de teste contêm muitos casos de teste.

## Complexidade Ciclomática (CC)

A complexidade ciclomática mede o número de caminhos linearmente independentes através do código-fonte de um programa. Um valor alto indica um código mais complexo, potencialmente mais difícil de entender, testar e manter. A ferramenta `radon` classifica a complexidade em:

- **A:** 1-5 (muito bom)  
- **B:** 6-10 (bom)  
- **C:** 11-20 (aceitável)  
- **D:** 21-30 (alto)  
- **E:** 31-40 (muito alto)  
- **F:** >40 (extremamente alto)

Resultados para o Backend (`tf-backend`):

- **`main.py`:**  
  - `update_checklist_items`: C (14)  
  - `update_checklist`: C (12)  

Complexidade Média: **C (13.0)**

A complexidade média do backend é classificada como 'C', o que é aceitável. As funções `update_checklist_items` e `update_checklist` em `main.py` apresentam uma complexidade ligeiramente maior (14 e 12, respectivamente), o que pode ser atribuído à lógica condicional envolvida na atualização de múltiplos itens ou na manipulação de dados de checklist. Embora estejam na faixa 'C', é um ponto a ser observado para futuras refatorações.

## Coesão

A coesão refere-se ao grau em que os elementos dentro de um módulo ou classe pertencem uns aos outros. Alta coesão é desejável, pois indica que um módulo tem uma única responsabilidade bem definida. O projeto demonstra alta coesão:

- `firebase_service.py` é altamente coeso, gerenciando apenas a conexão e interação com o Firebase.  
- `models.py` agrupa todas as definições de modelos de dados.  
- As funções de autenticação e gerenciamento de checklists em `main.py` estão logicamente agrupadas.  

Embora `main.py` seja um arquivo grande, ele poderia ser dividido em módulos menores (ex: `auth_routes.py`, `checklist_routes.py`) para aumentar a coesão individual.

## Acoplamento

O acoplamento refere-se ao grau de dependência entre os módulos de software. Baixo acoplamento é desejável, pois facilita manutenção e reutilização. Observações do projeto:

- Frontend e backend são desacoplados pela API RESTful.  
- No backend, `main.py` depende de `models.py` e `firebase_service.py`, mas a dependência é gerenciada de forma eficaz.  
- A injeção de dependência via `Depends` do FastAPI para `get_current_user` contribui para um acoplamento mais fraco, pois as rotas dependem de uma interface e não de uma implementação concreta.  
- O arquivo `config.py` centraliza configurações, reduzindo acoplamento a valores hardcoded.

---

Esta análise das métricas e princípios de design fornece uma visão abrangente da qualidade do código-fonte do projeto **TodoList**.

