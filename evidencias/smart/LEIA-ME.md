# Análise SMART — TGT-SLST-240

## 1. Identificação

- Modelo: TGT-SLST-240
- Capacidade nominal: 240 GB
- Capacidade reconhecida: aproximadamente 223,57 GB
- Interface: SATA III, conectado por adaptador USB/UASP
- Firmware: W0315A0
- Ferramenta: CrystalDiskInfo 9.9.4 x64

## 2. Indicadores gerais

Nas capturas analisadas:

- Saúde reportada: 100%
- Temperatura: 40 °C
- Horas de funcionamento: 2.352
- Ciclos de inicialização: 428

## 3. Atributos SMART relevantes

| ID | Atributo | Captura 1 | Captura 2 |
|---|---|---:|---:|
| 05 | Reallocated Sectors Count | 0x23 | 0x1D |
| B2 | Runtime Invalid Block Count | 0x23 | 0x1D |
| C5 | Current Pending Sector Count | 0x23 | 0x1D |
| C6 | Uncorrectable Error Count | 0 | 0 |
| C7 | Ultra DMA CRC Error Count | 0 | 0 |

## 4. Interpretação preliminar

Os atributos 05, B2 e C5 apresentam valores brutos diferentes de zero. Entretanto, como não foi confirmada a codificação específica utilizada pelo firmware, não é possível determinar com segurança o significado exato desses valores.

Os atributos C6 e C7 aparecem zerados nas duas capturas.

A saúde reportada de 100% não é suficiente para descartar problemas no dispositivo.

## 5. Ressalvas técnicas

- Os valores brutos podem utilizar codificação específica do fabricante.
- A conexão USB/UASP pode influenciar a apresentação dos dados SMART.
- Não foi confirmada a interpretação específica de todos os atributos para este modelo.
- A diferença entre as duas capturas precisa ser investigada.

## 6. Conclusão preliminar

Os dados SMART apresentam indicadores que justificam investigação adicional, apesar da saúde geral reportada como 100%.

Não é possível confirmar exclusivamente por esses dados que exista defeito físico definitivo.

Os resultados serão cruzados com os erros de leitura, resultados do CHKDSK e eventos registrados pelo Windows.

## 7. Evidências

- 01-crystaldiskinfo-captura-1.jpeg
- 02-crystaldiskinfo-captura-2.jpeg
