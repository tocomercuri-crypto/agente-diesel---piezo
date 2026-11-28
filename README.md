# Agente Diesel — Bicos Injetores Piezo Bosch CRI3

Assistente técnico especializado em regulagem de bicos injetores diesel piezoelétricos Common Rail Bosch, série CRI3.

## Funcionalidades

- Cadastro de injetores piezo com dados de identificação (Código Bosch, veículo, motor, ponteira, disco da ponteira)
- Teste de bancada completo: valores elétricos, regulagem mecânica e resultados de teste
- Calço Ideal: média automática de múltiplos testes do mesmo injetor (mín, máx, média)
- Integração com Google Sheets como banco de dados via Claude

## Parâmetros

| Categoria | Parâmetros |
|-----------|-----------|
| Elétricos | Capacitância (μF), Resistência (kΩ), Amperagem com Carga (mA) |
| Mecânicos | AH/Gap, Mola (mm), Profundidade do Bico (mm), Calço de Marcha Lenta (mm), Fluxo de Ponteira (ml/min @4bar), Calço do Tucho (mm), Disco da Ponteira (nº) |
| Teste | Vazão e Tempo de Resposta para: Plena Carga, Retorno, Pré-injeção, Marcha Lenta, Carga Parcial |
| Codificação | IMA / C2I |

## Tipos CRI3

| Tipo | Pressão Máxima | Aplicação |
|------|---------------|----------|
| CRI3-16 | 1.600–1.800 bar | Veículos leves, Euro 5 |
| CRI3-20 | 2.000 bar | Veículos leves/médios, Euro 5/6 |
| CRI3-27 | 2.700 bar | Alta performance, Euro 6 |

## Como usar

O agente funciona como um artifact dentro do Claude (claude.ai). Abra o artifact para interagir.
