---
title: "Política de Privacidade — TN FINANCE"
permalink: /privacidade.html
---

# Política de Privacidade — TN FINANCE

**Última atualização: 13 de dezembro de 2026**

## 1. Responsável e contato

O TN FINANCE é disponibilizado sob a marca **TN TECNOLOGIA**, sob responsabilidade de **Paulo Tiago Negreiros de Moraes**, pessoa física, Brasil. Para assuntos de privacidade e suporte: **tnfinancebrasil@gmail.com**.

## 2. Quem pode utilizar

O TN FINANCE é destinado exclusivamente a pessoas com 18 anos ou mais. Menores de 18 anos não estão autorizados a criar ou utilizar uma conta. Essa condição também deve ser refletida nas configurações de público-alvo e classificação etária da Google Play antes de eventual lançamento. A declaração nesta política, por si só, não representa verificação técnica de idade.

## 3. Dados tratados

Conforme o uso dos recursos, podem ser tratados:

- **Dados de conta:** identificador Firebase (UID) e endereço de e-mail associado à autenticação Google. Dependendo dos atributos disponibilizados pela conta Google, o Firebase Authentication também pode receber e armazenar informações de perfil, como nome e foto associados à conta. O login é opcional para o uso local do aplicativo.
- **Dados financeiros inseridos pelo usuário:** descrição, valor, natureza da movimentação (receita ou despesa), categoria, data e valores de orçamento.
- **Dados técnicos:** informações necessárias à autenticação, integridade do aplicativo, prevenção de abuso, operação, conexão e diagnóstico processadas pelos serviços Google/Firebase utilizados, incluindo Firebase Authentication, Cloud Firestore, Firebase App Check com Google Play Integrity no Android e reCAPTCHA Enterprise (Fraud Defense) na página de exclusão web. Esses serviços podem processar identificadores técnicos, endereço IP, informações de conexão e sinais de integridade e prevenção de abuso.
- **Mensagens de suporte:** informações que o usuário decidir incluir voluntariamente ao entrar em contato.

O manifesto Android da versão auditada não solicita permissões de contatos, localização, câmera ou microfone. Essa informação deve ser reavaliada sempre que houver alterações no aplicativo.

## 4. Finalidades

Os dados são utilizados para autenticar a conta, armazenar e sincronizar movimentações e orçamentos entre aparelhos, criar e restaurar backups locais solicitados pelo usuário, proteger a conta, reduzir abuso, resolver conflitos de sincronização, prestar suporte e executar solicitações de exclusão.

## 5. Armazenamento e segurança

- **No aparelho:** os dados financeiros locais são protegidos por criptografia AES-256-GCM, com chave mantida pelo Android Keystore.
- **Firebase Authentication e Cloud Firestore:** utilizados para autenticação e sincronização dos dados associados ao UID da conta.
- **Backups locais:** o histórico interno de cópias fica no aparelho. O usuário também pode exportar um arquivo JSON e escolher onde armazená-lo; a proteção desse arquivo externo depende do local escolhido e de quem pode acessá-lo.

O TN FINANCE não oferece atualmente integração para enviar, listar ou restaurar backups pelo Google Drive. Backups antigos enviados ao Google Drive por versões anteriores permanecem na conta Google do usuário e devem ser apagados manualmente por ele, se desejar. Arquivos JSON exportados também não são apagados automaticamente.

São adotadas medidas técnicas de proteção, mas nenhum sistema elimina todos os riscos de falha, perda do aparelho, comprometimento da conta Google ou acesso indevido a arquivos exportados.

## 6. Compartilhamento e fornecedores

