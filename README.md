<div align="center">
  <img src="./assets/hero-banner.svg" alt="Geovane Santiago — Engenharia de Software orientada a Confiabilidade, Precisão Transacional e Segurança" width="100%" />

  <br />

  <p>
    <a href="https://geovanesantiago789.github.io/janela-certa/">
      <img src="https://img.shields.io/badge/Live%20App-Janela%20Certa%20(Testar%20no%20Navegador)-10B981?style=for-the-badge&logo=githubpages&logoColor=white" alt="Testar Janela Certa Ao Vivo" />
    </a>
    &nbsp;
    <a href="https://geovanesantiago789.github.io/finops-reconcile-cli/">
      <img src="https://img.shields.io/badge/Live%20Report-Auditoria%20FinOps%20HTML-0EA5E9?style=for-the-badge&logo=databricks&logoColor=white" alt="Ver Relatório Executivo FinOps Ao Vivo" />
    </a>
    &nbsp;
    <a href="https://www.linkedin.com/in/geovane-santiago-dev/">
      <img src="https://img.shields.io/badge/LinkedIn-geovane--santiago--dev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Conectar no LinkedIn" />
    </a>
    &nbsp;
    <a href="mailto:geovanesantiago789@gmail.com">
      <img src="https://img.shields.io/badge/Contato-geovanesantiago789%40gmail.com-6366F1?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar E-mail" />
    </a>
  </p>
</div>

---

### Por que explorar este portfólio? *(Em 20 segundos para Recrutadores & Tech Leads)*

Em vez de CRUDs genéricos, cada projeto deste GitHub foi desenhado para eliminar **falhas reais de produção que custam receita, disponibilidade ou segurança**: cobranças duplicadas em retentativas de rede, corrida concorrente pelo último item em estoque, *webhooks* falsificados ou vulneráveis a SSRF, vazamento silencioso de taxas MDR em gateways de pagamento e resposta desorganizada a incidentes críticos.

Sou estudante de **Análise e Desenvolvimento de Sistemas** com foco prático em **Engenharia Backend, Sistemas Confiáveis, Automação Financeira (FinOps) e Aplicações Full-Stack** em **Python 3.12+** e **Node.js 24**. Todos os repositórios de software possuem **testes automatizados, análise de segurança e pipelines reais de CI no GitHub Actions**.

<details>
  <summary>🌐 <b>For International Recruiters &amp; Engineering Managers (Read in English)</b></summary>
  <br />
  <blockquote>
    <p><b>Software Engineering focused on Transactional Integrity, Applied Security &amp; Operational Reliability.</b></p>
    <p>Rather than tutorial clones, every repository in my portfolio addresses production failure modes where bugs cost real money or uptime: idempotent webhook delivery with exponential backoff &amp; DLQ, race-safe multi-SKU inventory reservations under concurrent load, zero-float financial reconciliation (<code>Decimal ROUND_HALF_EVEN</code> &amp; integer-cent accounting), OWASP defenses (constant-time <code>HMAC-SHA256</code>, active SSRF filtering, strict Zero-CDN CSP, CSV formula-injection neutralization), and Google SRE multi-window SLO burn-rate intelligence.</p>
    <p><b>Core Stack:</b> Python 3.12+ (FastAPI, SQLAlchemy 2.0, Pydantic v2, Typer, Rich, Pytest, Ruff/Bandit) and Node.js 24 Native Runtime (Zero-Dependency HTTP, <code>node:sqlite</code> WAL, atomic file locks, ES Modules, <code>node:test</code>).</p>
  </blockquote>
</details>

---

### DNA de Engenharia Aplicado

<div align="center">
  <img src="./assets/engineering-dna.svg" alt="4 Pilares de Engenharia: Resiliência, AppSec & OWASP, FinOps & Dados, SRE & Qualidade" width="100%" />
</div>

---

### Roteiro Rápido por Perfil de Vaga *(Qual repositório abrir primeiro?)*

