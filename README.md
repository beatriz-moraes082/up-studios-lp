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
- Preços, unidades disponíveis, endereço e entrega: tabe.la/markup, consultado em 28/11/2026. A lista de unidades na seção de plantas precisa ser atualizada quando a tabela mudar.
- Rentabilidade (R$ 5.500/mês, 55% de ocupação): estudo da MME, informado pela Trilha.

## Pendências (marcadas com tracejado vermelho na página)

- Duração e link do vídeo.
- Regra de uso próprio, o que vem mobiliado e vaga dos studios (FAQ).
- Nome da farmácia, status do Salsa, Instagram e site.
- Nº do memorial de incorporação, CNPJ e link da Política de Privacidade.
- Coberturas sem preço e disponibilidade: as áreas da tabela (47–49 m² e 32–33 m²) não batem com as do folder (57, 65–83 e 72 m²).
- Fonte Timun (licenciada): colocar os .woff2 em `/fonts` e apontar no `@font-face`. Sem o arquivo, cai na Michroma.
