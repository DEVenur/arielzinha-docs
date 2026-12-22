# Política de Privacidade da Arielzinha

**Última atualização:** 22 de dezembro de 2026

## Resumo

Esta política explica quais informações a Arielzinha trata, para que são utilizadas e quais limitações existem nos controles de retenção e exclusão.

- **Identificadores:** IDs de usuário, servidor e canal do Discord são utilizados para comandos, configurações e permissões.
- **Dados persistidos:** configurações de servidores, preferências de usuários, favoritos, integrações e dados de vinculação ao Last.fm podem ser armazenados.
- **Comandos e mensagens:** o bot recebe mensagens para reconhecer comandos e pedidos por menção. O registro agregado de uso não identifica quem executou; o log detalhado de comandos é opcional e pode conter IDs de usuário.
- **Retenção:** os registros de uso e os arquivos de log possuem prazos distintos, definidos pelo responsável pela configuração da instância. Esses prazos não são opções disponibilizadas aos usuários pelo bot e não estabelecem um prazo global para todos os dados.
- **Terceiros:** a operação pode envolver Discord, Last.fm, provedores de música, hospedagem e infraestrutura.
- **Exclusão:** existe um fluxo de autoatendimento para apagar dados vinculados ao usuário, mediante confirmação. Ele não remove todos os registros operacionais, backups ou dados mantidos por terceiros.

## 1. Introdução

Esta Política de Privacidade se aplica ao bot de música **Arielzinha** para Discord e descreve o tratamento de dados realizado por sua implementação.

O tratamento efetivo pode variar conforme a configuração da instância, especialmente quanto ao banco de dados, aos registros de comandos, aos logs e às integrações habilitadas.

## 2. Informações tratadas

### 2.1. Identificadores e dados de contexto do Discord

Durante a operação, o bot utiliza identificadores como:

- ID do usuário que executa um comando;
- ID do servidor (guild) e do canal;
- informações de contexto necessárias para verificar permissões, cargos, canais e presença em canais de voz.

O bot também consulta, em tempo real, membros e estados de voz para executar funcionalidades do player. A implementação utiliza essas informações durante a operação; esta política não afirma que todo o histórico de presença seja armazenado.

### 2.2. Dados persistidos de usuários

A implementação possui registros associados ao ID do usuário que podem incluir:

- prefixo personalizado;
- links favoritos;
- dados de integração;
- token ou credenciais de integração, quando utilizados pelos recursos correspondentes;
- histórico ou informações recentes de faixas;
- nome de usuário, chave de sessão do Last.fm e preferência de scrobble;
- dados auxiliares necessários às funcionalidades do bot;
- dados de sessão do painel, quando a persistência estiver habilitada: ID e nome de usuário do Discord, nome global, avatar e informações dos servidores associados, além dos horários de criação e último acesso. O identificador interno da sessão é armazenado em hash; o cookie ou token bruto da sessão, token do Discord, IP e user-agent não são gravados nesse registro.

A chave de sessão do Last.fm é uma credencial de acesso à conta vinculada e deve ser tratada como informação sensível de autenticação.

### 2.3. Dados persistidos de servidores

Os registros associados aos servidores podem incluir:

- prefixo do servidor;
- configurações do player e dos canais de controle;
- skins e personalizações;
- cargos e configurações relacionadas ao uso do player;
- status de canal de voz e convites de escuta conjunta;
- outras preferências necessárias às funcionalidades habilitadas.

### 2.4. Filas, faixas e dados auxiliares

O bot pode salvar filas de reprodução associadas ao usuário, incluindo metadados das faixas, data de criação e ID do servidor. A implementação grava essas filas em arquivos locais.

O recurso de scrobble também mantém registros locais auxiliares de faixas que não puderam ser identificadas ou enviadas ao Last.fm. Há ainda caches locais de metadados e resultados de consultas. Esses arquivos não devem ser confundidos com um histórico completo de todas as mensagens ou de toda a atividade do usuário.

### 2.5. Mensagens, comandos, registro de uso e logs

O bot recebe mensagens dos servidores para reconhecer comandos com prefixo, menções e pedidos de música. Isso não significa que todas as mensagens sejam arquivadas.

A implementação possui mecanismos diferentes de registro:

