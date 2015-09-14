#Especificação de caso de uso - Montar equipe

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|

**Descrição:**

Esse caso de uso permite ao Gerente de projetos montar uma equipe para seu projeto.
	
**Ator Principal:**

Gerente de projeto.

**Pré-condições:**

Para realizar esse caso de uso o usuário deve ter aceito o papel de gerente de algum projeto.

**Fluxo Principal - Criar equipe:**

1. O usuário seleciona o projeto o qual está como gerente.
2. O usuário seleciona a opção criar equipe.**[FA1]**
3. O sistema apresenta uma lista com os membros da empresa e suas respectivas características.**[RN03]**
4. O usuário seleciona os membros para projeto.**[FE1]****[RN02]****[RN07]****[RN08]**
5. O usuário aciona a opção salvar.**[RN01]**
6. O sistema salva a equipe e apresenta a mensagem de confirmação **[MSG01]**.
7. O sistema retorna para a página do projeto.**[RN06]**
8. O caso de uso é encerrado.

**Fluxo Alternativo 1(FA1) - Alterar equipe :**

1. O usuário seleciona a opção editar equipe.
2. O sistema apresenta a lista de membros da empresa e a lista com os membros da equipe do projeto.**[RN03]**
3. O usuário remove ou adiciona membros da equipe do projeto.**[FE2]****[RN02]****[RN07]****[RN08]**
4. O usuário aciona a opção salvar.**[RN01]**
5. O sistema salva a lista apresenta a mensagem de confirmação **[MSG02]**.
6. O sistema retorna para a página do projeto.
7. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário não adicionada nenhum membro na lista da equipe de projeto e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG03]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.

**Fluxo de Exceção 1(FE2):**

1. O usuário remove todos os membros da lista da equipe de projeto e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG03]**.
3. O sistema retorna ao passo 2 do fluxo alternativo.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Sua equipe foi criada."

**MSG02** - "Sua equipe foi alterada."

**MSG03** - "A equipe deve possuir ao menos um membro da empresa."




**Pós-condições:**

O sistema deve enviar uma mensagem aos membros da equipe de projeto para que estes escolham aceitar ou não entrar equipe.