# Instalación y configuración de NeoVim en linux

NeoVim es una versión extendida de vim el cual es uno de los editores mas utilizados por los desarrolladores dentro del mundo de linux.
A continuación se encuentra una pequeña guía de instalación y configuración de NeoVim.

Lo primero es instalar neovim en nuestro sistema operativo. En este momento me encuentro utilizando una versión de Ubuntu por lo que los comandos utilizadas para este primer paso pueden cambiar si tu versión es otra.

Para instalar neovim podemos dirigirnos al github _https://github.com/neovim/neovim/wiki/Installing-Neovim_ y seguir la guía de instalación que se ajuste a nuetro SO. En mi caso (Ubuntu) basta con ejecutar el siguiente comando desde una terminal

`sudo apt-get install neovim`

Para abrir NeoVim se realiza con el comando nvim ARCHIVO. 

Es importante aclarar que NeoVim no es como un editor de texto normal, o mejor dicho la forma en la que nos movemos e interactuamos con este editor es bastante singular por lo que es necesario al principio saber los comandos mínimos para movernos dentro del fichero que hayamos abierto. A continuación te dejo una lista de comando básicos pero puedes encontrar la lista completa en el siguiente enlace:

Comandos básicos NeoVim
.Ejecutar 			nvim
.Entrar en modo edición		i
.Salir del modo edición		esc
.Desplazamiento			h, j, k, l
.Salir/Cerrar			:q o :q!
.Escribir			:w
.Escribir y cerrar		:wq

El siguiente paso es realizar la configuración de NeoVim. Para ello es necesario desplazarse a la carpeta donde se va a almacenar la configuración por lo que es necesario abrir una terminal e introducir el siguiente comando

`cd ~/.config/nvim`

Si no tenemos la carpeta la creamos con el comando 'mkdir'

Una vez en el directorio de configuración de NeoVim es necesario crear el fichero de configuración por lo que ejecutamos en una terminal

`touch init.vim`

Después de crear el fichero ya comenzamos con la edición del mismo para introducir toda la configuración que vamos a necesitar.
Abrimos init.vim para su configuración.

`nvim init.vim`

Comenzamos colocando las opciones de configuración. En mi caso las siguiente

set number
set mouse=a
syntax enable
set showcmd
set encoding=utf-8
set showmatch
set relativenumber

**NOTA:** Para poder visualizar los cambios siempre es necesario reiniciar el editor por lo que es necesario salir y volver a entrar.

El siguiente paso es configurar los pluggins y para ello se puede utilizar 'vim-plug' el cual se puede encontrar en la siguiente URL _[https://github.com/junegunn/vim-plug](https://github.com/junegunn/vim-plug)_
La instalación es muy sencilla. Solo es necesario descargar un fichero y colocarlo en el directorio 'autoload'

Descargar el fichero plug.vim [https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim](https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim)

Crear directorio 'autoload'
`mkdir ~/.config/nvim/autoload`

Mover el fichero 'plug.vim' al nuevo directorio
`mv ~/Desktop/plug.vim ~/.config/nvim/autoload`

Para comprobar que se instaló correctamente se pude introducir en la linea de comando dentro de NeoVim lo siguiente ':P' si aparecen opciones es que se ha instalado correctamente.

Para configurar los plugins es necesario introducir en el fichero de configuracion init.vim lo siguiente

call plug#begin('~/.vim/plugged')

call plug#end()

Dentro de esta sección se colocan los diferentes pluggins y fuera de ella la configuración propia del pluggin, como por ejemplo si queremos establecer un tema deberia de ser así

Dentro del 'call plug'

Plug 'sainnhe/gruvbox-material'

Fuera del 'call plug' la configuración del tema por ejemplo

set background=dark
let g:gruvbox_material_background='medium'
colorscheme gruvbox-material


