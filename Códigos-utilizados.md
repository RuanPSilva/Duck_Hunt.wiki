# Troca de Img

 ```javascript
  List<String> images = [
    "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQTIZccfNPnqalhrWev-Xo7uBhkor57_rKbkw&usqp=CAU",
    "https://wallpaperaccess.com/full/2637581.jpg",
    "https://images.wallpapersden.com/image/download/purple-sunrise-4k-vaporwave_bGplZmiUmZqaraWkpJRmbmdlrWZlbWU.jpg",
    "https://uhdwallpapers.org/uploads/converted/20/01/14/the-mandalorian-5k-1920x1080_477555-mm-90.jpg"
  ];


  PageView.builder(
            itemCount: 2,
            pageSnapping: true,
            itemBuilder: (context,pagePosition){
              return Container(
                margin: EdgeInsets.all(10),
                child: Image.network());
            })

  PageView.builder(
  itemCount: 2,
  pageSnapping: true,
  itemBuilder: (context,pagePosition){
  return Container(
    margin: EdgeInsets.all(10),
    child: Image.network(images[pagePosition]));
})
)
//Ele faz com que a imagem seja alterada
```
# Add.Img

```javascript
const Image(
  image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl.jpg'),
)
  // Criação de uma imagem 
 ```
# Add. Button

```javascript
  IconButton(
    onPressed: () {},
    icon: const Icon(Icons.sunny),
  ),
    //Adiciona funcionalidade ao botão
```

# Add. Text
```javascript
  Text(
    "Texto_App",
    style: TextStyle(
        fontFamily: 'Paytone one',
        fontSize: 96,
        fontWeight: FontWeight.bold
    ),
)
 //Estilizando o texto
```
