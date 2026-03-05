# Relatório de Bugs – Teste Técnico QA Tester | 4blue

**Candidato:** Vinícius Paes  
**Vaga:** Analista de Testes / QA Jr  
**Sistema testado:** [https://qa-play-sim.lovable.app/](https://qa-play-sim.lovable.app/)  
**Data da análise:** 05/03/2026

---

## Bugs Encontrados

---

### BUG 01 – Formulário de cadastro não valida nenhum campo

| Campo | Detalhe |
|---|---|
| **Título** | Cadastro aceita qualquer coisa, incluindo campos vazios |
| **Descrição** | Testei várias situações no formulário: campos totalmente vazios, só alguns preenchidos, senha só com números e senha com menos de 8 caracteres. Em todos os casos a conta foi criada sem nenhum erro. A mensagem que aparece dizendo que a senha precisa ter 8 caracteres e um especial não faz nada na prática. |
| **Passos para reproduzir** | 1. Acessar a tela de Criação de Conta. 2. Tentar criar conta nas situações: a) Todos os campos vazios. b) Só o nome preenchido. c) Nome e e-mail preenchidos, senha só com números. d) Senha com menos de 8 caracteres. |
| **Resultado atual** | A conta é criada com sucesso em todos os casos. |
| **Resultado esperado** | Todos os campos deveriam ser obrigatórios. A senha deveria seguir a regra exibida na tela. O formulário deveria bloquear o envio e mostrar erro em cada campo inválido. |
| **Severidade** | Crítico |
| **Prioridade** | Alta |
| **Observação** | Bug raiz do sistema. Vários outros bugs que encontrei são consequência direta da ausência de validação aqui. |

---

### BUG 02 – Tela restrita acessível sem autenticação via URL

| Campo | Detalhe |
|---|---|
| **Título** | Tela de sucesso acessível por qualquer pessoa que tenha o link |
| **Descrição** | Depois de fazer login copiei a URL da tela de sucesso, fechei o site completamente, abri uma aba nova e colei o link. O sistema carregou a tela normalmente, sem nenhuma autenticação. |
| **Passos para reproduzir** | 1. Fechar o site completamente. 2. Abrir uma aba nova. 3. Colar a URL `https://qa-play-sim.lovable.app/sucesso?op=cadastro`. 4. Pressionar Enter. |
| **Resultado atual** | A tela de sucesso abre normalmente sem estar logado. |
| **Resultado esperado** | O sistema deveria checar se o usuário está autenticado antes de carregar qualquer página restrita. Se não estiver, deveria redirecionar para o login. |
| **Severidade** | Crítico |
| **Prioridade** | Alta |
| **Observação** | Independente de todos os outros bugs. Não precisa nem ter conta criada para explorar essa falha. |

---

### BUG 03 – Notificação de erro aparece mesmo com login correto

| Campo | Detalhe |
|---|---|
| **Título** | Erro inesperado exibido durante login com dados válidos |
| **Descrição** | Criei uma conta, fui para o login, coloquei os dados certos e apareceu uma notificação de "erro inesperado". Mesmo assim o login foi concluído e fui redirecionado para a tela de sucesso. Testei mais de uma vez e o erro aparece sempre. |
| **Passos para reproduzir** | 1. Criar uma conta. 2. Ir para o login. 3. Preencher os dados corretamente. 4. Clicar em "Entrar". |
| **Resultado atual** | Notificação de erro inesperado aparece, mas o login é feito mesmo assim. |
| **Resultado esperado** | O login deveria acontecer sem erros. Se houver erro real, o fluxo deveria ser interrompido. |
| **Severidade** | Crítico |
| **Prioridade** | Alta |
| **Observação** | O sistema detecta o erro internamente mas ignora e segue em frente, o que esconde o que está acontecendo no servidor. |

---

### BUG 04 – Cliques rápidos no botão criam contas duplicadas

| Campo | Detalhe |
|---|---|
| **Título** | Duplo clique no "Criar conta" gera registros duplicados |
| **Descrição** | Cliquei várias vezes seguidas no botão "Criar conta" e o sistema criou a mesma conta mais de uma vez. |
| **Passos para reproduzir** | 1. Acessar a tela de Criação de Conta. 2. Preencher os campos. 3. Clicar no botão várias vezes rapidamente. |
| **Resultado atual** | Várias contas criadas com os mesmos dados. |
| **Resultado esperado** | O botão deveria ser desabilitado após o primeiro clique e o sistema deveria barrar e-mail duplicado. |
| **Severidade** | Alto |
| **Prioridade** | Alta |

---

### BUG 05 – Campo de telefone aceita letras

| Campo | Detalhe |
|---|---|
| **Título** | Campo Telefone sem restrição de tipo |
| **Descrição** | Digitei letras no campo de telefone e o cadastro foi feito normalmente, sem nenhum aviso. |
| **Passos para reproduzir** | 1. Acessar a tela de Criação de Conta. 2. Digitar letras no campo Telefone (ex: `abcdefgh`). 3. Clicar em "Criar conta". |
| **Resultado atual** | Cadastro feito com letras no campo de telefone. |
| **Resultado esperado** | O campo deveria aceitar só números e formatar automaticamente no padrão `(00) 00000-0000`. |
| **Severidade** | Alto |
| **Prioridade** | Alta |
| **Observação** | Consequência do BUG 01. |

