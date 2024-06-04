# Container

É um widget altamente flexível que pode ser usado para criar layouts complexos. Ele é frequentemente utilizado para adicionar padding, margens, bordas, cor de fundo.

* Sua numeração será incrementada na próxima atualização da prototipação.

**Demonstração de aplicação em todas as guias sobre o jogo. A seguir, exibimos a Tela - Personagens.**

<img width="500" src="https://github.com/LehLapa/ProjetoMobile2/assets/128638269/ed3dd3d3-3a4c-4dd7-877b-117c02495806">

## Principais Parâmetros

* child: O widget filho que será contido dentro do Container. Pode ser qualquer outro widget, como um Text, Image, Row, Column, etc.

* alignment: Alinha o widget filho dentro do Container. Utiliza a classe Alignment para definir a posição, como Alignment.center, Alignment.topLeft, etc.

* padding: Define o espaço interno ao redor do widget filho. Utiliza a classe EdgeInsets para especificar os valores, como EdgeInsets.all(8.0) ou EdgeInsets.symmetric(horizontal: 10.0, vertical: 5.0).

* margin: Define o espaço externo ao redor do Container. Também utiliza a classe EdgeInsets.

* width e height: Especificam a largura e altura do Container. Podem ser definidos como valores fixos ou proporcionais ao espaço disponível.


