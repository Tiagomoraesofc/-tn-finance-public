---
title: "Política de Privacidade — TN FINANCE"
permalink: /privacidade.html
---

# Política de Privacidade — TN FINANCE
> **RASCUNHO PARA REVISÃO — NÃO PUBLICAR AINDA.** Antes da publicação, ainda é necessário conferir os escopos OAuth efetivamente solicitados, as declarações de coleta/compartilhamento dos SDKs e realizar validação jurídica adequada.

**Última atualização do rascunho:** 13 de dezembro de 2026

## 1. Quem é responsável
O TN FINANCE é disponibilizado sob a marca **TN TECNOLOGIA**, sob responsabilidade de **Paulo Tiago Negreiros de Moraes**, pessoa física, Brasil. Contato para privacidade e suporte: **tnfinancebrasil@gmail.com**.

## 2. Dados tratados
Conforme os recursos utilizados no aplicativo, podem ser tratados:
- **Dados de conta:** identificador Firebase (UID) e endereço de e-mail associado à autenticação Google.
- **Dados financeiros inseridos pelo usuário:** descrição, valor, natureza da movimentação (receita ou despesa), categoria, data e valores de orçamento.
- **Dados técnicos necessários ao funcionamento:** informações relacionadas à autenticação, integridade do aplicativo, verificação antiabuso, operação, conexão e diagnóstico que possam ser processadas pelos serviços Google/Firebase utilizados, incluindo Firebase Authentication, Cloud Firestore, Google Play Integrity e reCAPTCHA. A lista exata dos dados e finalidades deve ser conferida nas documentações e declarações dos fornecedores e da Google Play antes da publicação.
- **Conteúdo enviado voluntariamente ao suporte:** informações que o usuário decidir incluir em sua mensagem.

O manifesto Android de lançamento auditado não solicita acesso a contatos, localização, câmera ou microfone.

## 3. Para que os dados são usados
Os dados são usados para autenticar a conta, mostrar e sincronizar movimentações e orçamentos entre aparelhos, criar/restaurar backups solicitados pelo usuário, proteger a conta, reduzir abuso, resolver conflitos de sincronização, atender solicitações de suporte e executar a exclusão de conta e dados.

## 4. Onde os dados ficam armazenados
- **No aparelho:** dados financeiros são armazenados localmente e protegidos com criptografia AES-256-GCM usando chave mantida pelo Android Keystore.
- **Firebase Authentication e Cloud Firestore:** usados para autenticação e sincronização dos dados associados ao UID da conta.
- **Google Drive:** quando o usuário autoriza e solicita o backup, o aplicativo grava arquivos JSON na área privada `appDataFolder` do Drive. **Esses arquivos JSON não são criptografados pelo próprio TN FINANCE antes do envio.** Para as operações de backup, listagem, restauração e exclusão, o código solicita o escopo OAuth `https://www.googleapis.com/auth/drive.appdata`, destinado à área privada de dados do aplicativo no Drive (`appDataFolder`), e não acesso geral aos arquivos do Drive. A autenticação Google usada para entrar no TN FINANCE é uma finalidade separada.

A exportação manual em JSON salva pelo usuário fora do aplicativo passa a estar sob controle de quem guarda e compartilha o arquivo.

## 5. Compartilhamento e fornecedores
O TN FINANCE utiliza serviços do Google, incluindo Google Sign-In, Firebase Authentication, Cloud Firestore, Google Play Integrity, reCAPTCHA e Google Drive API. Esses fornecedores podem processar dados para fornecer autenticação, armazenamento, sincronização, integridade, proteção contra abuso e backup, conforme suas próprias condições e políticas. O responsável pelo aplicativo não vende dados pessoais.

## 6. Anúncios e análise
Na árvore completa de dependências de execução da versão de lançamento auditada, não foram identificadas bibliotecas de anúncios ou de análise/telemetria de terceiros comumente usadas, como AdMob, Google Analytics, Crashlytics, Sentry, Mixpanel ou AppsFlyer. Essa verificação descreve as dependências encontradas nessa versão e não garante ausência de todo processamento técnico pelos serviços Google/Firebase, nem se aplica automaticamente a versões futuras. Qualquer inclusão de SDK ou mudança de funcionalidade deverá ser reavaliada e refletida nesta política e nas declarações da Google Play.

## 7. Segurança
O aplicativo usa criptografia local AES-256-GCM com Android Keystore e regras de acesso do Firestore vinculadas ao UID autenticado. Nenhuma medida de segurança elimina totalmente riscos de falha, perda do aparelho, comprometimento da conta Google ou acesso indevido ao arquivo JSON exportado/backup.

## 8. Retenção e exclusão
O usuário deve iniciar e concluir a exclusão da conta pelo próprio aplicativo, usando a opção disponível nas configurações. O fluxo implementado bloqueia novas gravações, tenta excluir os backups identificados do TN FINANCE no espaço privado do Drive, exclui as subcoleções de movimentações e orçamentos no Firestore, exclui a conta Firebase Authentication e limpa os dados locais do aparelho que executa o procedimento quando as etapas remotas são confirmadas.

**O e-mail é somente um canal de suporte e orientação:** se o usuário tiver dificuldade para localizar ou concluir a exclusão no aplicativo, poderá escrever para **tnfinancebrasil@gmail.com**. O suporte orientará o usuário a concluir o procedimento dentro do TN FINANCE; não executará a exclusão da conta, dos dados do Firestore ou dos backups do Drive com base apenas em uma mensagem de e-mail. Nunca envie senha, código de autenticação ou token de acesso.

**Limitações importantes:** um aparelho que esteja offline não pode ser apagado remotamente; será necessário abrir o aplicativo nesse aparelho e aguardar que ele reconheça o marcador de exclusão e execute a limpeza local. O documento mínimo de bloqueio no Firestore (`deletionStatus=deleting`, UID e horário da solicitação) é mantido para impedir que sessões antigas enviem dados novamente. **Atualmente não há prazo automático definido para remover esse marcador**, portanto o identificador Firebase (UID) e o horário associado permanecem armazenados enquanto esse mecanismo de proteção estiver em uso. Essa retenção tem a finalidade de impedir a recriação ou o reenvio de dados por sessões antigas; não significa que os dados financeiros excluídos continuem disponíveis.

Falhas de rede ou de autorização durante a exclusão de backups do Drive podem exigir nova tentativa. O usuário deve seguir as instruções exibidas no aplicativo e não considerar o processo finalizado até receber a confirmação.

## 9. Direitos do titular
O titular pode solicitar confirmação de tratamento, acesso, correção e informações sobre compartilhamento pelo e-mail **tnfinancebrasil@gmail.com**. Pedidos de exclusão da conta TN FINANCE devem ser concluídos pelo próprio usuário dentro do aplicativo; o suporte por e-mail poderá orientar esse procedimento. Os direitos são atendidos observadas as hipóteses legais de retenção e as limitações técnicas descritas nesta política.

## 10. Crianças e adolescentes
O TN FINANCE é destinado exclusivamente a pessoas com **18 anos ou mais**. Menores de 18 anos não estão autorizados a criar ou utilizar uma conta no aplicativo. Essa restrição deverá ser refletida nas configurações de público-alvo, classificação etária e declarações da Google Play antes do lançamento.


## 11. Alterações
Esta política poderá ser atualizada quando houver mudanças no aplicativo, nos serviços utilizados ou nas obrigações legais. A versão vigente deverá ficar disponível em uma URL pública e estável.

## 12. Contato
**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: tnfinancebrasil@gmail.com  
Brasil
