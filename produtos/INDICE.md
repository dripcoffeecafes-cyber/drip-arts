# Índice de produtos da Drip Coffee Label

Ponto de partida para quem precisa das artes de produto (projeto do site, loja, atendimento). Mantido pelo projeto Drip Coffee Label: cada produto novo ou arte nova atualiza este arquivo no mesmo commit.

## Como usar
- Cada produto tem um código e uma pasta: `produtos/<código>/`.
- Site e loja: use só a subpasta `loja/`, com as imagens 1500 x 1500 em PNG (`<código>_loja_<nº>_<peça>_v<n>.png`, em ordem pelo número), a descrição em HTML (`<código>_loja_descricao_v<n>.html`), os textos prontos (nome, descrição curta e SEO em `<código>_loja_textos_v<n>.txt`) e, quando houver, o vídeo.
- `ml/` (Mercado Livre) e `shopee/` são versões para marketplace: sem @, WhatsApp e links. Não servem para o site. Cada uma tem seu arquivo de textos pronto para colar (`<código>_<canal>_textos_v<n>.txt`: título, cadastro, descrição, mensagem pós-venda e respostas).
- Vale sempre a maior versão (`_v<n>`). Versões antigas vão para `_arquivo/` dentro da pasta.
- Status: **pronto** (arte entregue, ainda não está no site) ou **no ar** (já publicado). Quando o site publicar um produto, avise o projeto Drip Coffee Label para mudar o status aqui.

## Avisos para o projeto do site (Online)

### 31/12/2026: as 29 artes prontas estão no ar
Status: **no ar** em driplabel.bloomingclub.com.br/modelos/ desde 31/12/2026 (conferido página por página), com simulação identificada. A foto real entra quando existir e não segura a publicação. Formato dos arquivos e numeração das artes: `artes/FORMATO-DAS-ARTES.md`, no repositório drip-site.

| Página no site | Código no site | Artes | Status |
|---|---|---|---|
| aniversario-infantil | DCL-PD-INF | 13: Jardim Encantado, Abraço de Recife, Rastro de Mergulho, Medalhão de Maré, Fashion, Pixel, Borboletas, Fazendinha, Grande Prêmio, Safari Baby, Super-herói, Astronauta, Futebol | no ar |
| maternidade | DCL-PD-MAT | 6: Concha Berço, Avião de Papel, Safári, Móbile de Cafeeiro, Ursinho com Bule, Coelhinho na Manta | no ar |
| aniversario | DCL-PD-ANI | 4: Xícara de Porcelana, Boas Conversas, Lado B, Década Nova | no ar |
| cafe-e-cafe | DCL-PD-CAF | 4: Coado não mexido, Placa do café, Ingresso cafezim, Carregando | no ar |
| casamento | DCL-PD-CAS | 1: Bem-casado | no ar |
| formatura | DCL-PD-FOR | 1: Microlote do Formando | no ar |

Ajustes pedidos no FORMATO-DAS-ARTES.md, nos PDF de produção do Drive (mesmo nome, arquivo novo):
- Grande Prêmio: feito. O 5 saiu do desenho e a idade entra viva no círculo do carro, nas medidas pedidas. A prévia do site já faz assim. Ao importar de novo, o PDF agora tem duas linhas "5" (número grande e carro): tirar o bloco `novos` do modelo e tratar a segunda linha.
- Jardim Encantado: feito no PDF e no site. Frase e data desceram para o espaço acima da xícara (centro em 50 mm, largura 34 mm, linhas de base em 98,5 e 103,5 mm); nada a importar.
- Coelhinho na Manta: feito, sem os traços ao lado do nome, nome centrado em 50 mm e data em Lato Black. **O site precisa importar o PDF novo:** o limite de 7 letras sai, largura máxima do nome 76 mm (nome longo encolhe; testado com Valentina e Maria Eduarda).
- Microlote do Formando e Década Nova: nada a mudar no arquivo. Valem as regras do site (nome e sobrenome, curso como campo; idades redondas de 20 a 90).

Pendente no site: o Kit de Natal ainda aparecia na galeria com selo "Novo". O produto é de época e volta no fim de 2027: confirmar com o Adriano se sai do ar agora.

## Produtos

