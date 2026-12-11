<p align="center">
  <img src="imagens_doc/social-preview.png" alt="Chat Captura IPED" width="640" />
</p>

# Chat Captura IPED

Plugin/customização em Java para o **IPED 4.3.1** que captura intervalos de mensagens de chats no viewer HTML, gerando pacote offline auditável (`html-message-v1`) acompanhado pelo **Verificador de Integridade** criptográfico independente (JAR Java 8+ e executável Windows x64 autocontido).

- **Versão atual do plugin:** `2.9.5` (estável / `main`)
- **Verificador de Integridade:** `1.6.2`
- **Compatibilidade alvo:** IPED `4.3.1` oficial (Java 11+) | Launcher EXE com runtime `.NET 10.0.15`
- **Build reproduzível auditável (Windows / Linux / macOS):** [`build-reproducible.ps1`](build-reproducible.ps1)
- **Licença e Direitos Autorais:** `Copyright (C) 2026 iagobusca` — [GNU General Public License v3.0 (GPLv3)](LICENSE) ([NOTICE](NOTICE))

---

## Demonstração do Resultado e Verificador de Integridade

Os fluxos abaixo foram divididos em animações curtas para facilitar a visualização e revisão de cada etapa:

1. **Abertura offline no navegador (`index.html`, `whatsapp.html` e modal de anexos):**

![1. Abertura offline da captura no navegador](imagens_doc/edit/resultado_1_navegador.gif)

2. **Verificador de Integridade (`Integridade Local`) gerando e copiando o histórico:**

![2. Verificador de Integridade gerando o histórico](imagens_doc/edit/resultado_2_verificador_historico.gif)

3. **Conferência pelo relatório HTML (`integridade.html`):**

![3. Conferência pelo verificador HTML](imagens_doc/edit/resultado_3_verificador_html.gif)

4. **Conferência pelo executável (`integridade-verifier.exe` em `Integridade Público`):**

![4. Conferência pelo verificador executável](imagens_doc/edit/resultado_4_verificador_executavel.gif)

Veja também o fluxo da **Auditoria de Origem** (`v2.8.11-beta` / **Verificador `1.5.9`**) conferindo a extração Avilla (`Hashs.txt`, `Hashs.avilla`, `report.pdf`, `msgstore.db`) contra as capturas geradas:

1. **Seleção da pasta de origem Avilla e validação prévia:**

![Auditoria de Origem — Parte 1: Seleção e validação da pasta Avilla](imagens_doc/edit/resultado_Auditoria_origem_1_selecao.gif)

2. **Execução das etapas (`1/9..9/9`), resultado `VÁLIDO` e geração de `auditoria-origem.txt`:**

![Auditoria de Origem — Parte 2: Execução e resultado final](imagens_doc/edit/resultado_Auditoria_origem_2_resultado.gif)

> **Cadeia de confiança (Auditoria de Origem e Verificação Offline):** Antes de executar o `integridade-verifier.exe` ou `integridade-verifier.jar` distribuído dentro de uma pasta de captura (evidência), o auditor **DEVE conferir o hash SHA-256 do verificador** contra o valor oficial publicado no GitHub / [CHECKSUMS.md](CHECKSUMS.md). O driver SQLite oficial (`sqlite-jdbc-3.41.2.2.jar`, SHA-256 pinado `0CDAB410...`) está embutido diretamente no binário do verificador (nenhum `.jar` externo é buscado ou carregado de pastas de evidência), garantindo confiança por transitividade.

Para instruções ilustradas passo a passo de instalação, captura, notas, censura e auditoria, consulte o guia completo em [GUIA_DE_USO.md](GUIA_DE_USO.md).

<p align="center">
  <a href="GUIA_DE_USO.md"><kbd>&nbsp;&nbsp;&nbsp;<b>📖 Abrir Guia de Uso Completo — Passo a Passo com Imagens (GUIA_DE_USO.md)</b>&nbsp;&nbsp;&nbsp;</kbd></a>
</p>

---

## Sobre o Projeto

Este repositório mantém o código-fonte, os testes automatizados, o compilador determinístico e o pacote instalador para aplicar a extensão do `HtmlLinkViewer` sobre uma instalação oficial do **IPED 4.3.1** sem exigir recompilação do IPED base:

