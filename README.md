# UP! Studios · Landing page

LP do UP! Studios Smart Living (Markup Incorporações), Jatiúca, Maceió. Página estática: `index.html` + `img/`, sem build.

## Rodar local

```bash
python3 -m http.server 4231
```

Abrir http://localhost:4231.

## Configuração (fim do `index.html`, objeto `CONFIG`)

- `whatsapp`: número com DDI+DDD, só dígitos. Hoje está o telefone da tabela de vendas, (82) 98229-4001. Confirmar se é o WhatsApp do comercial.
- `endpointLead`: URL que recebe o lead (webhook do CRM/Kommo, Make etc.). Vazio = o formulário só mostra a tela de sucesso.
- `videoYoutubeId`: ID do vídeo do tour. Vazio = o botão mostra "Vídeo em breve".

O formulário envia também UTMs, `fbclid`, `gclid`, a página e a tipologia escolhida na seção de plantas (`tipologia_interesse`). Dispara `fbq('track','Lead')` e `gtag('event','generate_lead')` se os pixels estiverem na página.

## Fontes dos dados

- Imagens, plantas e logos: folder "Folder - 50x28cm - Up!.pdf" (46 págs).
- Preços, unidades disponíveis, endereço e entrega: tabe.la/markup, consultado em 09/12/2026. A lista de unidades na seção de plantas precisa ser atualizada quando a tabela mudar.
- Rentabilidade: "UP! Studios Smart Living · Projeção de resultado" (Temporada MME, nov/2026), studio: R$ 4.807/mês, 62% de ocupação, diária R$ 369, R$ 57.678/ano. Os 12,5% a.a. do estudo ficam fora: são sobre R$ 460 mil, e o studio mais barato da tabela é R$ 483.337,53 (11,93%).
- Números da MME (337 mil diárias em 2025, 200+ canais, 1.210 unidades, 30+ anos): mesmo estudo.
- Foto do rooftop: última página do estudo.

## Fora da página até confirmar com a Markup

- Coberturas: plantas na página desde 09/12 (pedido da Markup), com as áreas do folder; preço e disponibilidade fora porque as áreas da tabela (47–49 m² e 32–33 m²) não batem com as do folder.
- Varanda da cobertura com hidro: na galeria vai um recorte da planta humanizada (folder, pág. 35, final 05) até a Markup mandar o render.
- Vídeo do tour, regra de uso próprio, o que vem mobiliado, vaga dos studios.
- Nº do memorial de incorporação, CNPJ, link da Política de Privacidade, Instagram e site.
- Número de WhatsApp do comercial (hoje o botão usa o telefone da tabela de vendas).
- Fonte Timun (licenciada): colocar os .woff2 em `/fonts` e apontar no `@font-face`. Sem o arquivo, cai na Michroma.

## Atualizar quando a tabela mudar

Seção de plantas (quantidade de studios disponíveis e "a partir de"), hero, bloco de pagamento e a 3ª pergunta do formulário. Última conferência no tabe.la: 09/12/2026.
