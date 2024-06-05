## Tela inicial
![tela_menu](https://github.com/RuanPSilva/Duck_Hunt/assets/128370700/1411838c-d1ee-4d34-ad82-aa99558326d1)

É uma tela que possui um design simples e vibrante, com um fundo azul, um título estilizado, e botões que direcionam o usuário para diferentes seções do aplicativo: História, Jogabilidade, e Fases.

```Dart
Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        fit: StackFit.expand,
        children: [
          Container(
            color: Color(0xFF63ADFF), // Cor de fundo hexadecimal #63ADFF
          ),
          Padding(
            padding: EdgeInsets.only(
              top: MediaQuery.of(context).size.height * 0.03,
            ),
            child: Column(
              children: [
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Text(
                      'Duck',
                      style: TextStyle(
                        color: Color(0xFF111111),
                        fontSize: 56,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                    Image.network(
                      'https://play-lh.googleusercontent.com/RLcmvCN4JGBZqw1jxkCJbvVnbFtlJJBOnUigfOe48fDpZ1W3ftCLK-YZVWi5CjnH1ro',
                      width: 70,
                      height: 70,
                    ),
                  ],
                ),
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Image.network(
                      'https://play-lh.googleusercontent.com/RLcmvCN4JGBZqw1jxkCJbvVnbFtlJJBOnUigfOe48fDpZ1W3ftCLK-YZVWi5CjnH1ro',
                      width: 70,
                      height: 70,
                    ),
                    Text(
                      'Hunt',
                      style: TextStyle(
                        color: Color(0xFF111111),
                        fontSize: 56,
                        fontWeight: FontWeight.bold,
                      ),
                    ),
                  ],
                ),
                SizedBox(height: 40), // Espaçamento entre os textos e os botões
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Historia(),
                      ),
                    );
                  },
                  style: ButtonStyle(
                    backgroundColor: MaterialStateProperty.all(Color(0xFFD3D331)), // Cor de fundo do botão
                    foregroundColor: MaterialStateProperty.all(Color(0xFF111111)), // Cor do texto do botão
                    padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25, horizontal: 130)), // Padding interno do botão
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(20), // Borda arredondada
                    )),
                  ),
                  child: Text(
                    'História', // Texto do botão
                    style: TextStyle(
                      fontSize: 26, 
                      fontWeight: FontWeight.bold,                       
                      color: Color(0xFF111111),
                    ), 
                  ),
                ),
                SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Joga(),
                      ),
                    );
                  },
                  style: ButtonStyle(
                    backgroundColor: MaterialStateProperty.all(Color(0xFFD43F3F)), // Cor de fundo do botão
                    foregroundColor: MaterialStateProperty.all(Color(0xFF111111)), // Cor do texto do botão
                    padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25, horizontal: 100)), // Padding interno do botão
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(20), // Borda arredondada
                    )),
                  ),
```

A tela possui um fundo com a cor hexadecimal #63ADFF, e tudo está organizado em uma coluna com espaçamentos "Padding" da borda na horizontal. 

No inicio da tela possui um título, onde é utilizado texto e imagens. Eles foram organizados com o nome "Dunk" e uma imagem de pato dentro de uma "Row (linha)" e embaixo a imagem do pato e ao lado o nome "Hunt".

Botões de Navegação: Cada botão possui o mesmo formato e tamanho, mas com cores e textos diferentes.

* História: Navega para a tela Historia e possui a cor amarela.

* Jogabilidade: Navega para a tela Jogabilidade e possui a cor vermelha.

* Fases: Navega para a tela Fases e possui a cor laranja.

Por fim, possui uma imagem no rodapé do personagem principal do jogo (cachorro).

## Tela história
![tela_historia](https://github.com/RuanPSilva/Duck_Hunt/assets/128370700/4763109f-4aab-4e43-948c-870907eb2b91)

É uma tela que apresenta um texto com a história do jogo e uma imagem do personagem principal.

```Dart
class Historia extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Color(0xFF63ADFF), // Cor de fundo personalizada para a AppBar
        title: Text('História'), 
        leading: IconButton(
          icon: Icon(Icons.arrow_back),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
      body: Stack(
        fit: StackFit.expand,
        children: [
          Container(
            color: Color(0xFF63ADFF), // Cor de fundo hexadecimal #63ADFF
          ),
          Center( // Centro do widget
            child: Padding(
              padding: EdgeInsets.symmetric(horizontal: 50), // Adiciona padding horizontal para espaçamento
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  SizedBox(height: 27),
                  Text(
                    'Duck Hunt é um jogo do NES lançado em 1984 pela Nintendo. Sua interação era com a pistola Zapper, visto que pertencia à linha Light Gun. Também permitia outros modos de partida, incluindo acertar discos e dois patos ao mesmo tempo na tela.', // Texto do botão
                    textAlign: TextAlign.center, // Alinha o texto no centro
                    style: TextStyle(
                      fontSize: 26, 
                      fontWeight: FontWeight.bold,                       
                      color: Color(0xFF111111),
                    ), 
                  ),
                  SizedBox(height: 20), // Espaçamento entre o texto e a imagem
                  Image.asset(
                    'img/cachorro2.png', // URL da imagem na internet
                    width: double.infinity,
                    height: 250, // Para preencher toda a largura disponível
                  ),
                ],
              ),
            ),        
          ),
        ],
      ),
    );
  }
}
```
A tela é composta por uma "AppBar" com a "Background Color (cor de fundo)" 0xFF63ADFF, um título "História" e um "Leading Icon" que é o Ícone de voltar (arrow_back) que retorna à tela inicial.

O "Body" da tela possui uma cor de fundo, um texto "Text" com a explicação sobre o jogo "Duck Hunt" e uma imagem do cachorro do jogo "Duck Hunt".

Layout:
* Utiliza Stack para sobrepor os elementos.
* Utiliza Center para centralizar o conteúdo.
* Utiliza Padding para adicionar espaçamento horizontal ao texto e à imagem.
* Utiliza Column para organizar o texto e a imagem verticalmente.

## Tela Jogabilidade
![tela_jogabilidade](https://github.com/RuanPSilva/Duck_Hunt/assets/128370700/93f6a931-ec6b-423b-b99e-7a16338ba5a6)

A tela "Jogabilidade" utiliza um carrossel de imagens (CarouselSlider) para exibir informações sobre diferentes elementos do jogo, incluindo personagens e modos de jogo. Cada item no carrossel consiste em uma imagem acompanhada por uma descrição textual e um título.

```Dart
class Joga extends StatefulWidget {
  @override
  _JogaEstado createState() => _JogaEstado();
}

class _JogaEstado extends State<Joga> {
  int _current = 0;

  List<Map<String, String>> imgList = [
    {
      'imageUrl': 'https://play-lh.googleusercontent.com/KWTbsZLqi1ukDWwnML695znoo64OeTCcPrDKM-64gaUnOzk9rRpMyQndGG15Y7Dvurki',
      'description':
          'Ele é um "amigo" do jogador ajudando o próprio, ele tem a função de espantar os patos de dentro do mato para que o jogador atinge o pato e faça a pontuação',
      'title': 'CACHORRO',
    },
    {
      'imageUrl': 'https://cdna.artstation.com/p/assets/images/images/044/509/520/large/samuel-preston-duck-from-duck-hunt.jpg?1640205455',
      'description':
          'São usados como "mira ao alvo" fazendo eles fugirem do cachorro, a função do jogador é eliminar os patos enquanto eles voam sem deixar que fujam!',
      'title': 'PATO',
    },
    {
      'imageUrl': 'img/modoA.png',
      'description': 'O objetivo do modo A é acertar todos os patos, sem deixar nenhum fugir. Aparece somente um pato por vez, e o objetivo do jogador é atirar no pato, sem deixar ele fugir. O limite de tiros por pato é de três tiros e, se o jogador errar os três, ele vai consequentemente fugir do jogador. São vários níveis. À medida que o jogador consegue passar deles, os patos vão voar cada vez mais rápido, e o jogo vai ficar cada vez mais difícil.',
      'title': 'MODO A',
    },
    {
      'imageUrl': 'img/modoB.png',
      'description': 'O modo B é semelhante ao A, com a diferença de haver dois patos por vez, que aparecem simultaneamente. O jogador tem que acertar os dois sem errar, para isso ele só pode errar um tiro; errando dois, um dos patos com certeza irá fugir. Assim como no A, a medida em que o jogador conclui os níveis, o jogo vai ficando cada vez mais desafiador, os patos vão ficando cada vez mais ágeis, e assim fica mais difícil capturá-los. A pontuação e igual ao Modo A',
      'title': 'MODO B',
    },
    {
      'imageUrl': 'img/modoC.png',
      'description': "O modo C, ao contrário do A e do B, consiste em pratos, jogados de dois em dois. O objetivo é acertar os dois pratos, sem errar nenhuma vez. É um modo mais difícil, pois os pratos são lançados para perto e para longe, e voam rápido, além deles serem bem menores que os patos, e assim como nos modos A e B, são três tiros por prato.",
      'title': 'MODO C',
    },
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Color(0xFF63ADFF), // Cor de fundo personalizada para a AppBar
        title: Text('Jogabilidade'), 
        leading: IconButton(
          icon: Icon(Icons.arrow_back),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
      body: Stack(
        children: [
          Container(
            color: Color(0xFF63ADFF), // Cor de fundo hexadecimal #63ADFF
          ),
          SafeArea(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: <Widget>[
                // Título dinâmico que muda conforme a imagem atual
                Padding(
                  padding: EdgeInsets.symmetric(vertical: 12.0),
                  child: Container(
                    child: Padding(
                      padding: EdgeInsets.all(8.0),
                      child: Text(
                        imgList[_current]['title']!,
                        style: TextStyle(
                          fontSize: 30.0,
                          fontWeight: FontWeight.bold,
                          color: Color(0xFF111111),
                        ),
                        textAlign: TextAlign.center,
                      ),
                    ),
                  ),
                ),
                Expanded(
                  child: CarouselSlider(
                    options: CarouselOptions(
                      height: MediaQuery.of(context).size.height * 0.6,
                      initialPage: _current,
                      onPageChanged: (index, reason) {
                        setState(() {
                          _current = index;
                        });
                      },
                    ),
                    items: imgList.map((img) {
                      return Builder(
                        builder: (BuildContext context) {
                          return Container(
                            width: MediaQuery.of(context).size.width,
                            margin: EdgeInsets.symmetric(horizontal: 5.0),
                            decoration: BoxDecoration(
                              borderRadius: BorderRadius.circular(12.0),
                            ),
                            child: Image.network(
                              img['imageUrl']!,
                              fit: BoxFit.cover,
                            ),
                          );
                        },
                      );
                    }).toList(),
                  ),
                ),
                Padding(
                  padding: EdgeInsets.symmetric(horizontal: 12.0),
                  child: Container(
                    child: Padding(
                      padding: EdgeInsets.all(8.0),
                      child: Text(
                        imgList[_current]['description']!,
                        style: TextStyle(
                          fontSize: 18.0,
                          fontWeight: FontWeight.bold,
                          color: Color(0xFF111111),
                        ),
                        textAlign: TextAlign.center,
                      ),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

Primeiro foram criadas listas contendo o conteúdo que será apresentado no carrossel.

A tela se inicia com uma "AppBar" que possui uma cor de fundo personalizada e um botão de voltar que leva o usuário de volta à tela anterior.

Logo em seguida vem o carrossel de Imagens, que permite aos usuários deslizarem horizontalmente entre diferentes itens, cada um contendo uma imagem, um título e uma descrição. A imagem é exibida na maior parte da tela, com ajuste automático para cobrir o espaço disponível.

O título do item atual é exibido acima do carrossel e muda conforme o usuário desliza para um novo item. A descrição correspondente ao item atual é exibida abaixo do carrossel, fornecendo informações detalhadas sobre o elemento do jogo.

Foram utilizados o "Container" para o fundo colorido e estilos de layout. E o "Padding" para espaçamento interno dos componentes.

## Tela fases
![tela_fases](https://github.com/RuanPSilva/Duck_Hunt/assets/128370700/c5f0bafd-7cb8-493e-a7b0-cf3f9f601514)

A tela "Fases" mostra uma série de imagens representando diferentes fases do jogo. Cada fase é apresentada com uma imagem clara, com espaçamento adequado entre elas para uma melhor organização.

```Dart
class Fases extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Color(0xFF63ADFF), // Cor de fundo personalizada para a AppBar
        title: Text('Fases'), 
        leading: IconButton(
          icon: Icon(Icons.arrow_back),
          onPressed: () {
            Navigator.pop(context);
          },
        ),
      ),
      body: Stack(
        fit: StackFit.expand,
        children: [
          Container(
            color: Color(0xFF63ADFF), // Cor de fundo hexadecimal #63ADFF
          ),
          Center( // Centro do widget
            child: Padding(
              padding: EdgeInsets.symmetric(horizontal: 10), // Adiciona padding horizontal para espaçamento
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.stretch, // Estica os widgets na direção transversal
                children: [ 
                  Image.asset(
                    'img/fase1.png', // URL da imagem na internet
                    width: double.infinity,
                    height: 150, // Para preencher toda a largura disponível
                  ),
                  SizedBox(height: 10), // Espaçamento entre o texto e a imagem
                  Image.asset(
                    'img/fase2.png', // URL da imagem na internet
                    width: double.infinity,
                    height: 150, // Para preencher toda a largura disponível
                  ),
                  SizedBox(height: 10), // Espaçamento entre o texto e a imagem
                  Image.asset(
                    'img/fase3.png', // URL da imagem na internet
                    width: double.infinity,
                    height: 150, // Para preencher toda a largura disponível
                  ),
                  SizedBox(height: 10), // Espaçamento entre o texto e a imagem
                  Expanded( // Expande para ocupar o espaço restante
                    child: Image.asset(
                      'img/cachorro.png', // URL da imagem na internet
                      width: double.infinity,
                    ),
                  ),
                ],
              ),
            ),        
          ),
        ],
      ),
    );
  }
}
```

A tela possui apenas a AppBar com uma cor de fundo personalizada, um título "Fases" e um botão de voltar que permite ao usuário retornar à tela anterior. E as 3 imagens das diferentes fases que são exibidas em uma coluna (Column) centralizada (Center), com espaçamento entre cada uma (Padding). No rodapé, finaliza com uma imagem do personagem principal do jogo.