- **Formato padrão `html-message-v1`:** captura determinística por intervalo DOM de mensagens e anexos recuperados diretamente do caso, tema offline preservado, CSP estrita, modal offline seguro (imagem, áudio, vídeo, PDF e documentos) e tolerância a anexos excedentes ou indisponíveis sem abortar a captura.
- **Laudo Técnico / Cadeia de Custódia (`laudo/`, novidade na `2.8.11-beta`):** janela modal pré-preenchida exibida após o aviso do verificador em **Start** e **Re-Extrair** (e acessível via botão **"Dados do Laudo..."**), registrando identificação do dispositivo, ferramenta/parâmetros do IPED, hashes SHA-256 originais e exportados, passo a passo cronológico e cadeia de custódia (`Quem coletou`, `Quem analisou`, `Quando`, `Onde` e seletor `[Pasta, Mídia lacrada, Custom]`). Copia e verifica bit-a-bit o `report.pdf` de origem para `laudo/report-origem.pdf` quando presente, gera `laudo/report-plugin.pdf` via Apache PDFBox 2.0.27 (com opção de PDF unificado `laudo/report-completo-unificado.pdf`), `laudo/laudo-tecnico.html` offline e log encadeado anti-adulteração (`laudo/registro-capturas.jsonl` + `.log`) com `INALTERADO_OK` e detecção de `ADICIONADO`/`DELETADO captura`.
- **Verificador de Integridade `1.5.9`:** utilitário independente para auditoria offline (**Integridade Local**), comparação contra referências externas ou histórico público anonimizado `CAPTURA|*-YYYYMMDD-HHMMSS` (**Integridade Público**) e **Auditoria de Origem** (`--audit-origin` / botão **Auditoria de origem...**) confrontando `origin-binding.json` com a pasta Avilla (`Hashs.txt` UTF-16LE, `report.pdf`, `msgstore.db`), caso IPED pai (`Lista de Arquivos.csv`), anexos, mídias embutidas no HTML e validação fail-closed de `laudo/report-origem.pdf`, ignorando `laudo/` na descoberta de capturas sem alterar o `rootHash`.
- **Allowlist exclusiva de segurança:** o plugin `2.8.11-beta` (`VerifierIntegrity.java`) e o instalador `instalar_captura_chat_zap.bat` aceitam exclusivamente os binários oficiais da série `1.5.9` (rejeitando versões anteriores), além de aplicar `html.disable=true` em renderizadores Swing e limpeza determinística de WebView/OpenCV/executores em `dispose()`.
- **Por que o instalador substitui `iped-viewers-impl-4.3.1.jar`:** no IPED `4.3.1` (`ViewerController.java` e `Bootstrap.java`), os visualizadores interativos são instanciados diretamente no código sem SPI (`ServiceLoader`) para viewers, e `lib/*` antecede `plugins/*` no classpath. O instalador cria backup automático da versão original e injeta apenas o necessário preservando `MultiViewer` e `org/opencv/**`.

---

## Como Instalar

> Antes de executar o instalador, confira o hash SHA-256 do ZIP baixado com os valores publicados em [CHECKSUMS.md](CHECKSUMS.md). O instalador `.bat` também valida todos os hashes dos arquivos extraídos antes de copiar para o IPED.

1. Feche completamente o IPED (para liberar os arquivos `.jar` em uso).
2. Baixe o pacote completo `instalador-chat-captura-IPED-2.8.12-beta-verificador-1.5.10.zip` na página de **Releases** e extraia em uma pasta local.
3. Execute `instalar_captura_chat_zap/instalar_captura_chat_zap.bat`.
4. Reabra o IPED e abra uma conversa do WhatsApp no viewer HTML.

### O que o instalador faz

