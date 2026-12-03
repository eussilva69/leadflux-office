# Lead Flux Office

Escritório virtual oficial da comunidade **Lead Flux** para o [WorkAdventure](https://workadventu.re).

![Mapa](map.png)

## Como usar

O mapa é o arquivo `map.tmj` (formato Tiled JSON). No painel admin do WorkAdventure: **My Worlds → mundo → Create New Room → Custom**, e cole o link do `map.tmj`, por exemplo:

```
https://cdn.jsdelivr.net/gh/eussilva69/leadflux-office@<commit>/map.tmj
```

## Ambientes (66 × 60 tiles)

| # | Área | O que tem |
|---|------|-----------|
| 1 | Recepção | Entrada principal, balcão, logo, sofás, painel de boas-vindas, diretório |
| 2 | Coworking | 28 mesas pessoais; Times Comercial, Marketing, Sites e Produto + Espaço Foco (silencioso) |
| 3 | Central de Prospecção | 12 estações com 2 monitores, telões com mapas e dashboards |
| 4 | Equipe Lead Flux (restrita) | 9 estações com código + mesa compartilhada |
| 5 | Salas de reunião (2) | Grupo e sala grande, com zona de vídeo privada |
| 5b | Meu Painel | Painel pessoal de vendas (`painel.html`): cada pessoa registra vendas, metas e anotações, salvas na própria conta do WorkAdventure |
| — | Mural de agenda (auditório) | `agenda.html` lê os eventos de `agenda.json` |
| 6 | Auditório Lead Flux | Palco, púlpito, telão com a logo, 24 lugares |
| 7 | Sala de Aula | Cards das aulas da Lead Flux Academy (ESPAÇO abre o vídeo do YouTube), cadeiras e telão |
| 8 | Cafeteria | Café, geladeiras, mesas, sofá, 2 arcades e música lo-fi ambiente |
| 9 | Central de Suporte | Balcão, estações e área de espera |

Na entrada tem um jardim pequeno com fonte e bancos.

## Zonas configuradas no mapa

- `meet-*`: salas de reunião com Jitsi (entrada com ESPAÇO)
- `palco-auditorio` e `plateia-auditorio`: áreas do auditório (configurar Podium/Audience no editor do WorkAdventure)
- `aula-card*`: na frente de cada card, ESPAÇO abre a aula do YouTube
- `foco-coworking`: zona silenciosa
- `musica-cafeteria`: toca `audio/cafe-lofi.mp3` em loop
- `start`: ponto de chegada na recepção

## Créditos

Veja [`CREDITS.md`](CREDITS.md).
