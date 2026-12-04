# Parte da Marielle - Etapa 2 (Validação Cruzada, Grupo 09)

Texto pronto para colar em `docs/RELATORIO_TESTES.md`: linhas T05-T07 da seção 6.3, a NC-01 da seção 6.4 e subsídios para a 6.5.

Ferramenta avaliada: https://github.com/Fiogooo/TrabalhoSI, tag `v1.0-entrega`, commit `38863c5`.
Ambiente: Windows (10.0.26300), Windows PowerShell 5.1. Documento de teste `doc.txt` (SHA-256 `a100c4f56d1d51e67578a010cd0146785bb167dbbc7546190875a9ad99166518`), em `docs/evidencias/artefatos/`.

## 6.3 Testes executados (linhas T05, T06 e T07)

| ID | Teste | Comando | Esperado | Obtido | Resultado | Evidência |
|----|-------|---------|----------|--------|:---------:|-----------|
| T05 | Gerar chaves, assinar e verificar o documento original | `keygen chaves\privA.pem chaves\pubA.pem`; `sign doc.txt chaves\privA.pem doc.sig`; `verify doc.txt chaves\pubA.pem doc.sig` | `doc.sig` com 64 bytes; `VALIDA`, saída 0 | `doc.sig` com 64 bytes (`(Get-Item doc.sig).Length` = 64); `VALIDA: A assinatura digital é válida.`, saída 0 | ✅ Aprovado | [evidencias_T05_T07_marielle.txt](evidencias/evidencias_T05_T07_marielle.txt) |
| T06 | Verificar um documento alterado em 1 letra | `verify doc_alterado_1letra.txt chaves\pubA.pem doc.sig` | `INVALIDA`, saída 1 | `INVALIDA: A assinatura digital é inválida para o documento ou chave pública informados.`, saída 1. O `doc_alterado_1letra.txt` difere do `doc.txt` em um byte (`FULANO` virou `FULANA`); hash `bd3c07f9…d367`, contra `a100c4f5…6518` do original | ✅ Aprovado | [evidencias_T05_T07_marielle.txt](evidencias/evidencias_T05_T07_marielle.txt) |
| T07 | Verificar com a chave pública de outro par | `keygen chaves\privB.pem chaves\pubB.pem`; `verify doc.txt chaves\pubB.pem doc.sig` | `INVALIDA`, saída 1 | `INVALIDA: A assinatura digital é inválida para o documento ou chave pública informados.`, saída 1 | ✅ Aprovado | [evidencias_T05_T07_marielle.txt](evidencias/evidencias_T05_T07_marielle.txt) |

Observação sobre o ambiente do T05-T07: o `Activate.ps1` do ambiente virtual foi bloqueado pela política de execução do PowerShell (`running scripts is disabled on this system`), e os comandos usaram o `python` do PATH, que já tinha a biblioteca `cryptography`. Isso não afeta os resultados, mas o ambiente virtual não estava ativo nesta execução. A mensagem de erro aparece no início da evidência.

## 6.4 Não conformidades

### NC-01 - O comando de exemplo do README diverge no Windows

| Campo | Descrição |
|-------|-----------|
| Gravidade | Baixa |
| Descrição | O comando `check` do README, com o hash de referência do arquivo `exemplos/declaracao_ficticia.txt`, retorna `DIVERGENTE` ao ser executado em um clone feito no Windows, embora a ferramenta esteja calculando o SHA-256 corretamente. |
| Esperado | Seguindo o README, o `check` retorna "o hash SHA-256 corresponde à referência" e saída 0. |
| Observado | `DIVERGENTE: O hash SHA-256 do documento não corresponde à referência.`, saída 1. Esperado `fc9d8f7a75476ea69dd74e475597569c5b02fbeadfa40b33ff63d8ee35f5110a`; calculado `854d2bea94e393e06a474b14f492222d9e22825548d114172b6ac44e98f7b460`. |
| Reprodução | 1) No Windows, com `core.autocrlf=true`, clonar `https://github.com/Fiogooo/TrabalhoSI` e fazer `git checkout v1.0-entrega`. 2) Instalar as dependências. 3) Rodar `python seguranca.py check exemplos/declaracao_ficticia.txt fc9d8f7a75476ea69dd74e475597569c5b02fbeadfa40b33ff63d8ee35f5110a`. |
| Causa provável | O Git converte as quebras de linha do arquivo de exemplo de LF para CRLF no checkout (`core.autocrlf=true`; o arquivo contém `\r\n` no Windows). O repositório não tem `.gitattributes` que preserve os bytes do arquivo. Como o hash depende dos bytes, o valor muda. O `certutil -hashfile` retorna o mesmo valor `854d2bea…b460` que a ferramenta, o que confirma que o arquivo em disco é que difere do original. |
| Verificação adicional | Em um sistema Linux (quebras de linha LF), o mesmo comando retorna `OK`, exit 0, o que isola a causa nas quebras de linha. |
| Sugestão | Adicionar um `.gitattributes` com `exemplos/*.txt -text` (ou `eol=lf`) para preservar os bytes dos arquivos de exemplo, ou avisar no README que, no Windows, é preciso desativar a conversão de quebras de linha. |
| Evidência | [evidencias_NC01_marielle.txt](evidencias/evidencias_NC01_marielle.txt) |

Nota: a falha é de configuração do repositório e dos exemplos, e não do código da ferramenta, que hasheia corretamente os bytes que recebe. Por isso a gravidade é baixa.

## Subsídios para a 6.5 (conclusão)

- Os testes T05, T06 e T07 foram aprovados: a ferramenta assina e verifica com a assinatura de 64 bytes (R04 e R05), e rejeita documento alterado e chave pública de outro par com `INVALIDA` e saída 1 (R06).
- A saída da verificação é clara e usa códigos de saída consistentes: 0 para válida, 1 para inválida, 2 para erro de uso.
- Foi registrada uma não conformidade de gravidade baixa (NC-01), relacionada às quebras de linha dos arquivos de exemplo no Windows.
- A interoperabilidade entre as duas ferramentas é coberta pelo T08, de responsabilidade da Sabrina.