O aplicativo e a página de exclusão utilizam serviços do Google, incluindo Google Sign-In, Firebase Authentication, Cloud Firestore e Firebase App Check, com Google Play Integrity no Android e reCAPTCHA Enterprise (Fraud Defense) na web. Esses fornecedores podem processar dados para fornecer autenticação, sincronização, integridade e proteção contra abuso, conforme seus próprios termos e políticas. O responsável pelo TN FINANCE não vende dados pessoais. Para conhecer o tratamento realizado pelos fornecedores, consulte a [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR) e as [informações de privacidade do Firebase](https://firebase.google.com/support/privacy).

Na árvore de dependências de execução da versão de lançamento auditada não foram identificadas bibliotecas de anúncios ou de análise/telemetria de terceiros comumente utilizadas, como AdMob, Google Analytics, Crashlytics, Sentry, Mixpanel ou AppsFlyer. Essa verificação se limita à versão examinada, não garante ausência de todo processamento técnico dos serviços Google/Firebase e não se aplica automaticamente a versões futuras. Qualquer inclusão de SDK ou alteração de funcionalidade exige nova avaliação e atualização das declarações aplicáveis.

## 7. Exclusão da conta e dos dados

O usuário pode iniciar e concluir a exclusão:

- **No aplicativo TN FINANCE**, pela opção de exclusão disponível nas configurações; ou
- **Pela página externa:** [Excluir conta TN FINANCE](https://tiagomoraesofc.github.io/-tn-finance-public/excluir-conta.html), entrando com a mesma Conta Google utilizada no aplicativo, confirmando a identidade e autorizando expressamente a exclusão.

Quando o fluxo externo é concluído com sucesso, ele bloqueia novas gravações, exclui as movimentações e os orçamentos sincronizados no Firestore e exclui a conta Firebase Authentication. A página web não consegue apagar diretamente os dados locais do aparelho. No fluxo iniciado pelo aplicativo, os dados locais do aparelho que executa o procedimento são limpos conforme a conclusão das etapas. Outros aparelhos precisam se conectar à internet e abrir o TN FINANCE para reconhecer o marcador de exclusão e concluir a limpeza local.

A exclusão da conta TN FINANCE não exclui a Conta Google do usuário, arquivos JSON exportados para outros locais nem backups antigos do Google Drive. Esses arquivos externos devem ser removidos manualmente pelo próprio usuário.

### Conservação antes da exclusão

Os registros financeiros sincronizados e os dados da conta permanecem armazenados enquanto a conta estiver ativa, até que o usuário exclua os registros ou a conta. Dados locais permanecem no aparelho até serem removidos pelo usuário ou pelo fluxo de exclusão aplicável. Os serviços do Google podem manter registros técnicos conforme seus próprios prazos e condições; esta política não estabelece um prazo de eliminação para registros mantidos exclusivamente por esses serviços. Mensagens de suporte podem ser conservadas pelo período necessário ao atendimento e às obrigações aplicáveis.

### Retenção técnica após a exclusão

Para impedir que sessões antigas ou aparelhos atrasados recriem dados após a exclusão, o sistema mantém no Firestore um marcador mínimo de bloqueio contendo o UID Firebase, o estado de exclusão e o horário da solicitação. Atualmente não há prazo automático definido para remover esse marcador; o identificador técnico permanece armazenado enquanto esse mecanismo de proteção estiver em uso. O marcador não contém as movimentações nem os orçamentos financeiros excluídos. Sua necessidade de conservação deve ser reavaliada considerando a finalidade de segurança e as obrigações legais aplicáveis. Solicitações relativas ao marcador podem ser encaminhadas ao contato de privacidade.

Se ocorrer um erro ou houver dúvida sobre a conclusão, não presuma que a exclusão terminou. Entre em contato pelo e-mail **tnfinancebrasil@gmail.com**, informando o e-mail Google da conta e a mensagem de erro. Nunca envie senha, código de autenticação ou token de acesso.

## 8. Direitos do titular

O titular pode solicitar confirmação do tratamento, acesso, correção, informações sobre compartilhamento, anonimização, bloqueio ou eliminação de dados desnecessários ou tratados irregularmente, portabilidade e revogação do consentimento quando aplicável, pelo e-mail **tnfinancebrasil@gmail.com**, observadas as condições e exceções legais. O titular também pode encaminhar petição à Autoridade Nacional de Proteção de Dados (ANPD), nos termos da legislação aplicável. A exclusão da conta pode ser concluída pelos meios descritos nesta política, observadas as limitações técnicas e a retenção mínima explicadas acima.

## 9. Alterações desta política

Esta política poderá ser atualizada quando houver mudanças no aplicativo, nos serviços utilizados ou nas obrigações aplicáveis. A versão vigente ficará disponível nesta URL pública e estável.

## 10. Contato

**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: **tnfinancebrasil@gmail.com**  
Brasil
