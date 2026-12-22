# Política de Privacidade da Arielzinha

**Última atualização:** 22 de dezembro de 2026

## 1. Sobre esta política

Esta política explica como a **Arielzinha**, um bot de música para Discord, trata informações quando você interage com o serviço. Ela descreve quais dados podem ser utilizados, por que são necessários, com quem podem ser compartilhados e quais opções você tem para solicitar sua exclusão.

Alguns dados são tratados apenas enquanto o bot está funcionando; outros podem ser mantidos para oferecer preferências, integrações e recursos entre sessões. O tratamento também pode variar conforme os recursos utilizados.

## 2. Informações que podem ser tratadas

### Dados do Discord

Para responder aos comandos e operar nos servidores, a Arielzinha utiliza identificadores e informações disponibilizadas pelo Discord, como:

- ID da sua conta;
- IDs e nomes de servidores e canais;
- informações necessárias para verificar permissões, cargos e participação em canais de voz.

O bot pode consultar membros e estados de voz durante a execução de recursos do player. Isso não significa que um histórico completo da sua presença em canais de voz seja armazenado.

### Preferências e informações associadas à sua conta

Conforme os recursos utilizados, podem ser armazenados dados associados à sua conta, como prefixo personalizado, links favoritos, preferências, informações recentes de faixas, configurações pessoais de rádio e dados necessários às integrações.

Se você vincular sua conta do Last.fm, podem ser tratados seu nome de usuário, chave de sessão e preferência de scrobble. A chave de sessão permite acesso à conta vinculada por meio da integração e deve ser protegida como uma credencial.

Se você utilizar o painel web, poderão ser tratados dados necessários para manter sua sessão, como ID e nome de usuário do Discord, nome global, avatar, informações dos servidores associados e horários de criação e último acesso. O identificador interno da sessão é armazenado em formato de hash. O registro da sessão não armazena o token bruto da sessão, o token do Discord, seu endereço IP ou user-agent.

### Configurações dos servidores

Para manter o funcionamento do bot, podem ser armazenadas configurações associadas ao servidor, incluindo prefixo, canais de controle, personalizações do player, cargos e preferências relacionadas à reprodução.

### Filas, faixas e dados auxiliares

Filas de reprodução salvas podem conter metadados das faixas, data de criação e ID do servidor. O recurso de scrobble também pode manter registros auxiliares de faixas que não puderam ser identificadas ou enviadas ao Last.fm. Caches podem guardar temporariamente metadados e resultados de consultas.

Esses dados não representam um arquivo completo de todas as mensagens ou de toda a sua atividade no Discord.

### Mensagens, comandos e registros técnicos

Arielzinha recebe mensagens para reconhecer comandos, menções e pedidos de música. Isso não significa que todas as mensagens enviadas nos servidores sejam arquivadas.

Para acompanhar o funcionamento do serviço, podem ser mantidos registros agregados de uso. Eles podem conter horário, servidor e canais utilizados, comando ou botão acionado, resultado da operação, latência e informações da faixa reproduzida. Esses registros agregados não identificam a pessoa que executou o comando e não incluem o texto digitado em uma busca.

Também podem existir registros técnicos mais detalhados. Dependendo das configurações de funcionamento, eles podem incluir o ID do usuário, o comando executado e parâmetros resumidos. Em situações específicas de diagnóstico, texto limitado e tratado para remover informações sensíveis também pode ser registrado.

Arquivos de log e mensagens técnicas produzidas durante a execução podem conter informações adicionais. A plataforma de hospedagem também pode registrar e armazenar dados operacionais de acordo com suas próprias práticas.

## 3. Como utilizamos essas informações

As informações são utilizadas para:

- executar comandos e controlar a reprodução de música;
- aplicar configurações, permissões e preferências;
- manter favoritos, filas salvas e personalizações;
- conectar sua conta do Last.fm e enviar faixas para now playing e scrobble, quando você habilita esse recurso;
- disponibilizar recursos do painel e outras integrações;
- identificar falhas, acompanhar a estabilidade e investigar uso indevido do serviço.

## 4. Serviços de terceiros

O funcionamento da Arielzinha pode envolver serviços externos:

