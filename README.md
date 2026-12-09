# 🌊 Maré de Vidro

Uma aventura curta de piratas criada com auxílio de agentes de inteligência artificial para explorar, na prática, como eles podem colaborar no desenvolvimento de um jogo.

**Projeto de [Luiz Eduardo — @LuizEdVS](https://github.com/LuizEdVS)**  
🎮 Jogo para navegador · 🇧🇷 Português brasileiro · 🧪 Experimento de aprendizado

## 💡 Por que criei este projeto

Eu sou Luiz Eduardo e utilizei agentes de IA para desenvolver este jogo com o objetivo de aprender e entender melhor como eles funcionam.

Quis experimentar como dividir um projeto entre diferentes especialidades, orientar cada tarefa e reunir as entregas em uma experiência jogável. Durante esse processo, explorei atividades de programação, narrativa, jogabilidade, arte, interface e áudio.

**Maré de Vidro é uma versão curta de teste para aprendizado.** O projeto tem escopo reduzido e pode apresentar limitações ou pontos que ainda precisam de ajustes. A proposta é compartilhar esse resultado e continuar aprendendo com ele.

## 🤖 Repositório dos agentes

As definições dos agentes que organizo para meus estudos estão no repositório abaixo.

### 👉 [Teste-cria-o-de-agentes](https://github.com/LuizEdVS/Teste-cria-o-de-agentes)

Você também pode acessar diretamente a [pasta de agentes](https://github.com/LuizEdVS/Teste-cria-o-de-agentes/tree/main/.codex/agents).

Essa coleção reúne instruções para especialistas e continua evoluindo conforme realizo novos testes. Ela faz parte do meu processo de aprendizado e pode ter sido atualizada depois da criação desta versão do jogo.

## 🏴‍☠️ A história

O mar do arquipélago de Salina está se transformando em vidro.

No comando da embarcação **Andorinha**, você acompanha a cartógrafa **Nara** em uma jornada para recuperar três lentes e alcançar o **Farol da Vigília**.

Ao longo do caminho, será necessário explorar destinos, administrar recursos, enfrentar adversários e tomar decisões que influenciam o desfecho da viagem.

## 🎮 O que você encontra no jogo

- **Seis destinos** para explorar pela carta náutica.
- **Três ofícios iniciais**, com vantagens diferentes.
- Escolhas narrativas e consequências durante a aventura.
- Combates navais por turnos.
- Ações de ataque, defesa, precisão e reparo.
- Melhorias para o navio.
- Gerenciamento de moedas, casco e kits de reparo.
- Um enigma no observatório.
- Conteúdo opcional no estaleiro.
- **Três desfechos**, conforme as escolhas e condições da campanha.
- Diário de bordo.
- Ilustrações, música sintetizada e efeitos sonoros.
- Salvamento local, quando permitido pelo navegador.

## ▶️ Como baixar e jogar

1. Na página deste repositório, clique em **Code → Download ZIP**.
2. Extraia o conteúdo do arquivo baixado.
3. Localize o arquivo **index.html**.
4. Abra esse arquivo no **Google Chrome** ou **Microsoft Edge**.
5. Clique em **Iniciar viagem**, escolha seu ofício e comece a aventura.

**O jogo funciona offline depois do download.** As imagens, os estilos, as regras e o áudio estão incorporados ao HTML.

Não é necessário instalar bibliotecas, criar uma conta ou utilizar uma chave de API para jogar.

> Se você baixou uma edição anterior, o arquivo principal pode estar com o nome `Mare_de_Vidro.html`. Ele também pode ser aberto diretamente no navegador.

## 🕹️ Controles

| Ação | Controle |
| --- | --- |
| Escolher destinos e opções | Clique ou toque nos botões |
| Usar bordada no combate | Tecla `1` |
| Aparar no combate | Tecla `2` |
| Usar precisão no combate | Tecla `3` |
| Reparar o navio no combate | Tecla `4` |
| Abrir o diário durante a partida | Tecla `J` ou botão Diário |
| Abrir opções ou fechar uma janela | Tecla `Esc` |
| Ajustar o som | Controle de som e menu Opções |

As ações disponíveis dependem do estado da partida e dos recursos do navio.

O navegador pode exigir uma interação com a página antes de permitir a reprodução do áudio.

## 💾 Como funciona o salvamento

O progresso, as preferências e os desfechos descobertos são armazenados localmente no navegador por meio de `localStorage`.

Para continuar uma partida, abra o mesmo arquivo no mesmo navegador e selecione **Continuar viagem**.

Alguns pontos importantes sobre essa versão

- Não há sincronização de progresso entre dispositivos.
- Limpar os dados do navegador pode apagar a partida.
- A navegação privada ou o bloqueio de armazenamento podem impedir o salvamento.
- Mover ou renomear o HTML pode alterar o acesso ao progresso salvo, dependendo do navegador.
- Quando não consegue salvar, o jogo apresenta um aviso nas opções.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| HTML | Estrutura das telas |
| CSS | Aparência, organização visual e adaptação da interface |
| JavaScript | Regras, escolhas, combates e gerenciamento da partida |
| Web Audio API | Música sintetizada e efeitos sonoros |
| localStorage | Progresso e preferências no navegador |
| Imagens incorporadas | Ilustrações disponíveis sem downloads adicionais |

Esta distribuição concentra o jogo em um único HTML, sem servidor de aplicação ou etapa de compilação.

## 🧠 Como a IA participou

A criação contou com assistência de IA no ambiente ChatGPT/Codex, incluindo apoio à elaboração de código, narrativa, interface, ilustrações, áudio e verificações.

Minha participação envolveu definir o objetivo do experimento, orientar os pedidos e acompanhar a evolução das entregas.

Esse processo me permitiu explorar questões como

- Como escrever instruções claras para um agente.
- Como separar responsabilidades entre especialistas.
- Quais informações precisam ser compartilhadas entre as tarefas.
- Como integrar resultados produzidos em etapas diferentes.
- Como identificar inconsistências e solicitar correções.
- Como verificar se uma entrega realmente funciona.

**Os agentes participaram do desenvolvimento. Durante a partida, o jogo executa seu código no navegador, sem consultar modelos de IA.**

## 🧪 Estado atual do projeto

Esta é uma experiência curta, voltada ao estudo e à experimentação.

A versão contém uma campanha com início, desafios e desfechos, mas possui conteúdo limitado e espaço para melhorias em balanceamento, acessibilidade, compatibilidade e variedade de situações.

O jogo não possui multiplayer, navegação livre em mundo aberto ou geração de conteúdo por IA durante a partida.

Na preparação desta edição, foram realizadas verificações automatizadas da lógica da campanha e testes de interação no navegador, incluindo retomada de uma partida e conclusão de um dos finais. Isso não representa uma validação completa de todos os dispositivos e navegadores.

## 🤝 Feedback e contribuições

Se você jogou, encontrou um problema ou tem alguma sugestão, sua contribuição é muito bem-vinda!

Você pode abrir uma **issue** para compartilhar sua experiência ou enviar uma **pull request** com uma melhoria.

Ao relatar um problema, procure informar

- O navegador e o dispositivo utilizados.
- O que você estava fazendo.
- Os passos para reproduzir a situação.
- O resultado esperado.
- O que aconteceu de fato.

Também agradeço sugestões sobre organização do código, uso de agentes de IA, documentação, narrativa e mecânicas.

Estou aprendendo, e toda contribuição construtiva ajuda a melhorar o projeto e meu entendimento sobre esse processo.

## 👨‍💻 Autor e créditos

**Luiz Eduardo — [@LuizEdVS](https://github.com/LuizEdVS)**

Projeto desenvolvido com auxílio de agentes e ferramentas de inteligência artificial, como parte dos meus estudos sobre programação e colaboração entre agentes.

**Coleção de agentes do estudo**  
[LuizEdVS/Teste-cria-o-de-agentes](https://github.com/LuizEdVS/Teste-cria-o-de-agentes)

🌊 Obrigado por experimentar Maré de Vidro e acompanhar meu aprendizado!
