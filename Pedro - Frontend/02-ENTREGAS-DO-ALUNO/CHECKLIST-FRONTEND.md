# Checklist Frontend — Pedro (Frontend)

Este documento contém o checklist abrangente de validação comportamental e funcional para os frontends de referência `noninferential` e `controlled-demo`, atualizado com o histórico de auditoria técnica.

---

## 📋 Registros de Auditoria e Testes Realizados

- **Data da Auditoria:** 27/08/2026
- **Passos Concluídos:** 
  - **Passo 1:** Leitura e verificação de integridade dos arquivos e execução de testes automatizados (`test_noninferential_frontend.py` com 6/6 testes `OK`).
  - **Passo 2:** Mapeamento de telas, botões, rotas e componentes (`MAPA-DAS-TELAS.md`).
  - **Passo 3:** Auditoria de carregamento, erros de API (modo offline/falha), ausência de dados (empty states) e responsividade mobile (`step3_audit.py` com 4/4 testes `OK`).
- **Arquivos de Teste Criados:**
  - `Pedro - Frontend/02-ENTREGAS-DO-ALUNO/exemplo_contrato_ecg.json` (Contrato de teste com 204 amostras do sinal MLII).

---

## 1. Interface Noninferential (`PROTOTYPE-002`)

### A. Carregamento e Estados Iniciais
- [x] **Estado Inicial:** Exibe o aviso de protótipo experimental e a mensagem de abstenção.
- [x] **Metadados:** Exibe "Sem dados" na tabela de metadados antes de qualquer arquivo ser carregado.
- [x] **Canvas:** Renderiza a grade técnica limpa antes de carregar amostras.
- [x] **Botão de Validação:** Permanece desabilitado (`disabled`) até a presença de um contrato válido.

### B. Carregamento por Arquivo JSON
- [x] **Rejeição de Arquivos Inválidos:** Trata arquivos não-JSON ou com JSON malformado exibindo mensagem de erro clara.
- [x] **Validação do Schema de Contrato:** Exige a versão de contrato `PROTOTYPE-002-NI-1` e rejeita versões incompatíveis.
- [x] **Verificação do Array de Sinal:** Garante que o campo `signal` seja um array válido.
- [x] **Visualização:** Atualiza o Canvas com o traçado de ciano e exibe o número total de amostras e tempo em segundos.

### C. Conexão Web Serial
- [x] **Detecção de Web Serial:** Trata navegadores incompatíveis exibindo mensagem de erro amigável.
- [x] **Ordem do Protocolo:** Exige mensagem do tipo `metadata` antes de receber amostras (`sample`).
- [x] **Checagem de Continuidade:** Detecta falhas de índice (`Descontinuidade serial`) caso uma amostra seja perdida.
- [x] **Limite de Buffer:** Interrompe a aquisição e lança aviso ao atingir o limite de 3.600 amostras.

### D. Integração de Validação com a API (`/ecg/validate`)
- [x] **Comunicação Ativa:** Realiza requisição `POST` com os dados do contrato ativo.
- [x] **Tratamento de Sucesso (Fail-Closed):** Exibe o código `DETECTOR_NOT_VALIDATED` e a mensagem de que o Gate C não foi atingido.
- [x] **Tratamento de Erro de API (Offline/Falha):** Em caso de falha de rede ou API fora do ar, exibe estado "Falha de comunicação" e código `API_UNAVAILABLE`, sem quebrar a aplicação.
- [x] **Isolamento de Segurança:** Não chama rotas de inferência `/predict` ou `/exams` sob nenhuma hipótese.

---

## 2. Interface Controlled Demo (`PROTOTYPE-003`)

### A. Carregamento e Verificação de Prontidão
- [x] **Checagem da API:** Realiza chamadas para `/controlled-demo/health`, `/controlled-demo/readiness` e `/controlled-demo/samples`.
- [x] **Garantia de Gate C:** Valida se a resposta da API confirma `gate_c_status == "not_achieved"`.
- [x] **Carregamento dos 4 Cards:** Renderiza exatamente as 4 amostras congeladas sem autorizar seleção de arquivo externo ou entrada de sinal livre.

### B. Execução de Inferência Controlada (`/controlled-demo/infer`)
- [x] **Aceite do Termo Controlado:** Envia obrigatoriamente `acknowledge_controlled_demo: true` no payload.
- [x] **Execução Individual:** Permite disparar cada um dos 4 casos individualmente.
- [x] **Execução Completa:** O botão "Executar demonstração completa" roda os 4 casos sequencialmente e atualiza a contagem ("4 de 4 executadas").
- [x] **Apresentação de Divergências:** Exibe explicitamente badges e mensagens diferenciando "Correspondência" e "Divergência" (sem ocultar classificações discordantes da referência).
- [x] **Pontuações Softmax:** Renderiza as barras percentuais para todas as 4 classes (`NORM`, `SVEB`, `VEB`, `F`).

### C. Rastreabilidade e Trilha Auditável
- [x] **Atualização do Painel de Trilha:** Atualiza `Request ID`, `Centro` (registro e amostra), `Origem` e `Checkpoint SHA256` a cada execução.
- [x] **Mensagem de Trilha Auditável:** Confirma se a referência e a previsão coincidem ou se a divergência foi preservada.
