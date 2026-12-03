# 🗺️ Mapa de Irati/PR

Mapa interativo de **Irati (Paraná)** com dados do **Censo 2022 (IBGE)**, indicadores de saúde do **DATASUS** (SINASC, SIM e SIA-SUS), equipamentos públicos georreferenciados e um recurso colaborativo para a comunidade sugerir novos pontos.

O projeto é **100% estático** (HTML, CSS e JavaScript): não precisa de servidor nem de build e pode ser hospedado no GitHub Pages.

---

## ✨ Funcionalidades

**Camadas do mapa**
- Limite da cidade, distritos, bairros e setores censitários
- Setores coloridos por indicador de **domicílios** (água, esgoto, lixo, moradores etc.) e de **população** (sexo, cor/raça, alfabetização)
- Pontos de **saúde**, **cultura** e **educação**, além de áreas verdes
- Legenda, contagem de camadas ativas e estatísticas (média, mediana, mínimo, máximo) por indicador

**Saúde (DATASUS)**
- Painel com indicadores de nascimentos (SINASC), óbitos (SIM) e produção ambulatorial (SIA) por ano
- Popup das unidades de saúde com **CNES**, procedimentos da competência e link para o dashboard do SIA

**Dashboard SIA-PA (`sia.html`)**
- Lê um arquivo **`.parquet`** direto do GitHub, no navegador, usando DuckDB-WASM
- Filtro por estabelecimento (CNES) e por competência
- Quantidade e valor aprovados, procedimentos distintos, evolução mensal e principais procedimentos

**Ajude a mapear**
- A comunidade escolhe o tipo de local, clica no mapa e preenche nome, endereço e observação
- Os pontos ficam salvos no navegador e podem ser enviados para uma **planilha do Google Sheets**

**Interface**
- Busca, tela cheia e layout responsivo (computador e celular)

---

## 📁 Estrutura

```
.
├── index.html                  # Mapa principal
├── sia.html                    # Dashboard do SIA-PA por CNES
├── apps-script-planilha.gs     # Script do Google Sheets (recebe os pontos colaborativos)
├── geojson/                    # Camadas geográficas
│   ├── cidade-irati.geojson
│   ├── distritos_censo_2022.geojson
│   ├── irati_setores_censo_2022.geojson
│   ├── irati_setores_domicilio_2022.geojson
│   ├── irati_setores_censo_pop_2022.geojson
│   ├── bairros_irati_censo_2022.geojson
│   └── lugares/
│       ├── saude.geojson
│       ├── cultura.geojson
│       ├── educacao.geojson
│       └── areaVerde.geojson
└── geral/                      # Dados tabulares
    ├── <sistema>_<ano>.json    # Indicadores de saúde (ex.: sinasc_2024.json)
    └── FINAL_SIA-PA_PR_Irati_2025_CONSOLIDADO.parquet
```

