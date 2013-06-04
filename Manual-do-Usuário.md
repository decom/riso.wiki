#Manual do Usuário
##Introdução
###Motivação
Quando somos responsáveis pela manutenção de um grande numero de computadores
garantir o funcionamento do sistema operacional com todos os softwares necessários é uma tarefa
árdua que se torna cada vez mais penosa à medida que o numero de computadores aumenta.
Frequentemente nesses ambientes esses computadores possuem hardware semelhante o que facilita
muito o nosso trabalho se usarmos softwares como g4u ou partimage que permitem a criação de
uma imagem que é distribuída pela rede. O RISO foi desenvolvido com a mesma finalidade, criar
uma imagem e distribuí-la pela rede, o seu diferencial é a simplicidade e o protocolo torrent usado
para distribuir essa imagem pela rede tornando o processo muito mais rápido. O desenvolvimento
do riso foi iniciado por um grupo de estagiários e funcionários do CEFET-MG e como somos
fervorosos defensores de uma cultura livre ele é um software livre implementado em scriptshell.

###Apresentação
O RISO é um sistema de recuperação de computadores que surgiu com a finalidade de
facilitar a administração de laboratórios de computação. Como nesses laboratórios existe um grande
numero de computadores por funcionários é muito difícil manter a configuração de todos
sincronizada. Com o RISO essa tarefa se torna trivial. O RISO vai permitir a configuração de um
computador que servira de modelo para os outros do laboratório, com ele, criaremos uma cópia
perfeita de todas as configurações e programas do computador de referência.
Para realizar essa tarefa o RISO cria imagens dos sistemas operacionais existentes no
computador de referência e através da rede por protocolo torrente envia essas imagens para os
outros computadores do laboratório.
O RISO é divide em duas partes, uma servidor que fica instalada no computador de
referência(risos) e uma cliente que fica instalada nos demais computadores do laboratório(riso). Em
ambos os casos o RISO fica instalado em uma praticão própria no HD sobre o Ubuntu Server que
deve ter espaço suficiente para armazenar as imagens 1 dos outros sistemas operacionais existentes
no computador.
Após a instalação do sistema RISO o HD terá o seguinte formato:
      Uma partição para Windows, uma partição para Linux Desktop, uma partição para a área de
troca(swap) e uma partição para o sistema de recuperação. Essa partição de recuperação contem o
Ubuntu Server com sistema RISO instalado, RISO Server(risos) no computador de referência e
RISO Cliente(riso) nas demais maquinas.
Atualmente o RISO trabalha apenas em computadores com dois sistemas operacionais um
Windows e um Linux, ele pode ser modificado para trabalhar com quantos sistemas forem
desejados entretanto essa modificação exigiria conhecimentos avançados em shell/bash,
programação, protocolo torrente, sistemas de arquivo e redes, portanto, não será abordada nesse
documento.

###Requisitos do sistema
Os requisitos mínimos para a utilização do sistema são:
• Processador Intel® Pentium® (mínimo de 66 MHz 486DX2) ou similar.
• Sistema operacional: Ubuntu Server 9.10 ou superior.
• 16MB de RAM.
• Placa de rede 100 Mbps.

## Usando o RISO
###Instalando o sistema RISO
Aqui começa a diversão. Escolha um computador para ser o nosso computador de referência
e mãos a obra.
A primeira coisa a fazer é fazer o particionamento do HD:
*  Uma partição para o Windows.
*  Uma para o Linux.
*  Uma para a Área de Troca(swap).
*  Uma para a partição de recuperação.
Com o HD formatado:
* Instale o Windows de sua preferência na partição do Windows, já testei com Windows XP
e com o Windows 7.
* Instale um Linux Desktop na partição do Linux, eu uso o Ubuntu mais vai funcionar com
qualquer distribuição.
* Na partição de recuperação instale o Ubuntu Server 9.10 ou superior. Não se preocupe em
arrumar o menu do grub2 agora pois a instalação do riso irá editá-lo.
Para instalar o sistema baixe o arquivo riso0.5.tar.gz. Ele pode ser baixado da seguinte forma:
* apt-get git-core
* git clone http://github.com/decom/RISO
Na partição de recuperação onde você instalou o sistema Ubuntu Server entre na pasta e instale o sistema.
* cd RISO
* ./install (certifique-se de estar conectado à internet, se o computador não estiver pegando
ip automaticamente durante o boot coloque um dhclient no rc.local)
Nas telas, você pode marcar e desmarcar opções com a barra de espaço. Deixe as duas selecionadas e aperte
<Confirmar>.
Agora espere até que todas as dependências sejam baixadas e o sistema seja instalado.
... isso pode levar alguns minutos ...
Bom, se tudo deu certo você pode abrir o RISO Cliente com o comando:
* riso
e o RISO Server com o comando:
* risos

