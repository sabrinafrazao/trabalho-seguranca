# Evidências

- **Etapa 1** (ferramenta do Grupo 09): `demonstracao_cli.txt`, `testes_automatizados.txt` e `tratamento_de_erros.txt`, nesta pasta.
- **Etapa 2** (validação cruzada da ferramenta https://github.com/Fiogooo/TrabalhoSI, tag `v1.0-entrega`): pastas [`sabrina/`](sabrina/) e [`marielle/`](marielle/), descritas abaixo. O relatório está em [`../RELATORIO_TESTES.md`](../RELATORIO_TESTES.md).

Todos os documentos de teste são fictícios, sem dados pessoais. Não há nenhuma chave privada nestas pastas (regra 9.6 do enunciado). Os arquivos de `*/artefatos/` são versionados com `-text` (ver `.gitattributes`), para que o Git não altere as quebras de linha e os hashes abaixo continuem válidos em qualquer sistema.

## [`sabrina/`](sabrina/): T01, T02, T03, T04 e T08

### Prints ([`sabrina/prints/`](sabrina/prints/))

| Print | Teste |
|---|---|
| [`T01_instalacao.png`](sabrina/prints/T01_instalacao.png) | T01: instalação e `--help` |
| [`T01_pytest_padrao.png`](sabrina/prints/T01_pytest_padrao.png) | T01 / NC-02: suíte `pytest` no Windows, configuração padrão |
| [`T01_pytest_utf8.png`](sabrina/prints/T01_pytest_utf8.png) | T01 / NC-02: contraprova com `PYTHONUTF8=1` |
| [`T02_hash.png`](sabrina/prints/T02_hash.png) | T02: SHA-256 comparado com OpenSSL e `certutil` |
| [`T03_modificacao.png`](sabrina/prints/T03_modificacao.png) | T03: arquivo alterado em 1 byte → `DIVERGENTE` |
| [`T04_keygen.png`](sabrina/prints/T04_keygen.png) | T04: chaves PKCS#8 / SPKI Ed25519 |
| [`T08_assinatura_grupo09.png`](sabrina/prints/T08_assinatura_grupo09.png) | T08: a ferramenta do Grupo 09 gera as chaves e assina |
| [`T08_verificacao_avaliada.png`](sabrina/prints/T08_verificacao_avaliada.png) | T08: a ferramenta avaliada verifica (`VALIDA` / `INVALIDA`) |

### Arquivos de teste ([`sabrina/artefatos/`](sabrina/artefatos/))

Nos prints, os arquivos aparecem sem o caminho da pasta (por exemplo, `doc.txt`).

| Arquivo | Uso | SHA-256 |
|---|---|---|
| [`doc.txt`](sabrina/artefatos/doc.txt) | Documento original do T02 (hash), do T03 (referência) e do T08 (documento assinado). | `57d7d84e551e6687727fd83e7c85fd4e76dfbef4fdfbd1523e6bbf271a985653` |
| [`doc_mod.txt`](sabrina/artefatos/doc_mod.txt) | Documento alterado do T03 e do controle negativo do T08: igual ao `doc.txt`, exceto o 1º byte (`D` 0x44 → `d` 0x64). | `33731f5026b1b668c057dcb6ae1720fbf7761d593d2261100393414e1168e7d8` |
| [`g09.sig`](sabrina/artefatos/g09.sig) | T08: assinatura Ed25519 binária (64 bytes) do `doc.txt`, gerada pela ferramenta do Grupo 09. | `191965edcf1fc50afded897905fb181823c0ea78d790a7490a31d6fd49e4eb87` |
| [`g09_pub.pem`](sabrina/artefatos/g09_pub.pem) | T08: chave pública PEM (SubjectPublicKeyInfo) correspondente à assinatura, usada pela ferramenta avaliada no `verify`. | `22285e832d7aa2ac2790f2e6ec5fe78f24e3a6f6b964809e82551185df3b2296` |

Para reproduzir o T08 com estes arquivos, na pasta da ferramenta avaliada (`TrabalhoSI`, tag `v1.0-entrega`):

```powershell
python seguranca.py verify <caminho>\sabrina\artefatos\doc.txt <caminho>\sabrina\artefatos\g09_pub.pem <caminho>\sabrina\artefatos\g09.sig       # VALIDA, saída 0
python seguranca.py verify <caminho>\sabrina\artefatos\doc_mod.txt <caminho>\sabrina\artefatos\g09_pub.pem <caminho>\sabrina\artefatos\g09.sig   # INVALIDA, saída 1
```

## [`marielle/`](marielle/): T05, T06, T07 e NC-01

### Saídas de terminal

| Arquivo | Teste |
|---|---|
| [`evidencias_T05_T07_marielle.txt`](marielle/evidencias_T05_T07_marielle.txt) | T05, T06 e T07: assinar/verificar, documento alterado e outra chave pública |
| [`evidencias_NC01_marielle.txt`](marielle/evidencias_NC01_marielle.txt) | NC-01: `check` do README retorna `DIVERGENTE` no Windows |

### Arquivos de teste ([`marielle/artefatos/`](marielle/artefatos/))

| Arquivo | Uso | SHA-256 |
|---|---|---|
| [`doc.txt`](marielle/artefatos/doc.txt) | Documento original assinado e verificado no T05 e no T07. É uma cópia de `exemplos/certificado_ficticio.txt` da ferramenta do Grupo 09. | `a100c4f56d1d51e67578a010cd0146785bb167dbbc7546190875a9ad99166518` |
| [`doc_alterado_1letra.txt`](marielle/artefatos/doc_alterado_1letra.txt) | Documento alterado do T06: igual ao `doc.txt`, exceto 1 byte (posição 109, `FULANO` → `FULANA`). | `bd3c07f978b4de920d240443b59c715a0d5fa6d6ad3263d11f830c28a844d367` |