| Se você recruta para... | Comece por estes projetos | Prova técnica imediata | Status CI / Demo |
| :--- | :--- | :--- | :--- |
| **Backend / APIs / Pagamentos** | [**webhook-sentinel-api**](https://github.com/geovanesantiago789/webhook-sentinel-api)<br/>[**estoque-seguro**](https://github.com/geovanesantiago789/estoque-seguro) | `HMAC-SHA256` Anti-Replay, `Idempotency-Key`, Backoff + DLQ, Anti-SSRF e disputa concorrente `12x` em `SQLite WAL` | [![CI](https://github.com/geovanesantiago789/webhook-sentinel-api/actions/workflows/ci.yml/badge.svg)](https://github.com/geovanesantiago789/webhook-sentinel-api/actions/workflows/ci.yml)<br/>[![CI](https://github.com/geovanesantiago789/estoque-seguro/actions/workflows/ci.yml/badge.svg)](https://github.com/geovanesantiago789/estoque-seguro/actions/workflows/ci.yml) |
| **Full-Stack / SRE / Plataforma** | [**incident-command-hub**](https://github.com/geovanesantiago789/incident-command-hub)<br/>[**janela-certa**](https://github.com/geovanesantiago789/janela-certa) | Motor Google SRE Burn-Rate (`6x`/`14.4x`), MTTA/MTTR + Postmortem `.md`, SPA Zero-CDN sob `Strict CSP` e acessibilidade ARIA | [![CI](https://github.com/geovanesantiago789/incident-command-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/geovanesantiago789/incident-command-hub/actions/workflows/ci.yml)<br/>[**Abrir App Live ↗**](https://geovanesantiago789.github.io/janela-certa/) |
| **FinOps / Dados / Automação** | [**finops-reconcile-cli**](https://github.com/geovanesantiago789/finops-reconcile-cli)<br/>[**concilia**](https://github.com/geovanesantiago789/concilia) | Conciliação ERP × Gateway sem `float` (`Decimal` / centavos), auditoria MDR & SLA `D+N`, outliers `MAD Z-Score` e lock atômico | [![CI](https://github.com/geovanesantiago789/finops-reconcile-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/geovanesantiago789/finops-reconcile-cli/actions/workflows/ci.yml)<br/>[**Ver Relatório Live ↗**](https://geovanesantiago789.github.io/finops-reconcile-cli/) |

---

### Vitrine Técnica dos Projetos Principais

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🛡️ <a href="https://github.com/geovanesantiago789/webhook-sentinel-api">Webhook Sentinel API</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/webhook-sentinel-api/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/webhook-sentinel-api/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="https://img.shields.io/badge/Python%203.12-FastAPI%20%7C%20SQLAlchemy%202-009688" alt="FastAPI" />
      </p>
      <p><b>Problema resolvido:</b> Evita perda de notificações críticas, baixas duplicadas e ataques de <i>spoofing/SSRF</i> em arquiteturas orientadas a eventos.</p>
      <ul>
        <li>Assinatura <code>HMAC-SHA256</code> em tempo constante + janela <b>Anti-Replay</b>.</li>
        <li>Deduplicação transacional via <code>Idempotency-Key</code> + fila <b>Dead Letter (DLQ)</b> com replay manual.</li>
        <li>Bloqueio ativo de SSRF (RFC 1918, loopback e metadata cloud <code>169.254.169.254</code>) + erros <code>RFC 7807</code>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🚨 <a href="https://github.com/geovanesantiago789/incident-command-hub">Incident Command Hub</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/incident-command-hub/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/incident-command-hub/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="https://img.shields.io/badge/Full--Stack-FastAPI%20%2B%20SPA%20SVG-6366F1" alt="Full-Stack SRE" />
      </p>
      <p><b>Problema resolvido:</b> Centraliza detecção de queima de Error Budget, comando de incidentes e geração de Postmortem sem dispersão operacional.</p>
      <ul>
        <li>Motor matemático <b>Google SRE Workbook</b> (limiares <code>6.0x</code> Fast Burn e <code>14.4x</code> Critical Page).</li>
        <li>Máquina de estados estrita com cálculo de <b>MTTA/MTTR</b> e exigência de Causa Raiz (RCA) antes do fechamento.</li>
        <li>Interface Dark/Light Zero-CDN com telemetria SVG operando sob <code>Content-Security-Policy: script-src 'self'</code>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔒 <a href="https://github.com/geovanesantiago789/estoque-seguro">Estoque Seguro</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/estoque-seguro/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/estoque-seguro/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="https://img.shields.io/badge/Node.js%2024-Zero--Deps%20%7C%20SQLite%20WAL-339933" alt="Node 24 SQLite" />
      </p>
      <p><b>Problema resolvido:</b> Impede <i>overselling</i> (estoque negativo) e reservas parciais inconsistentes durante picos simultâneos de checkout.</p>
      <ul>
        <li>Transações atômicas multi-SKU com <code>BEGIN IMMEDIATE</code> e validação de saldo no próprio SQL.</li>
        <li>Testado sob <b>disputa concorrente de 12 requisições simultâneas</b> pelo último saldo disponível.</li>
        <li>100% módulos nativos do Node.js 24, proteção contra abuso em <i>chunked streams</i> (<code>413</code>) e <code>Idempotency-Key</code>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📊 <a href="https://github.com/geovanesantiago789/finops-reconcile-cli">FinOps Reconcile CLI</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/finops-reconcile-cli/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/finops-reconcile-cli/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <a href="https://geovanesantiago789.github.io/finops-reconcile-cli/"><img src="https://img.shields.io/badge/Demo-Relat%C3%B3rio%20HTML%20Live-0EA5E9" alt="Live HTML Report" /></a>
      </p>
      <p><b>Problema resolvido:</b> Automatiza auditoria entre razão ERP e liquidações de adquirentes (PIX, Crédito, Débito), expondo perdas financeiras ocultas.</p>
      <ul>
        <li>Zero ponto flutuante: aritmética exata com <code>decimal.Decimal</code> e <i>Banker's Rounding</i> (<code>ROUND_HALF_EVEN</code>).</li>
        <li>Detecta 7 classes de anomalia: falta de liquidação, taxa MDR abusiva, violação de SLA <code>D+N</code>, duplicidade e outliers <b>MAD Z-Score</b>.</li>
        <li>Exporta relatórios HTML (XSS-safe), CSV (protegido contra <i>OWASP Formula Injection</i>) e JSON com <code>--fail-on-critical</code>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🗓️ <a href="https://github.com/geovanesantiago789/janela-certa">Janela Certa</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/janela-certa/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/janela-certa/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <a href="https://geovanesantiago789.github.io/janela-certa/"><img src="https://img.shields.io/badge/Demo-Testar%20App%20Ao%20Vivo-10B981" alt="Live App" /></a>
      </p>
      <p><b>Problema resolvido:</b> Distribui ordens de manutenção entre múltiplas equipes respeitando janela de liberação, prioridade, SLA e capacidade do turno.</p>
      <ul>
        <li>Algoritmo determinístico de alocação que diferencia atraso de SLA, estouro de janela e gargalo de capacidade.</li>
        <li>Interface web acessível (ARIA live regions, navegação por teclado, restauração de foco) + exportação CSV segura.</li>
        <li>Servidor Node.js 24 Zero-Dependency com bloqueio de <i>path traversal</i> e cabeçalhos CSP estritos.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/geovanesantiago789/concilia">Concilia</a></h4>
      <p>
        <a href="https://github.com/geovanesantiago789/concilia/actions/workflows/ci.yml"><img src="https://github.com/geovanesantiago789/concilia/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="https://img.shields.io/badge/Node.js%2024-CLI%20Zero--Deps%20%7C%20Atomic%20Lock-339933" alt="Node 24 CLI" />
      </p>
      <p><b>Problema resolvido:</b> Concilia lotes CSV de pedidos e liquidações em ambientes de pipeline onde processos concorrentes não podem corromper artefatos.</p>
      <ul>
        <li>Domínio contábil inteiro em centavos com rastreabilidade exata das linhas de origem e retenção de ambiguidades.</li>
        <li>Publicação atômica coordenada por arquivo de lock exclusivo (<code>.concilia.lock</code>) + renomeação transacional.</li>
        <li>Validação estrita de bytes UTF-8, bloqueio de referências maliciosas e contrato de códigos de saída (<code>0</code>, <code>2</code>, <code>1</code>).</li>
      </ul>
    </td>
  </tr>
</table>

---

### Critério Arquitetural: Ecossistema Tipado vs. Runtime Nativo Zero-Dependency

Uma pergunta comum em entrevistas técnicas é **quando adotar frameworks robustos e quando minimizar dependências externas**. Meu portfólio demonstra domínio prático nos dois espectros:

- **Python 3.12+ (`FastAPI`, `SQLAlchemy 2.0`, `Pydantic v2`, `Typer`, `Rich`, `Ruff/Bandit`):** Escolhido quando contratos OpenAPI 3.1 automáticos, modelagem relacional tipada (`Mapped[]`), aritmética `Decimal` nativa e ergonomia de CLIs analíticas aceleram a entrega sem abrir mão de segurança estática.
- **Node.js 24 Puro (`node:http`, `node:sqlite`, `node:crypto`, `node:fs`, `node:test` — *Zero npm dependencies*):** Escolhido para provar domínio profundo dos fundamentos da plataforma (protocolo HTTP, *streams* em chunks, locks de sistema de arquivos, SQLite em modo WAL e ES Modules no navegador), eliminando superfície de ataque de *supply chain*.
- **Conexão com Indicadores de Negócio:** Além dos sistemas em código, mantenho o repositório complementar [**controle-comercial-excel**](https://github.com/geovanesantiago789/controle-comercial-excel) como registro prático de modelagem de KPIs comerciais e fluxo de caixa para pequenas operações — refletindo minha visão de que software existe para dar clareza e previsibilidade ao negócio.

---

### Padrão de Qualidade & Reprodutibilidade Local

Qualquer avaliador técnico consegue clonar e validar cada projeto em menos de um minuto:
- **Configuração explícita e segura:** `.env.example` documentado com rejeição automática de segredos *placeholder* fracos, versões fixadas (`requirements.txt` / `.node-version`) e zero credenciais hardcoded.
- **Dados determinísticos prontos para teste:** Geradores e *seeds* realistas integrados para inspecionar cenários completos imediatamente após subir a aplicação.
- **Verificação automatizada:** `pytest -v` + `ruff check .` (com regras de segurança *Bandit*) nos projetos Python e `node --test` nativo nos projetos Node.js — espelhados em CI a cada *push*.

---

<div align="center">
  <b>Quer conversar sobre uma oportunidade em Backend, Full-Stack, Dados/FinOps ou Confiabilidade?</b><br />
  Conecte-se comigo no <a href="https://www.linkedin.com/in/geovane-santiago-dev/"><b>LinkedIn (/in/geovane-santiago-dev)</b></a> ou envie um e-mail direto para <a href="mailto:geovanesantiago789@gmail.com"><b>geovanesantiago789@gmail.com</b></a>.
</div>
