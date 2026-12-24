# Guia de entrega: site do Espaço Beleza e Estética

## Antes de publicar
1. **Endereço do site:** canonical, `og:url` e `og:image` apontam para `https://prototipo-espacob.netlify.app/`. Se o domínio mudar, troque esse endereço no início do `index.html`.
2. **Terceira integrante:** troque foto, apelido, nome e bio (procure `INTEGRANTE 3`).
3. **Avaliações:** preencha a lista `REAIS` com depoimentos autorizados. Enquanto vazia, aparecem os exemplos.
4. **Portfólio:** troque as imagens ilustrativas por fotos reais e apague "Imagens ilustrativas".
5. **Mapa:** confira o ponto na porta. Para acertar, preencha `COORD`.

## Depois de publicar (depende de serviços externos)
- Hospedagem com HTTPS, compressão (gzip/brotli) e cache longo para `img/` e `assets/`.
- Medição: preencha `META_PIXEL_ID` e/ou `GA_ID`. Com medição ativa, inclua aviso de privacidade e consentimento (LGPD).
- Perfil da Empresa no Google com o mesmo nome, endereço e telefone.
- Validar em: PageSpeed Insights, Teste de Pesquisa Aprimorada (Google) e Depurador de Compartilhamento (Meta).

## Pendências de informação
CEP, preços, coordenadas, IDs de medição, nome oficial "HidraGloss" ou "Hydra Gloss Labial".

## Arquivos
O site usa as imagens `.webp`. Os `.jpg` e `.png` originais ficaram como reserva e não precisam ser enviados à hospedagem, exceto `img/og.jpg` e `img/icone.png`.
`equipe.html` é um bloco avulso antigo e não precisa ser publicado.
