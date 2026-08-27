# Portal de Tarefas

Portal de gerenciamento de tarefas e comunicação interna para pequenos times, construído inteiramente em **no-code** com [Bubble.io](https://bubble.io).

**Aplicação publicada:** https://ligialopes88.bubbleapps.io/version-test

---

## 📋 Sobre o projeto

Times pequenos de empresas iniciantes de serviços digitais costumam organizar tarefas por canais informais — WhatsApp, planilhas soltas, anotações dispersas — o que gera perda de contexto, retrabalho e falta de clareza sobre quem é responsável por cada demanda.

O **Portal de Tarefas** resolve isso oferecendo um espaço único onde um time pode:

- Criar **projetos** e organizar o trabalho por time (Team)
- Criar **tarefas** dentro de cada projeto, com título, descrição e prazo
- Definir **responsável** e **criador** de cada tarefa
- Acompanhar **status** (To do / In progress / Done) e **prioridade** (Low / Medium / High) de cada tarefa, com atualização em tempo real
- Conversar sobre o andamento por meio de **comentários** vinculados a cada tarefa

Este projeto foi desenvolvido como parte da disciplina *Fundamentos de No-code e Low-code* (UniFECAF), aplicando na prática modelagem de dados relacional, lógica de workflows, interface responsiva e publicação no Bubble.

---

## 🚀 Como acessar e testar

1. Acesse: **https://ligialopes88.bubbleapps.io/version-test**
2. Crie uma conta (Sign up) com e-mail e senha, ou faça login se já tiver uma.
3. Na **Dashboard**, crie um novo projeto preenchendo nome e descrição.
4. Clique no projeto criado para abrir a página do **Project** e crie uma nova tarefa.
5. Clique na tarefa para abrir a página da **Task**:
   - Altere o **status** e a **prioridade** pelos dropdowns (salva automaticamente).
   - Escreva um comentário e envie — ele aparece na lista de comentários da tarefa.
6. Use os botões **"← Voltar"** para navegar de volta (Task → Project → Dashboard).

Não é necessário nenhum acesso especial: qualquer pessoa pode criar sua própria conta e testar o fluxo completo.

---

## 🧩 Modelagem de dados

| Entidade | Campos principais | Relacionamentos |
|---|---|---|
| **Team** | name | — |
| **User** | team | Team |
| **Project** | name, description | Team |
| **Task** | title, description, due_date, status, priority | project (Project), assigned_to (User), created_by (User) |
| **Comment** | text | task (Task), author (User) |

`status` e `priority` são **Option Sets** (listas fixas de valores), garantindo consistência dos dados. Todo relacionamento entre entidades é modelado como referência direta a outro Data Type — o equivalente, no Bubble, a uma chave estrangeira em um banco relacional.

Detalhamento completo da modelagem, dos workflows e prints de evidência estão no documento teórico do projeto (`documento_teorico_portal_tarefas.docx`).

---

## ⚙️ Principais workflows

| Ação do usuário | O que acontece |
|---|---|
| Cria um projeto | Novo registro de Project é criado e o formulário é limpo automaticamente |
| Cria uma tarefa | Novo registro de Task é criado, vinculado ao projeto atual, e o formulário é limpo |
| Muda o status/prioridade | O registro da Task é atualizado em tempo real, sem precisar de botão "salvar" |
| Escreve um comentário | Novo registro de Comment é criado, vinculado à tarefa e ao autor, e o campo é limpo |
| Clica em "← Voltar" | Navega para a página anterior, levando o dado certo (ex: o projeto da tarefa atual) |

---

## 🖥️ Telas e navegação

| Tela | O que mostra | Notas de usabilidade |
|---|---|---|
| **Index** (login/cadastro) | Formulário de login e criação de conta | Ação primária (entrar) em destaque; usuário novo cria conta na mesma tela, sem precisar navegar para outro lugar |
| **Dashboard** | Formulário de novo projeto + lista dos projetos do usuário | Formulário sempre visível no topo, lista abaixo, para o fluxo natural "criar → ver criado" |
| **Project** | Dados do projeto + formulário de nova tarefa + lista de tarefas | Botão "← Voltar" leva direto à Dashboard; nome do projeto sempre visível no topo da tela para orientar o usuário sobre onde está |
| **Task** | Detalhes da tarefa, dropdowns de status/prioridade, lista de comentários | Botão "← Voltar" retorna ao projeto correto (não a uma lista genérica); status e prioridade salvam ao selecionar, sem exigir um passo extra de confirmação |

Todas as telas seguem o mesmo padrão visual (cards brancos com sombra sobre fundo cinza claro, botões e inputs com o mesmo estilo global), o que mantém a experiência consistente em toda a navegação.

---

## 🛠️ Tecnologias utilizadas

- **[Bubble.io](https://bubble.io)** — plataforma no-code para banco de dados, lógica de negócio (workflows) e interface, tudo em um único ambiente visual.
- **Bubble Data Types & Option Sets** — modelagem do banco de dados relacional.
- **Bubble Workflows** — lógica de negócio (criação de registros, atualização em tempo real, navegação entre páginas).
- **Bubble Deploy** — publicação da aplicação (plano Free).

---

## 📸 Capturas de tela

**Index — Login / Cadastro**

![Login](screenshots/01-index-login.png)

**Dashboard — Criar projeto e lista de projetos**

![Criar projeto](screenshots/02-dashboard-new-project.png)
![Meus projetos](screenshots/03-dashboard-my-projects.png)

**Project — Detalhes do projeto e tarefas**

![Projeto](screenshots/04-project-view.png)
![Lista de tarefas](screenshots/05-project-tasks-list.png)

**Task — Detalhes, status/prioridade e comentários**

![Detalhe da tarefa](screenshots/06-task-detail.png)
![Comentários](screenshots/07-task-comments.png)

---

## 🔗 Links

- **Aplicação publicada:** https://ligialopes88.bubbleapps.io/version-test
- **Documento teórico + evidências de funcionamento (banco de dados e workflows):** `documento_teorico_portal_tarefas.docx`