| Código | Produto | Linha | Status no site | Pasta do site | Vídeo para o site | Atualizado |
|---|---|---|---|---|---|---|
| DCL-PD-VIR01-BP | Drip Pitágoras (Branco Premium 10 x 15, meme do teorema) | Padronizado (arte pronta, venda direta) | pronto | [produtos/DCL-PD-VIR01-BP/loja/](DCL-PD-VIR01-BP/loja/) | [ml/DCL-PD-VIR01-BP_ml_video_9x16_v1.mp4](DCL-PD-VIR01-BP/ml/DCL-PD-VIR01-BP_ml_video_9x16_v1.mp4) (9:16, serve ao site) | 24/11/2026 |
| DCL-PD-NAT26-PR | Kit Drip de Natal (20 sachês, 5 artes de Natal, 4 de cada; Kraft e Branco Premium 10 x 15) | Padronizado (arte pronta, venda direta) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-NAT26-PR_ml_video_9x16_v1.mp4](DCL-PD-NAT26-PR/ml/DCL-PD-NAT26-PR_ml_video_9x16_v1.mp4) | 28/11/2026 |
| DCL-PD-FOR02-KC | Drip de Formatura, Direito, Kraft Clássico 10 x 12 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR02-KC_ml_video_9x16_v1.mp4](DCL-PD-FOR02-KC/ml/DCL-PD-FOR02-KC_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR03-KC | Drip de Formatura, Administração, Kraft Clássico 10 x 12 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR03-KC_ml_video_9x16_v1.mp4](DCL-PD-FOR03-KC/ml/DCL-PD-FOR03-KC_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR04-KC | Drip de Formatura, Sistemas de Informação, Kraft Clássico 10 x 12 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR04-KC_ml_video_9x16_v1.mp4](DCL-PD-FOR04-KC/ml/DCL-PD-FOR04-KC_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR05-BP | Drip de Formatura, Medicina, Branco Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR05-BP_ml_video_9x16_v1.mp4](DCL-PD-FOR05-BP/ml/DCL-PD-FOR05-BP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR07-BP | Drip de Formatura, Enfermagem, Branco Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR07-BP_ml_video_9x16_v1.mp4](DCL-PD-FOR07-BP/ml/DCL-PD-FOR07-BP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR08-BP | Drip de Formatura, Pedagogia, Branco Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR08-BP_ml_video_9x16_v1.mp4](DCL-PD-FOR08-BP/ml/DCL-PD-FOR08-BP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR09-KP | Drip de Formatura, Odontologia, Kraft Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR09-KP_ml_video_9x16_v1.mp4](DCL-PD-FOR09-KP/ml/DCL-PD-FOR09-KP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR10-KP | Drip de Formatura, Medicina Veterinária, Kraft Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR10-KP_ml_video_9x16_v1.mp4](DCL-PD-FOR10-KP/ml/DCL-PD-FOR10-KP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-FOR11-KP | Drip de Formatura, Fisioterapia, Kraft Premium 10 x 15 cm (arte pronta com nome e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-FOR11-KP_ml_video_9x16_v1.mp4](DCL-PD-FOR11-KP/ml/DCL-PD-FOR11-KP_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAS08-KC | Drip de Casamento, Ramo de Cafeeiro, Kraft Clássico 10 x 12 cm (arte pronta com nomes e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-CAS08-KC_ml_video_9x16_v1.mp4](DCL-PD-CAS08-KC/ml/DCL-PD-CAS08-KC_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAS05-PR | Drip de Casamento, Chuva de Grãos, Branco ou Kraft Premium 10 x 15 cm, à escolha (arte pronta com nomes e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-CAS05-PR_ml_video_9x16_v1.mp4](DCL-PD-CAS05-PR/ml/DCL-PD-CAS05-PR_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAS06-PR | Drip de Casamento, Votos, Branco ou Kraft Premium 10 x 15 cm, à escolha (arte pronta com nomes e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-CAS06-PR_ml_video_9x16_v1.mp4](DCL-PD-CAS06-PR/ml/DCL-PD-CAS06-PR_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAS03-PR | Drip de Casamento, Guirlanda de Florada, Branco ou Kraft Premium 10 x 15 cm, à escolha (arte pronta com iniciais e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-CAS03-PR_ml_video_9x16_v1.mp4](DCL-PD-CAS03-PR/ml/DCL-PD-CAS03-PR_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAS04-PR | Drip de Casamento, Pombinhos, Branco ou Kraft Premium 10 x 15 cm, à escolha (arte pronta com nomes e data, anúncio próprio no ML e na Shopee) | Padronizado (arte pronta com nome) | pronto (só ML e Shopee) | sem pasta `loja/` | [ml/DCL-PD-CAS04-PR_ml_video_9x16_v1.mp4](DCL-PD-CAS04-PR/ml/DCL-PD-CAS04-PR_ml_video_9x16_v1.mp4) | 30/12/2026 |
| DCL-PD-CAFMIN | Drip Café&Café Mineiro, 5 artes na variação Modelo (Shopee) | Padronizado (arte pronta) | pronto (só Shopee) | sem pasta `loja/` | [shopee/DCL-PD-CAFMIN_shopee_video_1x1_v1.mp4](DCL-PD-CAFMIN/shopee/DCL-PD-CAFMIN_shopee_video_1x1_v1.mp4) | 30/12/2026 |
| DCL-PD-CAFCIE | Drip Café&Café Ciência, 2 artes na variação Modelo (Shopee) | Padronizado (arte pronta) | pronto (só Shopee) | sem pasta `loja/` | [shopee/DCL-PD-CAFCIE_shopee_video_1x1_v1.mp4](DCL-PD-CAFCIE/shopee/DCL-PD-CAFCIE_shopee_video_1x1_v1.mp4) | 30/12/2026 |
| DCL-PD-CAFTRA | Drip Café&Café Trabalho, 2 artes na variação Modelo (Shopee) | Padronizado (arte pronta) | pronto (só Shopee) | sem pasta `loja/` | [shopee/DCL-PD-CAFTRA_shopee_video_1x1_v1.mp4](DCL-PD-CAFTRA/shopee/DCL-PD-CAFTRA_shopee_video_1x1_v1.mp4) | 30/12/2026 |
| DCL-PD-CAFAMO | Drip Café&Café Amo Café, 3 artes na variação Modelo (Shopee) | Padronizado (arte pronta) | pronto (só Shopee) | sem pasta `loja/` | [shopee/DCL-PD-CAFAMO_shopee_video_1x1_v1.mp4](DCL-PD-CAFAMO/shopee/DCL-PD-CAFAMO_shopee_video_1x1_v1.mp4) | 30/12/2026 |
| DCL-PD-CAF01-KC | Drip Café&Café Café, Café e Mais Café, Kraft Clássico 10 x 12 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF01-KC_ml_video_9x16_v1.mp4](DCL-PD-CAF01-KC/ml/DCL-PD-CAF01-KC_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF02-KC | Drip Café&Café Elementos Essenciais, Kraft Clássico 10 x 12 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF02-KC_ml_video_9x16_v1.mp4](DCL-PD-CAF02-KC/ml/DCL-PD-CAF02-KC_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF15-BP | Drip Café&Café Agenda da Semana, Branco Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF15-BP_ml_video_9x16_v1.mp4](DCL-PD-CAF15-BP/ml/DCL-PD-CAF15-BP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF13-BP | Drip Café&Café C de Café, Branco Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF13-BP_ml_video_9x16_v1.mp4](DCL-PD-CAF13-BP/ml/DCL-PD-CAF13-BP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF05-BP | Drip Café&Café Café é Vida, Branco Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF05-BP_ml_video_9x16_v1.mp4](DCL-PD-CAF05-BP/ml/DCL-PD-CAF05-BP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF11-BP | Drip Café&Café Estudo Científico, Branco Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF11-BP_ml_video_9x16_v1.mp4](DCL-PD-CAF11-BP/ml/DCL-PD-CAF11-BP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF06-BP | Drip Café&Café Uai, Sô, Branco Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF06-BP_ml_video_9x16_v1.mp4](DCL-PD-CAF06-BP/ml/DCL-PD-CAF06-BP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF04-KP | Drip Café&Café Foco, Força e Café, Kraft Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF04-KP_ml_video_9x16_v1.mp4](DCL-PD-CAF04-KP/ml/DCL-PD-CAF04-KP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF16-KP | Drip Café&Café Formulário Mineiro, Kraft Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF16-KP_ml_video_9x16_v1.mp4](DCL-PD-CAF16-KP/ml/DCL-PD-CAF16-KP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF03-KP | Drip Café&Café Passa um Café, Sô, Kraft Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF03-KP_ml_video_9x16_v1.mp4](DCL-PD-CAF03-KP/ml/DCL-PD-CAF03-KP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF12-KP | Drip Café&Café Receita de um Dia Bão, Kraft Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF12-KP_ml_video_9x16_v1.mp4](DCL-PD-CAF12-KP/ml/DCL-PD-CAF12-KP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-PD-CAF09-KP | Drip Café&Café Tá Bão, Kraft Premium 10 x 15 cm (arte pronta, anúncio próprio no ML) | Padronizado (arte pronta) | pronto (só ML) | sem pasta `loja/` | [ml/DCL-PD-CAF09-KP_ml_video_9x16_v1.mp4](DCL-PD-CAF09-KP/ml/DCL-PD-CAF09-KP_ml_video_9x16_v1.mp4) | 05/12/2026 |
| DCL-KC-1012 | Kraft Clássico 10 x 12 | Personalizado | no ar | sem pasta `loja/` (arte do site feita no projeto do site) | não | 24/11/2026 |
| DCL-BP-1015 | Branco Premium 10 x 15 | Personalizado | no ar | sem pasta `loja/` (arte do site feita no projeto do site) | não | 24/11/2026 |
| DCL-KP-1015 | Kraft Premium 10 x 15 | Personalizado | no ar | sem pasta `loja/` (arte do site feita no projeto do site) | não | 24/11/2026 |

Os três personalizados têm material só para marketplace, em `2026-11/mercado-livre/<linha>/` e `2026-11/shopee/<linha>/` (linhas: kraft, branco, kraft-premium). Não use esse material no site.
