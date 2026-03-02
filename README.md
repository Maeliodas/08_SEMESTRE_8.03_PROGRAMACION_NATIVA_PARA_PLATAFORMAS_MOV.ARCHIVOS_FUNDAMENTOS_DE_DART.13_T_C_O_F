Decimo tercer archivo,aca veremos el try chatch pero con finally añadido al codigo, el cual es el siguiente

```dart
void main() async { //para quitar la instancia de funcion debemos indicarle el async y el await
  print('Inicio del programa');
  
  try {
      final value = await httpGet('http://api.victor.dev'); //Una forma es agregando el .then otra forma es usando funciones async y await
      print(value);
  }
  on Exception catch(err){
        print ('Tenemos una excepcion: $err');
  } 
  catch(err) {
    print('OPPS!!! Algo terrible ha pasado: $err');
  } 
  finally {
    print('Fin del try-catch');
  }

  print('Fin del programa');
}

Future<String> httpGet(String url) async {
  await Future.delayed(const Duration(seconds: 2)); 
  //throw Exception('No hay parametros en la url'); 
  //return 'Tenemos un valor'; 
  //podemos comentarlo si antes se usa throw exception aunque no es necesario hacerlo
  throw 'Error en la petición';
}

```

En donde se manejan los errores, capturamos el error especifico por el tipo y hacemos la limpieza general con el finally
