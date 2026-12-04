# Relatório de Validação Cruzada — Etapa 2 (Grupo 09)

## 6.1 Identificação

| Item | Valor |
|------|-------|
| Grupo avaliador | Grupo 09 — Sabrina Frazão · Marielle Mar |
| Ferramenta do grupo avaliador | https://github.com/sabrinafrazao/trabalho-seguranca, tag `v1.0-entrega`, commit `387d67e` |
| Grupo avaliado | Diogo Aires de Souza Filho, Keylla Cileny Gomes da Paixão (conforme `docs/RELATORIO_TECNICO.md` do repositório avaliado) |
| Repositório avaliado | https://github.com/Fiogooo/TrabalhoSI |
| Versão avaliada | tag `v1.0-entrega`, commit `38863c5bb37a1ad76c1a89d5dae9ba3ac8907dde` |
| Data da execução | T01–T04 e T08: 02/12/2026 (Sabrina) · T05–T07 e NC-01: 03/12/2026 (Marielle) |

Os testes foram executados sobre a versão entregue, sem alterar o código-fonte avaliado. As evidências estão em [`docs/evidencias/`](evidencias/), separadas por integrante:

- [`sabrina/`](evidencias/sabrina/) (T01–T04 e T08): prints do terminal em [`prints/`](evidencias/sabrina/prints/) e arquivos de teste em [`artefatos/`](evidencias/sabrina/artefatos/).
- [`marielle/`](evidencias/marielle/) (T05–T07 e NC-01): saídas de terminal copiadas em `evidencias_*.txt` e arquivos de teste em [`artefatos/`](evidencias/marielle/artefatos/).

O [`LEIAME.md`](evidencias/LEIAME.md) explica cada arquivo, com o teste em que foi usado e o SHA-256.

## 6.2 Ambiente de testes

Os testes foram executados em dois computadores:

| | T01–T04 e T08 (Sabrina) | T05–T07 e NC-01 (Marielle) |
|---|---|---|
| Sistema operacional | Windows 11 (build 10.0.26300, x64) | Windows (build 10.0.26300) |
| Terminal | Windows PowerShell 5.1 | Windows PowerShell 5.1 |
| Python | 3.14.7, em ambiente virtual (`.venv`) com o `requirements.txt`: `cryptography==50.0.2`, `pytest==9.2.0` | `python` do PATH, fora do ambiente virtual, com a `cryptography` já instalada (versões não registradas na evidência) |

- **Requisito do README:** Python 3.10+, com as dependências do `requirements.txt`.
- **Referências independentes:** OpenSSL 3.5.7 (distribuído com o Git for Windows) e `certutil` (nativo do Windows).
- **Git:** Git for Windows com `core.autocrlf=true`, que é o padrão da instalação.
- **Procedimento:** seção 3 do README para Windows/PowerShell. A sequência foi `.\.venv\Scripts\Activate.ps1` → `python -m pip install -r requirements.txt` → `python seguranca.py --help` → `pytest -v` → execução manual da CLI (`python seguranca.py ...`).
- **Documentos de teste** (textos fictícios, sem dados pessoais):
  - T02, T03 e T08: [`sabrina/artefatos/doc.txt`](evidencias/sabrina/artefatos/doc.txt), SHA-256 `57d7d84e551e6687727fd83e7c85fd4e76dfbef4fdfbd1523e6bbf271a985653`. Nos prints ele aparece como `doc.txt`.
  - T05–T07: [`marielle/artefatos/doc.txt`](evidencias/marielle/artefatos/doc.txt), cópia de `exemplos/certificado_ficticio.txt` da nossa ferramenta, SHA-256 `a100c4f56d1d51e67578a010cd0146785bb167dbbc7546190875a9ad99166518`.
- **Codificação do terminal:** T01–T04 e T08 foram executados num PowerShell padrão, sem `PYTHONUTF8` nem `PYTHONIOENCODING`. `PYTHONUTF8=1` foi usado na contraprova da NC-02 (identificado no print) e na sessão dos T05–T07. Isso afeta só a codificação das mensagens, não os resultados de hash, assinatura e verificação.
- **Observação sobre os T05–T07:** o `Activate.ps1` do ambiente virtual foi bloqueado pela política de execução do PowerShell (`running scripts is disabled on this system`), e os comandos usaram o `python` do PATH, que já tinha a biblioteca `cryptography`. Isso não afeta os resultados, mas o ambiente virtual não estava ativo nessa execução. A mensagem de erro aparece no início da evidência. Nos demais testes, o bloqueio foi contornado com `Set-ExecutionPolicy -Scope Process Bypass`.
- **Ferramenta do avaliador no T08:** a ferramenta do Grupo 09 (`..\trabalho-seguranca\src\seguranca.py`, commit `387d67e`) foi executada com o mesmo Python 3.14.7 e a mesma `cryptography 50.0.2` do ambiente de testes, versão que atende ao requisito dela (`cryptography ≥ 42`).