- **Discord:** fornece a plataforma, os comandos, identificadores e eventos necessários ao funcionamento do bot.
- **Last.fm:** quando você vincula sua conta, a integração pode consultar informações e enviar dados de faixas, como artista, título, álbum e duração.
- **Serviços de música:** dependendo da fonte escolhida e do recurso utilizado, consultas e metadados podem ser processados por serviços como Spotify, Deezer e servidores Lavalink.
- **Hospedagem e banco de dados:** são utilizados para manter o bot em funcionamento e armazenar as informações necessárias aos recursos oferecidos. A Arielzinha está atualmente hospedada na [Altare](https://altare.gg/). Como provedora de hospedagem, a Altare pode processar informações e arquivos armazenados no servidor, além de dados técnicos necessários à segurança e à operação da infraestrutura. O tratamento de dados sob responsabilidade da Altare é descrito em sua [Política de Privacidade](https://altare.gg/en/privacy).

Esses serviços recebem ou processam apenas as informações necessárias às funcionalidades que dependem deles, conforme suas próprias operações e políticas. A comunicação com a API do Last.fm utiliza HTTPS; nas operações autenticadas, a chave de sessão é enviada no corpo da requisição, e não na URL.

Não vendemos dados pessoais.

## 5. Armazenamento e retenção

As informações podem ser mantidas em banco de dados e em arquivos utilizados pelo serviço. O período de armazenamento depende do tipo de informação e da finalidade.

Os registros agregados de uso têm retenção padrão de 30 dias, mas esse período pode variar. Arquivos de logs técnicos, quando mantidos, têm retenção padrão de 183 dias, também sujeita a alterações. Sessões do painel normalmente expiram após até 12 horas ou 60 minutos de inatividade, o que ocorrer primeiro.

Esses períodos não representam um prazo geral para todos os dados. Preferências, configurações, favoritos, integrações, filas salvas, caches e backups podem seguir regras diferentes. A hospedagem e os serviços externos também podem manter seus próprios registros conforme suas políticas.

Remover a Arielzinha de um servidor interrompe sua atuação naquele servidor, mas não apaga automaticamente os dados que já tenham sido armazenados.

## 6. Segurança

São adotadas medidas técnicas para proteger as informações utilizadas pelo serviço. Ainda assim, nenhum sistema pode garantir segurança absoluta. A proteção dos dados também depende dos serviços de hospedagem, banco de dados e terceiros envolvidos.

Não afirmamos que todos os dados estejam criptografados em repouso ou que todos os serviços utilizem os mesmos mecanismos de segurança.

## 7. Seus direitos e como solicitar a exclusão

Você pode solicitar a exclusão dos dados associados à sua conta pelo comando `/apagar_meus_dados` no Discord ou pela opção de apagamento na área da conta do painel. O procedimento exige confirmação; pelo painel, é necessário também estar em uma sessão autenticada recentemente.

O processo remove os dados pessoais cobertos pela rotina de exclusão, incluindo preferências, dados de integração e vínculo com Last.fm, registros locais de scrobble, configurações pessoais de rádio, favoritos personalizados, playlists de sua propriedade, conexões vinculadas, filas salvas e sessões do painel. Referências associadas a você em estações de rádio compartilhadas são anonimizadas, sem excluir a estação inteira.

A exclusão não remove necessariamente todos os registros operacionais. Configurações gerais dos servidores, registros agregados de uso, logs técnicos, backups, dados já capturados pela hospedagem e informações mantidas por serviços externos podem permanecer. O procedimento também pode gerar um registro técnico de auditoria para comprovar o resultado da solicitação.

Se o processo indicar que a exclusão foi parcial, ou se você quiser solicitar acesso ou correção de informações, entre em contato pelo [servidor oficial de suporte no Discord](https://dcserver.link/brasilpokedrink). Não envie senhas, tokens ou chaves de sessão.

A exclusão de dados mantidos diretamente por serviços externos deve ser solicitada também aos respectivos provedores, conforme os procedimentos deles.

## 8. Privacidade de menores

O uso da Arielzinha deve respeitar os requisitos de idade aplicáveis ao Discord e à legislação da sua região.

## 9. Alterações nesta política

Esta política poderá ser atualizada quando houver mudanças relevantes no funcionamento da Arielzinha ou no tratamento de informações. A versão vigente estará disponível nesta página.

## 10. Contato

Para dúvidas ou solicitações relacionadas à privacidade e aos dados tratados pela Arielzinha, utilize o [servidor oficial de suporte no Discord](https://dcserver.link/brasilpokedrink).
