---
title: "Exclusão de Conta — TN FINANCE"
permalink: /exclusao-de-conta.html
---

# Exclusão de conta — TN FINANCE
> **RASCUNHO DE IMPLEMENTAÇÃO — NÃO INFORMAR COMO DISPONÍVEL ATÉ CONFIGURAR O FIREBASE, PUBLICAR O SITE E TESTAR O FLUXO COMPLETO.**

## Como solicitar a exclusão
Quando a página externa estiver ativa, acesse **[Excluir conta TN FINANCE](./excluir-conta.html)** e entre com a mesma Conta Google usada no aplicativo. Após confirmar a identidade, leia os efeitos da exclusão e confirme a solicitação.

A página deverá bloquear novas gravações, excluir as movimentações e os orçamentos sincronizados no Firebase e excluir a conta de autenticação TN FINANCE. Se houver falha em alguma etapa, a página deverá informar que a exclusão não foi concluída e orientar a tentativa segura de retomada. Não presuma que a conta foi excluída sem a confirmação final.

Também é possível iniciar a exclusão pela opção disponível nas configurações do aplicativo.

## O que é excluído
- Conta de autenticação do TN FINANCE.
- Movimentações e orçamentos sincronizados no Firebase.
- Dados locais no aparelho em que o fluxo do aplicativo é concluído; aparelhos offline precisam se conectar e abrir o app para executar a limpeza local após reconhecer o marcador.

## O que não é excluído automaticamente
- A Conta Google do usuário.
- Arquivos JSON exportados para Downloads ou outros locais.
- Backups antigos que tenham sido enviados ao Google Drive em versões anteriores. Esses arquivos devem ser removidos manualmente pelo próprio usuário.

## Registro técnico mínimo
Para impedir que aparelhos antigos recriem dados após a exclusão, o sistema mantém um marcador de bloqueio no Firestore com UID, estado de exclusão e horário da solicitação. Esse marcador técnico não contém as movimentações nem os orçamentos excluídos. Atualmente não há prazo automático definido para removê-lo; essa retenção deverá ser reavaliada e descrita na política de privacidade.

## Se ocorrer um erro
Não envie senha, código de autenticação ou token. Entre em contato com **tnfinancebrasil@gmail.com**, informando apenas o e-mail Google da conta TN FINANCE e a mensagem de erro. O suporte orientará a retomada segura do processo; nunca pedirá credenciais.

## Responsável
**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: **tnfinancebrasil@gmail.com**
