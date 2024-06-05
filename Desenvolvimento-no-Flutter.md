Olá! nesta guia vamos esclarecer as telas exibindo seus respectivos códigos utilizados e a tela desenvolvida no Flutter.

Caso alguma dúvida, conheça mais na Wiki [Protótipo Imagens](https://github.com/LehLapa/ProjetoMobile2/wiki/Protótipo-Imagens)!

# Tela Inicial

## Tela Desenvolvida

A tela menu, em uma estetética simples, apresenta a logo do jogo e botôes funcionais que reorienta para as páginas apresentadas.

![image inicial](https://github.com/LehLapa/ProjetoMobile2/assets/128638269/7f361eba-c8c9-41bd-8cb8-b52cf5a52ab6)

## Códigos Inicial 
Primeiramente, criamos um projeto tipo empty e esse será o código inicial para os elementos existirem na tela. A seguir, também definimos o nome da nossa tela, a cor do background do projeto e a logo do jogo Blast Corps.

     ` void main() {
      runApp(const MyApp());
      }

     class MyApp extends StatelessWidget {
     const MyApp({Key? key}) : super(key: key);

     @override
     Widget build(BuildContext context) {
       return MaterialApp(
         home: Builder(
           builder: (context) => Scaffold(
             appBar: AppBar(
               title: const Text('Blast Corps'),
               backgroundColor: const Color(0xffffae42),
               centerTitle: true,
             ),
             backgroundColor: const Color(0xff252525),
             body: Center(
               child: Column(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: <Widget>[
                     Image.network(
                         'https://www.raregamer.co.uk/staf/bclogo_final2.jpg',
                     width: 300,
                     height: 150,
                     ),
                     const SizedBox(
                         height: 60,
                     ), `

## Códigos Botões
Nesse momento, utilizamos os botões ElevatedButton, que irá conter sua cor, estilo e tamanho definido. Ao clicar, ele irá executar a função de levar o examinador a tela definida no botão.

### Definindo estilo do botão 
      ` ElevatedButton(
           style: ElevatedButton.styleFrom(
           primary: const Color(0xffffae42),
           fixedSize: const Size(160, 60),
           ),`
### Definindo a ação do botão
Em questão, o código a seguir está definindo o botão "História", que irá redirigir o examinador a Tela - História. Todos os botões: Personagens, Fases e Veículos, seguem o mesmo raciocínio.

    ` onPressed: () {
         Navigator.push(
             context,
             MaterialPageRoute(
                 builder: (context) => const HistoriaTela(),
             ),
         );
      },
      child: const Text('História'), `

# Tela - História

## Tela Desenvolvida
Este é a tela desenvolvida no qual exibirá a história que o jogo desenvolve. 

![image](https://github.com/LehLapa/ProjetoMobile2/assets/128638269/f17c28bb-cb1c-4087-a848-b19a353f92ed)

## Códigos
A premissa do código em si é simples, ele usa apenas uma constante de texto dentro do corpo da aplicação para apresentar o conteúdo.    
>       body: Container(
>         color: const Color(0xff252525),
>         child: Center(
>         child: Container(
>         color: Colors.orange,
>         padding: const EdgeInsets.all(16.0),
>         margin: const EdgeInsets.all(16.0),
>         child: const Text(
>        'A premissa de "Blast Corps" é bastante direta: o jogador deve destruir obstáculos para limpar o caminho de um caminhão de transporte nuclear que está fora de controle. Se o caminhão colidir com algo, causará uma explosão nuclear. Os jogadores controlam uma equipe de veículos de demolição, cada um com habilidades únicas, para destruir edifícios, pontes e outros obstáculos que se interpõem no caminho do caminhão.',
>         style: TextStyle(color: Colors.black),
>       ),
>      ),
>     ),
>    ),
> 


# Tela - Personagem 

## Tela Desenvolvida

Na guia Personagens, é possível notar as explicações sobre o personagem, sua função e imagem correspondente. Durante a gameplay, existe 1 personagem controlável que consegue caminhar pelo mapa e controlar os veículos, que logo após serão também apresentados no aplicativo.

![image](https://github.com/LehLapa/ProjetoMobile2/assets/128638269/563d8dae-059a-4ea9-8081-964319832ca4)

## Códigos
Em primeiro plano, o código define a parte superior da tela com o Título "Personagens", cores, background e a funcionalidade do Botão ElevatedButton.

    ` class PersonagensTela extends StatelessWidget {
         const PersonagensTela({Key? key}) : super(key: key);

         @override
         Widget build(BuildContext context) {
            return Scaffold(
              appBar: AppBar(
                title: const Text('Personagens'),
                backgroundColor: const Color(0xffff9200),
                centerTitle: true,
                leading: IconButton(
                   icon: const Icon(Icons.arrow_back),
                   onPressed: () {
                       Navigator.pop(context);
                   },
                ),
               ), `

Seguindo, No primeiro Container, adicionamos o tópico "Personagens Humanóides", estilo de texto, cor e tamanho da fonte.

       ` body: Container(
           color: const Color(0xff252525),
           padding: const EdgeInsets.all(16.0),
           child: Column(
               crossAxisAlignment: CrossAxisAlignment.start,
               children: [
                  const Text(
                    'Personagens Humanóides',
                  style: TextStyle(
                     color: Colors.white,
                     fontSize: 20,
                     fontWeight: FontWeight.bold,
                  ),
                 ),
                 const SizedBox(height: 10), `

No próximo Container, foi definido o texto com a explicação do conteúdo. 

       ` Container(
           color: Colors.orange,
           padding: const EdgeInsets.all(16.0),
           child: const Text(
             'Embora o foco principal do jogo esteja nos veículos, há uma equipe de suporte que inclui pilotos e engenheiros que operam esses veículos.',
             style: TextStyle(
               color: Colors.white,
               fontSize: 16,
             ),
           ),
        ), `

Conseguinte, novamente foi definido o estilo do Tópico "Operadores", com os mesmos parâmetros do tópico "Personagens Humanóides".

E por fim, foi adicionado o texto sobre o conteúdo e a imagem anexada representando o personagem jogável.

      ` Container(
          color: Colors.orange,
          padding: const EdgeInsets.all(16.0),
          child: Column(
             crossAxisAlignment: CrossAxisAlignment.start,
             children: [
               const Text(
                 'Os operadores dos veículos são parte da equipe de demolição da Blast Corps, responsáveis por garantir que o caminho do caminhão nuclear esteja livre de obstáculos.',
                  style: TextStyle(
                    color: Colors.white,
                    fontSize: 16,
                  ),
               ),
               const SizedBox(height: 10),
               Image.network(
                    'https://i.ytimg.com/vi/_87LloKg-Co/hqdefault.jpg?sqp=-oaymwEmCOADEOgC8quKqQMa8AEB-AH-BIAC4AOKAgwIABABGH8gEygaMA8=&rs=AOn4CLCAEUFAlNEpi5u_CoPQtbioU4sl_w',
                    fit: BoxFit.cover,
               ),
             ],
          ),
      ),
      const Expanded(
        child:
            SizedBox()), // Adicionando um Expanded para permitir a rolagem do conteúdo
          ],
        ),
      ),
    );
  }
} `
# Tela - Fases

## Tela Desenvolvida

No desenvolvimento do nosso aplicativo, priorizamos por explicar o objetivo de cada fase do jogo, sendo elas: Fases de Treinamento, Fases Principais, Fases de Salvamento, Fases de Desafio e Fases de Platinum, em que todas em conjunto, contribuem para toda a gameplay.

![image](https://github.com/LehLapa/ProjetoMobile2/assets/128638269/eaf28b54-3657-4407-8eba-3f55a692f89b)

## Códigos
Assim como nas guias anteriores, foi elaborado o nome da guia, sua respectiva cor e navegação conectada com o botão. 

     ` class FasesTela extends StatelessWidget {
         const FasesTela({Key? key}) : super(key: key);

         @override
         Widget build(BuildContext context) {
           return Scaffold(
              appBar: AppBar(
                title: const Text('Fases'),
                backgroundColor: const Color(0xffe55e05),
                centerTitle: true,
                leading: IconButton(
                   icon: const Icon(Icons.arrow_back),
                   onPressed: () {
                      Navigator.pop(context);
                   },
               ),
              ), `

No Body, também foi criado um Container que definiou a cor do background e a seguir, a Children armazena também o conteúdo que foi descrito através de um molde, continuando a estrutura e alterando apenas o conteúdo.

         ` body: Container(
            color: const Color(0xff252525),
            padding: const EdgeInsets.all(16.0),
            child: ListView(
               children: [
                _buildFaseItem(
                title: 'Fases de Treinamento',
                description:
                  'Essas fases introduzem os jogadores às mecânicas básicas do jogo e aos diferentes veículos de demolição.',
               ),
               _buildFaseItem(
               title: 'Fases Principais',
               description:
                  'Essas são as fases centrais onde o objetivo é limpar o caminho para o caminhão nuclear.',
               ),
               _buildFaseItem(
                title: 'Fases de Salvamento',
                description:
                  'Nessas fases, os jogadores devem usar suas habilidades de demolição para salvar civis presos ou em perigo.',
               ),
              _buildFaseItem(
               title: 'Fases de Desafio',
               description:
                  'Fases adicionais desbloqueadas após completar certos objetivos, oferecendo desafios extras.',
               ),
               _buildFaseItem(
               title: 'Fases de Platinum',
               description:
                  'Fases mais difíceis que são desbloqueadas depois de completar as fases principais com altas pontuações.',
               ),
           ],
         ),
       ),
     );
   } `

E por fim, foi definido alguns parâmetros para personalizar a estética de fontes, tamanhos, cores, backgrounds e etc, que gostariamos de implementar no aplicativo.

      ` Widget _buildFaseItem({required String title, required String description}) {
          return Container(
          margin: const EdgeInsets.symmetric(vertical: 8.0),
          padding: const EdgeInsets.all(16.0),
          decoration: BoxDecoration(
              color: Colors.orange,
              borderRadius: BorderRadius.circular(10.0),
          ),
          child: Column(
               crossAxisAlignment: CrossAxisAlignment.start,
               children: [
                  Text(
                     title,
                     style: const TextStyle(
                       color: Colors.white,
                       fontSize: 18.0,
                       fontWeight: FontWeight.bold,
                     ),
                  ),
                  const SizedBox(height: 8.0),
                  Text(
                    description,
                    style: const TextStyle(
                        color: Colors.white,
                        fontSize: 16.0,
                    ),
                 ),
              ],
           ),
       );
     }
   } `



# Tela - Veículos 

## Tela Desenvolvida
Durante o jogo, muitos veículos são apresentados e controlados para seguir o enredo principal. Em nosso aplicativo, exibimos uma explicação breve sobre suas funções e operadores, que em sua maioria não são especificados no jogo, por apenas 1 personagem humanoide.
O objetivo deste segmento da aplicação é apresentar os diferentes veículos disponíveis dentro do jogo.

![image](https://github.com/LehLapa/ProjetoMobile2/assets/128638269/69292e28-8e18-42c7-8f3a-47d9cc8f7f43)

## Códigos
A página se resume a uma grande child com uma propriedade de scrow, isto é, ela apresenta mais conteúdo ao rolar a página para baixo. Além disso os veículos são descritos através de um molde, que segue a mesma estrutura para todos apenas mudando seu conteúdo.
>       body: Container(
>         color: const Color(0xff252525),
>         padding: const EdgeInsets.all(16.0),
>         child: SingleChildScrollView(
>           child: Column(
>             crossAxisAlignment: CrossAxisAlignment.start,
>             children: [
>               Text(
>                 "No jogo, os jogadores controlam uma variedade de veículos de demolição, cada um com suas próprias características e habilidades únicas, mas os personagens humanos envolvidos no jogo são menos desenvolvidos em comparação com os veículos.",
>                 style: TextStyle(color: Colors.white),
>               ),
>               SizedBox(height: 20),
>               _buildVehicleContainer(
>                 "Ramdozer",
>                 "Um bulldozer robusto que pode destruir a maioria das construções ao colidir com elas.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Backlash",
>                 "Um caminhão basculante que destrói estruturas ao derrapar e bater na traseira.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Skyfall",
>                 "Um carro esportivo que pode saltar e destruir estruturas ao cair sobre elas.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Siderwinder",
>                 "Um veículo rápido com capacidade de saltar e girar para destruir obstáculos.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "J-Bomb",
>                 "Um robô de salto equipado com propulsores que pode esmagar construções ao aterrissar sobre elas.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Thunderfist",
>                 "Um robô gigante que destrói estruturas com socos poderosos.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Cyclone Suit",
>                 "Um robô equipado com lâminas giratórias para destruir construções.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Ballista",
>                 "Um carro esportivo equipado com mísseis que podem destruir estruturas à distância.\nOperador: Não especificado no jogo.",
>               ),
>               _buildVehicleContainer(
>                 "Titan",
>                 "Um tanque que pode disparar projéteis para destruir obstáculos.\nOperador: Não especificado no jogo.",
>               ),
>               SizedBox(height: 20),
>               Image.network(
>                 "https://i.ytimg.com/vi/_87LloKg-Co/hqdefault.jpg?sqp=-oaymwEmCOADEOgC8quKqQMa8AEB-AH-BIAC4AOKAgwIABABGH8gEygaMA8=&rs=AOn4CLCAEUFAlNEpi5u_CoPQtbioU4sl_w",
>               ),
>             ],
>           ),
>         ),
>       ),
>     );

### _buidVeicleContainer()
>      Widget _buildVehicleContainer(String title, String description) {
>        return Container(
>          margin: EdgeInsets.only(top: 20),
>          padding: EdgeInsets.all(16),
>          decoration: BoxDecoration(
>            color: Colors.orange,
>            borderRadius: BorderRadius.circular(10),
>          ),
>          child: Column(
>            crossAxisAlignment: CrossAxisAlignment.start,
>            children: [
>              Text(
>                title,
>                style: TextStyle(
>                  color: Colors.white,
>                  fontWeight: FontWeight.bold,
>                  fontSize: 18,
>                ),
>              ),
>              SizedBox(height: 10),
>              Text(
>                description,
>                style: TextStyle(color: Colors.white),
>              ),
>            ],
>          ),
>        );
>      }
>    }