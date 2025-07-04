# CHAT
## Manual de usuario
1. Se necesita tener instalado node.js y Visual Studio Code. Puedes descargar node.js desde la [web](https://nodejs.org/) y desde [aquí](https://code.visualstudio.com/download) VSCode. Yo he utilizado la última versión estable de node.js: 20.11.0. Para poder acceder a la versión puedes utilizar el siguiente comando desde un terminal a través de VSCode:
`node -v`

2. Para acceder a los ficheros que componen mi chat tienes que descargar la [carpeta P3](https://github.com/lguaygua2020/LTAW-Practicas/tree/main/P3) o clonar mi [repositorio](https://github.com/lguaygua2020/LTAW-Practicas).

Una vez descargado todo:

3. Abre un terminal desde la carpeta P3, se puede desde VSCode situando el cursor sobre el archivo y clicando el botón derecho. Aparecerá la opción Open in Integrated Terminal.

4. Instala los siguientes módulos (¡IMPORTANTE!):
`npm i colors`,
`npm i express `,
`npm i socket.io `.
5. Para acceder al chat, abre el navegador y escribe lo siguiente: https://localhost:9090/ o http://127.0.0.1:9090/ Esto significa: "Conéctate al puerto 9090 de tu propia máquina".
## Mejoras
Permitir que los usuarios tengan nicknames.