- **Registro de uso (`usage_events`):** fica ativo para registrar, em nível agregado, quando e onde o bot é usado. Pode incluir horário, ID do bot, servidor e canais de texto/voz, tipo e nome do comando ou botão, resultado, rótulo de erro e latência. Eventos de reprodução também podem incluir título e autor da faixa, origem, duração, comando que a colocou na fila, tempo ouvido e motivo do encerramento. Esse registro não inclui ID, nome, avatar ou outros identificadores de quem executou o comando, nem o texto digitado na busca.
- **`COMMAND_LOG`:** é opcional e vem desativado por padrão. Quando ativado, registra comandos de usuários que não são os proprietários, incluindo `user_id`, `guild_id`, nome qualificado do comando e parâmetros resumidos. Para comandos de prefixo, o texto livre normalmente é representado pelo tamanho; servidores explicitamente configurados em `LOG_DEBUG_GUILDS` podem registrar também o texto, limitado, saneado e com segredos redigidos.
- **Logs técnicos em arquivo:** `LOG_FILE=auto` é o padrão: o arquivo diário fica habilitado fora da imagem Docker e desabilitado dentro dela; o operador também pode forçar `on` ou `off`. Quando ativo, os arquivos ficam em `.logs/disnake-AAAA-MM-DD.log`. A retenção é definida pelo operador da instância por meio da variável de ambiente `LOG_RETENTION_DAYS` (183 dias por padrão; faixa aceita de 30 a 730 dias). `LOG_RETENTION_HOLD=true` suspende a poda desses arquivos.
- **Saída do processo:** mensagens de diagnóstico e logs também podem aparecer no console/saída padrão. A plataforma de hospedagem pode capturar e reter essa saída de acordo com suas próprias configurações.

O registro de uso tem retenção própria, descrita na seção 5. Os logs de arquivo seguem `LOG_RETENTION_DAYS` apenas quando o arquivo está habilitado. Esses controles não definem prazo para a saída capturada pela hospedagem nem para todos os outros dados.

## 3. Finalidades do tratamento

Os dados são utilizados para:

- executar comandos e controlar a reprodução de música;
- aplicar configurações, permissões e preferências de usuários e servidores;
- manter favoritos, filas salvas e recursos de personalização;
- vincular contas Last.fm e registrar faixas quando o usuário habilita o scrobble;
- manter integrações e recursos associados;
- diagnosticar erros, monitorar o funcionamento e investigar abusos, quando os registros correspondentes estiverem habilitados.

## 4. Serviços de terceiros e compartilhamento

A utilização do bot pode envolver os seguintes serviços:

- **Discord:** plataforma na qual o bot recebe comandos, identificadores, contexto de servidor e eventos necessários às funcionalidades.
- **Last.fm:** quando a integração é configurada, o bot utiliza a API do Last.fm para autenticar a conta, consultar informações e enviar dados de faixas para now playing e scrobble. Isso pode incluir nome do artista, título, álbum, duração e chave de sessão.
- **Serviços de música:** conforme a fonte e a funcionalidade utilizada, consultas e metadados podem ser processados por serviços como Spotify, Deezer e servidores Lavalink configurados na instância.
- **Hospedagem e banco de dados:** os dados podem ser armazenados na infraestrutura local do operador ou em MongoDB, conforme a configuração da instância. O provedor de hospedagem e o provedor de banco de dados podem ter acesso técnico aos dados sob sua infraestrutura.

**Observação técnica sobre Last.fm:** na implementação consultada, as requisições à API utilizam HTTPS. Nas operações autenticadas, a chave de sessão e os parâmetros de assinatura são enviados no corpo de uma requisição POST, e não na URL.

Não vendemos dados pessoais. O operador da instância deve avaliar os serviços de terceiros efetivamente habilitados e as respectivas políticas e condições.

## 5. Armazenamento e retenção

A implementação suporta armazenamento em TinyMongo local ou MongoDB, conforme a configuração. Além disso, determinados dados auxiliares — incluindo dados de scrobble, caches e filas salvas — são gravados em arquivos locais.

Há controles automáticos de expiração independentes entre si:

