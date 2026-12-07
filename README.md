# Lane Crepes — site

Site da **Lane Crepes**, empresa de crepe francês e crepe no palito para eventos (aniversários, casamentos, confraternizações, condomínios e faculdades), no ar desde 2019.

O site substitui o PDF de cardápio que a empresa enviava aos clientes: mostra os cardápios, explica como o serviço funciona e monta o pedido de orçamento, que vai pronto para o WhatsApp. O valor é passado pela própria Lane Crepes no WhatsApp.

**Site no ar:** https://lanecrepes.vercel.app

![Prévia do site da Lane Crepes](docs/preview.png)

## Destaques

- **Pedido de orçamento**: escolhe o cardápio, o número de adultos e crianças, adicionais (crepe no palito, salada, cones) e o local do evento, avisa sobre o mínimo de convidados e envia o pedido pronto pelo WhatsApp, sem mostrar valores.
- **Cardápios gerados a partir de dados**: sabores, regras e perguntas frequentes ficam num único bloco no topo do script, fácil de atualizar.
- **Linha do tempo animada** do evento e animações de entrada, partículas e efeitos de mouse.
- **Responsivo**: menu próprio para celular, testado em telas de 320 px a desktop.
- **Acessível**: respeita a preferência de movimento reduzido do sistema, navegação por teclado na galeria e textos alternativos nas imagens.
- **Sem dependências**: HTML, CSS e JavaScript puros, sem framework e sem etapa de build.

## Como rodar

Abra o `public/index.html` no navegador. Para servir localmente:

```bash
npx serve public
```

## Publicação

O site é publicado na **Vercel** em https://lanecrepes.vercel.app (Framework Preset *Other*, Output Directory `public`). Cada envio para a branch `main` gera uma nova publicação automaticamente.

O [`wrangler.jsonc`](wrangler.jsonc) permite publicar a mesma pasta `public/` na Cloudflare Workers, se preciso.

## Como editar o conteúdo

Tudo fica no início do `<script>` do [`public/index.html`](public/index.html):

| Bloco | O que controla |
| --- | --- |
| `CONFIG` | WhatsApp, Instagram, região, mínimo/máximo de convidados, salada, sinal e pagamento |
| `CARDAPIOS` | Opções e sabores |
| `FOTOS` | Galeria de fotos |
| `PALITO` | Sabores do crepe no palito |
| `FAQ` | Perguntas frequentes |

## Estrutura

```
public/index.html  página única (HTML, CSS e JavaScript)
public/assets/     logo e fotos
wrangler.jsonc     configuração opcional para a Cloudflare
docs/preview.png   imagem de prévia deste README
```

## Direitos

O código deste repositório foi escrito para a Lane Crepes. A marca, o logo, as fotos e os textos pertencem à **Lane Crepes** e não podem ser reutilizados.
