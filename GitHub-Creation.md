Creación del repositorio en GitHub.


Para la creación del repositorio en esta ocasión se realizo sin el README y fue por medio del OS de Windows, inicialmente se intento realizar la creación de la carpeta del laboratorio con el CMD de Windows, el CMD permitía crear la carpeta, sin embargo, no permitía vincular esta con GitHub como tal. 

Después de investigar encontramos que en vez del CMD se debía usar la consola de comandos de GIT, ya que esta era la que permitía vincular la carpeta con GitHub, por lo cual se elimino el proceso anterior y se inicio desde 0 con GIT para evitar incidentes.

Se realizo el paso por paso como lo mostraba la guía de GitHub para crear el repositorio:

* echo "# nn" >> README.md
* git init
* git add README.md
* git commit -m "first commit"
* git branch -M main
* git remote add origin https://github.com/Luk117/nn.git
* git push -u origin main

Se creo la carpeta del repositorio y se siguieron los comandos propuestos por GitHub.

Nota: es importante resaltar que hay un paso que no se menciono en clase ni se menciona en la guía de GitHub, este paso es vincular la cuenta de GitHub con Git en los comandos.

![Screenshot 2021-02-18 184141](https://user-images.githubusercontent.com/78616272/108436293-224aac00-7219-11eb-8cd4-b1710019da72.png)


La linea de comandos finalizada queda de la siguiente manera:

![unknown](https://user-images.githubusercontent.com/78616272/108436354-49a17900-7219-11eb-8b9a-71ca8bae8b02.png)


Se verifico que el "GIT PUSH" funcionara y mantuviera todo actualizado.

Para finalizar se invito a los colaboradores al Git.

El README.md quedo en la carpeta de el lab de manera local y tambien en el repositorio


![Screenshot 2021-02-18 185015](https://user-images.githubusercontent.com/78616272/108436857-3511b080-721a-11eb-82a5-3c97e0d50940.png)


![Screenshot 2021-02-18 185127](https://user-images.githubusercontent.com/78616272/108436914-51ade880-721a-11eb-9f4b-526c53b19b78.png)








