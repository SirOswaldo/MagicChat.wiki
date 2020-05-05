### Atributos básicos de un canal

``` Yaml
# Este atributo determina que es el canal por defecto
# Si no se encuentra presente el valor sera "false"
#
# No es requerido
default: true
```
``` Yaml
# Este atributo determina el formato
# Si no se encuentra presente el canal sera desactivado
#
# Es requerido 
format: "%player_name% :"
```
``` Yaml
# Este atributo determina que color tendrá el mensaje
# Si no se encuentra presente el color sera "white"
# Colores permitidos: black, dark_blue, dark_green, dark_aqua, dark_red, purple, gold
# light_gray, dark_gray, blue, green, aqua, red, pink, yellow, white
#
# No es requerido
color: "white"
```
```Yaml
# Este atributo determina el permiso necesario para poder usar el canal
# Si no se encuentra presente todos podrán acceder
# 
# No es requerido
permission: "custom.node"
```
```Yaml
# Este atributo determina si se entra al canal automáticamente al ingresar al servidor
# Si no se encuentra presente se necesitara ejecutar el comando para ingresar
# 
# No es requerido
autoJoin: true
```
```Yaml
# Este atributo determina con que comando se ingresa
# Si no se encuentra presente el canal sera desactivado
#
# Es requerido
command: "customcommand"
```
```Yaml
# Este atributo determina los alias del comando
# Si no se encuentra presente no pasara nada :+1:
#
# No es requirido
aliases:
- "alias1"
- "alias2"
```
```Yaml
# Este atributo determina si es un canal proxy
# Si no se encuentra presente el valor sera "false"
#
# No es requerido
bungee: true
```