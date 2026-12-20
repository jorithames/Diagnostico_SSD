# Análise dos Eventos do Windows

## 1. Objetivo

Documentar os eventos registrados pelo Windows relacionados ao SSD SATA de 240 GB, identificado como Disco 1 e associado à unidade D:.

A consulta foi realizada por meio do PowerShell, utilizando o log `System` do Windows e filtrando registros relacionados aos provedores Disk, NTFS e UASPStor.

## 2. Eventos identificados

### Evento 7 — Disk

**Nível:** Erro

**Horários observados:** 06/11/2026, entre 20:29:54 e 20:30:15.

**Mensagem observada:**

`O dispositivo, \Device\Harddisk1\DR8, possui um setor defeituoso.`

**Interpretação:**

O Windows registrou múltiplas ocorrências informando a presença de um setor defeituoso no dispositivo identificado pelo caminho `\Device\Harddisk1\DR8`.

Esse registro é relevante por indicar problemas relacionados ao acesso ou à integridade de armazenamento do dispositivo.

Entretanto, o evento não identifica isoladamente a origem física do problema.

### Evento 153 — Disk

**Nível:** Aviso

**Horários observados:** 06/11/2026, às 20:30:10 e 20:30:30.

**Mensagens observadas:**

Foram registradas operações de entrada e saída (E/S) repetidas em dois endereços de bloco lógico:

- `0xe55500`
- `0x6170d8`

**Interpretação:**

O Windows registrou operações de E/S que precisaram ser repetidas durante a comunicação com o Disco 1.

Esse comportamento indica dificuldades na conclusão normal de determinadas operações de armazenamento e pode estar relacionado ao dispositivo ou ao caminho de comunicação utilizado.

### Evento 129 — UASPStor

**Nível:** Aviso

**Horário observado:** 06/11/2026, às 20:30:10.

**Mensagem observada:**

`Redefinir para dispositivo, \Device\RaidPort8, emitido.`

**Interpretação:**

O provedor UASPStor registrou uma solicitação de redefinição do dispositivo no subsistema de armazenamento.

Esse registro deve ser analisado em conjunto com os eventos Disk 7 e Disk 153, considerando que o SSD estava conectado por uma interface USB com protocolo UASP.

### Evento 98 — Microsoft-Windows-Ntfs

**Nível:** Informações

**Horário observado:** 06/11/2026, às 20:30:36.

**Mensagem observada:**

`Volume D: (\Device\HarddiskVolume35) está íntegro. Nenhuma ação é necessária.`

**Interpretação:**

O NTFS informou que o volume D: estava íntegro naquele momento e que nenhuma ação era necessária.

Esse registro representa a avaliação do sistema de arquivos realizada pelo Windows naquele contexto.

Ele não comprova a integridade física do SSD nem invalida os demais eventos de armazenamento registrados anteriormente.

## 3. Relação entre os eventos

Os registros apresentam diferentes ocorrências durante a utilização do dispositivo:

- **Disk 7:** mensagens indicando a presença de setor defeituoso.
- **Disk 153:** operações de entrada e saída que precisaram ser repetidas.
- **UASPStor 129:** solicitação de redefinição do dispositivo.
- **NTFS 98:** informação de que o volume D: estava íntegro naquele momento.

Os eventos Disk 7, Disk 153 e UASPStor 129 demonstram que o Windows registrou anormalidades relacionadas às operações de armazenamento e comunicação com o Disco 1.

O Evento NTFS 98 deve ser considerado em conjunto com esses registros, pois sua mensagem se refere à avaliação do volume pelo sistema de arquivos, não à condição física do dispositivo.

Embora os registros indiquem problemas reais durante as operações de armazenamento, eles não permitem determinar isoladamente se a causa está na memória NAND, na controladora do SSD, no adaptador USB, no cabo ou em outro componente do caminho de comunicação.

## 4. Conclusão preliminar

Os eventos registrados pelo Windows constituem evidências de anormalidades durante o funcionamento do dispositivo.

As mensagens de setor defeituoso, repetição de operações de E/S e redefinição do dispositivo justificam a continuidade da investigação e devem ser consideradas em conjunto com os resultados do CHKDSK, os atributos SMART e os testes de leitura.

Apesar da mensagem de integridade do volume registrada pelo NTFS, não é possível concluir que o dispositivo estava fisicamente íntegro.

Com os dados disponíveis, a origem exata das falhas permanece indeterminada.

## 5. Evidências

- `06-eventos-disco-01.png`
- `07-eventos-disco-02.png`
- `08-eventos-disco-03.png`

As capturas documentam os registros dos provedores Disk, UASPStor e Microsoft-Windows-Ntfs obtidos durante a consulta ao log System.
