# Política de Privacidade do sBikeBridge

Última atualização: 2026-12-09

## Resumo

O sBikeBridge funciona no seu Mac. Não há contas, nem ligação à nuvem, nem análise de utilização, nem publicidade. Os seus passeios, rotas e definições ficam no seu Mac. A aplicação só se liga à internet para três coisas: a apresentação do mapa com os Mapas da Apple, o carregamento de dados de altitude e — apenas se o ativar — a pesquisa de locais da Apple para dar nome às rotas. Com os seus próprios mapas offline e sem dados de altitude da internet, nada sai do seu Mac. Tudo isto está descrito a seguir.

## Que dados a aplicação processa

- **Passeios do seu ciclocomputador.** Quando o seu aparelho Garmin ou Bryton aparece como unidade através de USB e já concedeu acesso uma vez na caixa de diálogo de abertura, a aplicação lê as gravações (trajeto, tempos, altitude, frequência cardíaca, cadência, potência) e copia-as para a sua biblioteca de passeios.
- **Ficheiros que importa** (FIT, GPX, TCX e outros) e **fotos** que anexa a um passeio. A aplicação não acede a nenhum ficheiro sem a sua seleção; o macOS garante-o através da App Sandbox.
- **Dados de GPS para fotos.** Quando atribui a fotos as posições de um passeio, a aplicação grava a posição, a altitude e a hora do GPS em cópias das fotos — nos originais, apenas se assim o escolher.
- **O que introduz em «O meu perfil» e «As minhas bicicletas»** (por exemplo, peso, ano de nascimento, bicicletas). Estes dados são usados apenas para análises no seu Mac, como a potência estimada.

## O que a aplicação guarda no seu Mac

- **A biblioteca de passeios** na pasta que escolheu para ela: os passeios, as respetivas notas, palavras-chave e anexos, as suas bicicletas, as comparações e as rotas conhecidas detetadas. Enquanto a biblioteca está aberta, contém também um pequeno ficheiro de bloqueio com o nome do seu computador, para que dois computadores não escrevam na mesma biblioteca ao mesmo tempo.
- **Definições, cópias de segurança das definições dos aparelhos e caches** no contentor protegido da aplicação. As caches (rotas simplificadas para comparação e pesquisa) podem ser recriadas a qualquer momento.
- **Dados de altitude**, se os carregar, na pasta que escolheu para eles.
- **A autorização do macOS para voltar a abrir a sua biblioteca, os seus mapas e os seus aparelhos no próximo arranque.** São guardados os caminhos das pastas, não o respetivo conteúdo.

Tudo isto é removido quando apaga a aplicação, o respetivo contentor e a sua biblioteca.

## Ligações à internet

**Apresentação do mapa com os Mapas da Apple.** Com os Mapas da Apple como fonte do mapa, a aplicação carrega blocos de mapa da área que está a ver. A Apple recebe o pedido relativo a essa área — não o seu passeio completo nem qualquer informação sobre as rotas que percorre. Se escolher os seus próprios **mapas offline** nas definições, não é carregado nenhum mapa da internet.

**Dados de altitude.** Para a correção de altitude e para fotos colocadas junto ao trajeto, a aplicação pode usar um modelo de altitude. Transfere as partes em falta a partir dos «Terrain Tiles», de utilização livre, na Amazon Web Services. Só é transmitido o nome de um bloco — um quadrado de 1° × 1°, com cerca de 100 × 100 km —, não os locais dos seus passeios nem das suas fotos. Os dados só são carregados se tiver escolhido uma pasta para o modelo de altitude e, nesse caso,
- ao atribuir dados de GPS a fotos e na correção de altitude de um passeio, sempre depois de lhe perguntar,
- em «Definições» › «Mapa», ao premir um botão,
- sem perguntar apenas se tiver ativado a correção de altitude na importação e, com ela, «Carregar automaticamente os blocos que faltam para isto».

A partir daí, o modelo de altitude funciona sem internet.

**Sugestões de nomes para rotas.** Em «Definições» › «Geral», escolhe de onde vêm os nomes das suas rotas conhecidas: apenas manualmente, dos mapas offline (ambos sem internet) ou dos mapas offline e, fora destes, da pesquisa de locais da Apple. Só com a terceira opção a aplicação envia à Apple **pontos isolados** de uma rota sem nome — o ponto de retorno e, se necessário, a partida, a chegada e o ponto mais alto — e recebe em troca nomes de locais. Trajetos, tempos e outros dados não são transmitidos; cada sugestão só é aplicada depois de a confirmar. Se os mapas offline estiverem escolhidos como fonte do mapa, a aplicação nunca consulta a Apple.

Aos Mapas da Apple e à pesquisa de locais aplica-se a Política de Privacidade da Apple; segundo a Apple, estes pedidos não são associados ao seu ID Apple (Apple ID). Aos dados de altitude aplica-se o aviso de privacidade da Amazon Web Services. Como em qualquer ligação à internet, o serviço vê o endereço IP da sua ligação.

## Autorizações

- **Ficheiros e pastas que seleciona** — biblioteca, importações, fotos, mapas, dados de altitude e o seu ciclocomputador como unidade. A aplicação não tem acesso a outros ficheiros.
- **Acesso à rede (saída)** — apenas para as ligações descritas acima. A aplicação não contacta nenhum outro endereço e não envia relatórios.

## Sem partilha, sem análise de utilização

Não há publicidade, nem análise de utilização, nem relatórios de falhas para terceiros, nem contas. A aplicação não partilha os seus passeios com ninguém; só quando exporta por si próprio é criado um ficheiro que fica sob o seu controlo.

## Contacto

Andreas Heiligtag · support@swiftappsbavaria.com
