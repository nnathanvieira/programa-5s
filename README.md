[← Nathan Vieira](https://github.com/nnathanvieira) · [Todos os projetos](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/)

[![Modelo visual de Programa 5S](capa.svg)](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/programa-5s/)

# Programa 5S

**A área deixou de inspecionar ou não estava prevista na escala?**

Mapeei como a escala, os registros de inspeção e o painel de acompanhamento se relacionam. Trabalhei na automação de atualizações e na identificação de pendências por área e turno.

**[Experimentar a demonstração →](https://nnathanvieira.github.io/gestao-operacional-bi/portfolio/programa-5s/)**

No turno A da primeira semana, abra a inspeção pendente no estoque. Registre os itens conformes e compare a frequência com a conformidade.

> Dados fictícios. A simulação foi criada para o portfólio e funciona localmente no navegador. Para testar sem internet, salve [demo.html](demo.html) e abra o arquivo.

## Decisão de projeto

A primeira decisão foi definir a unidade de controle. Uma inspeção esperada precisa corresponder a uma área e a um período de funcionamento. Um segundo envio no mesmo intervalo não cobre a ausência de outra área.

### Exemplo de cobertura

O turno A tem quatro inspeções previstas. Uma área enviou duas vezes e outra ficou sem registro. Foram quatro envios, mas apenas três obrigações atendidas. A cobertura é de **75%**. O turno B tem três inspeções previstas e três atendidas.

A cobertura conjunta é **6 ÷ 7 = 85,7%**. Uso o total de obrigações como denominador porque os turnos têm tamanhos diferentes.

**Governança de indicadores.** Ao investigar uma pendência, verifico a escala, o envio e a atualização do painel. Cada etapa exige uma intervenção diferente. Essa distinção evita cobrar uma equipe por uma inconsistência de cadastro.

## O que mudou

A conferência distingue falhas de cadastro, registros repetidos e rotinas realmente pendentes. Essa separação orienta a conversa com a equipe responsável.

**Indicadores de acompanhamento**  
Cobertura das inspeções previstas, atrasos de atualização e ocorrências de duplicidade.

**Ferramentas do projeto**  
AppSheet · Apps Script · Looker Studio

---

[Próximo projeto · Inteligência Logística →](https://github.com/nnathanvieira/inteligencia-logistica)
