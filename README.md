# Site do Vareio Finance

Landing, Política de Privacidade e Termos de Uso, em HTML e CSS puros, sem build.
É publicado no **GitHub Pages** do repositório público `ismaeldf/vareio-finance`
(branch `main`, raiz `/`), em https://ismaeldf.github.io/vareio-finance/.

As URLs estão gravadas no app (`PremiumStore.site/terms/privacy`) e no App Store
Connect (`apple/loja/preencher_loja.py`): **não renomeie o repositório nem as páginas.**

Para atualizar:

```bash
cd "$(mktemp -d)" && gh repo clone ismaeldf/vareio-finance . \
  && cp -R /Volumes/Jamal/Projetos/DCA/site/* . && git diff --stat \
  && git add -A && git commit -m "Atualiza o site" && git push
```

- O GitHub Pages publica em cerca de 1 minuto.
- Quando mudar a privacidade ou os termos, atualize a data de "Última atualização" nas
  duas páginas.
- A tela "Política de privacidade" do app (`AboutView.swift`) tem o mesmo conteúdo,
  resumido.
