# Maré de Vidro

**Uma aventura curta de piratas criada como experimento de aprendizado com agentes de inteligência artificial.**

Projeto de **[Luiz Eduardo — @LuizEdVS](https://github.com/LuizEdVS)**, no contexto de estudos do projeto Programação Dado.

> Eu, Luiz Eduardo, utilizei agentes de IA para desenvolver este jogo como uma forma prática de aprender e entender como esses agentes funcionam. Meu objetivo foi explorar como dividir tarefas, orientar especialistas e reunir suas entregas em um resultado jogável. Maré de Vidro é uma versão curta de teste para aprendizado, com escopo reduzido e espaço para melhorias.

## Repositório dos agentes de IA

Minha coleção de agentes está em **[LuizEdVS/Teste-cria-o-de-agentes](https://github.com/LuizEdVS/Teste-cria-o-de-agentes)**.

As definições podem ser consultadas na **[pasta .codex/agents](https://github.com/LuizEdVS/Teste-cria-o-de-agentes/tree/main/.codex/agents)**.

Esse repositório faz parte dos meus estudos sobre agentes especializados. O link identifica a coleção de agentes que organizo, sem representar um registro de execução de cada arquivo durante a criação deste jogo. A coleção pode evoluir independentemente desta versão.

## Sobre o jogo

O mar do arquipélago de Salina está virando vidro. No comando da embarcação **Andorinha**, você acompanha a cartógrafa Nara em uma viagem para recuperar três lentes, alcançar o Farol da Vigília e decidir o destino das rotas do arquipélago.

A experiência combina exploração por uma carta náutica, escolhas narrativas, gestão de recursos, um enigma e combates navais por turnos. É uma campanha curta com começo, desenvolvimento e desfecho.

## O que esta versão oferece

- Seis destinos no arquipélago.
- Três ofícios iniciais com vantagens diferentes.
- Três lentes para recuperar durante a aventura.
- Batalhas navais por turnos, com ataque, defesa, precisão e reparos.
- Melhorias para o navio e gerenciamento de moedas, casco e kits.
- Enigma no observatório e conteúdo opcional no estaleiro.
- Três desfechos, sujeitos às escolhas e condições da campanha.
- Diário de bordo para acompanhar a história.
- Ilustrações, música sintetizada e efeitos sonoros incorporados ao HTML.
- Ajustes de som, volume e redução de movimentos.
- Salvamento local, quando permitido pelo navegador.

## Como baixar e jogar

1. Baixe este repositório pelo menu **Code → Download ZIP** do GitHub.
2. Extraia o conteúdo do ZIP para uma pasta no seu computador.
3. Abra o arquivo **index.html** no Chrome ou Edge.
4. Clique em **Iniciar viagem**, escolha seu ofício e siga as opções na tela.

Você também pode baixar apenas o arquivo `index.html` usando a opção de download do arquivo no GitHub. Ele contém todos os recursos necessários para esta edição.

**Depois do download, o jogo funciona offline.** Não é necessário instalar bibliotecas, criar conta, usar uma chave de API ou contratar um serviço de IA para jogar.

Os agentes participaram do processo de criação. A partida roda como um jogo em JavaScript no navegador, sem chamadas a modelos de IA durante a execução.

## Controles

| Ação | Controle |
| --- | --- |
| Selecionar destinos e decisões | Clique ou toque nos botões |
| Bordada durante um combate | Tecla `1` |
| Aparar durante um combate | Tecla `2` |
| Precisão durante um combate | Tecla `3` |
| Reparar durante um combate | Tecla `4` |
| Abrir o diário durante a partida | Tecla `J` ou botão Diário |
| Abrir opções ou fechar uma janela | Tecla `Esc` |
| Ajustar o áudio | Botão de som e menu Opções |

As ações de combate dependem dos recursos e do estado da partida. A música pode começar somente depois de uma interação com a página.

## Salvamento e dados

O jogo utiliza `localStorage` para guardar o progresso, os desfechos descobertos e as preferências no navegador.

Para retomar, abra o mesmo arquivo no mesmo navegador e selecione **Continuar viagem**. O comportamento do armazenamento de arquivos locais pode variar entre navegadores. Mover ou renomear o arquivo também pode fazer o navegador utilizar outro espaço de armazenamento.

Limpar os dados do navegador pode apagar a partida. A navegação privada ou o bloqueio do armazenamento podem impedir a persistência. O jogo apresenta um aviso nas opções quando não consegue salvar.

Esta versão não possui conta, sincronização em nuvem ou transferência de progresso entre dispositivos. Não inclui ferramentas de análise de público, anúncios ou requisições externas durante a partida.

## Tecnologias e organização

| Arquivo | Finalidade |
| --- | --- |
| `index.html` | Jogo completo, com HTML, CSS, JavaScript e imagens incorporados |
| `README.md` | Apresentação, objetivo educacional e instruções |
| `CREDITOS.md` | Responsabilidade pelo projeto e participação da IA |
| `.gitignore` | Exclusão de arquivos temporários comuns |

A interface usa HTML e CSS. As regras, escolhas e batalhas usam JavaScript. O áudio é sintetizado com a Web Audio API. As imagens estão incorporadas como dados no próprio HTML.

Não há servidor de aplicação, banco de dados remoto, dependências externas ou etapa de compilação nesta distribuição. O código-fonte está dentro de `index.html` e pode ser aberto em um editor de texto.

## Como colocar no seu GitHub

Extraia o pacote e envie os arquivos desta pasta para a raiz do repositório destinado ao jogo. Envie os arquivos extraídos para que o GitHub apresente o README e disponibilize o HTML individualmente.

O nome `index.html` também permite usar esta edição em uma hospedagem de páginas estáticas, como GitHub Pages. A hospedagem precisa ser configurada no repositório pelo responsável. Este pacote não pressupõe que exista uma página pública do jogo já publicada.

## O que este experimento busca ensinar

- Definir funções e instruções para agentes especialistas.
- Dividir uma tarefa maior em entregas menores.
- Coordenar narrativa, interface, programação, ilustrações e áudio.
- Revisar a coerência entre entregas geradas com assistência de IA.
- Testar regras e corrigir problemas em um produto integrado.
- Documentar decisões e compartilhar um resultado que outras pessoas possam experimentar.

O uso de agentes exige orientação, revisão e testes. Ter instruções de especialistas em um repositório não executa tarefas automaticamente. A execução depende do ambiente e das ferramentas utilizadas.

## Estado e limitações

Esta é uma **versão curta de teste educacional**. O conteúdo, a variedade de desafios e a duração foram limitados para permitir a experimentação do processo de criação com agentes.

O projeto não representa uma produção comercial finalizada. Não há multiplayer, mundo aberto de navegação livre, conteúdo gerado durante a partida ou suporte garantido a todos os dispositivos.

Na preparação desta edição, a lógica da campanha passou por verificações automatizadas, incluindo combinações de caminhos e desfechos. A interface foi exercitada no navegador, com retomada de uma partida e conclusão de um dos finais. Esses testes não equivalem a uma validação de todos os navegadores e aparelhos.

## Feedback

Sugestões e relatos de problemas ajudam o aprendizado. Ao abrir uma issue, informe o navegador, o dispositivo, os passos para reproduzir o problema, o resultado esperado e o resultado observado. Uma imagem pode ajudar quando o problema for visual.

## Créditos e licença

Veja [CREDITOS.md](CREDITOS.md) para os detalhes da participação de Luiz Eduardo e das ferramentas de IA.

Nenhuma licença de reutilização foi definida nesta distribuição. A escolha de uma licença fica a cargo de Luiz Eduardo antes de conceder permissões específicas de reutilização do projeto e de seus recursos.