- **Registro de uso (`USAGE_RETENTION_DAYS`):** 30 dias por padrão; o operador da instância pode definir outro valor entre 1 e 365 dias. No MongoDB, a expiração é feita por índice TTL; no banco local, uma rotina de poda é executada a cada hora. O prazo vale para a coleção `usage_events`, não para os demais dados do usuário ou do servidor.
- **Logs técnicos em arquivo (`LOG_RETENTION_DAYS`):** 183 dias por padrão; o operador da instância pode definir outro valor entre 30 e 730 dias. Aplica-se somente aos arquivos diários `.logs/disnake-AAAA-MM-DD.log`, quando `LOG_FILE` mantém o arquivo habilitado. A poda ocorre na inicialização, na troca do dia e durante a manutenção periódica. `LOG_RETENTION_HOLD=true` suspende essa poda enquanto estiver ativo.
- **Sessões do painel (`PANEL_SESSION_TTL_HOURS` e `PANEL_SESSION_IDLE_MINUTES`):** expiram pelo limite que ocorrer primeiro: 12 horas de duração máxima ou 60 minutos de inatividade por padrão. O operador da instância pode definir esses limites, respectivamente, entre 1 e 168 horas e entre 5 e 1.440 minutos. As sessões só sobrevivem a reinícios quando `PANEL_SESSION_PERSIST=true` e um segredo persistente está configurado; nesse caso, são armazenadas no MongoDB ou em arquivo local. Sem segredo persistente, as sessões não sobrevivem ao reinício. Com `PANEL_SESSION_PERSIST=false`, a persistência é desativada e as sessões salvas são apagadas na próxima inicialização.

`LOG_RETENTION_HOLD` não suspende a expiração de `usage_events`, e `USAGE_RETENTION_DAYS` não controla logs técnicos. Nenhuma dessas variáveis define a retenção de configurações de usuários/servidores, favoritos, integrações, filas salvas, caches, backups, logs de acesso de outros serviços ou registros mantidos pela hospedagem. Esses dados seguem mecanismos próprios ou dependem das ações e políticas do operador/provedor.

Remover o bot de um servidor interrompe sua operação naquele servidor, mas não remove automaticamente os registros existentes no banco de dados, arquivos locais, backups ou logs da hospedagem.

## 6. Segurança

O operador deve proteger os arquivos de banco de dados, backups, variáveis de ambiente, tokens e chaves de sessão, restringindo o acesso às pessoas autorizadas. A segurança também depende da configuração e das práticas do provedor de hospedagem e do banco de dados.

Não é correto interpretar esta política como uma garantia de criptografia em repouso, criptografia em trânsito em todos os serviços ou segurança absoluta. O uso de HTTPS na integração Last.fm não altera as práticas de transporte ou armazenamento dos demais serviços.

## 7. Solicitações de acesso, correção ou exclusão

A implementação disponibiliza o comando `/apagar_meus_dados` no Discord e a opção de apagamento na área da conta do painel. O pedido exige confirmação explícita; no painel, também depende de uma sessão autenticada recentemente. O fluxo apaga os dados vinculados ao usuário nos armazenamentos cobertos pela rotina, incluindo dados de conta e preferências pessoais, integrações e vínculo com Last.fm, registros locais de scrobble, configurações pessoais de rádio, favoritos personalizados associados ao usuário, playlists de sua propriedade, conexões vinculadas e arquivos de filas salvas. Referências do usuário em estações de rádio compartilhadas são anonimizadas, em vez de a estação inteira ser removida. Caches, conexões ativas e sessões do painel também são limpos.

Esse apagamento não equivale à eliminação de todos os registros relacionados à atividade do usuário. Ele não apaga configurações gerais de servidores, eventos agregados de `usage_events` (que não contêm ID de quem executou, mas podem conter IDs e nomes de servidor/canal e metadados de faixas), logs técnicos, backups, saída já capturada pela hospedagem ou dados mantidos por serviços externos. O processo também gera uma linha de auditoria técnica que contém o ID do usuário, a origem e o resultado do pedido, contagens e duração. Essa linha pode permanecer nos logs até a retenção aplicável ao arquivo ou à plataforma de hospedagem.

Se o fluxo informar que o apagamento foi parcial, alguns armazenamentos não puderam ser limpos; entre em contato com o operador pelo [servidor oficial de suporte no Discord](https://dcserver.link/brasilpokedrink). Para pedidos de acesso ou correção, ou dúvidas sobre dados que não são cobertos pelo fluxo automático, utilize o mesmo canal. Não envie senhas, tokens ou chaves de sessão.

A exclusão de backups e registros mantidos pelo provedor de hospedagem ou por serviços externos depende também das políticas e dos recursos desses provedores.

## 8. Privacidade de menores

O uso da Arielzinha deve respeitar os requisitos de idade aplicáveis ao Discord e à legislação da região do usuário. O operador não deve permitir o uso do serviço em desacordo com esses requisitos.

## 9. Alterações nesta política

Esta política pode ser atualizada para refletir mudanças no código, nas configurações ou nos serviços utilizados. A versão vigente será publicada neste repositório.

## 10. Contato

Para dúvidas ou solicitações relacionadas aos dados tratados pela instância Arielzinha, utilize o [servidor oficial de suporte no Discord](https://dcserver.link/brasilpokedrink).
