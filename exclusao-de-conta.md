---
title: "Exclusão de Conta — TN FINANCE"
permalink: /exclusao-de-conta.html
---

# Orientação para exclusão de conta — TN FINANCE
> **RASCUNHO PARA REVISÃO — NÃO PUBLICAR AINDA.** Esta página deve ser publicada somente depois da revisão final do texto e da confirmação dos canais de suporte.

## Como excluir sua conta
A exclusão da conta TN FINANCE deve ser iniciada e concluída pelo próprio usuário dentro do aplicativo, usando a opção de exclusão de conta disponível nas configurações.

O processo no aplicativo solicita a autenticação necessária e exclui os dados financeiros sincronizados no Firebase e os dados locais do aparelho em que a exclusão é iniciada. Siga as instruções exibidas na tela até receber a confirmação do resultado. Se ocorrer uma falha, não presuma que a exclusão foi concluída; siga a orientação do aplicativo e tente novamente quando solicitado.

## Precisa de ajuda?
Se você não encontrar a opção de exclusão ou tiver dificuldade para concluir o processo, envie uma mensagem para **tnfinancebrasil@gmail.com** com o assunto **Ajuda para exclusão de conta TN FINANCE**.

Informe apenas o e-mail Google utilizado no TN FINANCE e descreva a dificuldade. O suporte responderá com orientações para que você conclua a exclusão dentro do aplicativo.

**O e-mail é um canal de suporte e orientação; não é um canal para executar a exclusão da conta em nome do usuário.** O responsável não realizará exclusões manuais de contas ou dados do Firestore com base apenas em uma mensagem de e-mail.

Nunca envie senha, código de autenticação, token de acesso ou dados bancários. O suporte não deve solicitar essas informações.

## O que o processo de exclusão no aplicativo abrange
Quando concluído com sucesso, o fluxo do aplicativo:
- remove a conta de autenticação do TN FINANCE;
- exclui as movimentações e os orçamentos armazenados na nuvem;
- limpa os dados locais do aparelho em que a exclusão foi iniciada.

A exclusão da conta TN FINANCE não exclui a conta Google do usuário. Arquivos JSON exportados manualmente para outros locais não são apagados pelo aplicativo. Backups que tenham sido enviados ao Google Drive por versões anteriores também permanecem na conta Google do usuário e devem ser removidos manualmente pelo próprio usuário, caso deseje apagá-los.

## Aparelhos offline e registro técnico
Aparelhos que estejam offline não recebem uma limpeza remota imediata. Quando voltarem a ficar conectados e o aplicativo reconhecer o marcador de exclusão da conta, a limpeza local poderá ser executada. Por isso, abra o TN FINANCE nos outros aparelhos conectados à mesma conta e confirme que os dados foram removidos antes de voltar a usar o aplicativo.

O sistema mantém um marcador mínimo de bloqueio no Firestore, contendo o UID Firebase, o estado de exclusão e o horário da solicitação, sem prazo automático de remoção enquanto esse mecanismo de proteção estiver em uso. Esse marcador impede gravações tardias e a recriação de dados por sessões antigas. Assim, os dados financeiros e a conta de autenticação são removidos pelo fluxo, mas esse identificador técnico mínimo permanece armazenado.

O fluxo atual não acessa nem remove backups antigos que tenham sido enviados ao Google Drive por versões anteriores. A exclusão desses arquivos deve ser feita manualmente pelo usuário na própria conta Google.

## Contato
**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: **tnfinancebrasil@gmail.com**