> A estrutura acima segue os caminhos usados no código. Se você mudar pastas ou nomes, ajuste as constantes indicadas em [Configuração](#️-configuração).

---

## 🚀 Como usar

### Online (GitHub Pages)
1. Faça o *fork* ou clone do repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Acesse `https://<seu-usuario>.github.io/<repositorio>/`.

### Localmente
Os arquivos são carregados com `fetch`, então abra por um servidor local em vez de clicar duas vezes no arquivo:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

---

## ⚙️ Configuração

### `index.html`

| Constante | Para que serve |
|---|---|
| `BASE` | Pasta dos arquivos `.geojson` (hoje via jsDelivr: `…/meu-mapa@main/geojson`) |
| `BASE_GERAL` | Pasta dos dados tabulares (`…/meu-mapa@main/geral`) |
| `URL_DASHBOARD_SIA` | Endereço do dashboard aberto pelo popup da saúde (padrão: `sia.html`) |
| `SHEETS_URL` | URL do Apps Script que recebe os pontos colaborativos (vazia = só salva no navegador) |

Para usar o seu próprio repositório, troque `ysilva13998-create/meu-mapa` pelo seu usuário e repositório em `BASE` e `BASE_GERAL`.

### Dados geográficos
- Cada camada de ponto é um GeoJSON com geometria `Point` e propriedade `nome`.
- Para o popup do SIA funcionar, o `saude.geojson` precisa ter o CNES de cada unidade em uma propriedade chamada `cnes` (também aceita `CNES` ou `co_cnes`).

---

## 📊 Dashboard SIA-PA (`sia.html`)

O dashboard baixa o parquet inteiro e o consulta com SQL no próprio navegador.

**Configuração (topo do script do `sia.html`)**

| Constante | Descrição |
|---|---|
| `REPO` | `usuario/repositorio` no GitHub |
| `PASTA` | Pasta do arquivo no repositório (padrão: `geral`) |
| `ARQUIVO` | Nome do parquet |
| `CANDIDATAS` | Nomes aceitos para cada coluna |

**Colunas necessárias no parquet**

| Informação | Nomes aceitos (sem diferenciar maiúsculas) |
|---|---|
| CNES | `PA_CODUNI`, `CNES`, `CO_CNES`, `CODUNI` |
| Competência | `PA_CMP`, `COMPETENCIA`, `CMP` |
| Procedimento | `PA_PROC_ID`, `PROC_ID`, `CO_PROCEDIMENTO`, `PROCEDIMENTO`, `PROC` |
| Quantidade aprovada | `PA_QTDAPR`, `QTD_APROVADA`, `QUANTIDADE`, `QTD`, `PA_QTDPRO` |
| Valor aprovado | `PA_VALAPR`, `VALOR_APROVADO`, `VALOR`, `VAL`, `PA_VALPRO` |
| Nome da unidade *(opcional)* | `NOME_UNIDADE`, `NO_FANTASIA`, `NOME_FANTASIA`, `ESTABELECIMENTO`, `NOME` |
| Nome do procedimento *(opcional)* | `PA_PROC_NOME`, `NOME_PROCEDIMENTO`, `NO_PROCEDIMENTO`, `PROCEDIMENTO_NOME`, `PROC_NOME` |

Se alguma coluna obrigatória não for reconhecida, a página lista as colunas encontradas no arquivo, e você ajusta `CANDIDATAS`.

**URL com filtros:** `sia.html?cnes=2093456&cmp=202510`

**Recomendações**
- Mantenha o parquet com poucos MB: filtre apenas Irati e guarde só as colunas necessárias.
- O repositório precisa ser **público**.
- O GitHub bloqueia arquivos acima de 100 MB, e o CSV bruto do SIA costuma ser bem maior que o parquet.

---

## 📝 Recebendo os pontos em uma planilha (Google Sheets)

1. Crie uma planilha no Google Sheets.
2. Abra **Extensões → Apps Script**, apague o conteúdo e cole o arquivo `apps-script-planilha.gs`.
3. Clique em **Implantar → Nova implantação → App da Web**:
   - **Executar como:** Eu
   - **Quem tem acesso:** Qualquer pessoa
4. Autorize e copie a URL que termina em `/exec` (abri-la no navegador deve mostrar `ativo`).
5. Cole a URL em `SHEETS_URL` no `index.html`.

A aba `Pontos` é criada automaticamente com as colunas: **Data, Tipo, Nome, Endereço, Observação, Latitude, Longitude, Status** (todo ponto entra como `Pendente`, para revisão).

> Ao alterar o script depois de implantado, crie uma **nova versão** da implantação, senão a URL continua rodando a versão antiga.

---

## 🧰 Tecnologias

- [Leaflet](https://leafletjs.com/) para o mapa
- [DuckDB-WASM](https://duckdb.org/docs/api/wasm/overview) para ler parquet no navegador
- Google Apps Script para receber os pontos colaborativos
- [jsDelivr](https://www.jsdelivr.com/) como CDN dos dados do repositório

> O `jsDelivr` mantém cache dos arquivos da branch `main`. Se você atualizou um dado e ele não mudou, aguarde alguns minutos ou aponte para um *commit* ou *tag* específico.

---

## 📚 Fontes de dados

- **IBGE** – Censo Demográfico 2022 (setores censitários, população, domicílios, bairros e distritos)
- **DATASUS** – SINASC (nascidos vivos), SIM (óbitos) e SIA-SUS (produção ambulatorial)
- **CNES** – cadastro nacional de estabelecimentos de saúde
- **Colaboração da comunidade** – pontos enviados pelo recurso "Ajude a mapear"

---

## 🛠️ Solução de problemas

| Sintoma | Causa provável |
|---|---|
| Camadas não aparecem | Caminho em `BASE` incorreto ou repositório privado |
| Dado atualizado não muda | Cache do jsDelivr (aguarde ou use um commit específico) |
| Popup mostra "Sem dados do SIA" | Falta o `cnes` no GeoJSON ou o CNES não existe nos dados do SIA |
| Dashboard diz "Colunas não reconhecidas" | Nomes das colunas do parquet diferentes dos de `CANDIDATAS` |
| Dashboard não encontra o arquivo | `PASTA` ou `ARQUIVO` incorretos, ou arquivo ainda não enviado |
| Pontos não chegam à planilha | Implantação do Apps Script sem acesso "Qualquer pessoa" ou `SHEETS_URL` vazia (veja a aba **Execuções** do Apps Script) |

---

## 🤝 Contribuindo

Sugestões e correções são bem-vindas:
1. Faça um *fork* do projeto
2. Crie uma branch (`git checkout -b minha-melhoria`)
3. Faça o *commit* (`git commit -m "Descreve a melhoria"`)
4. Envie (`git push origin minha-melhoria`) e abra um *Pull Request*

Você também pode ajudar usando o botão **Ajude a mapear** diretamente no site.

---

## 📄 Licença

Defina a licença do projeto (por exemplo, MIT para o código) e confira as condições de uso de cada fonte de dados citada acima.