###Criando os clone
Se tiver algum problema com alguma dos passos abaixo de uma olhada na descrição
detalhada das funções no tópico correspondente.
Para começar a criar clones da maquina que acabamos de fazer precisamos criar um LIVE-
CD do RISO. Para fazer isso execute a função 4. Criar LIVE-CD do RISOS e siga os passos até que
tenha um LIVE-CD do RISO em mãos.
Depois de criar o LIVE-CD você precisa criar as imagens dos sistemas operacionais
existentes na maquina de referência. Para isso use a função criar imagens no risos e selecione todas
6as imagens.
Aqui começamos a usar o maquina que sera o nosso clone.
De boot pelo LIVE-CD e execute a função 3. baixar imagem de recuperação. Quando o
processo terminar, remova o CD e de boot pelo HD.
Antes de baixar e instalar a imagem do Windows e do Linux precisamos iniciar o servidor
com a função 1. Iniciar servidor do risos no computador de referência.
Volte ao computador que sera o clone e execute a função 2. Baixar e instalar imagens.
Quando o processo terminar você terá uma cópia perfeita da maquina de referência. Lembre-
se de que o instalação da imagem de recuperação, parte que envolve o live-cd, só é necessária na
primeira vez em que a maquina é clonada. Nas posteriores clonagens será necessário baixar a
imagens do Linux e do Windows.
Se ao final do processo de instalação da imagem do Windows e do Linux alguns dos
sistemas operacionais não estiverem listados no menu do grub2, entre novamente na partição de
recuperação e execute o comando:
* update-grub
isso fará com que todos os sistemas operacionais sejam identificados corretamente.

##RISOS
###Apresentação
Esse é o RISO que fica instalado no computador de referência do qual todos os outros
computadores do laboratório serão um espelho, portanto, recomendo que esse computador seja
colocado numa sala separada e inacessível aos usuário do laboratório pois um problema nele será
repassado a todos os outros computadores do laboratório.
Executando
Para executar o RISO para servidor abra o terminal e digite “sudo risos”, um tela sera exibida:
As opções fornecidas por ela são:
1. 1. Iniciar servidor;
1. 2. Criar imagens;
1. 3. Criar torrents;
1. 4. Criar live-cd;
1. 5. Atualizar;
1. 6. Créditos;
1. 7. Help.
Cada uma dessas opções está explicada abaixo.
###Iniciar servidor
Nessa opção você ira escolher quais imagens deseja disponibilizar na rede se pretende baixar
a imagem de ambos os sistemas operacionais deve escolher Windows e Linux se pretende baixar
apenas uma delas escolha apenas a opção correspondente, para marcar ou desmarcar uma opção na
checklist use “espaço” quando terminar tecle “ENTER”.
Você deve ter percebido que a imagem da partição de recuperação onde o RISO está
instalado não esta disponível, isso é porque diferente das outra imagens ela não é disponibilizada
através do protocolo torrente mas sim via scp, portanto, não precisa que o servidor seja iniciado
para ser baixada.
Para parar o servidor e finalizar a distribuição de imagens na rede digite “CTRL + q”.
###Criar imagens
Antes de iniciar o servidor para disponibilizar as imagens na rede precisamos cria-las, essa
opção nos permitirá fazer isso, as imagens criadas ficaram armazenadas em “/usr/riso/imagens/”
Use “espaço” para marcar ou desmarcar uma opção. O importante ressaltar aqui é que como
as imagens do Linux e do Windows ficam armazenadas dentro da partição de recuperação quando
criar uma imagem da partição de recuperação todas as imagens existentes serão apagadas. Isso
significa que quando criar uma imagem da partição de recuperação terá que criar as imagens do
Linux e do Windows novamente. Isso foi feito para deixar a imagem de recuperação com o menor
tamanho possível.
###Criar torrents
Para disponibilizar as imagens é usado o protocolo torrent. Os arquivos torrent são
automaticamente criados quando uma imagem é criada e esses arquivos contem o endereço IP do
computador em que as imagens estão armazenadas. Como o endereço IP do computador de
referencia pode mudar por algum motivo essa função permite que os arquivos torrent sejam criados
sem a necessidade de criar as imagens novamente.
Se o endereço IP do computador de referencia for alterado e o arquivo torrent não for
recriado as maquinas clientes não conseguiram fazer o download da imagem.
###Criar live-cd
Essa opção nos permite criar um LIVE-CD do RISO.
Quando criamos um clone do computador de referencia precisamos formatar seu HD para
que seu particionamento fique igual ao do computador de referência. Para fazer isso é necessário
rodar o RISO a partir de algum outro dispositivo que não o HD, por isso usamos esse CD.
Após executar essa função um arquivo .iso será gerado em “/home/remastersys/riso0.5.iso”.
Para gravar essa imagem em um CD insira uma mídia virgem no drive de cd e digite:
* cdrecord -v -fs=16M speed=32 dev=1,0,0 -data /home/remastersys/riso0.5.iso
o seu dispositivo de dev pode ser outro, para identificar os seu dev corretamente use:
* cdrecore -scanbus
###Atualizar
Essa é a opção que permite atualizar o RISO, quando executá-la uma nova versão do RISO
será instalada.
As versões do RISO não são retrocompatíveis portanto quando fizer a atualização do RISOS
no servidor atualize também o RISO no cliente, o mesmo vale para o caso oposto.
###Créditos
Essa opção exibe a seguinte tela:
Esse é um agradecimento às pessoas que ajudaram a desenvolver o sistema RISO, se algo
der errado durante a utilização do sistema a culpa é deles.

##RISO

	