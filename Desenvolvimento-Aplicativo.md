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