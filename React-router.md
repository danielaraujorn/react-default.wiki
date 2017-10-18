## O roteamento serve para dividir a aplicação em endereçamentos lógicos e melhorar o fluxo de usabilidades.
**```npm install --save react-router@3.0.5```**
***
Ele possui diversas tags para serem usadas.  
* ```<Router>``` (ele é o roteador) englobando todas as rotas, e é preciso colocar o historiador (usaremos o hashHistory) que irá guardar as informações das rotas visitadas.  
* ```<Redirect>``` redireciona uma rota para a outra a tag.  
* ```<Route>``` define as suas rotas e poderá renderizar um componente dentro desta rota.    
* ```<IndexRoute>``` define uma sub-rota padrão para aquela rota.

``` jsx
//imports para todas as tags  
<Router history={hashHistory}>
  <Route path="/">
    <IndexRoute component={Feed} />
    <Route path="novo" component={Form} />
  </Route>
  <Redirect from="*" to="/" />
  <!--isso vai redirecionar qualquer tentativa de acessar uma rota que não existe, e irá mandar para a rota padrão “/”  -->
</Router>
```