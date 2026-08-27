# Frontend — Projeto de Redes Neurais e Testes de Qualidade

Este repositório contém a documentação técnica, mapeamentos de interface, relatórios de acessibilidade e evidências referentes ao desenvolvimento e auditoria de **Frontend e Testes de Qualidade** do projeto de processamento e visualização de ECG.

---

## 🗺️ Como Navegar no Repositório

Toda a produção e entregas de testes e interface estão concentradas na pasta **`Pedro - Frontend/02-ENTREGAS-DO-ALUNO/`**. Os arquivos de referência originais do sistema permanecem preservados e isolados.

### 📁 Arquivos para Abrir e Consultar (`Pedro - Frontend/02-ENTREGAS-DO-ALUNO/`):

1. 📄 **[`MAPA-DAS-TELAS.md`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/MAPA-DAS-TELAS.md)**
   - Mapeamento completo das telas, botões, campos de formulário, Canvas de sinal de ECG e rotas de API dos protótipos `PROTOTYPE-002` (`noninferential`) e `PROTOTYPE-003` (`controlled-demo`).

2. 📄 **[`CHECKLIST-FRONTEND.md`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/CHECKLIST-FRONTEND.md)**
   - Registros de auditoria funcional, validação de schema de contrato JSON, protocolo Web Serial, política *fail-closed* e controle do status de Gate C.

3. 📄 **[`RELATORIO-RESPONSIVIDADE-ACESSIBILIDADE.md`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/RELATORIO-RESPONSIVIDADE-ACESSIBILIDADE.md)**
   - Avaliação técnica de acessibilidade (WCAG 2.1 AA), contraste de cores (> 7:1), navegação por teclado (`Tab`), suporte a leitores de tela e responsividade para dispositivos móveis.

4. 📄 **[`INSTRUCOES-FRONTEND.md`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/INSTRUCOES-FRONTEND.md)**
   - Guia de execução local do servidor estático e comandos para execução das suítes de testes automatizados.

5. 📄 **[`exemplo_contrato_ecg.json`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/exemplo_contrato_ecg.json)**
   - Exemplo válido de arquivo de contrato JSON (`PROTOTYPE-002-NI-1`) com 204 amostras do sinal ECG para testes de upload na interface.

6. 📂 **[`EVIDENCIAS-TELAS/`](./Pedro%20-%20Frontend/02-ENTREGAS-DO-ALUNO/EVIDENCIAS-TELAS/)**
   - Pasta destinada ao armazenamento de evidências visuais e capturas de tela dos testes executados.

---

## 🚀 Como Rodar o Projeto Localmente

Para visualizar e testar as interfaces em seu navegador:

```bash
# Iniciar o servidor HTTP local na porta 3000
npx http-server "Pedro - Frontend/99-REFERENCIAS/frontend" -p 3000
```

Endereços no navegador:
- **Visualização Não Inferencial:** [http://127.0.0.1:3000/noninferential/index.html](http://127.0.0.1:3000/noninferential/index.html)
- **Demonstração Controlada:** [http://127.0.0.1:3000/controlled-demo/index.html](http://127.0.0.1:3000/controlled-demo/index.html)

---

## 👤 Autor e Identificação

- **Usuário GitHub:** `PeterDzn`
- **E-mail:** `peterdzn13@gmail.com`
- **Repositório:** `Frontend-Projeto_Redes_Neurais`
