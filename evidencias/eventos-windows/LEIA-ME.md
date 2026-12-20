# Análise dos Eventos do Windows

## 1. Objetivo

Documentar os eventos registrados pelo Windows relacionados ao SSD SATA de 240 GB, identificado como Disco 1 e associado à unidade D:.

A consulta foi realizada por meio do PowerShell, utilizando o log System do Windows.

## 2. Eventos identificados

### Evento 7 — Disk

**Nível:** Erro

**Mensagem observada:** O dispositivo `\Device\Harddisk1\DR8` possui um setor defeituoso.

**Interpretação:** O Windows registrou uma ocorrência relacionada a setor defeituoso no dispositivo identificado como Disco 1.

Esse registro é relevante para a investigação de possíveis problemas de leitura e integridade do dispositivo.

### Evento 153 — Disk

**Nível:** Aviso

**Mensagem observada:** Uma operação de entrada/saída em determinado endereço de bloco lógico para o Disco 1 foi repetida.

**Interpretação:** O Windows precisou repetir uma operação de I/O, indicando dificuldade na conclusão normal da comunicação com o dispositivo.

Esse comportamento pode estar relacionado ao dispositivo, à conexão ou ao caminho de comunicação.

### Evento 129 — UASPStor

**Nível:** Aviso

**Mensagem observada:** Uma redefinição para o dispositivo `\Device\RaidPort8` foi emitida.

**Interpretação:** O subsistema de armazenamento solicitou uma redefinição do dispositivo após uma condição anormal de comunicação ou resposta.

Esse evento merece ser analisado em conjunto com os registros de disco e as condições da conexão USB/UASP.

## 3. Relação entre os eventos

Os registros apresentam três ocorrências relevantes:

- Indicação de setor defeituoso.
- Repetição de operações de entrada e saída.
- Redefinição do dispositivo.

Em conjunto, esses eventos demonstram que o Windows registrou problemas durante operações de armazenamento envolvendo o Disco 1.

Entretanto, os registros não permitem determinar isoladamente se a causa está no SSD, na controladora, no adaptador USB ou em outro componente do caminho de comunicação.

## 4. Conclusão preliminar

Os eventos reforçam a existência de anormalidades durante o funcionamento do dispositivo.

Essas informações devem ser cruzadas com os resultados do CHKDSK, os atributos SMART e os testes de leitura documentados nas demais pastas.

## 5. Evidências

- 06-eventos-disco-01.png
- 07-eventos-disco-02.png
- 08-eventos-disco-03.png
- 09-eventos-disco-04.png
