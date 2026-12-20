# LEIA-ME — Diagnóstico do SSD

## Objetivo

Documentar os testes realizados no SSD SATA de 240 GB (JM​​icron Tech), identificado como Disco 1 e associado à unidade D:.

## Sequência dos testes

### 1. Verificação com CHKDSK (/scan)

Foi executado o comando `chkdsk D: /scan` para verificar a integridade do sistema de arquivos NTFS.

**Resultado:** foram identificados erros na estrutura do sistema de arquivos, incluindo segmentos de registro de arquivo inválidos. A verificação não conseguiu concluir a correção em modo somente leitura.

### 2. Tentativa de correção com CHKDSK (/f)

Foi executado `chkdsk D: /f` para tentar corrigir os erros encontrados.

**Resultado:** a operação apresentou erros não especificados e não conseguiu concluir a correção.

### 3. Identificação do dispositivo e volume

Foram utilizados comandos do PowerShell, como `Get-Disk` e `Get-Volume`, para identificar o dispositivo e verificar seu estado reportado pelo Windows.

**Resultado:** o SSD foi identificado como Disco 1, com capacidade aproximada de 223,57 GB e volume D:. O Windows reportou os estados `Healthy` e `OK`, apesar dos erros observados em outros testes.

### 4. Verificação de arquivos e leitura

Foram realizadas tentativas de listar arquivos e acessar diretórios do volume D:, incluindo arquivos do diretório Windows.

**Resultado:** foram encontrados erros de leitura, incluindo mensagens de arquivo ou pasta corrompida e ilegível.

### 5. Consulta aos eventos do Windows

Foi realizada uma consulta ao log System por meio do comando `Get-WinEvent`, buscando registros relacionados a disco e sistema de arquivos.

**Resultado:** foram encontrados eventos de erro informando que o dispositivo apresentava setor defeituoso, além de avisos de operações de entrada e saída repetidas e redefinição do dispositivo.

## Conclusão preliminar

Os testes identificaram problemas de integridade do sistema de arquivos e erros de leitura no SSD.

Embora as ferramentas de gerenciamento do Windows tenham reportado o dispositivo como `Healthy` e `Online`, os registros de eventos e as falhas durante as operações indicam que o dispositivo apresentou comportamento anormal.

Os resultados justificam uma investigação mais aprofundada. Entretanto, não permitem, isoladamente, determinar com certeza a causa física da falha ou descartar problemas de conexão, controladora ou outros componentes.

## Evidências

As capturas de tela relacionadas à análise SMART estão disponíveis nesta pasta:

- `./01-crystaldiskinfo-captura-1.jpeg`
- `./02-crystaldiskinfo-captura-2.jpeg`

As demais evidências da investigação estão organizadas nas pastas correspondentes dentro de `evidencias/`.
