##Histórico de Versão
| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 08/10/2015| 0.1| Criação do Documento| João Guilherme|

Operação: entrarNaEquipe()

Referências cruzadas: Caso de Uso "Entrar na equipe".

Pré-condições: foi identificada uma solicitação para entrar um uma equipe de projeto; o usuário aceitou ou recusou o convite para ingressar em uma equipe de projeto.

Pós-condições: 1- Caso de recusa: o administrador que criou a equipe recebeu o aviso da recusa do membro; o membro retornou para lista de membros disponíveis para esta equipe.
2- Caso de aceitação: o administrador que criou a equipe recebeu o aviso da aceitação do membro; o membro foi adicionado na lista de membros da equipe de projeto; o membro foi removido da lista de membros disponíveis para adicionar na equipe em questão; o projeto em que o usuário entrou na equipe foi adicionado na sua lista de projetos.