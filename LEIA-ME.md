# HyperEsnor Hub

## Publicar (GitHub Pages)
1. Descompacte o zip e envie todos os arquivos para um repositório público.
2. Settings > Pages > Deploy from a branch > main.
3. Abra o link e use "Instalar app" ou "Adicionar à tela inicial".

## Sincronização (Firebase, opcional)
1. No console do Firebase, crie um projeto (ou use um separado do jogo) e adicione um app Web.
2. Copie a configuração para o config.js.
3. Authentication: ative o provedor Google e, em Domínios autorizados, adicione SEUUSUARIO.github.io.
4. Firestore: crie o banco e publique estas regras:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /hubs/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

5. No hub, abra Configuração > Entrar com Google, primeiro no aparelho que já tem os seus dados.

A imagem de wallpaper própria não sincroniza; ela vai na cópia exportada.
