# Minha Fita LED

App web para controlar a fita **Vont Smart LED (VNT-SSL01)** por Bluetooth, sem o app original, que foi descontinuado.

## Funções

- Ligar e desligar
- Cores prontas e seletor de cor
- Brilho
- Efeitos arco-íris e respiração, com velocidade

## Como usar

1. Abra o link do GitHub Pages no **Chrome do Android** (no PC, Chrome ou Edge com Bluetooth).
2. Ligue o Bluetooth e a Localização.
3. Toque em **Conectar** e escolha a fita (`Vont SSL01_...`).

Se a fita não aparecer, desconecte outros apps que estejam usando o Bluetooth dela. Durante os efeitos, mantenha o app aberto e a tela ligada.

## Protocolo

Serviço `FFE0`, característica `FFE1`.

Pacote: `AA 55` | tamanho (2 bytes) | série (2 bytes) | `80` | comando | dados | verificação

Verificação: (soma dos bytes anteriores `& FF`) `XOR 33`

| Ação | Comando | Dados |
|---|---|---|
| Ler estado | `82` | (vazio) |
| Ligar | `83` | `00 01 09 01` |
| Desligar | `83` | `00 01 09 00` |
| Cor | `83` | `00 06 05 00 RR GG BB` |

**Atenção:** não escreva no serviço terminado em `1912` (provável atualização de firmware) nem use o comando `96` (reset).

## Próximos passos

- Integração com Alexa e Google usando um ESP32

## Aviso

Projeto pessoal, sem ligação com a Vont.
