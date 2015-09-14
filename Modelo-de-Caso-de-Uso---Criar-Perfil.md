#Especificação de caso de uso - Criar Perfil

##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 13/09/2015| 0.1| Criação do Documento| João Guilherme|

##1. Detalhamento do caso de uso 01 - Criar Perfil
**Descrição:**

Esse caso de uso permite ao Gerente de projetos montar uma equipe para seu projeto.
	
**Ator Principal:**

Membro da empresa.

**Pré-condições:**

Não há pré-condições para realizar este caso de uso.

**Fluxo Principal - Criar perfil:**

1. O usuário seleciona a opção para criar um perfil.
2. O sistema apresenta o formulário para cadastro de perfil.
3. O usuário preenche o formulário para cadastro de perfil e aciona a opção salvar.**[FE1]**
4. O sistema salva o perfil e apresenta a mensagem de confirmação **[MSG01]**.
5. O caso de uso é encerrado.

**Fluxo de Exceção 1(FE1):**

1. O usuário deixa algum campo em branco e aciona a opção salvar.
2. O sistema apresenta a mensagem **[MSG02]**.
3. O sistema retorna ao passo 3 do fluxo principal.
4. O fluxo de exceção é encerrado.
	
**Mensagens**

**MSG01** - "Perfil criado. Entre no e-mail informado para confirmar seu cadastro."

**MSG02** - "Todos os campos devem ser preenchidos."

**Pós-condições:**

O sistema deve enviar um e-mail ao membro para que ele confirme seu cadastro.