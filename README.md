# Viagem Sistema Solar

Jogo educativo no navegador para crianças e estudantes explorarem o Sistema Solar, com fichas, curiosidades e um mini-jogo em cada parada.

🌐 **Site:** [https://jorgeramalho.github.io/Astronavesistemasolar/](https://jorgeramalho.github.io/Astronavesistemasolar/)  
📂 **Repositório:** [github.com/JorgeRamalho/Astronavesistemasolar](https://github.com/JorgeRamalho/Astronavesistemasolar)

## Sobre

A Viagem Sistema Solar é um jogo de front-end, sem instalação, para quem está conhecendo os planetas, o Sol e a Lua. A jornada segue onze paradas, guarda o progresso no navegador e junta a leitura da ficha técnica com um desafio curto em cada destino. A tripulação narra a viagem por voz, e o mapa animado permite ver os corpos em órbita sem obedecer à ordem da aventura.

## Funcionalidades

- Viagem espacial com onze paradas (Terra, Lua, Mercúrio, Vênus, Marte, Júpiter, Saturno, Urano, Netuno, Plutão e Sol), com progresso salvo no navegador e opção de continuar ou recomeçar
- Mini-jogo em canvas em cada parada, no teclado ou por toque: desvio de meteoros, pouso lunar, erupções solares, corrida em Mercúrio, fuga em Vênus, tempestade em Júpiter, anéis de Saturno, gelo de Urano, ventos de Netuno e mineração em Plutão
- Mapa animado do Sistema Solar, com os corpos em órbita e a ficha técnica ao clicar
- Modo exploração com diâmetro, temperatura, distância e curiosidades do Sol, dos planetas, da Lua e de Plutão
- Narração por voz da Comandante Alexis e da Navegadora Caroll, com botão para ligar ou desligar, e música ambiente gerada no navegador
- Compartilhamento por link e QR Code, inclusive para abrir o jogo no celular na mesma rede Wi-Fi

## Tecnologias

- HTML, CSS e JavaScript
- Canvas, Web Audio API e Web Speech API no navegador
- Node.js somente no servidor local de teste (`serve.js`), sem `package.json`

## Como executar

```bash
git clone https://github.com/JorgeRamalho/Astronavesistemasolar.git
cd Astronavesistemasolar
node serve.js
```

O jogo abre em `http://localhost:8765`. O servidor escuta na porta `8765` (ou na porta definida pela variável `PORT`), mostra o endereço da rede local e abre `celular.html`, com o link e o QR Code para testar no celular na mesma rede Wi-Fi.

No Windows, `start-teste.bat` inicia o mesmo servidor. Para o celular alcançar o computador, execute `liberar-firewall.bat` como administrador. Se o Node.js não estiver instalado, `serve.ps1` pode subir um servidor com Python.

Para jogar só neste computador, abra o arquivo `index.html` no navegador. Não há `npm install` nem script de desenvolvimento.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do jogo |
| `css/style.css` | Estilos da interface |
| `js/` | Dados dos corpos celestes, modos de jogo, mini-jogos, áudio e narração |
| `serve.js` | Servidor local de teste na porta 8765 |
| `celular.html` | Guia para abrir o jogo no celular |
| `rede.html` | Link da rede local e QR Code |
| `docs/` | Estratégia de branches e histórico de desenvolvimento |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
