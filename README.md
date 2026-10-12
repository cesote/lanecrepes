# Lane Crepes — site

Site da **Lane Crepes**, empresa de crepe francês e crepe no palito para eventos (aniversários, casamentos, confraternizações, condomínios e faculdades), no ar desde 2019.

O site substitui o PDF de cardápio que a empresa enviava aos clientes: mostra os cardápios, explica como o serviço funciona e calcula o orçamento na hora, mandando o pedido pronto para o WhatsApp.

![Prévia do site da Lane Crepes](docs/preview.png)

## Destaques

- **Simulador de orçamento**: escolhe o cardápio, o número de adultos e crianças (meia e isenção por idade), adicionais (crepe no palito, salada, cones) e a região do evento, avisa sobre o mínimo de convidados e envia a mensagem pronta pelo WhatsApp.
- **Cardápios gerados a partir de dados**: preços, sabores, regras e perguntas frequentes ficam num único bloco no topo do script, fácil de atualizar.
- **Linha do tempo animada** do evento e animações de entrada, partículas e efeitos de mouse.
- **Responsivo**: menu próprio para celular, testado em telas de 320 px a desktop.
- **Acessível**: respeita a preferência de movimento reduzido do sistema, navegação por teclado na galeria e textos alternativos nas imagens.
- **Sem dependências**: HTML, CSS e JavaScript puros, sem framework e sem etapa de build.

## Como rodar

Abra o `index.html` no navegador. Para servir localmente:

```bash
npx serve .
```

## Como editar o conteúdo

Tudo fica no início do `<script>` do [`index.html`](index.html):

| Bloco | O que controla |
| --- | --- |
| `CONFIG` | WhatsApp, Instagram, região, mínimo/máximo de convidados, preços dos adicionais, sinal e pagamento |
| `CARDAPIOS` | Opções, preços e sabores |
| `FOTOS` | Galeria de fotos |
| `PALITO` | Sabores do crepe no palito |
| `FAQ` | Perguntas frequentes |

## Estrutura

```
index.html        página única (HTML, CSS e JavaScript)
assets/           logo e fotos
docs/preview.png  imagem de prévia deste README
```

## Direitos

O código deste repositório foi escrito para a Lane Crepes. A marca, o logo, as fotos, os textos e os preços pertencem à **Lane Crepes** e não podem ser reutilizados.
