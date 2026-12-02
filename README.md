# Lead Flux Office

Escritório virtual oficial da comunidade **Lead Flux** para o [WorkAdventure](https://workadventu.re).

![Mapa](map.png)

## Como usar

O mapa é o arquivo `map.tmj` (formato Tiled JSON). Quando publicado no GitHub Pages, o link fica:

```
https://<usuario>.github.io/leadflux-office/map.tmj
```

No painel admin do WorkAdventure: **My Worlds → mundo → Create New Room → Custom**, e cole esse link.

## Ambientes (110 × 104 tiles)

| # | Área | O que tem |
|---|------|-----------|
| 1 | Recepção | Entrada principal, balcão, logo grande, sofás, painel de boas-vindas, diretório |
| 2 | Coworking | 60 estações em 4 times (Comercial, Marketing, Sites, Produto), monitores duplos, lounge |
| 3 | Central de Prospecção | 27 estações com 2 monitores, telões com mapas e dashboards |
| 4 | Estúdio de Desenvolvimento | 18 estações com código, mesas compartilhadas |
| 5 | Salas de reunião (6) | 2× 1:1, 2× grupo pequeno, executiva, grande, todas com zona de vídeo privada |
| 6 | Auditório Lead Flux | Palco, púlpito, telão com a logo, 64 lugares |
| 7 | Academia Lead Flux | Estantes, mesas de estudo, notebooks, telão de aula, canto de foco (silencioso) |
| 8 | Networking | Sofás, poltronas e mesas para grupos |
| 9 | Oportunidades | Murais de anúncios/projetos/parceiros e mesas de negociação |
| 10 | Central de Suporte | Balcão, espera, estações e 2 salas de atendimento privado |
| 11 | Cafeteria | Balcão com máquinas de café, geladeiras, mesas e sofá |
| 12 | Jogos & Descanso | Sinuca, pingue-pongue, videogame, 3 arcades, sofás |
| 13 | Jardim | Árvores, caminhos, fonte, bancos e mesas ao ar livre |
| 14 | Administração | Escritório da equipe + reunião interna (acesso restrito, ver abaixo) |

## Zonas configuradas no mapa

- `meet-*`: salas de reunião com Jitsi (`jitsiRoom`, entrada com ESPAÇO)
- `palco-auditorio` e `plateia-auditorio`: áreas do auditório
- `foco-academia`: zona silenciosa
- `start`: ponto de chegada na recepção

**Configurar depois no editor de mapa do WorkAdventure** (esses recursos só existem no editor):
- Auditório: propriedade **Podium** no palco e **Audience** na plateia
- Administração: **direitos de acesso** (tag da equipe) na área `sala-adm`

## Créditos

Veja [`CREDITS.md`](CREDITS.md).
