# Política de Privacidade — TN FINANCE
> **RASCUNHO PARA REVISÃO — NÃO PUBLICAR AINDA.** Antes da publicação, ainda é necessário conferir os escopos OAuth, os SDKs e suas declarações de dados, além de realizar validação jurídica adequada.

**Última atualização do rascunho:** 13 de dezembro de 2026

## 1. Quem é responsável
O TN FINANCE é disponibilizado sob a marca **TN TECNOLOGIA**, sob responsabilidade de **Paulo Tiago Negreiros de Moraes**, pessoa física, Brasil. Contato para privacidade e suporte: **tnfinancebrasil@gmail.com**.

## 2. Dados tratados
Conforme os recursos utilizados no aplicativo, podem ser tratados:
- **Dados de conta:** identificador Firebase (UID) e endereço de e-mail associado à autenticação Google.
- **Dados financeiros inseridos pelo usuário:** descrição, valor, natureza da movimentação (receita ou despesa), categoria, data e valores de orçamento.
- **Dados técnicos necessários ao funcionamento:** informações de autenticação, integridade, operação, conexão e diagnóstico que possam ser processadas pelos serviços Google/Firebase utilizados pelo aplicativo. A lista exata desses dados deve ser conferida na documentação e nas declarações dos SDKs antes da publicação.
- **Conteúdo enviado voluntariamente ao suporte:** informações que o usuário decidir incluir em sua mensagem.

O aplicativo não solicita acesso a contatos, localização, câmera ou microfone no manifesto Android atualmente auditado.

## 3. Para que os dados são usados
Os dados são usados para autenticar a conta, mostrar e sincronizar movimentações e orçamentos entre aparelhos, criar/restaurar backups solicitados pelo usuário, proteger a conta, resolver conflitos de sincronização, atender solicitações de suporte e executar a exclusão de conta e dados.

## 4. Onde os dados ficam armazenados
- **No aparelho:** dados financeiros são armazenados localmente e protegidos com criptografia AES-256-GCM usando chave mantida pelo Android Keystore.
- **Firebase Authentication e Cloud Firestore:** usados para autenticação e sincronização dos dados associados ao UID da conta.
- **Google Drive:** quando o usuário autoriza e solicita o backup, o aplicativo grava arquivos JSON na área privada `appDataFolder` do Drive. **Esses arquivos JSON não são criptografados pelo próprio TN FINANCE antes do envio.** O acesso é limitado ao escopo de dados do aplicativo concedido pelo Google.

A exportação manual em JSON salva pelo usuário fora do aplicativo passa a estar sob controle de quem guarda e compartilha o arquivo.

## 5. Compartilhamento e fornecedores
O TN FINANCE utiliza serviços do Google, incluindo Google Sign-In, Firebase Authentication, Cloud Firestore e Google Drive API. Esses fornecedores processam dados para fornecer autenticação, armazenamento, sincronização e backup, conforme suas próprias condições e políticas. O responsável pelo aplicativo não vende dados pessoais.

## 6. Anúncios e análise
Na configuração direta de dependências Android atualmente inspecionada, não foram encontradas dependências diretas de AdMob, Google Analytics ou Crashlytics. Isso não é uma garantia de ausência de todo processamento técnico pelos SDKs de terceiros. Esta seção deverá ser revalidada sempre que dependências ou funcionalidades forem alteradas.

## 7. Segurança
O aplicativo usa criptografia local AES-256-GCM com Android Keystore e regras de acesso do Firestore vinculadas ao UID autenticado. Nenhuma medida de segurança elimina totalmente riscos de falha, perda do aparelho, comprometimento da conta Google ou acesso indevido ao arquivo JSON exportado/backup.

## 8. Retenção e exclusão
O usuário pode solicitar a exclusão pelo próprio aplicativo. O fluxo implementado bloqueia novas gravações, tenta excluir os backups identificados do TN FINANCE no espaço privado do Drive, exclui as subcoleções de movimentações e orçamentos no Firestore, exclui a conta Firebase Authentication e limpa os dados locais do aparelho que executa o procedimento quando as etapas remotas são confirmadas.

**Limitações importantes:** um aparelho que esteja offline não pode ser apagado remotamente; será necessário abrir o aplicativo nesse aparelho e concluir a limpeza indicada. O documento mínimo de bloqueio no Firestore (`deletionStatus=deleting`, UID e horário da solicitação) é mantido para impedir que sessões antigas enviem dados novamente. **Atualmente não há prazo automático definido para remover esse marcador**, portanto o identificador Firebase (UID) e o horário associado permanecem armazenados enquanto esse mecanismo de proteção estiver em uso. Essa retenção tem a finalidade de impedir a recriação ou o reenvio de dados por sessões antigas; não significa que os dados financeiros excluídos continuem disponíveis.

Falhas de rede durante a exclusão de backups do Drive podem exigir nova tentativa; portanto, não se deve prometer remoção instantânea e absoluta em todos os sistemas.

O usuário também pode solicitar ajuda para exclusão pelo e-mail **tnfinancebrasil@gmail.com**. Esse endereço é acompanhado pelo responsável. Após o recebimento e a verificação razoável da titularidade, o prazo operacional informado para concluir o atendimento externo é de **até 30 dias corridos**. Se houver impedimento técnico ou necessidade de informação adicional, o titular deverá ser informado.

## 9. Direitos do titular
O titular pode solicitar confirmação de tratamento, acesso, correção, informações sobre compartilhamento e eliminação dos dados pessoais, observadas as hipóteses legais de retenção e as limitações técnicas descritas nesta política. Os pedidos podem ser enviados para **tnfinancebrasil@gmail.com**.

## 10. Crianças e adolescentes
O TN FINANCE não é projetado especificamente para crianças. A faixa etária e a elegibilidade de uso deverão ser definidas e refletidas nas configurações e declarações da Google Play antes do lançamento.

## 11. Alterações
Esta política poderá ser atualizada quando houver mudanças no aplicativo, nos serviços utilizados ou nas obrigações legais. A versão vigente deverá ficar disponível em uma URL pública e estável.

## 12. Contato
**TN TECNOLOGIA**  
Responsável: Paulo Tiago Negreiros de Moraes  
E-mail: tnfinancebrasil@gmail.com  
Brasil
