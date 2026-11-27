# ZERO TO ONE — v1.0

Aplicativo pessoal de calistenia, mobile-first, sem dependências externas, sem servidor próprio, sem conta e sem API de IA. Português brasileiro. A configuração inicial é de 5 sessões semanais de até 20 minutos (3 de força e 2 leves), com descanso aos fins de semana. O código não contém seu nome, altura ou peso: esses dados opcionais são inseridos no Perfil e ficam no aparelho.

## Publicar gratuitamente no GitHub Pages

1. Entre no GitHub e crie um repositório público chamado `zero-to-one`. Não inclua dados pessoais nem arquivos de backup.
2. Extraia o ZIP e envie **os arquivos de dentro da pasta** para a raiz do repositório (não coloque a pasta inteira dentro de outra pasta). O `index.html` deve estar no primeiro nível.
3. Acesse Settings > Pages. Em Build and deployment, selecione Deploy from a branch, branch `main`, pasta `/ (root)`, e salve.
4. Confira a conclusão da implantação em Actions e abra a URL indicada em Settings > Pages. Se o nome da conta for DudsFR e o repositório for zero-to-one, o endereço esperado é `https://dudsfr.github.io/zero-to-one/` (não publicado nem verificado por este arquivo).
5. Abra o endereço no celular. No iPhone, use Safari > Compartilhar > Adicionar à Tela de Início. No Android, use Chrome > menu > Instalar aplicativo ou Adicionar à tela inicial (o nome depende do navegador). No computador, use o navegador.
6. Visite o aplicativo online primeiro; o service worker armazena os recursos para uso offline. Depois de carregar a versão instalada, teste ativando o modo avião e reabrindo.

## O que está incluído

- Calendário, sessões guiadas e em lista, treino editável com limites de segurança.
- Demonstrações esquemáticas animadas e instruções de execução.
- Registro de séries com resultado real e dificuldade percebida; cronômetro de descanso ajustável e pausável.
- Histórico e gráficos SVG de resultados individuais por exercício (não há dependência de Chart.js).
- Progressão automática após duas sessões completas e toleradas, regressão ou redução de alvo quando necessário. Registro de dor pausa o movimento; não retome até o desconforto estar resolvido.
- XP, níveis, conquistas e árvore de habilidades. XP recompensa sessões, não autoriza habilidades. As metas avançadas são exibidas, mas seus treinos não foram implementados nesta versão inicial; alguns movimentos necessitam de equipamento apropriado, avaliação e preparação adicional.
- Dados no IndexedDB com fallback localStorage, exportação/importação de backup JSON, metas pessoais editáveis.
- PWA instalável e cache offline após a primeira carga online, sujeitos ao suporte do navegador. Lembretes somente com o app aberto, conforme permissão e suporte. Não há notificações agendadas garantidas quando fechado.

## Segurança e dados

O treino inicial é conservador, mas não substitui avaliação individual por profissional de educação física. Não use barra instável, nem salte para alcançar a barra. Interrompa exercício com dor, tontura ou mal-estar. Registre apenas o que efetivamente realizou, e não tente cumprir todos os alvos à custa da técnica. Pare aos 20 minutos se necessário. O plano não foi avaliado presencialmente. As ilustrações são esquemáticas, não vídeos profissionais.

O progresso é por dispositivo e navegador. Limpar dados do site, perder o aparelho ou desinstalar o app pode causar perda de dados; faça backups no Perfil. O backup contém seus registros pessoais: não o publique no GitHub. Para trocar de aparelho, exporte e importe o arquivo localmente.

## Verificação desta entrega

Sintaxe JavaScript e service worker verificadas com Node. Testes de lógica em ambiente JavaScript: renderização das cinco telas como HTML, calendário, criação de sessão, progressão, pausa por dor, XP, histórico, gráfico, validação do backup e conquistas. A política do navegador de testes bloqueou a navegação local, portanto não foi possível verificar cliques reais, instalação PWA, cache offline, persistência IndexedDB, notificações ou comportamento visual em dispositivos reais. Faça esses testes após a publicação antes do uso regular.

## Teste de aceitação sugerido

- Início: clique em treino de um dia útil, inicie a sessão e alterne os modos guiado/lista.
- Registre um resultado real, confira o cronômetro, pause e ajuste o tempo; finalize a sessão e veja os registros em Evolução.
- Recarregue a página e verifique se o histórico permaneceu. Exporte um backup, e teste importação apenas com dados de teste.
- Confira navegação e instalação no celular; teste modo avião após primeira carga online. Confirme permissão de notificação e horário de lembrete com aplicativo aberto.
- Se os resultados forem simulados, apague os dados pelo Perfil antes de começar a usar de verdade.
