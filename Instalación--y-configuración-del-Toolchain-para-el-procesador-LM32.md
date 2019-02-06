# Instalación
##  Opción 1: 
### Compilar e instalar binutils
1. La última versión se puede descargar desde [http://ftp.gnu.org/gnu/binutils](http://ftp.gnu.org/gnu/binutils) o desde la URL genérica [http://ftpmirror.gnu.org/binutils](http://ftpmirror.gnu.org/binutils).

2. Desde la terminal (^ Ctrl + ⎇ Alt + T) ejecute los siguientes comandos:

```
   $ tar -xvzf binutils-2.30.tar.gz 
   $ cd binutils-2.30
   $ mkdir build && cd build
   $ ../configure --target=lm32-elf --prefix=/opt/lm32
   $ make
   $ sudo make install
```
### Compilar e instalar GCC.
1. Descargar la última versión desde la URL [https://gcc.gnu.org/releases.html](https://gcc.gnu.org/releases.html)
2. Desde la terminal (^ Ctrl + ⎇ Alt + T) ejecute los siguientes comandos:

```
   $ tar -xvzf gcc-7.3.0.tar.gz 
   $ cd gcc-7.3.0
   $ ./contrib/download_prerequisites  
   $ rm -rf libstdc++-v3
   $ mkdir build && cd build
   $ ../configure --target=lm32-elf --prefix=/opt/lm32 --enable-languages="c,c++" --disable-libgcc --disable-libssp
   $ make
   $ sudo make install

```
### Compilar e instalar GDB.
1. Descargar la última versión de GDB desde la URL [https://www.gnu.org/software/gdb/download/](https://www.gnu.org/software/gdb/download/)

2. Desde la terminal (^ Ctrl + ⎇ Alt + T) ejecute los siguientes comandos:

```
   $ tar -xvzf gdb-8.1.tar.gz 
   $ cd gdb-8.1
   $ mkdir build && cd build
   $ ../configure --target=lm32-elf --prefix=/opt/lm32
   $ make
   $ sudo make install

```
### Configuración del PATH. 

Es necesario modificar la variable de entono __PATH__. para ellos se debe modificar el archivo __.bashrc__ , que se encuentra dentro de la carpeta principal del "usuario", para ello ejecute en una terminal:  

```
   $ cd ~
   $ nano .bashrc

```
Al final del  fichero  agregar la siguiente linea

```
   PATH=$PATH:/opt/lm32/bin

```

Guardar cambios y reiniciar la terminar o ejecute el siguiente comando 

```
   $ exec bash

```
***
##  Opción 2: Descarga de los archivos pre-configurados (solo para 64 bit)

### Descarga de un repositorio externos

Para ello ejecute los siguientes comandos en la terminal

```
wget http://www.das-labor.org/files/madex/lm32_linux_i386.tar.bz2
tar -xvjf lm32_linux_i386.tar.bz2
sudo rm -rf /opt/lm32-toolchain/
sudo mv lm32 /opt/lm32-toolchain
echo 'export PATH=/opt/lm32-toolchain/bin/:$PATH' >> ~/.bashrc

```
### Descarga del repositorio de digital2 (solo si la opción de descarga interna no funciona)

1. Descargar todo el contenido de la carpeta rtems-4.11  del siguiente [link](https://drive.google.com/open?id=1Nl577Awo5DLenyvjjP4WjswqjpeL3Ev-).
Dicha carpeta contiene todos los archivos necesarios para la compilación de los programas del lm32
2. Copiar la carpeta al directorio "opt", para ello ejecute los siguientes comandos en la terminal: 

```
   $ sudo rm -rf /opt/rtems-4.11
   $ sudo mv rtems-4.11 /opt/rtems-4.11
   $ cd  /opt/rtems-4.11
```
3. Cambiar permisos. Desde el directorio __opt/rtems-4.11__ se cambia los permisos del los ficheros 

```
   $ cd  /opt/rtems-4.11
   $ sudo chown -R root:root *
   $ sudo find -type d -exec chmod 755 "{}" \;
   $ sudo find -name "*.h" -exec chmod 744 "{}" \;
   $ sudo find libexec/gcc/lm32-rtems4.11/4.5.4 -type f -exec chmod 755 "{}" \;
   $ sudo find lm32-rtems4.11/lib/ -name "*.la" -exec chmod 755 "{}" \;
   $ sudo chmod 755 lm32-rtems4.11/bin/*
   $ sudo chmod 755 bin/*
```
4. Configuración del PATH. En este punto, se debe tener listo los archivos necesarios para compilar, sin embargo, es necesario modificar la variable de entono __PATH__. para ellos se debe modificar 
el archivo __.bashrc__ , que se encuentra dentro de la carpeta principal del usuario, es decir __/home/usuario/.bashrc__ 

```
   $ cd ~
   $ nano .bashrc

```
Al final del  fichero  agregar la siguiente linea

```
   PATH=$PATH:/opt/rtems-4.11/bin

```

Guardar cambios y reiniciar la terminar o ejecute el siguiente comando 

```
   $ exec bash

```



##  Opción 3: Descarga Docker-Container para LM32 basado en migen  y litex
# TODO

***
# Comprobar Funcionamiento

Para comprobar que este bien configurado el toolchain accedemos a la carpeta del procesador lm32_soc, el cual se ha descargado del github [https://github.com/Fabeltranm/lm32_soc_HDL](https://github.com/Fabeltranm/lm32_soc_HDL)

1.  Acceder a la carpeta __firware/hw-test__ y construir la imagen


```
$  cd firware/hw_test
$  make clean
$  make all 
```
El resultado es tener un  fichero __image.ram__,  el cual es usado para sintetizar el hardware.
 