## 6.3 Testes executados

Estados: **AP** = aprovado, **RE** = reprovado, **BL** = bloqueado.

| ID | Teste | Comando | Esperado | Obtido | Estado | Evidência |
|----|-------|---------|----------|--------|:------:|-----------|
| T01 | Instalar e executar a ferramenta conforme o README | `.\.venv\Scripts\Activate.ps1`; `python -m pip install -r requirements.txt`; `python seguranca.py --help`; `pytest -v` | Execução sem intervenções não documentadas | Dependências instaladas sem erro; o `--help` lista os 5 subcomandos (keygen, hash, check, sign, verify) e a CLI funciona sem intervenção (T02–T08). **Observação:** a suíte `pytest` do grupo avaliado falha no Windows com a configuração padrão (2 aprovados, 25 falhas, 1 pulado). Com `PYTHONUTF8=1`, que não é documentado no README, o resultado é 27 aprovados e 1 pulado. Registrado como **NC-02** | **AP** | [T01_instalacao.png](evidencias/sabrina/prints/T01_instalacao.png) · [T01_pytest_padrao.png](evidencias/sabrina/prints/T01_pytest_padrao.png) · [T01_pytest_utf8.png](evidencias/sabrina/prints/T01_pytest_utf8.png) |
| T02 | Calcular o SHA-256 de um arquivo e comparar com referência independente | `hash doc.txt`; `openssl dgst -sha256 doc.txt`; `certutil -hashfile doc.txt SHA256`; `check doc.txt 57d7d84e…5653` | Hash igual ao das referências; `check` com `OK` | `57d7d84e551e6687727fd83e7c85fd4e76dfbef4fdfbd1523e6bbf271a985653` nas três ferramentas; `OK: O hash SHA-256 corresponde à referência.` | **AP** | [T02_hash.png](evidencias/sabrina/prints/T02_hash.png) |
| T03 | Modificar um arquivo e comparar com o hash original | `copy doc.txt doc_mod.txt` (1º byte trocado no Bloco de Notas); `fc.exe /b doc.txt doc_mod.txt`; `check doc_mod.txt 57d7d84e…5653`; `$LASTEXITCODE` | `DIVERGENTE`, saída 1 | `fc.exe` mostra `00000000: 44 64` (`D` virou `d`, 1 byte); `DIVERGENTE: O hash SHA-256 do documento não corresponde à referência.`, calculado `33731f50…e7d8`, saída 1 | **AP** | [T03_modificacao.png](evidencias/sabrina/prints/T03_modificacao.png) |
| T04 | Gerar par de chaves Ed25519 | `keygen chaves\privA.pem chaves\pubA.pem`; `Get-Content chaves\pubA.pem`; `Get-Content chaves\privA.pem \| Select-String "BEGIN\|END"`; `openssl pkey -pubin -in chaves\pubA.pem -noout -text` | Chaves nos formatos PEM da Etapa 1 (PKCS#8 e SPKI) | `-----BEGIN PRIVATE KEY-----` (PKCS#8 sem senha) e `-----BEGIN PUBLIC KEY-----` (SPKI); o OpenSSL reconhece `ED25519 Public-Key`. O print mostra só o cabeçalho e o rodapé da chave privada | **AP** | [T04_keygen.png](evidencias/sabrina/prints/T04_keygen.png) |
| T05 | Gerar chaves, assinar e verificar o documento original | `keygen chaves\privA.pem chaves\pubA.pem`; `sign doc.txt chaves\privA.pem doc.sig`; `verify doc.txt chaves\pubA.pem doc.sig` | `doc.sig` com 64 bytes; `VALIDA`, saída 0 | `doc.sig` com 64 bytes (`(Get-Item doc.sig).Length` = 64); `VALIDA: A assinatura digital é válida.`, saída 0 | **AP** | [evidencias_T05_T07_marielle.txt](evidencias/marielle/evidencias_T05_T07_marielle.txt) |
| T06 | Verificar um documento alterado em 1 letra | `verify doc_alterado_1letra.txt chaves\pubA.pem doc.sig` | `INVALIDA`, saída 1 | `INVALIDA: A assinatura digital é inválida para o documento ou chave pública informados.`, saída 1. O [`doc_alterado_1letra.txt`](evidencias/marielle/artefatos/doc_alterado_1letra.txt) difere do `doc.txt` em um byte (`FULANO` virou `FULANA`); hash `bd3c07f9…d367`, contra `a100c4f5…6518` do original | **AP** | [evidencias_T05_T07_marielle.txt](evidencias/marielle/evidencias_T05_T07_marielle.txt) |
| T07 | Verificar com a chave pública de outro par | `keygen chaves\privB.pem chaves\pubB.pem`; `verify doc.txt chaves\pubB.pem doc.sig` | `INVALIDA`, saída 1 | `INVALIDA: A assinatura digital é inválida para o documento ou chave pública informados.`, saída 1 | **AP** | [evidencias_T05_T07_marielle.txt](evidencias/marielle/evidencias_T05_T07_marielle.txt) |
| T08 | Verificar, na ferramenta avaliada, assinatura produzida pela ferramenta do Grupo 09 | Nossa ferramenta: `keygen ..\t08_chave_privada\g09_privada.pem g09_pub.pem`; `sign doc.txt ..\t08_chave_privada\g09_privada.pem g09.sig`. Ferramenta avaliada: `verify doc.txt g09_pub.pem g09.sig`; controle: `verify doc_mod.txt g09_pub.pem g09.sig` | `VALIDA`, saída 0 | `g09.sig` com 64 bytes; `VALIDA: A assinatura digital é válida.`, saída 0. Controle negativo com o arquivo alterado do T03 ([`doc_mod.txt`](evidencias/sabrina/artefatos/doc_mod.txt)): `INVALIDA`, saída 1. Usou o mesmo arquivo, a assinatura binária e a chave pública PEM ([`sabrina/artefatos/`](evidencias/sabrina/artefatos/)) | **AP** | [T08_assinatura_grupo09.png](evidencias/sabrina/prints/T08_assinatura_grupo09.png) · [T08_verificacao_avaliada.png](evidencias/sabrina/prints/T08_verificacao_avaliada.png) |

## 6.4 Não conformidades

### NC-01 - O comando de exemplo do README diverge no Windows

| Campo | Descrição |
|-------|-----------|
| Teste relacionado | T01 (reprodução dos exemplos do README) |
| Gravidade | Baixa |
| Descrição | O comando `check` do README, com o hash de referência do arquivo `exemplos/declaracao_ficticia.txt`, retorna `DIVERGENTE` ao ser executado num clone feito no Windows, embora a ferramenta calcule o SHA-256 corretamente. |
| Esperado | Seguindo o README, o `check` retorna "o hash SHA-256 corresponde à referência" e saída 0. |
| Observado | `DIVERGENTE: O hash SHA-256 do documento não corresponde à referência.`, saída 1. Esperado `fc9d8f7a75476ea69dd74e475597569c5b02fbeadfa40b33ff63d8ee35f5110a`; calculado `854d2bea94e393e06a474b14f492222d9e22825548d114172b6ac44e98f7b460`. |
| Reprodução | 1) No Windows, com `core.autocrlf=true`, clonar `https://github.com/Fiogooo/TrabalhoSI` e fazer `git checkout v1.0-entrega`. 2) Instalar as dependências. 3) Rodar `python seguranca.py check exemplos/declaracao_ficticia.txt fc9d8f7a75476ea69dd74e475597569c5b02fbeadfa40b33ff63d8ee35f5110a`. |
| Causa provável | No checkout, o Git converte as quebras de linha do arquivo de exemplo de LF para CRLF (`core.autocrlf=true`; o arquivo contém `\r\n` no Windows), e o repositório não tem um `.gitattributes` que preserve os bytes do arquivo. Como o hash depende dos bytes, o valor muda. O `certutil -hashfile` retorna o mesmo valor `854d2bea…b460` que a ferramenta, o que confirma que o arquivo em disco é que difere do original. |
| Verificação adicional | Num sistema Linux (quebras de linha LF), o mesmo comando retorna `OK`, saída 0, o que isola a causa nas quebras de linha. |
| Sugestão | Adicionar um `.gitattributes` com `exemplos/*.txt -text` (ou `eol=lf`) para preservar os bytes dos arquivos de exemplo, ou avisar no README que, no Windows, é preciso desativar a conversão de quebras de linha. |
| Evidência | [evidencias_NC01_marielle.txt](evidencias/marielle/evidencias_NC01_marielle.txt) |

