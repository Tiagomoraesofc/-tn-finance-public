---
title: "Exclusão de Conta — TN FINANCE"
permalink: /exclusao-de-conta.html
---

# Exclusão de conta — TN FINANCE

Você pode concluir a exclusão da sua conta TN FINANCE pelo próprio aplicativo ou pela página externa.

## Opção 1 — Página externa

1. Acesse [Excluir conta TN FINANCE](https://tiagomoraesofc.github.io/-tn-finance-public/excluir-conta.html).
2. Entre com a mesma Conta Google utilizada no TN FINANCE.
3. Confira o e-mail apresentado e leia os avisos sobre os dados que serão excluídos e os que permanecerão.
4. Marque a confirmação e pressione **Excluir minha conta TN FINANCE**.
5. Aguarde a mensagem final de conclusão.

A página externa autentica sua Conta Google para confirmar que você controla a conta. Ela não solicita sua senha Google nem códigos de autenticação.

## Opção 2 — Pelo aplicativo

Abra as configurações do TN FINANCE e utilize a opção de exclusão de conta. Siga as etapas exibidas no aplicativo até receber a confirmação do resultado.

## O que é excluído

Quando o procedimento é concluído com sucesso:

- A conta de autenticação TN FINANCE (Firebase Authentication).
- As movimentações e os orçamentos sincronizados no Cloud Firestore.
- No fluxo iniciado pelo aplicativo, os dados locais do aparelho em que a exclusão é concluída.

A exclusão pela página externa não apaga diretamente os dados locais de nenhum aparelho. Os outros aparelhos precisam voltar a ficar online e ter o TN FINANCE aberto para reconhecer o marcador de exclusão e concluir a limpeza local.

## O que não é excluído automaticamente

- Sua Conta Google.
- Arquivos JSON exportados para Downloads ou outros locais.
- Backups antigos enviados ao Google Drive por versões anteriores do TN FINANCE. Esses arquivos devem ser removidos manualmente na própria conta Google.
- Dados locais de aparelhos que ainda estejam offline ou que não tenham sido abertos novamente para processar o marcador de exclusão.

## Registro técnico mínimo

Para impedir que sessões antigas recriem dados após a exclusão, o sistema mantém no Firestore um marcador de bloqueio com o UID Firebase, o estado de exclusão e o horário da solicitação. Atualmente não há prazo automático definido para remover esse marcador. Ele não contém as movimentações nem os orçamentos excluídos.

## Se ocorrer um erro

Não presuma que a exclusão foi concluída se a página ou o aplicativo apresentar uma falha. Entre em contato com **tnfinancebrasil@gmail.com**, informando o e-mail Google utilizado no TN FINANCE e a mensagem de erro. O suporte orientará a retomada segura do processo.

Nunca envie senha, código de autenticação ou token de acesso.

## Responsável

**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: **tnfinancebrasil@gmail.com**
