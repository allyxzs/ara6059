# Guia de Árvores e Verde Urbano · ARA 6059

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6059/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6059/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Árvores e Verde Urbano logo">

**Guia de espécies de arborização urbana.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de espécies de arborização urbana. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Formato da folha, casca e fruto identificam a maioria das espécies da rua; na dúvida, anote a dúvida em vez de chutar um nome.
- Espécies nativas alimentam aves e insetos locais: o guia as marca para o próximo plantio escolher pensando no bairro.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60590> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Espécies a catalogar** = `45.0`
- **Já catalogadas** = `9.0`
- **Espécies por semana** = `3.0`
- **Semanas de catalogação** = `9.0`

Saídas:

- **Espécies que faltam catalogar**: `36.0`
- **Necessário por semana**: `4.0`
- **Projeção de catalogadas**: `36.0`
- **Progresso do catálogo (%)**: `20.0`

```console
$ ./bin/ara6059 demo
Urban Trees & Green Guide
{"agent": "ara6059", "name": "Urban Trees & Green Guide", "inputs": [45.0, 9.0, 3.0, 9.0], "result": [36.0, 4.0, 36.0, 20.0]}
$ ./bin/ara6059 calculate 45.0 9.0 3.0 9.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Rota | Descrição |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6059","port":60590}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Dias de coleta, ecopontos e manejo de árvores seguem os serviços da sua cidade: confira os horários oficiais antes de agir. Formato da folha, casca e fruto identificam a maioria das espécies da rua; na dúvida, anote a dúvida em vez de chutar um nome.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, exportar/importar local, página trilíngue, exemplo de acessibilidade - link de pulo, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## License

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