Nota: a falha é de configuração do repositório e dos exemplos, e não do código da ferramenta, que calcula corretamente o hash dos bytes que recebe. Por isso a gravidade é baixa.

### NC-02 - A suíte de testes automatizados falha no Windows

| Campo | Descrição |
|-------|-----------|
| Teste relacionado | T01 (execução da suíte automatizada indicada na seção 7 do README) |
| Gravidade | Média |
| Descrição | A suíte `tests/test_seguranca.py` não passa no Windows com a configuração padrão do Python. A CLI imprime mensagens acentuadas ("referência", "inválido", "válida"). Quando a saída é capturada por outro processo, o Python no Windows a codifica em cp1252, mas a função `run_cli` dos testes (linhas 47–57) a decodifica como UTF-8 (`encoding="utf-8"`). A decodificação falha (`UnicodeDecodeError`), `stdout`/`stderr` ficam `None` e as asserções terminam em `TypeError`. |
| Esperado | `pytest -v` executado conforme o README, que traz instruções para Windows → todos os testes aprovados. |
| Observado | 2 aprovados, 25 falhas e 1 pulado, com `TypeError: argument of type 'NoneType' is not a container or iterable`. |
| Reprodução | No Windows 11, num PowerShell sem `PYTHONUTF8`/`PYTHONIOENCODING` definidos, ativar o venv e rodar `pytest -v`. |
| Verificação adicional | Com `$env:PYTHONUTF8 = "1"` seguido de `pytest -v`, o resultado é `27 passed, 1 skipped`, o que isola a causa na codificação de texto. O README e o relatório técnico do grupo não mencionam essa dependência, e as evidências do próprio grupo foram geradas em Linux (`platform linux`), onde o problema não aparece. |
| Sugestão | Em `run_cli`, passar `env={**os.environ, "PYTHONIOENCODING": "utf-8"}` para o `subprocess.run`, ou, na CLI, forçar UTF-8 com `sys.stdout.reconfigure(encoding="utf-8")` e `sys.stderr.reconfigure(encoding="utf-8")`. Outra opção é documentar `PYTHONUTF8=1` no README. |
| Evidência | [T01_pytest_padrao.png](evidencias/sabrina/prints/T01_pytest_padrao.png) · [T01_pytest_utf8.png](evidencias/sabrina/prints/T01_pytest_utf8.png) |

