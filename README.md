# Calculadora de Remuneração Variável (RV) - Time de Entrega

Aplicação web para cálculo de Remuneração Variável de motoristas e ajudantes do time de entrega, com funcionalidade de bônus especial para a Copa do Mundo.

## Funcionalidades

- Upload de arquivos CSV/TXT do relatório de entregas
- Cálculo automático da RV por colaborador
- Detalhamento por mapa/roteiro
- Bônus Copa do Mundo (presença em dias de jogo)
- Exportação de relatórios em CSV

## Memória de Cálculo

### 1. Filtragem dos Dados

Apenas registros com:
- `Entrega = "Rota"`
- `Transp = "010"`

### 2. Taxas de Remuneração

| Perfil | Taxa Entrega | Taxa Caixa |
|--------|:------------:|:----------:|
| Motorista (rota normal) | R$ 0,95 por entrega | R$ 0,16 por caixa |
| Motorista (van - frota Fixo) | R$ 0,95 por entrega | R$ 0,14 por caixa |
| Ajudante | R$ 0,65 por entrega | R$ 0,10 por caixa |

### 3. Fator de Ajudantes

O **fator** é calculado com base na quantidade de ajudantes no mapa:

| Ajudante 1 | Ajudante 2 | Fator |
|:----------:|:----------:|:-----:|
| Preenchido | Preenchido | 2 |
| Preenchido | Vazio | 1 |
| Vazio | Vazio | 0 |

### 4. Cálculo do Motorista

**Rota normal (frota ≠ "Fixo"):**
- Se **fator = 0** (sem ajudantes): taxas dobram
  - `RV Entrega = QtdEntregas × (0,95 × 2)`
  - `RV Caixa = CxEntreg × (0,16 × 2)`
- Se **fator ≥ 1** (com ajudante): taxas normais
  - `RV Entrega = QtdEntregas × 0,95`
  - `RV Caixa = CxEntreg × 0,16`

**Motorista de van (frota = "Fixo"):**
- `RV Entrega = QtdEntregas × 0,95`
- `RV Caixa = CxEntreg × 0,14`
- Não dobra com fator 0

**Recarga:**
- Motorista: R$ 150,00 fixo
- Ajudante: R$ 120,00 fixo

### 5. Cálculo do Ajudante

- Se **fator = 2** (dois ajudantes): taxas divididas por 2
  - `RV Entrega = QtdEntregas × (0,65 / 2)`
  - `RV Caixa = CxEntreg × (0,10 / 2)`
- Se **fator = 1** (apenas um ajudante): taxas normais
  - `RV Entrega = QtdEntregas × 0,65`
  - `RV Caixa = CxEntreg × 0,10`

### 6. Recarga

Quando `CargaAtual = "Recarga"`, o valor é fixo:
- Motorista: **R$ 150,00**
- Ajudante: **R$ 120,00**

### 7. Bônus Copa do Mundo

O sistema gerencia um ciclo de presença em dias de jogo do Brasil:

- **Veio trabalhar no dia do jogo**: RV do dia é **dobrada** (bônus = valor original)
- **Faltou no dia do jogo**: o bônus acumulado no ciclo é **zerado**
- O ciclo recomeça a cada falta: os mapas acumulados desde o último jogo em que o colaborador veio perdem o bônus
- Após uma falta, o ciclo recomeça zerado no próximo jogo em que o colaborador comparecer

### 8. Resumo das Taxas

| Situação | Motorista | Motorista Van | Ajudante |
|----------|:---------:|:-------------:|:--------:|
| Entrega (normal) | R$ 0,95 | R$ 0,95 | R$ 0,65 |
| Caixa (normal) | R$ 0,16 | R$ 0,14 | R$ 0,10 |
| Entrega (sem ajudante) | R$ 1,90 | R$ 0,95 | - |
| Caixa (sem ajudante) | R$ 0,32 | R$ 0,14 | - |
| Entrega (2 ajudantes) | R$ 0,95 | R$ 0,95 | R$ 0,325 |
| Caixa (2 ajudantes) | R$ 0,16 | R$ 0,14 | R$ 0,05 |
| Recarga | R$ 150,00 | R$ 150,00 | R$ 120,00 |

## Como usar

1. Abra o arquivo `index.html` em qualquer navegador moderno
2. Na aba **Arquivos**, selecione um ou mais arquivos CSV/TXT do relatório
3. O sistema processa automaticamente e exibe o resumo consolidado
4. Navegue pelas abas para ver detalhamento por colaborador
5. Na aba **Bônus Copa**, cadastre as datas dos jogos e aplique o bônus

## Estrutura do Projeto

```
├── index.html                          # Aplicação web completa
├── 2artq_congel_01_062026_0157_0010.txt  # Exemplo de dados (01/06)
├── 2artq_congel_16_062026_0157_0010.txt  # Exemplo de dados (16/06)
├── 2artq0107_0157_00010.csv              # Exemplo de dados (01-02/07)
└── README.md
```
