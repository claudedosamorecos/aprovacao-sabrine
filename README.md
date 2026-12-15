# Aprovação de artes · Studio Sabrine Moreira

Site para a cliente ver as artes de dezembro. Abre com o logo se desenhando, mostra um catálogo com todas as artes (como o perfil do Instagram) e, ao tocar numa arte, abre um visualizador igual ao feed: desliza para cima para a próxima, para o lado nos carrosséis, toque duplo ou coração para aprovar, comentário para pedir ajuste.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório novo (ex.: `aprovacao-sabrine`). Pode ser público.
2. Clique em **Add file → Upload files** e arraste **o conteúdo** desta pasta (o `index.html`, o `favicon.svg`, o `.nojekyll` e as pastas `artes` e `fonts`). Confirme em **Commit changes**.
3. Vá em **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 ou 2 minutos o link aparece no topo dessa página, no formato `https://SEU-USUARIO.github.io/aprovacao-sabrine/`. É esse link que vai para a cliente.

Pelo terminal, se preferir:

```bash
git init && git add . && git commit -m "Artes de dezembro"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/aprovacao-sabrine.git
git push -u origin main
```

## Receber as respostas no WhatsApp da agência

No `index.html`, procure `CONFIG` no começo do `<script>` e preencha o número da agência, só dígitos, com 55 e DDD:

```js
whatsapp: "5531999998888",
```

Se ficar vazio, o botão abre o WhatsApp da cliente com o texto pronto e ela escolhe para quem mandar.

## Como funciona a aprovação

- Cada arte tem **Aprovar** e **Pedir ajuste**. Dá para aprovar também com toque duplo na imagem ou no coração. No ajuste, sobe uma folha onde a cliente escolhe a lâmina (nos carrosséis) e escreve o que mudar.
- As respostas ficam salvas no navegador da cliente, então ela pode fechar e voltar depois.
- O botão **Enviar respostas** monta um resumo (aprovadas, ajustes com a lâmina e o comentário, e o que ficou sem resposta) e abre o WhatsApp. Também dá para copiar o texto.
- Nada é guardado em servidor: a agência recebe as respostas pela mensagem que a cliente envia.

## Trocar ou adicionar artes

- Para trocar uma arte, substitua o arquivo em `artes/` mantendo o mesmo nome (1080 × 1350 px).
- Para adicionar, coloque o arquivo em `artes/` e inclua uma linha na lista `ARTES` do `index.html`. Carrosséis usam `id-1.jpg`, `id-2.jpg`… e `slides: N`.
- Ao mandar uma nova rodada, mude `storageKey` no `CONFIG` (ex.: `aprovacao-sabrine-jan-2027`) para a cliente começar do zero.
