README-template.md
100%

# EsToDoList

> Projeto voltado para o regsistro de tarefas


**Autor(a):** \[Seu nome completo]
**Turma:** \[Ex.: Técnico em Desenvolvimento de Sistemas, 2026/2]
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima
**Escola:** SENAI/SESI Itapeva

\---

## Sobre o projeto

> O projeto EsToDoList foi criado com base o ramo escolar, servindo como forma dos alunos possam se lembrar das tarefas e atividades

## Funcionalidades

* \[x] Entrar no sistema com login e sair (logout)
* \[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
* \[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
* \[x] Listar as tarefas, com a prioridade e o status de cada uma
* \[x] Validar o formulário (campos obrigatórios e prazo válido)
* \[x] Concluir tarefa
* \[x] Editar tarefa
* \[x] Excluir tarefa, com tela de confirmação
* \[x] Reabrir tarefa concluída (desafio da Aula 19)
* \[ ] Publicar o sistema na internet (deploy), previsto para a próxima aula
* \[ ] \[Outra funcionalidade que você criou, se houver]

## Telas

|Login|Lista de tarefas|
|-|-|
|![Tela de login](docs/prints/login.png)|![Lista de tarefas](docs/prints/lista.png)|

|Nova tarefa|Tarefa concluída e botão Reabrir|
|-|-|
|![Formulário de nova tarefa](docs/prints/formulario.png)|![Tarefa concluída com o botão Reabrir](docs/prints/reabrir.png)|

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

* Python 3.14.3 
* MySQL Server e MySQL Workbench
* Git

### Passo a passo

**1. Baixe o projeto**

```
gh repo clone Matheus-3363/estodolistweb
cd estodolist
```

**2. Instale as bibliotecas**

```
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

> \*\*Atenção:\*\* esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` são os do **seu** MySQL.

**5. Ligue o sistema**

```
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login de teste está definido no início do `app.py` (`ADMIN\_EMAIL` e `ADMIN\_SENHA`).


## Estrutura do projeto


```
estodolistweb/
│
├── .git/
├── __pycache__/
│
├── docs/
│   └── prints/
│       ├── login.png
│       ├── lista.png
│       ├── formulario.png
│       └── reabrir.png
│
├── static/
│   ├── css/
│   │   └── style.css
│   │
│   ├── img/
│   │
│   └── js/
│
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── index.html
│   ├── formulario.html
│   ├── _mensagens.html
│   ├── confirmar_exclusao.html
│   └── erro404.html
│
├── app.py
├── database.py
└── teste_banco.py
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha|
|`/logout`|GET|Encerra o acesso e volta para o login|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída|
|`/reabrir/<id>`|POST|Volta a tarefa concluída para Pendente|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada sozinha pelo MySQL|
|`nomeTarefa`|VARCHAR(30)|Obrigatório|
|`descricao`|VARCHAR(100)|Opcional|
|`categoria`|VARCHAR(30)|Obrigatório|
|`dataPrazo`|DATE|Obrigatório|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`|
|`status`|ENUM|`Pendente`, `Concluída` ou `Não realizada` (padrão: Pendente)|

## Desafio da Aula 19: reabrir tarefa

**O problema:**
Antes da função `Reabrir_tarefa`, quando você quisesse reabrir a tarefa, era necessário deletar e preencher novamente o formulário, fazendo o usuário gastar tempo.

**Como resolvi:**

* Em `database.py`: A função reabrir_tarefa altera o status de uma tarefa concluída para Pendente no banco de dados, utilizando o comando SQL UPDATE para atualizar o registro correspondente ao ID da tarefa.
* Em `app.py`: A rota verifica se a tarefa existe e se está concluída antes de reabri-la. Ela aceita apenas o método POST porque realiza uma alteração no banco de dados, evitando que essa ação seja executada apenas ao acessar um link pelo navegador.
*O botão aparece somente quando a condição tarefa.status == "Concluída" é verdadeira. O {% if %} verifica o status da tarefa e, se ela estiver concluída, exibe o botão Reabrir.

**O que aprendi / maior dificuldade:** 
Minha maior dificuldade foi no inicio, onde não entendia como o Flask e o Jinja funcionavam

## Limitações conhecidas

Tentar melhorar o Front-End, adição da opção de buscar tarefas, além da opção de conseguir filtrar por matérias

* A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos **dentro do código**. Isso é aceitável só no seu computador. Antes de publicar o sistema na internet, esses segredos vão para variáveis de ambiente (assunto da próxima aula).
* Existe um único usuário de teste; não há cadastro de usuários.
* \[Outra limitação que você percebeu.]

## Próximos passos

* \[ ] Publicar o sistema na internet (deploy)
* \[ ] Mover os segredos do código para variáveis de ambiente
* \[ ] \[Uma ideia sua: filtrar por categoria, ordenar por prazo, buscar por nome...]

## Autor(a)

**Matheus Rodrigues Martins Costa**

* GitHub: [(https://github.com/Matheus-3363](https://github.com/Matheus-3363))
* E-mail: matheus.rmcosta.senai@gmail.com

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. -->

Exibindo README-template.md…