---

### BUG 06 – Campo de e-mail aceita formato inválido

| Campo | Detalhe |
|---|---|
| **Título** | E-mail sem domínio é aceito no cadastro |
| **Descrição** | Consegui criar conta com e-mail sem domínio, por exemplo `teste@` ou só `teste`. O sistema não verificou o formato. |
| **Passos para reproduzir** | 1. Acessar a tela de Criação de Conta. 2. No campo E-mail, digitar `teste@`. 3. Clicar em "Criar conta". |
| **Resultado atual** | Conta criada com e-mail inválido. |
| **Resultado esperado** | O sistema deveria validar o formato `usuario@dominio.com` e bloquear se estiver errado. |
| **Severidade** | Alto |
| **Prioridade** | Alta |
| **Observação** | Consequência do BUG 01. E-mail inválido na base impede qualquer contato futuro com o usuário. |

---

### BUG 07 – Máscara do campo de telefone não funciona

| Campo | Detalhe |
|---|---|
| **Título** | Placeholder sugere formatação que não acontece |
| **Descrição** | O campo mostra `(00) 00000-0000` como exemplo, mas ao digitar só números os parênteses e o hífen não aparecem automaticamente. |
| **Passos para reproduzir** | 1. Acessar a tela de Criação de Conta. 2. Digitar só números no campo Telefone (ex: `11999999999`). |
| **Resultado atual** | Número sem formatação: `11999999999`. |
| **Resultado esperado** | Formatação automática para `(11) 99999-9999` conforme o usuário digita. |
| **Severidade** | Médio |
| **Prioridade** | Média |

---

### BUG 08 – Layout quebrado no celular

| Campo | Detalhe |
|---|---|
| **Título** | Interface não responsiva em telas mobile |
| **Descrição** | Simulei o acesso mobile pelo DevTools. Todo o layout ficou com zoom desproporcional e os elementos ficaram cortados. |
| **Passos para reproduzir** | 1. Abrir o sistema no navegador. 2. Pressionar F12. 3. Clicar no ícone de celular 📱. 4. Navegar pelas telas. |
| **Resultado atual** | Layout com zoom excessivo e elementos cortados. |
| **Resultado esperado** | Layout adaptado ao tamanho da tela, com todos os elementos acessíveis. |
| **Severidade** | Alto |
| **Prioridade** | Alta |

---

### BUG 09 – Badge da ferramenta de desenvolvimento visível na interface

| Campo | Detalhe |
|---|---|
| **Título** | Badge do Lovable aparece para o usuário final |
| **Descrição** | Na tela de login aparece um badge da plataforma Lovable, que é a ferramenta usada para desenvolver o sistema. Isso não deveria estar visível para quem usa o produto. |
| **Passos para reproduzir** | 1. Acessar a tela de Login. 2. Observar o canto da tela. |
| **Resultado atual** | Badge do Lovable visível na interface. |
| **Resultado esperado** | Nenhum elemento de ferramenta de desenvolvimento deveria aparecer para o usuário final. |
| **Severidade** | Alto |
| **Prioridade** | Alta |

---

### BUG 10 – Mensagem de regra de senha na tela de login

| Campo | Detalhe |
|---|---|
| **Título** | Regra de senha exibida no lugar errado |
| **Descrição** | Na tela de login aparece a mensagem "A senha precisa ter no mínimo 8 caracteres e 1 caractere especial". Essa informação só faz sentido na criação de conta. |
| **Passos para reproduzir** | 1. Acessar a tela de Login. 2. Observar o texto abaixo do campo Senha. |
| **Resultado atual** | Mensagem de regra de senha visível na tela de Login. |
| **Resultado esperado** | Mensagem deveria aparecer só na tela de Criação de Conta. |
| **Severidade** | Baixo |
| **Prioridade** | Baixa |

---

## Quais 2 bugs eu corrigiria primeiro?

### 1º — BUG 01: Formulário sem validação

É o problema raiz. Sem validação, qualquer dado entra no sistema — conta vazia, senha fraca, e-mail inválido. Corrigir esse bug já resolve vários outros de uma vez.

**Como corrigir:** Validação em todos os campos no frontend com mensagem de erro por campo, e validação no backend rejeitando dados fora das regras.

### 2º — BUG 02: Acesso à área restrita sem autenticação

Qualquer pessoa com a URL acessa a tela de sucesso sem login. É independente de todos os outros e representa uma falha de segurança real.

**Como corrigir:** Verificar sessão autenticada antes de carregar qualquer página restrita. Se não houver, redirecionar para o login.

---

## Sugestões de melhoria

- Mensagem de erro específica em cada campo inválido, não só bloquear o botão.
- Botão "Criar conta" desabilitado até todos os campos obrigatórios estarem preenchidos.
- Ícone para mostrar e esconder a senha nos campos de senha.
- Link "Esqueci minha senha" na tela de login.
- Aviso quando o e-mail já estiver cadastrado.
- Validar se os campos senha e confirmar senha são iguais antes de criar a conta.
- Botão de voltar na tela de sucesso para facilitar a navegação.

---

*Relatório elaborado por Vinícius Paes – Processo Seletivo 4blue*
