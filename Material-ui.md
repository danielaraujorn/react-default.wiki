## O [Material-ui](http://www.material-ui.com/#/) vem pra facilitar e agilizar o desenvolvimento de uma aplicação. Ele possui diversos componentes prontos para serem usados de acordo com a sua necessidade.
**```npm i --save material-ui react-tap-event-plugin```**
***
* O material-ui pede para usar o react-tap-event-plugin e instanciar o injectTapEventPlugin, que serve como uma alternativa para substituir o onClick com o toque em telas touch, ele introduz a função onTouchTap(segue um exemplo).   
* Também é necessário usar a tag ```<MuiThemeProvider>``` para injetar o tema do material design nos componentes do material-ui, [nesse link](http://www.material-ui.com/#/customization/themes) ensina a editar esse tema.
* Você pode simplesmente olhar a lista de componentes que o material-ui dispõe e usar em seu projeto, irei mostrar com o exemplo do [Paper](http://www.material-ui.com/#/components/paper) e também mostrarei o uso do [Raised Button](http://www.material-ui.com/#/components/raised-button';).  

**O app.js deve se assemelhar a isso:**  
``` jsx
import React,{Component} from 'react';
//imports para o material-ui funcionar
import injectTapEventPlugin from 'react-tap-event-plugin'
injectTapEventPlugin()
import MuiThemeProvider from 'material-ui/styles/MuiThemeProvider'
//import do Paper e do Raised Button
import Paper from 'material-ui/Paper';
import RaisedButton from 'material-ui/RaisedButton';

//outros imports que vc quiser...

class App extends Component {
  render() {
    return (
      <div className="App">
        <MuiThemeProvider>
          <div>
            <Paper>
              <componenteCriado />
              <outroComponenteDoMaterialUi />
              <RaisedButton label="botão" primary={true} onTouchTap={alert("fui clicado")} />
            </Paper>
          </div>
        </MuiThemeProvider>
      </div>
    );
  }
}
```