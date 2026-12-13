# Viagens

Páginas estáticas de GitHub Pages, sem build. As páginas têm `noindex`.

- `index.html`: lista das viagens e das pendências de cada uma.
- `gramado/`: roteiro de Gramado e Canela, 26 a 29/12/2026.
- `financeiro/`: Painel Financeiro de imóveis e carros (antes na raiz deste repositório).

Para uma viagem nova, crie uma pasta com `index.html` e acrescente um item em `TRIPS` no `index.html` da raiz.

## Painel financeiro

Lê uma planilha do Google Sheets e mostra cartões de totais, quatro gráficos
(Chart.js), tabelas e filtros, comparando o rendimento dos imóveis com 12% ao ano da LCI.

### Privacidade

- O link ou ID da planilha **não está no código**. Ele é colado no campo a cada
  uso e não fica salvo no navegador.
- A planilha precisa estar compartilhada como **"Qualquer pessoa com o link: Leitor"**,
  porque a página a lê direto do navegador. Quem tiver o link da planilha vê os dados.

### Como usar

1. Abra `financeiro/`.
2. Cole o link da planilha (ou só o ID) e clique em **Processar**.

### Formato da planilha

As abas têm que manter nomes e ordem de colunas (linha 1 é o cabeçalho):

**Página1 (imóveis):** Imóvel, Valor de compra, Manutenção acumulada,
Valor investido total, Aluguel mensal, Meses vagos no ano, Receita anual líquida,
Rendimento mensal (%), Rendimento anual (%), Valor de mercado atual.

**Carros:** Carro, Valor de compra, Gastos, Valor de venda, Lucro, Lucro (%),
Valor encaixado no imóvel, Imóvel comprado, Valor de mercado do imóvel,
Ganho de patrimônio.

Valores em reais podem estar como `R$ 1.234,56`, e porcentagens como `12,5%`.

## Publicação

GitHub Pages: Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.

Alternativa com senha: Cloudflare Pages ligado a este repositório, com
Cloudflare Access (Zero Trust) liberando só o seu e-mail. Nesse caso o
repositório pode ser privado.
