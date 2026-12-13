# Registro técnico da página externa de exclusão

Este documento registra a configuração já realizada e as verificações ainda pendentes da página estática de exclusão do TN FINANCE. Não contém credenciais.

## Configuração concluída

- Projeto Firebase: `tn-finance-516922`.
- Aplicativo Firebase Web registrado e configuração pública inserida em `excluir-conta.html`.
- Firebase Authentication com Google habilitado.
- Domínio `tiagomoraesofc.github.io` autorizado no Firebase Authentication.
- GitHub Pages habilitado no repositório público, branch `main`, pasta raiz.
- Página externa publicada em: https://tiagomoraesofc.github.io/-tn-finance-public/excluir-conta.html
- Teste realizado com uma conta Google de teste: autenticação concluída, exclusão solicitada pela página e conta removida do Firebase Authentication.
- Verificação no Firestore após o teste: subcoleções `movements` e `budgets` ausentes e documento pai mantido com `deletionStatus=deleting`.
- Regras Firestore revisadas: o marcador bloqueia novas gravações de movimentações e orçamentos; a exclusão física dos documentos continua permitida para concluir a limpeza.

## Como o fluxo funciona

1. O navegador autentica o usuário com Google por Firebase Authentication.
2. O usuário confirma expressamente a exclusão.
3. A página grava o marcador `deletionStatus=deleting` no documento associado ao UID.
4. A página apaga em lotes as subcoleções `movements` e `budgets`.
5. Consulta novamente o servidor para confirmar ausência de movimentações/orçamentos e presença do marcador, confere a identidade da sessão e só então solicita a exclusão da conta Firebase Authentication. Não usa resultados de cache para confirmar a exclusão.
6. O marcador técnico permanece para bloquear sincronizações tardias de dispositivos antigos.

Se a exclusão da conta Auth falhar depois que os dados financeiros já foram apagados, o marcador mantém a conta bloqueada. O usuário pode autenticar novamente na página para tentar concluir a etapa pendente.

## Validação funcional mais recente

Em 13/12/2026, após as alterações de verificação diretamente no servidor e correção da chave reCAPTCHA, o responsável relatou a mensagem de conclusão da exclusão web em novo teste. A consulta independente ao Firebase Authentication e Firestore para esse teste específico não foi realizada nesta revisão. A validação de volume elevado e interrupções de ponta a ponta continua pendente.

## Limitações e testes ainda necessários

- App Check Web integrado via reCAPTCHA Enterprise/Fraud Defense. Em 13/12/2026, o responsável confirmou emissão de token na página independente `diagnostico-appcheck.html`, após correção da chave pública reCAPTCHA. A emissão não comprova obrigatoriedade no servidor; manter monitoramento enquanto clientes legítimos não forem validados.
- A página web não apaga diretamente os dados locais dos aparelhos. O aplicativo deve reconhecer o marcador quando o aparelho voltar a ficar online e for aberto.
- O teste de limpeza local em um segundo aparelho que permaneceu offline ainda precisa ser executado com uma conta exclusivamente de teste.
- Não foi realizado teste de exclusão com mais de 400 documentos por subcoleção.
- Não foi realizado teste sistemático de interrupção de rede em cada etapa e retomada do processo.
- Não foi executado um teste ativo que tente gravar movimentações/orçamentos depois do marcador e confirme a rejeição em tempo de execução. As regras foram revisadas e a negação efetiva aprovada em emulador no PR privado 23, incluindo exclusão de 601 movimentações em lotes de 450 e retomada. Isso não substitui teste da página web com lotes de 400 nem validação em produção.
- Testar o fluxo em navegadores móveis diferentes e com bloqueadores de pop-up; não prometer compatibilidade universal sem essa validação.
- Confirmar visualmente as páginas públicas após cada publicação do GitHub Pages.
- Antes de lançar na Google Play, revisar a política com orientação jurídica adequada e preencher as declarações de Segurança dos dados, público-alvo, classificação etária e URL de exclusão de conta com base no comportamento real da versão publicada.

## Chave Firebase e alerta do GitHub

A chave `apiKey` presente em `excluir-conta.html` é a chave pública de configuração do aplicativo Web Firebase. A documentação oficial do Firebase esclarece que essas chaves identificam o projeto e não substituem autorização; a proteção dos dados depende de Firebase Security Rules, IAM e App Check. A chave Web é diferente da chave configurada no aplicativo Android.

O GitHub Secret Scanning sinalizou uma ocorrência dessa chave no histórico público. Não marcar o alerta como "revogado" enquanto a chave continuar ativa e em uso. Primeiro, confirmar no painel do alerta que o achado corresponde somente à chave pública Firebase e, se o GitHub permitir, encerrar como uso público legítimo/falso positivo, documentando a justificativa. Não remover ou rotacionar a chave sem planejar a atualização da página e testar login/exclusão.

## Aviso de geocodificação no Google Cloud

Durante uma tentativa de restringir a chave Web por HTTP referrer, o Console mostrou uso ativo de `geocoding-backend.googleapis.com`. A API não foi encontrada na lista de APIs permitidas da chave nem no painel geral consultado. A origem desse aviso permanece não identificada. Segundo os testes e confirmações do responsável, a chave foi posteriormente restringida a 19 APIs e aos domínios GitHub Pages e Firebase Auth, com login e exclusão testados. O alerta do GitHub foi encerrado como falso positivo segundo o responsável. A origem do aviso de geocodificação continua não confirmada; não considerar o risco encerrado nem alterar restrições novamente sem investigação.

## Segurança do site estático

- GitHub Pages é hospedagem estática; não há backend secreto neste fluxo.
- Nunca inserir credenciais de Admin SDK, service accounts, chaves privadas ou tokens no repositório público.
- A chave Firebase Web é pública por natureza, mas deve permanecer restrita às APIs Firebase necessárias. Serviços Google não relacionados ao Firebase devem usar chaves separadas e restritas.
- A segurança da exclusão depende das regras Firestore e do Firebase Authentication. Reavaliar as regras sempre que o fluxo mudar.
