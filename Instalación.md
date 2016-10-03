## Dependencias

Lista de dependencias:
* [Go lang](https://golang.org/doc/install)
* [Mongo db](https://www.mongodb.com/download-center)
* Git CLI o cualquier preferencia

## Instalación

Reemplazar `$HOME/yangee` por el directorio deseado.

1. `export GOPATH=$HOME/yangee` 
1. `cd $HOME/yangee`
1. `go get https://github.com/pgmonzon/Yng_Servicios`
1. `cd src/github.com/pgmonzon/Yng_Servicios`
1. `go install`
1. `go build`
1. `./Yng_Servicios`

Si la instalación fue exitosa, aparecerá en terminal: `2016/10/03 17:00:00 Yangee API Service`

Por el momento, el método utilizado para armar la base de datos se encuentra en [README.md](https://github.com/pgmonzon/Yng_Servicios/blob/master/README.md)