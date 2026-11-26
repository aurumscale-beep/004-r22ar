# 09 — Google Tag Manager e eventos

## Contêiner

`GTM-KSL3M9LL` — instalado nas duas versões do site (Manus e GitHub Pages).

## Como está instalado

**No `<head>`, logo depois do `<meta charset>`** (o mais alto possível, como o Google recomenda):

```html
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-KSL3M9LL');</script>
<!-- End Google Tag Manager -->
```

**Logo depois da abertura do `<body>`** (fallback para quem está sem JavaScript):

```html
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-KSL3M9LL"
height="0" width="0" style="display:none;visibility:hidden" title="Google Tag Manager"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->
```

## Por que não foi usado o trecho do `gtag`

O pedido original trazia o snippet do GTM misturado com o stub do `gtag`:

```js
window.dataLayer = window.dataLayer || [];
function gtag(){dataLayer.push(arguments);}
gtag('js', new Date());
```

Esse stub é do **GA4 instalado direto na página**, não do GTM. O snippet do GTM já cria o `dataLayer` e envia `gtm.start`. Manter o `gtag('js', ...)` sem um `gtag('config', 'G-...')` só empilha um objeto inútil, que aparece no Preview como evento desconhecido. Por isso ele ficou de fora: o GA4 (ou qualquer outra tag) deve ser configurado **dentro do GTM**, não no HTML.

Se um dia for necessário usar `gtag()` na página, o caminho é declarar a variável no GTM e chamar `dataLayer.push` — ou instalar o GA4 direto, aí sim com o stub completo e o `config`.

## Eventos enviados para o dataLayer

O site empilha dois eventos nomeados, para você criar as tags de conversão no GTM sem depender de clique em CSS.

### `whatsapp_click`

Disparado em qualquer botão de WhatsApp (hero, menu móvel, seções, botão flutuante e o botão do resultado da calculadora).

| Campo | Exemplo | Observação |
|---|---|---|
| `event` | `whatsapp_click` | nome do evento |
| `origem` | `calculadora`, `servicos`, `topo` | id da `<section>` onde o botão está; `topo` quando não há seção |
| `rotulo` | `Pedir orçamento pelo WhatsApp` | texto do botão, até 60 caracteres |

Implementado em `app.js` com um listener delegado no `document`, então botões novos são rastreados sem alteração extra.

### `calculadora_resultado`

Disparado a cada cálculo válido, depois de mostrar o resultado.

| Campo | Exemplo |
|---|---|
| `event` | `calculadora_resultado` |
| `area_m2` | `20` |
| `pessoas` | `3` |
| `janelas` | `2` |
| `eletronicos` | `1` |
| `sol` | `tarde` (`nao-tem`, `manha`, `tarde`, `dia-todo`) |
| `btu_estimado` | `15200` |
| `capacidade_sugerida` | `18000` (0 quando passa de 60.000) |

Implementado em `calculadora.js`, chamando `window.r22Track("calculadora_resultado", {...})`. O helper `r22Track` está em `app.js` e só faz `dataLayer.push`, com guarda para o caso de o dataLayer não existir.

## Como conferir

1. **Preview do GTM:** no painel, botão *Preview*, abra o site, veja `gtm.js`, `gtm.dom`, `gtm.load` e, ao clicar num botão de WhatsApp, o evento `whatsapp_click` com `origem`/`rotulo`. Ao calcular BTU, `calculadora_resultado`.
2. **No console do navegador:** `dataLayer.filter(x => x && x.event)` lista os eventos empilhados.
3. **Tag Assistant:** extensão do Chrome, informe a URL e confira se o contêiner é encontrado.

Teste feito no domínio publicado: `gtm.js` carregado de `https://www.googletagmanager.com/gtm.js?id=GTM-KSL3M9LL`, `dataLayer` com `gtm.js`, `gtm.dom` e `gtm.load`, `whatsapp_click` com `origem: topo`, `calculadora_resultado` com os valores do formulário, console sem erros.

## O que ainda precisa ser feito no painel do GTM

O site entrega os eventos; as tags são criadas no painel. Para medir no GA4, o caminho é:

1. Criar a tag **Google Analytics: GA4 Configuration** (ou "Google Tag") com o ID `G-...` do cliente, disparando em *All Pages*.
2. Criar um gatilho de evento personalizado `whatsapp_click` e uma tag de evento GA4 com o nome `whatsapp_click`, passando `origem` e `rotulo` como parâmetros.
3. Repetir para `calculadora_resultado`, com `btu_estimado` e `capacidade_sugerida` como parâmetros.
4. Testar no Preview e publicar a versão do contêiner.

## Observação sobre privacidade

O GTM em si é um contêiner: ele não coleta nada até você configurar uma tag. Quando entrar GA4, Meta Pixel ou Google Ads, o site passa a gravar cookies de terceiros. Como não existe banner de consentimento, vale avaliar com o cliente se é necessário um aviso de cookies (LGPD) — o site não tem política de privacidade publicada hoje.

## Cuidado ao editar

- Não mover o snippet do `<head>` para o fim do `<body>`: ele precisa estar antes de qualquer tag que dependa do `dataLayer`.
- Não duplicar o contêiner: se for criar outro, remova o antigo, senão os eventos contam duas vezes.
- O `noscript` fica imediatamente após `<body>`; se for mover, mantenha antes do conteúdo.
