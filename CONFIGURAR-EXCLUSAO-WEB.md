# Configuração obrigatória da página externa de exclusão

**Não publicar nem cadastrar no Google Play até concluir todos os passos e testes.**

1. No Firebase Console do projeto `tn-finance-516922`, registre um aplicativo da plataforma **Web**.
2. Copie a configuração pública do Firebase Web App (`apiKey`, `authDomain`, `projectId`, `appId`) para o objeto `firebaseConfig` em `excluir-conta.html`. Não use credenciais de Admin SDK, chaves privadas ou service accounts no site.
3. Em Authentication > Sign-in method, confirme que Google está habilitado.
4. Em Authentication > Settings > Authorized domains, adicione o domínio exato que será usado pelo GitHub Pages (por exemplo, `tiagomoraesofc.github.io`, após confirmar o endereço real).
5. Ative GitHub Pages no repositório, usando a branch principal e a pasta raiz. Confirme o endereço público HTTPS gerado.
6. Teste em conta de teste: login com a mesma conta Google do app; bloqueio de novas gravações; exclusão de movimentações e orçamentos; exclusão da conta Firebase Auth; tentativa de retomada após simular falha; limpeza local em segundo aparelho após reconectar.
7. Teste também uma conta sem dados, uma conta com mais de 400 documentos por coleção e falhas de rede durante cada etapa.
8. Só depois dos testes, remova os avisos de rascunho, atualize a política de privacidade e cadastre a URL externa de exclusão no Play Console.

## Como o fluxo funciona

- O navegador autentica com Google usando Firebase Authentication.
- O usuário confirma explicitamente a exclusão.
- A página grava o marcador `deletionStatus=deleting` no documento do próprio UID.
- A página apaga em lotes as subcoleções `movements` e `budgets`.
- Por último, solicita a exclusão da conta Firebase Authentication.
- O marcador mínimo permanece para bloquear sincronizações tardias de dispositivos antigos.

Se a exclusão da conta Auth falhar depois de os dados serem removidos, o marcador mantém a conta bloqueada. O usuário pode autenticar novamente na página para tentar concluir a etapa pendente.

A página não apaga arquivos exportados pelo usuário nem backups antigos no Google Drive. Ela não limpa diretamente o armazenamento local de aparelhos offline.

## Limites conhecidos

- GitHub Pages é hospedagem estática; não há backend secreto neste fluxo.
- A segurança depende das regras Firestore vigentes e do Firebase Authentication. Revise e teste as regras antes de publicar.
- O domínio de hospedagem precisa estar autorizado no Firebase Authentication.
- O fluxo usa popup Google; teste em navegadores móveis e bloqueadores de pop-up. Não prometa compatibilidade até validar.
