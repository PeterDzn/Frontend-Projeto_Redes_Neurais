# Instruções de Execução do Frontend — Pedro (Frontend)

Este guia explica como executar, visualizar e testar os frontends `noninferential` e `controlled-demo`.

---

## 1. Pré-requisitos
- Node.js (versão 18 ou superior) ou qualquer servidor HTTP estático (Python `http.server`, VS Code Live Server, etc.).
- Navegador moderno com suporte a HTML5 Canvas e Web Serial (Google Chrome / Microsoft Edge recomendados para Web Serial).

---

## 2. Como Rodar Localmente (Via Node.js)

### Opção A: Servidor HTTP Simples
Na pasta do projeto, você pode subir o servidor estático rodando:
```bash
npx http-server "Pedro - Frontend/99-REFERENCIAS/frontend" -p 3000
```

### Opção B: Servidor Node.js Nativo
Se preferir usar o script de apoio:
```bash
node server.js
```

Após iniciar o servidor, acesse as URLs:
- **Visualização Não Inferencial:** `http://127.0.0.1:3000/noninferential/index.html`
- **Demonstração Controlada:** `http://127.0.0.1:3000/controlled-demo/index.html`

---

## 3. Como Executar os Testes Automatizados

Para rodar a suíte de testes de fronteira do frontend usando o Python da máquina:
```bash
python -m unittest "Pedro - Testes-Qualidade/99-REFERENCIAS/tests/test_noninferential_frontend.py"
python -m unittest "Pedro - Testes-Qualidade/99-REFERENCIAS/tests/test_controlled_demo_stage6_frontend.py"
```

---

## 4. Guia de Teste Manual

### A. Testando `noninferential`
1. Abra `http://127.0.0.1:3000/noninferential/index.html`.
2. Clique em **"Carregar contrato JSON"** e selecione um arquivo de contrato técnico de ECG.
3. Observe a renderização do sinal no Canvas ciano e a atualização dos metadados.
4. Clique em **"Validar e registrar"**.
5. Verifique a resposta da API: o status deve indicar `DETECTOR_NOT_VALIDATED` e a mensagem deve confirmar que o Gate C não foi atingido.

### B. Testando `controlled-demo`
1. Abra `http://127.0.0.1:3000/controlled-demo/index.html`.
2. Verifique se os 4 cards das amostras congeladas foram carregados na tela.
3. Clique no botão **"Executar demonstração completa"**.
4. Observe as barras de pontuação Softmax sendo preenchidas para cada classe (`NORM`, `SVEB`, `VEB`, `F`).
5. Confira os badges de **Correspondência** e **Divergência** e o painel de rastreabilidade na parte inferior.
