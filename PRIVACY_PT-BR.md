# Política de Privacidade do sBikeBridge

Última atualização: 2026-12-09

## Resumo

O sBikeBridge funciona no seu Mac. Não há contas, nem conexão com a nuvem, nem análise de uso, nem publicidade. Seus passeios, rotas e ajustes ficam no seu Mac. O app só se conecta à internet para três coisas: a exibição do mapa com os Mapas da Apple, o carregamento de dados de elevação e — somente se você ativar — a busca de lugares da Apple para dar nome às rotas. Com seus próprios mapas offline e sem dados de elevação da internet, nada sai do seu Mac. Tudo isso está descrito a seguir.

## Quais dados o app processa

- **Passeios do seu ciclocomputador.** Quando seu aparelho Garmin ou Bryton aparece como unidade via USB e você concedeu acesso uma vez na caixa de diálogo de abertura, o app lê as gravações (trajeto, tempos, altitude, frequência cardíaca, cadência, potência) e as copia para a sua biblioteca de passeios.
- **Arquivos que você importa** (FIT, GPX, TCX e outros) e **fotos** que você anexa a um passeio. O app não acessa nenhum arquivo sem a sua seleção; o macOS garante isso por meio do App Sandbox.
- **Dados de GPS para fotos.** Quando você atribui a fotos as posições de um passeio, o app grava a posição, a altitude e a hora do GPS em cópias das fotos — nos originais, somente se você escolher.
- **O que você informa em “Meu Perfil” e “Minhas Bicicletas”** (por exemplo, peso, ano de nascimento, bicicletas). Isso é usado apenas para análises no seu Mac, como a potência estimada.

## O que o app guarda no seu Mac

- **A biblioteca de passeios** na pasta que você escolheu para ela: os passeios, suas notas, palavras-chave e anexos, suas bicicletas, as comparações e as rotas conhecidas detectadas. Enquanto a biblioteca está aberta, ela também contém um pequeno arquivo de bloqueio com o nome do seu computador, para que dois computadores não gravem na mesma biblioteca ao mesmo tempo.
- **Ajustes, cópias de segurança dos ajustes dos aparelhos e caches** no contêiner protegido do app. Os caches (rotas simplificadas para comparação e busca) podem ser recriados a qualquer momento.
- **Dados de elevação**, se você os carregar, na pasta que você escolheu para eles.
- **A permissão do macOS para reabrir sua biblioteca, seus mapas e seus aparelhos na próxima abertura do app.** São guardados os caminhos das pastas, não o conteúdo delas.

Tudo isso é removido quando você apaga o app, o contêiner dele e a sua biblioteca.

## Conexões com a internet

**Exibição do mapa com os Mapas da Apple.** Com os Mapas da Apple como fonte do mapa, o app carrega blocos de mapa da área que você está vendo. A Apple recebe a solicitação dessa área — não o seu passeio inteiro e nenhuma informação sobre quais rotas você percorre. Se você escolher seus próprios **mapas offline** nos ajustes, nenhum mapa é carregado da internet.

**Dados de elevação.** Para a correção de altitude e para fotos posicionadas ao lado do trajeto, o app pode usar um modelo de elevação. Ele baixa as partes que faltam dos “Terrain Tiles”, de uso livre, na Amazon Web Services. Só é transmitido o nome de um bloco — um quadrado de 1° × 1°, cerca de 100 × 100 km —, não os locais dos seus passeios nem das suas fotos. Os dados só são carregados se você tiver escolhido uma pasta para o modelo de elevação e, nesse caso,
- ao atribuir dados de GPS a fotos e na correção de altitude de um passeio, sempre depois de perguntar a você,
- em “Ajustes” › “Mapa”, ao clicar em um botão,
- sem perguntar somente se você ativou a correção de altitude na importação e, junto com ela, “Carregar automaticamente os blocos que faltam para isso”.

Depois disso, o modelo de elevação funciona sem internet.

**Sugestões de nomes para rotas.** Em “Ajustes” › “Geral” você escolhe de onde vêm os nomes das suas rotas conhecidas: somente à mão, dos mapas offline (ambos sem internet) ou dos mapas offline e, fora deles, da busca de lugares da Apple. Somente com a terceira opção o app envia à Apple **pontos isolados** de uma rota sem nome — o ponto de retorno e, se necessário, a largada, a chegada e o ponto mais alto — e recebe nomes de lugares em troca. Trajetos, tempos e outros dados não são transmitidos; cada sugestão só é aplicada depois que você a confirma. Se os mapas offline estiverem escolhidos como fonte do mapa, o app nunca consulta a Apple.

Aos Mapas da Apple e à busca de lugares se aplica a Política de Privacidade da Apple; segundo a Apple, essas solicitações não são associadas ao seu ID Apple (Apple ID). Aos dados de elevação se aplica o aviso de privacidade da Amazon Web Services. Como em qualquer conexão com a internet, o serviço vê o endereço IP da sua conexão.

## Permissões

- **Arquivos e pastas que você seleciona** — biblioteca, importações, fotos, mapas, dados de elevação e seu ciclocomputador como unidade. O app não tem acesso a outros arquivos.
- **Acesso à rede (saída)** — somente para as conexões descritas acima. O app não contata nenhum outro endereço e não envia relatórios.

## Sem compartilhamento, sem análise de uso

Não há publicidade, nem análise de uso, nem relatórios de falhas para terceiros, nem contas. O app não compartilha seus passeios com ninguém; somente quando você mesmo exporta é criado um arquivo que fica sob o seu controle.

## Contato

Andreas Heiligtag · support@swiftappsbavaria.com
