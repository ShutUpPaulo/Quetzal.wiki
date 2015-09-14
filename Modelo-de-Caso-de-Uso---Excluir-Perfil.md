#Especificação de caso de uso - Excluir Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|

**Descrição:**

Esse caso de uso permite um membro da empresa excluir seu perfil.
	
**Ator Principal:**

Membro da empresa.

**Pré-condições:**

O usuário deve estar logado no sistema.

**Fluxo Principal - Editar perfil:**

1. O usuário seleciona a opção para excluir perfil.
2. O sistema apresenta a mensagem de confirmação **[MSG01]**.
3. O usuário confirma a exclusão do seu perfil.**[FE1]****[RN04]**
4. O sistema apresenta a mensagem de confirmação de exclusão **[MSG02]**. 
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário confirma sua exclusão porém ele ele está dentro de uma equipe de projeto.
2. O sistema apresenta a mensagem **[MSG03]**.
3. O sistema retorna ao perfil do usuário.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Tem certeza que deseja excluir seu perfil?".

**MSG02** - "Perfil excluído."

**MSG03** - "Seu perfil faz parte de uma equipe de projeto e não pode ser excluído."

**Pós-condições:**

Não se aplica.