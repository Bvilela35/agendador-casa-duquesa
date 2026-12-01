# Colocar o agendador da Casa da Duquesa no ar

O processo é igual ao da Favo (`rastreio/agendador-instagram`). Rode os comandos no Terminal, a partir desta pasta.

## 1. Repositório público no GitHub

```bash
cd "/Users/bernardosanches/Documents/Casa da Duquesa/agendador-instagram"
git init -b main && git add -A && git commit -m "Agendador da Casa da Duquesa"
gh repo create Bvilela35/agendador-casa-duquesa --public --source=. --push
```

O repositório precisa ser público. O Instagram baixa as imagens de `raw.githubusercontent.com`.

## 2. Painel no Railway

```bash
railway init --name agendador-casa-duquesa
railway add --service agendador
railway volume add --mount-path /data
railway variables --set REPOSITORIO=Bvilela35/agendador-casa-duquesa --set PERFIL=casadaduquesabr --set IG_USER_ID=17841479785169533 --set ESTADO_JSON=/data/publicados.json --set MEDIA_BASE_URL=https://raw.githubusercontent.com/Bvilela35/agendador-casa-duquesa/main/midia/
railway up
railway domain
```

Nesse ponto, o painel abre em modo "Somente visualização".

## 3. Ligar a publicação

1. Gere o token do Instagram da @casadaduquesabr no painel da Meta. O passo 2 do README explica como. O token que começa com `EAA` não expira.
2. Cole o token no Railway: **Variables → New variable**, com o nome `IG_ACCESS_TOKEN`.
3. Crie também a variável `PUBLICAR` com o valor `1`.
4. O Railway reinicia sozinho, e o painel passa a mostrar "Publicando".

## No dia a dia

- Para mudar um post, edite `posts.csv`, coloque a imagem em `midia/` e a miniatura em `miniaturas/`.
- Depois rode `git push` e `railway redeploy`.
- Para conferir antes de enviar, rode `python3 scheduler.py verificar`.
