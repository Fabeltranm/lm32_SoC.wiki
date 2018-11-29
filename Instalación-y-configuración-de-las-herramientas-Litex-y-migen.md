Para mayor información puede acceder a las siguientes paginas: 
* [https://github.com/enjoy-digital/litex](https://github.com/enjoy-digital/litex)
* [https://github.com/timvideos/litex-buildenv/wiki/LiteX-for-Hardware-Engineers](https://github.com/timvideos/litex-buildenv/wiki/LiteX-for-Hardware-Engineers)
* [https://github.com/m-labs/migen](https://github.com/m-labs/migen)

# Porqué Litex?

Litex permite construir diseños de SoC a partir de núcleos  y llegar a diseños completos en FPGA.  Litex es basado en [Migen](https://m-labs.hk/migen/manual/introduction.html) por lo que proporciona un mayor nivel de  abstracción y permite la integración mas eficiente de los diferentes bloques del SoC. En Otras palabras, Litex permite crear, desarrollar  y depurar SoC en FPGA basado en python. 

Por lo tanto, se puede decir que LiteX es el Frond-end, que a partir de la descripción de Hardware en python y/o verilog,  genera el netlist y lanza el back-end (ISE o Vivado, posiblemente Yosys) para construir el bitstreams de la FPGA

# Estructura y diagrama de flujo

# Configuración

### Comprobar la versión de python3 (=>3.5) 

```
python3 --version
```
Recuerde que debe instalar los paquetes de sintetización: ISE o Vivado 

### Clonar el repositorio LiteX
Este repositorio contiene el script litex_setup.py que permite instalar y configurar migen, liteX y los nucleos desarrollados por liteX

```
git clone https://github.com/enjoy-digital/litex.git

```

### Instalar migen, liteX  y los core de LiteX
Se recomienda mover la carpeta descargada al directorio /opt, (no es obligatorio). luego ingresar a la carpeta litex  y ejecutar el script  litex_setup.py. Ejecute en la terminal lo siguientes comandos
```
sudo mv litex /opt/litex
cd  /opt/litex
sudo ./litex_setup.py init install
```
el argumento `init` clona de forma recursiva los repositorios faltantes y el argumento `install`, instala las dependencias faltantes en el directorio `/usr/local/lib/python3.5/dist-packages/` al igual que  genera los respectivos enlaces de migen y LiteX

### Instalar el IDE de su preferencia
* [Vim](https://www.vim.org/)
* [Atom](https://atom.io/)
* [Eclipse](https://www.eclipse.org) + [PyDev](https://www.pydev.org/)
* [Sublime Text](http://www.sublimetext.com)


