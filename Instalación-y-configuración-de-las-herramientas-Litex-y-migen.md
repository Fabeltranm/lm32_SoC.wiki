Para mayor información puede acceder a las siguientes paginas: 
* [https://github.com/enjoy-digital/litex](https://github.com/enjoy-digital/litex)
* [https://github.com/timvideos/litex-buildenv/wiki/LiteX-for-Hardware-Engineers](https://github.com/timvideos/litex-buildenv/wiki/LiteX-for-Hardware-Engineers)
* [https://github.com/m-labs/migen](https://github.com/m-labs/migen)

# Porqué Litex?

Litex permite construir diseños de SoC a partir de núcleos  y llegar a diseños completos en FPGA.  Litex es basado en [Migen](https://m-labs.hk/migen/manual/introduction.html) por lo que proporciona un mayor nivel de  abstracción y permite la integración mas eficiente de los diferentes bloques del SoC. En Otras palabras, Litex permite crear, desarrollar  y depurar SoC en FPGA basado en python. 

Por lo tanto, se puede decir que LiteX es el Frond-end, que a partir de la descripción de Hardware en python y/o verilog,  genera el netlist y lanza el back-end (ISE o Vivado, posiblemente Yosys) para construir el bitstreams de la FPGA

# Estructura y diagrama de flujo

TODO 
# Pre-instalación
## Verificar la versión de python
se debe  verificar que se cuenta con la versión de python3.5 o superior, para ellos ejecutar en la Terminal el siguiente comando:

     python3 --version

Comprobar que en la salida de la consola indique la versión de python. si la versión es inferior a la 3.5 , se debe desinstalar con `sudo apt remove python3`  e instalar la versión correspondiente `sudo apt install python3.X`, remplace la X por 5,6 o 7 

## Instalar dependencias 

* Instalar setuptools: `sudo apt install python3-setuptools`


  
# Configuración Framework para FPGA
## 1a. Configuración Automática de Litex
***

> **NOTA: Si lo prefiere puede descargar el script [litex_migen_install.py](https://raw.githubusercontent.com/Fabeltranm/lm32_SoC/master/SoC_litex/litex_migen_install.py) del siguiente [link](https://raw.githubusercontent.com/Fabeltranm/lm32_SoC/master/SoC_litex/litex_migen_install.py).** 

Para descargar el script, puede ejecutar en una terminal el siguiente comando:

    wget https://raw.githubusercontent.com/Fabeltranm/lm32_SoC/master/SoC_litex/litex_migen_install.py


Luego de descargar el script. Ejecutar en la terminal el siguiente comando (verifique que en el directorio de trabajo de la terminal, se encuentra el script que acaba de descargar):

     sudo python3 litex_migen_install.py

> **Este script automatiza el proceso descrito en los siguientes pasos, e instala en /opt/LiteX los paquetes de migen, litex  y los core eth, usb, dram, pcie, sdcard, video, scope, iclink. Por lo tanto, si realizo este proceso 
 salte al paso 2** 

***

## 1b. Configuración Manual de LiteX(si no hizo el paso anterior)

### a. Comprobar la versión de python3 (=>3.5) 

```
python3 --version
```
Recuerde que debe instalar los paquetes de sintetización: ISE o Vivado 

### b. Clonar el repositorio LiteX
Este repositorio contiene el script litex_setup.py que permite instalar y configurar migen, liteX y los nucleos desarrollados por liteX

```
git clone https://github.com/enjoy-digital/litex.git

```

### c. Instalar migen, liteX  y los core de LiteX
Se recomienda mover la carpeta descargada al directorio /opt, (no es obligatorio). luego ingresar a la carpeta litex  y ejecutar el script  `litex_setup.py`. Ejecute en la terminal lo siguientes comandos
```
sudo mv litex /opt/litex
cd  /opt/litex
sudo ./litex_setup.py init install
```
El argumento `init` clona de forma recursiva los repositorios faltantes y el argumento `install`, instala las dependencias faltante, y genera los respectivos enlaces de migen y LiteX en el directorio `/usr/local/lib/python3.5/dist-packages/`

Si no desea descargar todos los core de LiteX, es aconsejable  editar el archivo `litex_setup.py` y comentar o borrar el repositorio que no desea descargar.


## 2. Instalar el IDE de su preferencia
* [Vim](https://www.vim.org/)
* [Atom](https://atom.io/)
* [Eclipse](https://www.eclipse.org) + [PyDev](https://www.pydev.org/)
* [Sublime Text](http://www.sublimetext.com)

Esta guía, se basa en el editor Atom, y por lo tanto se recomienda instalar los siguientes paquetes en este IDE:

`apm install language-verilog`


## 3. Instalar driver programación para FPGA
Dependiendo de la tecnología FPGA y/o la tarjeta de desarrollo a usar, se debe instalar y configurar las  herramienta de inicialización, porgramación y borrado de FPGA (Ej. Digilent Adept , xc3sprog). Seguir las instrucciones de instalación de cada proveedor:

* [Digilent Adept](https://reference.digilentinc.com/reference/software/adept/start?redirect=1#software_downloads). En linux instalar Runtime y Utilities
* [xc3sprog](http://xc3sprog.sourceforge.net/)
* [openOCD](http://openocd.org/getting-openocd/)

´openOCD´, ademas de programar el firmware y ser una herramienta para el Debug en el chip, es útil para descargar el bitstream a la FPGA o a la Flash.
Se recomienda tener la última versión actualizada  de openOCD, para ello descargar el código fuente del link: [https://sourceforge.net/p/openocd/code/ci/master/tree/](https://sourceforge.net/p/openocd/code/ci/master/tree/).  para cargar el bitstream, a la FPGA debe ejecutar el siguiente comando  
'''
# openocd -f quacho_basic_at.cfg -c "init;xc6s_print_dna xc6s.tap;shutdown"

'''
