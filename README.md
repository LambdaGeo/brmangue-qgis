# brmangue-qgis

Plugin do QGIS para submeter e visualizar simulações do modelo **BR-MANGUE** (dinâmica de manguezais e inundação costeira) pela DisSModel Platform. A ciência roda no servidor: o plugin envia o job, acompanha o andamento, baixa o GeoTIFF do resultado e aplica a simbologia de cada banda no mapa. Não é preciso instalar o `dissmodel` nem o `brmangue-dissmodel` na máquina.

Faz parte do ecossistema DisSModel, do LambdaGeo / UFMA. Versão 0.2.0, marcada como experimental.

## Requisitos

- QGIS 3.16 a 3.x;
- acesso a um servidor da DisSModel Platform e uma chave de API (API Key).

## Instalação

O plugin ainda não está no repositório oficial de plugins do QGIS. Para instalar a partir do código:

1. Copie esta pasta para a pasta de plugins do seu perfil do QGIS, com o nome `brmangue-qgis`:
   - Linux: `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/`
   - Windows: `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\`
   - macOS: `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/`
2. Reinicie o QGIS e ative o plugin em **Complementos → Gerenciar e instalar complementos**.

<!-- CONFERIR: o plugin não está publicado no repositório do QGIS? E há um zip de release? Escrevi a instalação manual porque o repositório não mostra outra. -->

## Como usar

O plugin aparece no menu **Raster** e na barra de ferramentas.

1. Informe a **URL** do servidor (o padrão é `http://127.0.0.1:8000`) e a **API Key**.
2. Indique a **URI do dataset** de entrada e o formato (`auto`, `tiff` ou `vector`). O botão de pré-visualização carrega a entrada no mapa.
3. Ajuste o número de passos da simulação (*end time*) e envie.
4. O plugin consulta o servidor até o job terminar e carrega o resultado em três camadas, cada uma com seu estilo: uso do solo (banda 1), elevação (banda 2) e solo (banda 3).

Os jobs enviados aparecem no log como links; clicar num deles abre o painel do experimento, com status e logs.

<!-- CONFERIR: a tela também pede taxa de elevação, altura da maré e acreção ativa, mas esses três parâmetros estão comentados em payload_builder.py e não vão para o servidor. -->

## Como funciona

O plugin fala com a API da DisSModel Platform, sempre com o cabeçalho `X-API-Key`:

| Chamada | Uso |
|---|---|
| `POST /submit_job` | envia o job do modelo `brmangue_raster` e recebe o `job_id` |
| `GET /job/{job_id}` | consulta o status (`completed`, `failed` etc.) |
| `GET /download?uri=...` | baixa o GeoTIFF do resultado ou da pré-visualização |

## Estrutura

| Arquivo | Papel |
|---|---|
| `plugin.py` | registra o botão e o item de menu |
| `dialog.py` | janela principal |
| `task.py` | tarefa em segundo plano: envia, acompanha e baixa |
| `payload_builder.py` | monta o JSON do job |
| `experiment_panel.py` | painel com os dados de um experimento |
| `symbology.py` e `styles__/` | estilos QML das bandas |

<!-- CONFERIR: symbology.py procura os estilos na pasta "styles", mas a pasta no repositório se chama "styles__". Parece que os estilos não são encontrados hoje. -->

## Como contribuir

Veja o [guia de contribuição](.github/CONTRIBUTING.md). As issues têm modelos para tarefa, bug, documentação e onboarding.

## Autores

Sérgio Souza Costa — LambdaGeo / UFMA.


## Licença

GNU GPL versão 2 ou posterior. Veja o arquivo [LICENSE](LICENSE).
