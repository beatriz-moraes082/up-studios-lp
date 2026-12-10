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

- Imagens, planta do studio e logos: folder "Folder - 50x28cm - Up!.pdf" (46 págs).
- Plantas das coberturas e foto da varanda com jacuzzi: "Up Studios - Book Digital.pdf", baixado do tabe.la (página do quarto e sala/cobertura) em 10/12/2026. Plantas = págs. 39 e 40 (pavimento cobertura), recortadas por par espelhado (04/05 e 11/12); render da varanda = pág. 32. As áreas batem com a tabela. As plantas de cobertura do folder (57, 65–83 e 72 m²) eram do projeto antigo e saíram.
- Preços, unidades disponíveis, endereço e entrega: tabe.la/markup, consultado em 10/12/2026. A lista de unidades na seção de plantas precisa ser atualizada quando a tabela mudar.
- Rentabilidade: "UP! Studios Smart Living · Projeção de resultado" (Temporada MME, nov/2026), studio: R$ 4.807/mês, 62% de ocupação, diária R$ 369, R$ 57.678/ano. Os 12,5% a.a. do estudo ficam fora: são sobre R$ 460 mil, e o studio disponível mais barato da tabela é R$ 492.546,00 (unidade 1111, 10/12/2026).
- Números da MME (337 mil diárias em 2025, 200+ canais, 1.210 unidades, 30+ anos): mesmo estudo.
- Foto do rooftop: última página do estudo.

## Fora da página até confirmar com a Markup

- Coberturas (10/12): 2 tipos. Com jacuzzi (terminações 01 a 08, 47 a 54 m²): 5 disponíveis (04 a 08), a partir de R$ 1.044.470 (08). Compacta (09 a 12, 32 a 33 m²): as 4 reservadas.
- Varanda da cobertura com hidro: render do Book Digital (pág. 32) na galeria.
- Vídeo do tour, regra de uso próprio, o que vem mobiliado, vaga dos studios.
- Nº do memorial de incorporação, CNPJ, link da Política de Privacidade, Instagram e site.
- Número de WhatsApp do comercial (hoje o botão usa o telefone da tabela de vendas).
- Fonte Timun (licenciada): colocar os .woff2 em `/fonts` e apontar no `@font-face`. Sem o arquivo, cai na Michroma.

## Atualizar quando a tabela mudar

Seção de plantas (quantidade de studios disponíveis e "a partir de"), hero, bloco de pagamento e a 3ª pergunta do formulário. Última conferência no tabe.la: 10/12/2026 (studios: 80, 73 vendidos, 3 reservados, 4 disponíveis; mais barato 1111, R$ 492.546).
