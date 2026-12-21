# Rotas de trilha · Calculadora de rumo e pontos · ARA 3612

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula rumos para rotas de trilha a partir dos seus deslocamentos norte/leste: distância, rumo verdadeiro e magnético, contagem de passos.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Calcula rumos para rotas de trilha a partir dos seus deslocamentos norte/leste: distância, rumo verdadeiro e magnético, contagem de passos. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Rumo é medido no sentido horário desde o norte: 0 norte, 90 leste, 180 sul, 270 oeste.
- Rumo magnético = rumo verdadeiro menos a declinação (declinação leste positiva).
- A declinação muda com lugar e ano: digite o valor local atual da margem do seu mapa.
- Contagem de passos funciona quando você calibra seu passo em terreno conhecido.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:36120> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Deslocamento norte (km)** = `19.2`
- **Deslocamento leste (km)** = `14.4`
- **Declinação magnética (graus, leste +)** = `12.0`
- **Comprimento do passo (m)** = `0.75`

Saídas:

- **Distância em linha reta (km)**: `24.0`
- **Rumo verdadeiro (graus)**: `36.87`
- **Rumo magnético (graus)**: `24.87`
- **Passos para percorrer**: `32000.0`

```console
$ ./bin/ara3612 demo
Trail Routes Bearing & Waypoint Calculator
{"agent": "ara3612", "name": "Trail Routes Bearing & Waypoint Calculator", "inputs": [19.2, 14.4, 12.0, 0.75], "result": [24.0, 36.87, 24.87, 32000.0]}
$ ./bin/ara3612 calculate 19.2 14.4 12.0 0.75 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3612","port":36120}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não navegação: este agente não tem mapa externo, GPS nem dados ao vivo - cada distância, escala, deslocamento e declinação é um número que você digita do seu mapa ou plano. A matemática de rota, rumo e esforço é exata para o modelo declarado (deslocamentos locais planos, esforço tipo Naismith), mas terreno real, clima, interdições e sua condição decidem o dia. Leve sempre mapa e bússola reais e confira fontes oficiais antes de ir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
