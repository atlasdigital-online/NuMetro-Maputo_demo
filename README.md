# Nu Metro Maputo — demo

Proposta de website para a Nu Metro Maputo (Gloria Mall, Av. da Marginal, Maputo).
Demonstração: não é o site oficial da Nu Metro, e os pagamentos são simulados.

## Funcionalidades

- Programação real da semana, com estado automático das sessões (a decorrer, a seguir, terminada)
- Quadro "Agora no Nu Metro", actualizado ao segundo
- Trailers: em fundo no destaque, numa secção com reprodução em sequência e em pré-visualização ao passar o rato nos cartazes
- Grelha das 4 salas, com indicação da hora actual
- Compra em 4 passos: lugares (disposição real da sala), bilhetes, pagamento (M-Pesa, e-Mola, mKesh, cartão, ou o sistema oficial Nu Metro) e bilhete com QR
- Brevemente, com contagem decrescente e lembretes

## Estrutura

```
index.html                 site (HTML, CSS e JS num só ficheiro)
assets/posters/*.webp      cartazes
assets/logo/*.png          logótipo Nu Metro
assets/trailers/*.mp4      trailers completos (720p)
assets/previews/*.mp4      clips de 12 s para as pré-visualizações
```

## Actualizar a programação

No `index.html`, editar `const FILMS=[...]`. Cada sessão segue o formato
`"AAAA-MM-DD": [["HH:MM", idDaSessão, sala], ...]`. O `idDaSessão` é o parâmetro
`ses` do link de reserva oficial da Nu Metro. Filmes sem sessões futuras e dias já
passados saem do site automaticamente. Filmes sem cartaz recebem um cartaz provisório com o título.