1. Confere os SHA-256 do fat-JAR do plugin (`2.8.12-beta`), do Verificador JAR/EXE (`1.5.10`) e valida a integridade das classes e bundles do JAR com `validate-plugin-jar.ps1`.
2. Cria backups com carimbo de data/hora (`*.bak-YYYYMMDD-HHMMSS`) de `lib\iped-viewers-impl-4.3.1.jar`, `lib\json-20250517.jar`, `opencv_java4120.dll`, bundles de localização e eventuais verificadores existentes.
3. Substitui `lib\iped-viewers-impl-4.3.1.jar` pelo fat-JAR `2.8.12-beta` (que já embute `org/opencv/**`), atualiza `lib\json-20250517.jar` com os bytes de `org.json` `20260719` mantendo a compatibilidade com o `Class-Path` do IPED (removendo cópias duplicadas em `lib\`) e instala `opencv_java4120.dll`.
4. Instala o Verificador de Integridade `1.5.10` (`.jar` e `.exe`) em `<IPED>\verificador-integridade\` e sincroniza as traduções de interface via `install-localization.ps1`.

---

## Artefatos e SHA-256 (`v2.8.12-beta` / Verificador `1.5.10`)

| Artefato | Tamanho (bytes) | SHA-256 | Finalidade |
| --- | ---: | --- | --- |
| `instalador-chat-captura-IPED-2.8.12-beta-verificador-1.5.10.zip` | `120396835` | `3ABB3DAF97E72C02FCC50EA56F326754D2F00EA8E9150D21E4E478F53F1EA90F` | Instalador completo (plugin `2.8.12-beta`, OpenCV, dependências, scripts e Verificador `1.5.10`) |
| `iped-viewers-impl-4.3.1-2.8.12-beta.jar` | `1663380` | `83FED2F39B3268B7744F48D61A74B881FB16B79650BD7495B85EDA90D90904F9` | Fat-JAR do plugin (`Implementation-Version: 2.8.12-beta`; mesmo binário de `iped-viewers-impl-4.3.1.jar`) |
| `integridade-verifier-1.5.10.jar` | `13058749` | `09D7166AE5EF62C63E6888B392D12C67A6457861974B2677352FE4D65520DE30` | Verificador independente Java 8+ (`SELF_TEST_OK 1.5.10`) |
| `integridade-verifier-1.5.10.exe` | `90585692` | `8C34C3E1E744BE108E5EE0D28010C053FF35166F5E7D119B1AE0E745E79082AC` | Verificador Windows x64 autocontido com runtime Java + `.NET 10.0.15` |

- Hashes detalhados e histórico: [CHECKSUMS.md](CHECKSUMS.md) | [versao_hash.md](versao_hash.md)
- Notas de lançamento e histórico de alterações: [RELEASE_NOTES.md](RELEASE_NOTES.md) | [CHANGELOG.md](CHANGELOG.md)
- Documentação técnica e especificação consolidada: [doc.md](doc.md) | [espec.md](espec.md) | [verificador-integridade/README.md](verificador-integridade/README.md)

---

## Compilação Determinística e Auditoria Bit a Bit

Qualquer auditor em **Windows**, **Linux** ou **macOS** pode baixar o código-fonte da tag `v2.8.11-beta` e recompilar os artefatos com os mesmos hashes SHA-256 exatos usando [`build-reproducible.ps1`](build-reproducible.ps1) (PowerShell 7+ / `pwsh` ou Windows PowerShell 5.1):

```powershell
pwsh -NoProfile -File ./build-reproducible.ps1 -DownloadDeps -PinTemurin -VerifyReproducibility -RunTests
```

- **Windows (`-Target auto` -> `full`):** gera `integridade-verifier.jar`, `iped-viewers-impl-4.3.1.jar`, `integridade-verifier.exe` e o ZIP instalador completo, compilando duas vezes e comprovando igualdade bit a bit (`REPRODUCIBLE_BUILD_VERIFIED=PASS`).
- **Linux / macOS (`-Target auto` -> `jar-only`):** gera e valida deterministicamente `integridade-verifier.jar`, `iped-viewers-impl-4.3.1.jar` e o pacote portátil de JARs usando exatamente o mesmo `Temurin JDK 21.0.13+9`, `OpenJFX 21.0.5` e `IPED 4.3.1` oficial verificados por SHA-256.

---

## Principais Recursos e Uso no IPED

1. **Captura por intervalo (`html-message-v1`):** no viewer HTML de uma conversa WhatsApp, clique com o botão direito para marcar a mensagem inicial e a mensagem final, informe a pasta de destino e clique em **Start** (separadores de data como início resolvem automaticamente para a próxima mensagem).
2. **Notas e Links por mensagem:** marque trechos com anotações do analista e/ou vincule outras conversas do caso em uma janela auxiliar com captura própria; todas as anotações são marcadas como `"notOriginalEvidence": true` em `anotacoes.json` sem modificar o caso original.
3. **Pesquisa no chat e no HTML offline:** busca textual normalizada (sem acentos/maiúsculas) em todo o chat carregado dentro do IPED e busca por conteúdo nos relatórios offline gerados.
4. **Censura visual por imagem de referência:** compare miniaturas com uma pasta de referência (similaridade `50%` / `75%` / `90%` e intensidade `20%` / `30%` / `60%` / `90%`). Em `html-message-v1`, a supressão visual de apresentação usa CSS (`filter: blur(...)` + aviso visual), mantendo os bytes originais íntegros em `attachments/` e fora da fórmula de hash público das mensagens.
5. **Re-Extrair e migração de capturas legadas:** refaça capturas existentes com reconciliação por mensagem (descartando regravação quando nada mudou) ou migre capturas PNG antigas (`version: 1`) de forma transacional para `html-message-v1`, com opção **Limpar registros e criar como nova captura**.
6. **Auditoria de Origem (opcional na captura) e Verificador `1.6.0`:** ao informar **Origem Avilla (opcional)** e/ou **Caso IPED pai (opcional)** no painel de captura, o plugin vincula `origin-binding.json` (lendo `report.pdf` via PDFBox, `Hashs.txt` UTF-16LE, `Lista de Arquivos.csv` do caso pai, cópia temporária read-only N3 do `msgstore.db` e registro explícito de eventual lacuna pós-`.tar` sem alterar `captureRootHash` nem capturas legadas). Na tela inicial do Verificador (`integridade-verifier.exe` ou `java -jar integridade-verifier.jar`), escolha **Integridade Local**, **Integridade Público** (`historico-capturas.txt` original ou público anonimizado `CAPTURA|*`) ou **Auditoria de origem...** (para selecionar **Pasta de origem**, **Pasta do caso (opcional)**, executar **Validar Auditoria**, ler/copiar o conteúdo e gerar **`Auditoria_relatorio.htm`** em **Exportar Auditoria**; ou via CLI `--audit-origin`, gravando `integridade/auditoria-origem.txt`).

### Principais arquivos gerados (`html-message-v1`)

- Na pasta da captura: `whatsapp.html`, `messages.json`, `manifest.json`, `integridade.json`, `attachments/` e, quando aplicável, `origin-binding.json`, `anotacoes.json`, `message-reconciliation.json`, `migration.json` e `legacy-annotations.json`.
- Na raiz da saída: `capturas-index.json`, `index.html`, `relatorio.htm`, `integridade/auditoria-origem.txt` / `Auditoria_relatorio.htm` (quando executada/exportada a Auditoria de Origem) e cópias verificadas do Verificador de Integridade.

---

## Estrutura do Repositório

```text
chat-captura IPED/
  LICENSE
  NOTICE
  README.md
  GUIA_DE_USO.md
  CHANGELOG.md
  CHECKSUMS.md
  RELEASE_NOTES.md
  versao_hash.md
  doc.md
  espec.md
  LEIA-ME.txt
  build-reproducible.ps1
  src/iped/viewers/              # Codigo-fonte do plugin (20 classes Java)
  tests/iped/viewers/            # Testes unitarios Java, integridade e OpenCV
  teste_antes_de_aplicar/        # Suites Python/PowerShell/Java e contratos de integridade
  instalar_captura_chat_zap/     # Instalador .bat, validate-plugin-jar.ps1, dependencias, bundles e JAR compilado
  verificador-integridade/       # Codigo-fonte Java 8, launcher .NET 10 win-x64, testes e binarios
  .github/workflows/             # Pipeline oficial de release no GitHub Actions (com atestado Sigstore)
  .gitea/                        # Workflows e scripts para GiteaRunner (release, cut-release 1-click e deploy local)
```

---

## Licença e Direitos Autorais (GNU GPLv3 — Seção 5(a))

- **Copyright (C) 2026 `iagobusca`**
- Este projeto é distribuído sob os termos da licença **GNU General Public License v3.0 (GPLv3)** — consulte o arquivo [`LICENSE`](LICENSE) para o texto integral.
- **Aviso de modificação (GPLv3 Seção 5(a)):** este trabalho deriva e estende o componente `iped-viewers-impl` do [IPED 4.3.1](https://github.com/sepinf-inc/IPED) (licenciado originalmente sob GNU GPLv3 pelos autores do IPED / SEPINF), modificado e ampliado por **`iagobusca`** entre **2026-10-31 e 2026-11-17** (captura `html-message-v1`, auditoria de origem `origin-binding.json`, anotações/links, busca no chat, censura por similaridade, Re-Extrair/migração transacional, allowlists e Verificador de Integridade independente). Consulte [`NOTICE`](NOTICE) para a relação completa de arquivos modificados/criados e datas.
