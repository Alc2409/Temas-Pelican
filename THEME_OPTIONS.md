# Opções do Voidwave Theme

O repositório disponibiliza duas opções de instalação do tema para o Pelican Panel. Instale apenas uma variante por vez, porque ambas usam o mesmo plugin `voidwave-theme`.

## Opção 1 — Voidwave Preto com Estrelas

Pacote: [`dist/voidwave-theme-black-red.zip`](dist/voidwave-theme-black-red.zip)

Mantém o fundo preto/carmesim com estrelas em Canvas, usando a versão otimizada de desempenho. Os botões do console permanecem diferenciados: Start verde, Restart azul médio e Stop/Kill vermelho forte.

SHA-256: [`dist/voidwave-theme-black-red.zip.sha256`](dist/voidwave-theme-black-red.zip.sha256)

## Opção 2 — Akatsuki Image Light

Pacote: [`dist/voidwave-theme-akatsuki-image-light.zip`](dist/voidwave-theme-akatsuki-image-light.zip)

Usa a imagem Akatsuki incluída no pacote como fundo global para todos os usuários, posicionada à direita com overlay preto/vermelho. Canvas, estrelas, partículas, nebulosa, cometas, efeitos de ponteiro, ripples e `backdrop-filter` foram desativados para ficar mais próximo do desempenho do Pelican padrão.

SHA-256: [`dist/voidwave-theme-akatsuki-image-light.zip.sha256`](dist/voidwave-theme-akatsuki-image-light.zip.sha256)

## Instalação

1. Remova ou desative a variante atualmente instalada.
2. No Pelican, abra **Admin → Plugins → Import from File**.
3. Envie o ZIP da opção escolhida.
4. Ative o **Voidwave Theme**.
5. Limpe os caches e recompile os assets se o painel solicitar:

```bash
php artisan optimize:clear
yarn build
```

Depois da troca, faça um recarregamento forçado do navegador para evitar CSS antigo em cache.
