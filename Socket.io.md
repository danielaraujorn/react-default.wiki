## É uma biblioteca de WebSocket, permite, assim, a comunicação bidirecional baseada em eventos e em tempo real.

**```npm install --save socket.io-client```**

***
Para conectar-se a um servidor WebSocket, fazemos apenas:
``` js
import io from 'socket.io-client'
const socket = io('http://localhost:3000/')
```

Após se conectar ao servidor, um socket é aberto entre cliente e servidor. Agora a comunicação é feita através de eventos. Esses eventos podem ter quaisquer nomes.

O cliente pode pedir um evento e o servidor responder através de outro evento e vice-versa.

``` js
socket.emit('pedeAlgo', pedido)
// a variável 'pedido' pode ser algum filtro que se queira ter
socket.on('recebeAlgo', (dados) => console.log(dados))
// o segundo parâmetro é uma função com a variável 'dados' que tem o conteúdo recebido
```