Nota: os mecanismos criptográficos e os códigos de saída da CLI funcionam corretamente (T02–T08 aprovados). A gravidade é média porque a suíte entregue como forma de validação não é reprodutível na plataforma para a qual o próprio README dá instruções, o que pode levar à conclusão errada de que a ferramenta está quebrada.

Nenhuma outra não conformidade foi observada nos mecanismos de integridade e assinatura.

**Observação (sem NC):** o teste `test_erro_permissao_negada_leitura` da suíte do grupo avaliado é pulado (`SKIPPED`) no Windows, porque depende de permissões POSIX (`chmod 000`) e de um usuário não-root em Unix. Isso foi programado pelo próprio grupo e é uma limitação da plataforma, não uma falha.

## 6.5 Conclusão técnica

- **Grau de atendimento aos requisitos:** alto. A ferramenta instala e roda conforme o README. O SHA-256 confere com duas implementações independentes (OpenSSL e `certutil`) e a alteração de um único byte é detectada (T02, T03). As chaves seguem o contrato: PKCS#8 sem senha para a privada e SPKI para a pública, em PEM e Ed25519 (T04). A ferramenta assina e verifica com assinatura de 64 bytes (R04 e R05) e rejeita documento alterado e chave pública de outro par com `INVALIDA` e saída 1 (R06) (T05–T07). As mensagens são claras e os códigos de saída são consistentes: 0 para válido, 1 para inválido e 2 para erro de uso.
- **Interoperabilidade:** **aprovada (T08 AP)**. A ferramenta avaliada verificou corretamente uma assinatura de 64 bytes produzida pela ferramenta do Grupo 09 e rejeitou a mesma assinatura sobre um documento alterado. Isso confirma que as duas ferramentas seguem o mesmo contrato: PureEd25519 sobre os bytes brutos, sem pré-hash, e chave pública SPKI em PEM.
- **Principais problemas e limitações:** NC-02 (suíte automatizada falha no Windows por incompatibilidade de codificação entre a CLI e os testes), de gravidade média, e NC-01 (exemplos do README não reproduzíveis no Windows por causa da conversão de quebras de linha), de gravidade baixa. As duas afetam a reprodutibilidade no Windows e não os mecanismos criptográficos.
- **Classificação final: CONFORME.** Todos os testes obrigatórios (T01–T08) foram aprovados. As não conformidades identificadas são de portabilidade e documentação e não afetam os mecanismos de integridade e assinatura digital.

**Issue no repositório avaliado:** https://github.com/Fiogooo/TrabalhoSI/issues/1
