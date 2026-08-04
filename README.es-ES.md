

<div align="center">
<h1>
<img width="160" height="150" src="assets/new_tubepy_logo.png"/>
</h1>
<h1>TUBEPY</h1> 
</div>
<p align="center"> <img src="https://camo.githubusercontent.com/3dbcfa4997505c80ef928681b291d33ecfac2dabf563eb742bb3e269a5af909c/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f6c6963656e73652f496c65726961796f2f6d61726b646f776e2d6261646765733f7374796c653d666f722d7468652d6261646765"> <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54"> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"><img src="https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=macos&logoColor=F0F0F0"><img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"> <img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white"><br><img src="https://img.shields.io/badge/Status-Active-green.svg"> </p>



> Un descargador de videos de Youtube para escritorio simple en Python.

## Versión 1

> Esta es una aplicación que utiliza la biblioteca [custom tkinter](https://github.com/TomSchimansky/CustomTkinter) para renderizar widgets de GUI y la biblioteca [pytube](https://pytube.io/en/latest/) para descargar archivos de YouTube.

> **Advertencia**
Pytube a menudo encuentra problemas de compatibilidad debido a las frecuentes actualizaciones de YouTube. Lamentablemente, la biblioteca Pytube tiene algunos desafíos de mantenimiento, lo que provoca retrasos en la resolución de estos problemas. En consecuencia, estamos explorando la posibilidad de integrar youtube-dl como una solución alternativa. No obstante, no dude en informar cualquier problema [aquí](https://github.com/AlbertSolomon/tubepy/issues) o participar en [discusiones aquí](https://github.com/AlbertSolomon/tubepy/discussions). Su opinión es valiosa para nosotros o también puede consultar o seguir **[el problema 1786 de pytube](https://github.com/pytube/pytube/issues/1786)**.

## Instalación

Para instalar Tubepy, siga los pasos a continuación:

1. Asegúrese de tener Python 3.10.8 o una versión superior instalada en su máquina.
2. Clone o bifurque (fork) el proyecto desde el repositorio de GitHub.
3. Cree un entorno virtual en el directorio raíz del proyecto. Puede encontrar más información sobre entornos virtuales [aquí](https://www.geeksforgeeks.org/python-virtual-environment/).
4. Active el entorno virtual y ejecute el siguiente comando para instalar las dependencias requeridas:

```bash
    pip install -r requirements.txt 
```

5. Para ejecutar la aplicación en Windows, ejecute el siguiente comando:

```bash
    python tubepy/setup.py 
```

En sistemas basados en Unix, ejecute el comando a continuación:

```bash
    python3 tubepy/setup.py 
```

Asegúrese de tener ``tkinter`` instalado mientras trabaja en Linux, utilizando el administrador de paquetes ofrecido por su distribución actual.

### fedora

```bash 
    sudo dnf install python3-tkinter
```

### Ubuntu

```bash
    sudo apt-get install python3-tk
```

### Generación de Binarios

Tubepy aprovecha la biblioteca cx_freeze para generar binarios, los cuales se pueden construir ejecutando el siguiente comando:

```bash
    python setup.py build # which is present in the root directory.
```

Tenga en cuenta que podría necesitar proporcionar información adicional o opciones de configuración al archivo ``setup.py`` para un proceso de compilación más personalizado.

### Script del Instalador

Antes de ejecutar ``tubepy_installer_exe_script.iss``, asegúrese de tener Inno Setup instalado. Abra el script en el editor, modifique las rutas de los directorios para que coincidan con su proyecto y ejecute. ¡Feliz instalación!

## Contribuciones

> Para obtener más información sobre cómo contribuir, lea el archivo CONTRIBUTIONS.md.

## Capturas de Pantalla

Página de inicio
![Home Page](https://github.com/AlbertSolomon/tubepy/blob/main/assets/screenshots/home%20page.png)

Página Acerca de
![About Page](https://github.com/AlbertSolomon/tubepy/blob/main/assets/screenshots/about%20page.png)

## Demostración

![Demo](https://github.com/AlbertSolomon/tubepy/blob/main/assets/demo.gif)

## Solución de Problemas

Si se encuentra con errores al instalar el software, asegúrese de haber instalado Python 3.10.8 o una versión más reciente en su sistema y de que ha instalado correctamente todas las dependencias necesarias en ``requirements.txt``. Si el error persiste, puede reportar un problema [aquí](https://github.com/AlbertSolomon/tubepy/issues) o iniciar una discusión en la [sección de discusiones](https://github.com/AlbertSolomon/tubepy/discussions).

> ¡Disfrute usando Tubepy para descargar sus videos favoritos de YouTube! 🍾.

<p align="center"><a href="https://github.com/AlbertSolomon/tubepy#"><img src="https://superagi.com/wp-content/uploads/2023/05/backToTopButton.png" alt="Back to top" height="29"/></a></p>

## Alerta (esta es deuda de código, por lo que esta base de código se está archivando
