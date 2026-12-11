# Tema Itachi para Pelican Panel

Tema estático e leve para o Pelican Panel, com a imagem do Itachi incorporada no pacote. A versão pública não usa estrelas, nuvens, Canvas, partículas, efeitos de ponteiro ou animações decorativas de fundo.

## Download direto

[Baixar `voidwave-theme-itachi-static.zip`](https://github.com/Alc2409/Temas-Pelican/releases/download/v1.10.1-itachi-static/voidwave-theme-itachi-static.zip)

Checksum SHA-256:

[`voidwave-theme-itachi-static.zip.sha256`](https://github.com/Alc2409/Temas-Pelican/releases/download/v1.10.1-itachi-static/voidwave-theme-itachi-static.zip.sha256)

O arquivo é um pacote de importação do Pelican e contém `plugin.json` na raiz.

## Instalação

1. Remova ou desative a versão anterior do Voidwave Theme.
2. No Pelican, abra **Admin → Plugins → Import from File**.
3. Envie o ZIP usando o link direto acima.
4. Ative o **Voidwave Theme**.
5. Limpe o cache do navegador e, se necessário, execute:

```bash
php artisan optimize:clear
yarn build
```

Faça um recarregamento forçado do navegador depois da troca para evitar CSS antigo em cache.

## Características

- Fundo global com a imagem do Itachi incluída no plugin.
- Overlay preto/vermelho para preservar a legibilidade.
- Imagem posicionada à direita; em telas pequenas, usa preenchimento central.
- Sem estrelas, nuvens, Canvas, partículas ou cometas.
- Sem animações decorativas, efeitos de ponteiro, ripples ou `backdrop-filter` pesado.
- Mantém a compatibilidade com os painéis `admin`, `server` e `app` do Pelican.
- Mantém os botões do console: Start verde, Restart azul médio e Stop/Kill vermelho forte.

## Compatibilidade

Instale somente este tema por vez. O pacote usa o ID de plugin `voidwave-theme` e substitui a variante anterior.

## Licença

MIT.
