# Orçamento de Bem-Casados · Chris Bender

Página onde a cliente monta o orçamento (quantidade, embalagem, adicionais, material que ela traz) e envia o pedido pronto pelo WhatsApp.
A página é o `index.html`, e as imagens ficam na pasta `img/` (logo, padrão de hortênsias, ícones e fotos). As duas precisam ir juntas para o GitHub.

O visual segue o *Manual de Identidade Visual & Design System* (PDF na pasta): as 7 cores oficiais (off-white, cinza carvão, taupe, azul hortênsia, lavanda, rosa blush e verde sálvia), as três fontes (Great Vibes para a caligrafia, Cormorant Garamond em caixa alta espaçada, Lato para preços e textos), o logo horizontal no topo, o monograma CB no resumo, o brasão oval na assinatura e os ícones de hortênsia em cada passo. As fotos seguem a direção fotográfica do manual: vista de cima, linho claro e hortênsias.

A versão anterior da página ficou guardada em `index-anterior.html`, e as fotos antigas em `fotos-anteriores/`. Não precisam ir para o GitHub.

## Como mudar preços e textos

1. Abra o `index.html` (no GitHub dá para editar direto no site, clicando no lápis ✏️).
2. Procure o bloco **`CONFIGURAÇÕES — EDITE AQUI`**, logo no começo do script.
3. Altere o que precisar:
   - `nomeNegocio`, `frase`: nome e frase da tela inicial
   - `whatsapp`: número com 55 + DDD, só números (ex.: `5511987654321`)
   - `quantidadeMinima`, `quantidadeInicial`, `passo`
   - `precoBase`: preço de 1 bem casado já com a embalagem simples
   - `fotoCapa` e `legendaCapa`: a foto em arco da tela inicial
   - `galeria`: as fotos que aparecem no topo, cada uma com a sua legenda e o seu grupo (o grupo vira um botão de filtro, como "Simples" ou "Elaborados"). Se a foto mostra um adicional (terço, medalha, tag...), escreva o nome dele no fim da linha, por exemplo `["Mini terço"]`, e o preço aparece embaixo da foto, para a cliente não achar que o enfeite vem incluído
   - `embalagens`: nome, descrição, `acrescimo` por unidade, `materialFita` e `materialPapel` (os valores descontados quando a cliente traz a fita ou o papel/tecido; os de papel são estimativas), `foto` (miniatura) e `fotos` (as que abrem em "Ver fotos")
   - `adicionais`: nome, descrição, `preco` por unidade, `foto` e (opcional) `fotos` para o botão "Ver fotos". Os preços da medalhinha e do canudo são estimativas pela média de mercado: confirme quando souber o custo real
   - Na embalagem, `nota` mostra um aviso em destaque no cartão. Na Elaborada, ele avisa que os enfeites são cobrados à parte. Ponha em "Ver fotos" da Elaborada só fotos sem enfeite pago
   - `descontos`: faixas por quantidade (`aPartirDe` e `percentual`)
   - `textoMaterial`: o texto do passo 4 ("Vai trazer algum material?"). `colocacaoEnfeite` (R$ 0,50) e `colocacaoCartao` (R$ 0,30) são o que se cobra para prender um terço, medalha, cartão ou tag que a cliente traz. Nos adicionais, `trazer: "enfeite"` ou `trazer: "cartao"` diz quais itens passam a cobrar só a colocação

**Atenção:** use ponto nos valores (`4.20`, não `4,20`), mantenha as aspas nos textos e as vírgulas no fim das linhas.

Se mudar o nome do negócio, ajuste também as linhas `og:title` e `og:description` no topo do arquivo. É delas que vem a prévia que aparece quando o link é colado no WhatsApp. Para a prévia mostrar a logo, a linha `og:image` precisa do endereço completo, por exemplo `https://seu-usuario.github.io/bem-casados/img/compartilhar.jpg`.

### Fotos
As fotos ficam em `img/fotos`. Cada uma tem duas versões: a normal (até 1000 px, para ampliar) e a `-mini` (quadrada, 600 px, para a foto do cartão de embalagem e dos adicionais). As que terminam em `-4` mostram quatro bem-casados juntos e aparecem em "Ver fotos". Para trocar ou acrescentar uma foto, salve o arquivo nessa pasta e escreva o caminho no CONFIG, por exemplo `"img/fotos/simples-rosa.jpg"`. Prefira fotos leves (até uns 200 KB). As originais do WhatsApp são pesadas demais para o celular das clientes.

## Controle de custos (só para você)

Coloque `#custos` no fim do link, por exemplo `https://seu-usuario.github.io/bem-casados/#custos`.

Nessa área você anota o que gasta com ingredientes, materiais e com o seu tempo. A página compara com os preços do CONFIG e mostra o custo, o lucro e a margem de cada embalagem e de cada adicional, e sugere um preço quando a margem fica abaixo da que você escolheu.

- Os números ficam salvos **só no navegador do aparelho** em que você preencheu. Eles não ficam no código e os clientes não veem.
- Use **Baixar backup** de vez em quando. Se trocar de celular ou limpar o navegador, é só usar **Restaurar backup**.
- "Começar com um exemplo" preenche a receita da Chris (rende ± 35: 7 ovos, 7 colheres de açúcar, 250 g de trigo, doce de leite de lata Moça e calda de açúcar). Os preços e os tempos são estimativas: troque pelo que você paga e pelo tempo que leva de verdade.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `bem-casados`) e envie o `index.html` e a pasta `img` inteira. Não precisa enviar as imagens originais grandes nem a pasta `bem-casados`.
2. No repositório, vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`. Salve.
4. Em um ou dois minutos o link aparece no topo dessa página: `https://seu-usuario.github.io/bem-casados/`.
5. Mande esse link para as clientes pelo WhatsApp.

Depois de cada alteração no `index.html`, o GitHub atualiza a página sozinho em cerca de um minuto.
