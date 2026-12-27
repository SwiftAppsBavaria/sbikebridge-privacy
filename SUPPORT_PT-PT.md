# sBikeBridge — Suporte

O sBikeBridge é uma aplicação para macOS destinada a ciclistas. Lê os seus passeios a partir de ciclocomputadores e de ficheiros — FIT, GPX, TCX e outros, além do Garmin BaseCamp e do Garmin Training Center —, guarda-os numa biblioteca de passeios própria e analisa-os: mapa, perfil de altitude e gráfico, estatísticas de todos os anos, comparações e rotas que se repetem. Se pretender, as fotos de um passeio recebem os dados de GPS da gravação.

## Ajuda na aplicação

O sBikeBridge inclui uma ajuda completa, que se abre através do menu «Ajuda» ou com ⌘/ (Comando + barra).

A ajuda explica como configurar a biblioteca, importar, encontrar e ver passeios, os dados de GPS para fotos, as estatísticas, as comparações, as rotas, as bicicletas e o perfil, os mapas, as definições, a ligação de aparelhos e os atalhos de teclado.

## Perguntas frequentes

**O meu ciclocomputador não aparece no sBikeBridge.**
Os aparelhos Garmin e Bryton que aparecem no Mac como unidade USB precisam de autorização de acesso uma única vez: ligue o aparelho, escolha «Ficheiro» › «Abrir dispositivo…» (⇧⌘E) e confirme a unidade do aparelho na caixa de diálogo. A partir daí, o sBikeBridge reconhece-o sempre que o ligar. Os aparelhos que não aparecem no Mac como unidade não podem ser lidos diretamente. Exporte os respetivos passeios como ficheiros FIT (por exemplo, a partir do portal web do fabricante) e importe-os com «Importar passeios…» (⇧⌘I).

**Que ficheiros posso importar?**
FIT (Garmin, Bryton e muitos outros aparelhos e serviços), GPX, TCX, HAC (.tur), Ciclosport Data Manager (.cdm) e GoldenCheetah (.json), além de bibliotecas do Garmin BaseCamp e do Garmin Training Center. Também pode arrastar ficheiros individuais ou pastas inteiras, incluindo subpastas, para a janela ou para o ícone da aplicação na Dock.

**Um passeio foi ignorado na importação.**
Se o mesmo passeio já estiver na biblioteca, o sBikeBridge deixa-o de fora. Se o mesmo passeio existir noutro formato — por exemplo, em GPX e em FIT —, o sBikeBridge pergunta antes da importação qual a versão que conta. A parte superior da janela de importação mostra quantos ficheiros foram ignorados e porquê.

**O sBikeBridge mostra «Biblioteca de passeios indisponível».**
A biblioteca está numa unidade que não está ligada neste momento, ou foi movida. Ligue a unidade e escolha «Tentar novamente» — ou abra outra com «Abrir outra biblioteca…». Para escolher uma biblioteca, mantenha a tecla ⌥ premida enquanto a aplicação arranca.

**O desnível positivo parece demasiado alto ou demasiado baixo.**
Os altímetros barométricos variam com o tempo atmosférico. No passeio, em «Pontos de medição», introduza a altitude correta em «Correção de altitude» nos locais cuja altitude conhece; a subida, o gráfico e as estatísticas passam a usá-la. O ficheiro original mantém-se inalterado.

**As fotos não recebem localização.**
Primeiro é preciso acertar o relógio da câmara: arraste uma foto para o ponto do mapa onde foi tirada ou escolha «O relógio estava certo». As fotos tiradas antes do início, depois do fim ou durante uma pausa da gravação não recebem localização; a lista de fotos indica o motivo. São suportados JPEG, HEIC e TIFF.

**Como obtenho um mapa offline?**
Em «Definições» › «Mapa», adicione um ficheiro MBTiles e escolha-o como «Fonte do mapa»; a alteração tem efeito depois de reiniciar a aplicação. Onde obter um mapa e como criá-lo por si próprio está descrito na página [Mapas offline](KARTEN_PT-PT.html).

**Como altero o idioma da aplicação?**
O macOS permite escolher o idioma de cada aplicação: «Definições» → «Geral» → «Idioma e região» → secção «Aplicações». Adicione aí o sBikeBridge e escolha o idioma pretendido.

## Contacto

SwiftAppsBavaria — support@swiftappsbavaria.com

Se algo correr mal numa importação ou com um aparelho, indique o modelo do aparelho e, se possível, anexe o ficheiro em questão. Isso facilita muito a identificação da causa.
