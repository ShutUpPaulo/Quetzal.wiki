#Especificação de caso de uso - Editar Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|

##1. Detalhamento do caso de uso 01 - Editar Perfil
**Descrição:**

Esse caso de uso permite um membro da empresa editar seu perfil.
	
**Ator Principal:**

Membro da empresa.

**Pré-condições:**

O usuário deve estar logado no sistema.

**Fluxo Principal - Criar perfil:**

1. O usuário seleciona a opção para editar perfil.
2. O sistema apresenta o formulário para edição de perfil.
3. O usuário edita seu formulário e aciona a opção salvar.**[FE1]**
4. O sistema salva o perfil e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário edita o formulário,deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 2 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Alterações salvas."

**MSG02** - "Todos os campos devem ser preenchidos."

**Pós-condições:**

Não se aplica.