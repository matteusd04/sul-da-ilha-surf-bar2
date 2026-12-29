# Sul da Ilha Surf Bar — landing page

Página estática, um único arquivo HTML mais a imagem. Não precisa de build nem de internet:
abra `index.html` no navegador (duplo clique) e tudo funciona, exceto os links externos
(WhatsApp, Instagram, Google Maps), que abrem quando houver conexão.

Não consegui abrir o site num navegador aqui, então confira o scroll antes de publicar.

## Arquivos

    index.html          a página inteira: HTML, CSS e JavaScript
    assets/maquete.jpg  a fotografia da maquete, recortada em camadas pelo próprio código
    README.md           este arquivo

## Como a animação funciona

O `<canvas>` monta a cena a partir de uma única fotografia, recortada em quatro camadas no
próprio navegador (as formas em `PATHS` são máscaras vetoriais). Não há vídeo, nem arquivos
pesados, nem requisições ao servidor.

A timeline de scroll, de 0 a 1, na altura `100vh + 100vh * 6` (5,2 no celular):

| Trecho | O que acontece |
| --- | --- |
| 0,00 – 0,02 | as quatro camadas caem e se encaixam |
| 0,02 – 0,14 | a câmera recua do herói para o plano médio |
| 0,06 – 0,28 | as luzes do bar acendem |
| 0,30 – 0,40 | a casa se separa em quatro camadas, com respingo d'água |
| 0,36 – 0,40 | os rótulos entram; saem em 0,555 – 0,585 |
| 0,55 – 0,75 | close-up na onda (0,55 – 0,625) e no balcão (0,655 – 0,715) |
| 0,765 – 0,845 | cada camada pousa no pedestal |
| 0,80 – 0,89 | headline, CTA e etiquetas verticais |

## Editar depois

- **Imagem:** troque `assets/maquete.jpg` por outra na mesma proporção (3:4, 864x1152) e
  mantenha o nome. As máscaras foram medidas nessa encomenda; com outra imagem o recorte
  não vai bater.
- **Textos, preços e horários:** no `<div id="home">` e no objeto `MENU`, dentro do `<script>`.
- **WhatsApp:** troque `554891673090` (aparece cinco vezes).
- **Endereço:** no `<section id="visita">`.
- **Cores:** as variáveis no topo do `<style>`: `--bg` é o fundo escuro de estúdio,
  `--accent` é a cor de acento única.

## O que conferir antes de publicar

- **WhatsApp:** o link da bio usa (48) 9167-3090. O Google mostra 99167-3090 e um cartaz de
  julho parece trazer 99176-3090. Confirme o número certo.
- **Endereço:** aparecem os números 890 e 792. Usei 890, do cartaz de setembro.
- **Domingo:** o Instagram diz até meia-noite, e o Google, até 22h. Usei o do Instagram.
- **Preços:** vêm de um cardápio publicado online, sem data. Reconfira a tabela.
- **Shows:** os nomes e as datas saíram da leitura automática de cartazes e já passaram.

## Publicar

Arraste a pasta inteira para Netlify Drop, Vercel ou Cloudflare Pages. Como não há build, o
diretório de publicação é a própria raiz. Para domínio próprio, aponte para essa hospedagem.

Se um dia você quiser o vídeo de verdade (os clipes A, B e C do briefing), esta página não
precisa ser jogada fora: `IMG` e `PATHS` viram o pôster e as máscaras, e o resto da timeline
continua igual.
