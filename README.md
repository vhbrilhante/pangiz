# pangiz

<img src="docs/logo.png" align="right" alt="ícone do pangiz" width="120" height="120">

O pangiz é um app de finanças pessoais que responde uma pergunta: **quanto posso investir, e em que mês?** Ele olha para as contas, faturas e parcelas que já estão a caminho e mostra o que sobra de verdade.

- **Mês a mês:** a projeção cobre 6 ou 12 meses e separa o que entra, o que sai e o que dá para investir.
- **Com reserva:** você escolhe quanto quer manter na conta, e a sugestão nunca passa desse limite.
- **Antes de gastar:** ao lançar uma compra, o app mostra o efeito na projeção antes de salvar.
- **No aparelho:** é um PWA, e os dados ficam no `localStorage` do celular.

<p align="center">
  <a href="https://vhbrilhante.github.io/pangiz/"><img src="docs/projecao.webp" alt="Tela de projeção do pangiz mostrando R$ 21.850 para investir em 12 meses" width="720"></a>
</p>

<p align="center">
  <a href="https://vhbrilhante.github.io/pangiz/"><b>ver no ar</b></a> · <a href="https://vhbrilhante.github.io/portifolio/">portfólio</a>
</p>

---

**projeto pessoal** · Next.js, TypeScript, Tailwind CSS

---

## Como funciona

```mermaid
flowchart LR
    S["saldo das contas hoje"] --> M["motor da projeção"]
    F["contas fixas e renda"] --> M
    C["compras e parcelas no cartão"] -->|"viram fatura do mês seguinte"| M
    R["reserva escolhida"] --> M
    M --> D["saldo dia a dia"]
    D --> I["quanto investir em cada mês"]
```

1. A projeção parte do saldo de hoje.
2. Contas fixas e boletos caem no dia deles. Compras no cartão entram na fatura do mês seguinte, e cada parcela na fatura do seu mês.
3. O valor de um mês é quanto dá para tirar no fim dele sem que o saldo fique abaixo da reserva em **nenhum dia depois**, até o fim do período.
4. O cálculo é guloso: sugere investir o mais cedo possível.

Com os dados de exemplo e reserva de R$ 500, o resultado soma R$ 21.850 em 12 meses:

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#8AA828"}}}}%%
xychart-beta
    title "Quanto dá para investir por mês (R$)"
    x-axis [dez, jan, fev, mar, abr, mai, jun, jul, ago, set, out, nov]
    y-axis "R$" 0 --> 3000
    bar [2840, 1060, 1390, 1380, 1390, 1560, 1830, 1830, 1840, 2240, 2240, 2250]
```

O motor fica em `src/lib/projection.ts`, com testes em `projection.test.ts`.

## Uso

Para experimentar, abra o [site](https://vhbrilhante.github.io/pangiz/). No computador, o app roda em uma moldura de iPhone. No celular, abre em tela cheia, e você pode usar "Adicionar à tela de início".

<details><summary><b>Rodar na sua máquina</b></summary>

```sh
npm install
npm run dev      # http://localhost:3000
npm test         # testes do motor de projeção
npm run build && npm start
```

Abra `/simulador` para ver o app na moldura de iPhone 15, com atalhos para cada tela e para recomeçar com dados de exemplo ou do zero.

</details>

<details><summary><b>Telas</b></summary>

1. `/boas-vindas`: 3 telas de onboarding (cartão prateado, visão total do saldo, projeções)
2. `/cadastro` e `/login`
3. `/verificacao`: código de 6 dígitos
4. `/conectar`: escolher bancos, sincronizando, sucesso
5. `/inicio`: bento com o saldo, o widget de investimentos (abre a projeção), o de faturas (abre cartões) e o próximo pagamento

Além do Figma:

- `/projecao`: o diferencial. Saldo mês a mês (6 ou 12 meses), quanto dá para investir em cada mês sem passar da reserva, detalhe de cada mês e aviso de dados desatualizados.
- `/lancar` (botão +): gasto, receita, compra parcelada ou conta fixa, mostrando o impacto na projeção antes de salvar.
- `/cartoes`: fatura em aberto, limite, próximas faturas e parcelamentos.
- `/perfil`: contas (com "corrigir saldo"), contas fixas e renda, sair, apagar dados.
- `/transacoes`: lista completa.
- `/saldo-inicial`: caminho manual, só saldo e renda, para quem não quer conectar banco.

</details>

<details><summary><b>Estrutura das pastas e publicação</b></summary>

```
src/
  app/                 telas (App Router)
    (app)/             abas com a navegação de baixo
  components/          ui.tsx (botões, campos, vidro), visuals.tsx (cartão 3D, gráficos, nav)
  lib/
    types.ts           modelo de dados
    projection.ts      motor da projeção
    store.tsx          estado + localStorage
    demo.ts            bancos e dados de exemplo
    dates.ts, format.ts, categories.ts
```

Cada push na `main` roda os testes, gera o site e publica no GitHub Pages. A landing page é `public/landing/index.html`, em HTML estático.

</details>

## O que ainda é simulado

- **Login e verificação**: não há servidor. Qualquer código de 6 dígitos funciona.
- **Conectar bancos**: carrega dados de exemplo (`src/lib/demo.ts`). A integração real (Open Finance ou importar extrato CSV/OFX) é o próximo passo grande.
- **Apple, Google e Face ID**: só os botões.
