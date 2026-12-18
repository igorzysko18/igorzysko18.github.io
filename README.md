# zysko.dev

Página inicial da Zysko Software e raiz do domínio.

- `index.html` — a vitrine dos apps.
- `.well-known/assetlinks.json` — App Links do Android (Nosso Treino e Quando pinga?).
  As impressões digitais são do certificado de assinatura dos APKs publicados; se a
  chave da EAS mudar, isto tem de mudar junto.
- `.nojekyll` — sem ele o Jekyll do GitHub Pages descarta pastas com ponto, e o
  `assetlinks.json` vira 404.

Os apps continuam nos próprios repositórios (`quando-pinga`, `nosso-treino`) e são
servidos em `/quando-pinga/` e `/nosso-treino/` deste mesmo domínio, porque o domínio
de um site de usuário vale para todos os sites de projeto da conta.
