# Mapa das Telas — Pedro (Frontend)

Este documento detalha o mapeamento completo de telas, componentes, botões, estados e integrações com APIs dos frontends de referência: **PROTOTYPE-002 (`noninferential`)** e **PROTOTYPE-003 (`controlled-demo`)**.

---

## 1. Frontend PROTOTYPE-002 (`noninferential`)

**Objetivo:** Entrada e visualização técnica de ECG sem classificação automática local ou cálculo diagnóstico.

### Estrutura de Interface
- **Cabeçalho (`<header>`):**
  - Identificador do protótipo: `PROTOTYPE-002`
  - Título principal: *Entrada e visualização técnica de ECG*
  - Mensagem de delimitação (Boundary): *Protótipo experimental não inferencial. O sistema valida e apresenta o sinal, mas não realiza classificação automática ou diagnóstico.*

### Painéis e Componentes

#### A. Painel de Controles (`.controls`)
- **Botão "Carregar contrato JSON" (`#file-input`):**
  - **Ação:** Permite upload de arquivo `.json` contendo o contrato do sinal (`PROTOTYPE-002-NI-1`).
  - **Fluxo/Tratamento:** Valida a presença de `contract_version`, `recording_id`, `sample_rate_hz`, `lead`, `amplitude_unit`, `sample_start_index` e array `signal`. Em caso de erro, exibe mensagem de rejeição.
- **Botão "Conectar Web Serial" (`#serial-connect`):**
  - **Ação:** Solicita porta serial (`navigator.serial.requestPort`) a 115200 baud.
  - **Fluxo:** Aguarda pacote JSON tipo `metadata` na primeira linha e amostras sequenciais tipo `sample`. Detecta descontinuidade de índice.
- **Botão "Finalizar buffer serial" (`#serial-finish`):**
  - **Ação:** Converte as amostras seriais adquiridas em contrato ativo e habilita validação.
  - **Estado:** Desabilitado por padrão (`disabled`). Habilitado após recebimento de metadados.
- **Botão "Validar e registrar" (`#validate`):**
  - **Ação:** Envia requisição `POST` para `${API_BASE}/ecg/validate`.
  - **Endpoint Chamado:** `http://127.0.0.1:8000/ecg/validate`
  - **Estado:** Desabilitado até haver um contrato carregado no estado.

#### B. Painel de Metadados Recebidos (`#metadata`)
- Exibe lista de pares chave-valor:
  - *Recording ID, Origem, Frequência (Hz), Derivação, Unidade, Índice Inicial, Início UTC, Dispositivo, Simulação*.

#### C. Painel do Sinal (`.signal-panel`)
- **Canvas de ECG (`#ecg-canvas`):**
  - Renderizador 2D (1200x360 px) do traçado de ECG em cor ciano sobre grade quadriculada técnica.
- **Sumário de Amostras (`#sample-summary`):**
  - Exibe quantidade de amostras e duração total calculada em segundos (`amostras / sample_rate_hz`).

#### D. Painel de Validação e Rastreabilidade (`.result`)
- Exibe os campos de retorno da API:
  - **Validação (`#validation-state`):** Ex: *Não executada*, *ACCEPTED*, *REJECTED*, *Falha de comunicação*.
  - **Gate C (`#gate-state`):** Estado fixo ou retornado (*not_achieved*).
  - **Request ID (`#request-id`):** Identificador único da requisição técnica.
  - **Resultado técnico (`#outcome-code`):** Código de resultado (ex: `DETECTOR_NOT_VALIDATED`, `API_UNAVAILABLE`).
  - **Mensagem de abstenção (`#abstention-message`):** *A classificação automática permanece indisponível.*

---

## 2. Frontend PROTOTYPE-003 (`controlled-demo`)

**Objetivo:** Demonstração controlada do modelo de IA (MODEL-003) em exatamente 4 amostras com centro conhecido (anotadas via MIT-BIH), sem seleção posterior ou inferência em fluxo contínuo.

### Estrutura de Interface
- **Cabeçalho Hero (`.hero`):**
  - Título: *A IA avaliando batimentos com centro conhecido*
  - Subtítulo: *Quatro amostras foram fixadas antes de consultar o modelo. A referência e a previsão experimental aparecem lado a lado, inclusive quando divergem.*
  - **Card de Delimitação (`.boundary-card`):**
    - Pipeline automático: **Bloqueado**
    - Gate C: **Gate C não atingido · not_achieved**
    - Uso clínico: **Uso clínico não autorizado**

### Painéis e Componentes

#### A. Barra de Ferramentas / Controles (`.toolbar`)
- **Status da API (`#api-status`):**
  - Exibe estado de conexão com a API controlada (`http://127.0.0.1:8001`).
- **Botão "Executar demonstração completa" (`#run-all`):**
  - **Ação:** Executa em sequência as 4 amostras congeladas chamando o endpoint `/controlled-demo/infer`.
  - **Estado:** Habilitado somente quando as 4 amostras estão carregadas e a API está pronta.

#### B. Grid de Amostras Congeladas (`#sample-grid`)
Gera 4 cards correspondentes aos batimentos congelados:
- **`DEMO-CI-001-NORM`** (Referência: `NORM`)
- **`DEMO-CI-001-SVEB`** (Referência: `SVEB`)
- **`DEMO-CI-001-VEB`** (Referência: `VEB`)
- **`DEMO-CI-001-F`** (Referência: `F`)

Em cada card:
- **Badge de Status:** *Correspondência* (verde), *Divergência* (vermelho/laranja) ou *Não executada* (cinza).
- **Linha de Metadados:** Registro, Centro (amostra), Símbolo original, Sinal (`MLII · 360 Hz`).
- **Visualização do Sinal (Canvas 800x180 px):** Desenha as 500 amostras normalizadas float32 com a marcação em linha tracejada do centro conhecido (índice 250).
- **Caixa de Previsão Experimental:** Exibe a classe prevista e o maior score.
- **Gráfico de Barras Softmax (`CLASS_ORDER = ["NORM", "SVEB", "VEB", "F"]`):** Apresenta as pontuações percentuais para todas as 4 classes ativas.
- **Botão "Executar caso" / "Executar novamente":** Dispara a inferência individual para aquele batimento.

#### C. Painel de Rastreabilidade (`.trace-panel`)
- Exibe o resultado da **última execução**:
  - `Request ID`
  - `Centro` (Registro e amostra)
  - `Origem`
  - `Checkpoint SHA256`
  - `Mensagem de Trilha` (Confirma se houve correspondência ou se a divergência foi preservada).

---

## 3. Resumo das Rotas e Endpoints de API Consumidos

| Frontend | Endpoint API | Método | Finalidade |
| :--- | :--- | :--- | :--- |
| **noninferential** | `http://127.0.0.1:8000/ecg/validate` | `POST` | Envia contrato JSON para registro e validação de limite técnico. |
| **controlled-demo** | `http://127.0.0.1:8001/controlled-demo/health` | `GET` | Checa integridade e saúde da API controlada. |
| **controlled-demo** | `http://127.0.0.1:8001/controlled-demo/readiness` | `GET` | Verifica se a API está pronta e confirma que Gate C é `not_achieved`. |
| **controlled-demo** | `http://127.0.0.1:8001/controlled-demo/samples` | `GET` | Obtém o catálogo com as 4 amostras congeladas. |
| **controlled-demo** | `http://127.0.0.1:8001/controlled-demo/infer` | `POST` | Envia o ID da amostra congelada e o aceite `acknowledge_controlled_demo: true` para inferência. |
