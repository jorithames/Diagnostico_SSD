# Diagnóstico de SSD SATA — TGT-SLST-240

## Sobre o projeto

Este repositório documenta uma investigação técnica realizada em um SSD SATA de 240 GB, modelo TGT-SLST-240, que apresentou falhas de leitura e acesso a arquivos.

O dispositivo foi retirado de uso após apresentar problemas e posteriormente submetido a uma série de testes para investigar suas condições de funcionamento, possíveis inconsistências lógicas e indícios de falhas relacionadas ao armazenamento.

## Objetivos

- Identificar o dispositivo e suas características.
- Analisar os indicadores SMART.
- Investigar erros de leitura e acesso a arquivos.
- Verificar a integridade do sistema de arquivos NTFS.
- Explorar procedimentos de diagnóstico e reparação.
- Documentar os resultados obtidos.

## Ferramentas utilizadas

- Windows PowerShell
- CrystalDiskInfo
- CHKDSK
- Gerenciamento de Disco do Windows
- Multímetro Hikari HM-1550

## Metodologia

A investigação foi realizada por meio de testes de identificação, leitura e análise do dispositivo, utilizando ferramentas disponíveis no Windows e procedimentos preliminares de inspeção elétrica.

O processo contou com orientação técnica do ChatGPT, utilizado como apoio na seleção de procedimentos, interpretação dos resultados e compreensão dos comandos executados.

Os testes foram realizados pelo autor, que acompanhou os procedimentos e reuniu as evidências apresentadas neste repositório.

## Resultados

Durante a investigação, foram identificados:

- Inconsistências na estrutura do sistema de arquivos NTFS, incluindo registros inválidos relacionados à MFT.
- Erros de leitura e acesso a arquivos armazenados no dispositivo.
- Eventos do Windows relacionados a uma indicação de setor defeituoso, repetição de operações de entrada e saída (I/O) e redefinição do dispositivo.
- Indicadores SMART que apresentaram valores brutos relevantes para investigação, apesar de o CrystalDiskInfo exibir 100% de saúde.
- A inspeção preliminar de continuidade dos contatos VCC e GND não identificou anormalidades evidentes, conforme lembrança do autor. Não foram preservados valores individuais das medições.

Os resultados apontam para problemas no funcionamento do dispositivo, mas não permitem determinar definitivamente qual componente causou as falhas.

Não foi possível confirmar a recuperação do SSD ou estabelecer um diagnóstico conclusivo de seus componentes internos.

As evidências e análises detalhadas estão organizadas nas respectivas pastas deste repositório.

## Status

Investigação técnica encerrada por limitações de recursos para aprofundamento dos testes. Documentação e organização das evidências concluídas.
