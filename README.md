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
- Rentabilidade (R$ 5.500/mês, 55% de ocupação): estudo da MME, informado pela Trilha.

## Fora da página até confirmar com a Markup

- Coberturas: plantas na página desde 09/12 (pedido da Markup), com as áreas do folder; preço e disponibilidade fora porque as áreas da tabela (47–49 m² e 32–33 m²) não batem com as do folder.
- Fotos que faltam: rooftop atualizado e varanda da cobertura com hidro. Estudo de rentabilidade novo da MME.
- Vídeo do tour, regra de uso próprio, o que vem mobiliado, vaga dos studios.
- Nº do memorial de incorporação, CNPJ, link da Política de Privacidade, Instagram e site.
- Número de WhatsApp do comercial (hoje o botão usa o telefone da tabela de vendas).
- Fonte Timun (licenciada): colocar os .woff2 em `/fonts` e apontar no `@font-face`. Sem o arquivo, cai na Michroma.

## Atualizar quando a tabela mudar

Seção de plantas (quantidade de studios disponíveis e "a partir de"), hero, bloco de pagamento e a 3ª pergunta do formulário. Última conferência no tabe.la: 09/12/2026.
