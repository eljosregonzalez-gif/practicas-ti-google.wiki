# 🐧 Práctica 1: Instalación de Linux (Ubuntu) en máquina virtual

---

## 📋 DATOS GENERALES

| Campo | Valor |
|-------|-------|
| **Fecha de realización** | 14 de marzo de 2026 |
| **Responsable** | José Armando González Romero |
| **Curso relacionado** | Curso 1: Fundamentos del Soporte Técnico |
| **Tiempo invertido** | 2.5 horas |

---

## 🎯 OBJETIVO

Instalar y configurar Ubuntu en una máquina virtual para aprender el sistema operativo Linux desde cero, comprender su estructura y manejar la terminal básica.

---

## 🛠️ HERRAMIENTAS UTILIZADAS

| Herramienta | Versión | Descarga |
|-------------|---------|----------|
| VirtualBox | 7.0.18 | [Descargar](https://www.virtualbox.org/) |
| Ubuntu Desktop | 24.04 LTS | [Descargar](https://ubuntu.com/download/desktop) |

---

## 📝 PROCEDIMIENTO

### 1. Instalación de VirtualBox
- Se descargó el instalador desde la página oficial
- Se ejecutó el instalador con opciones por defecto
- Se reinició la PC después de la instalación

### 2. Descarga de ISO de Ubuntu
- Se descargó la versión 24.04 LTS (Long Term Support)
- Archivo de 5.8 GB aproximadamente

### 3. Creación de la máquina virtual
Nombre: Ubuntu Linux
Tipo: Linux
Versión: Ubuntu (64-bit)
Memoria RAM: 4096 MB
Procesadores: 2
Disco duro: 25 GB (tipo VDI, reservado dinámicamente)


### 4. Instalación de Ubuntu
- Se inició la máquina virtual
- Se siguió el asistente de instalación (idioma español, teclado español)
- Se creó usuario "jose" con contraseña

### 5. Instalación de Guest Additions
- En el menú de VirtualBox: Dispositivos → Insertar imagen de CD de Guest Additions
- En la terminal de Ubuntu:
  ```bash
  sudo apt update
  sudo apt install build-essential dkms -y
  sudo mount /dev/cdrom /mnt
  cd /mnt
  sudo ./VBoxLinuxAdditions.run
  sudo reboot⚠<html>

Comandos aprendidos 

💻 COMANDOS APRENDIDOS

1. pwd - Muestra el directorio actual
1. ls - Lista archivos y carpetas
1. cd - Cambia de directorio
1. mkdir - Crea una carpeta
1. touch - Crea un archivo vacío
1. rm - Elimina archivos
1. rm -r - Elimina carpetas y su contenido
1. cp - Copia archivos
1. mv - Mueve o renombra archivos
1. cat - Muestra el contenido de un archivo
1. nano - Editor de texto en terminal
1. sudo - Ejecuta comandos como superusuario
1. apt - Gestor de paquetes de Ubuntu
1. chmod - Cambia permisos de archivos
1. chown - Cambia propietario de archivos
1. ps - Muestra procesos en ejecución
1. kill - Termina un proceso por su ID
1. grep - Busca texto dentro de archivos
1. df - Muestra espacio en discos
1. du - Muestra tamaño de carpetas
1. ifconfig - Muestra configuración de red
1. ping - Prueba conectividad
1. wget - Descarga archivos desde internet
1. tar - Comprime o descomprime archivos
1. man - Muestra el manual de un comando

***


 PROBLEMAS ENCONTRADOS Y SOLUCIONES


Problema 1: Error al iniciar la máquina virtual
Error: 0xc0000405 en Windows

Solución:

1. Se desinstaló y reinstaló VirtualBox en C:\Program Files
1. Se desactivó temporalmente el firewall de Windows
1. Funcionó correctamente después del reinicio

Problema 2: Pantalla pequeña en Ubuntu

1. Solución: Instalación de Guest Additions



✅ VERIFICACIÓN DE LOGROS
VirtualBox instalado correctamente

ISO de Ubuntu descargada

Máquina virtual creada con 4GB RAM, 2 núcleos, 25GB disco

Ubuntu instalado sin errores

Usuario y contraseña creados

Guest Additions instaladas

Pantalla completa funcionando

10 comandos básicos probados en terminal

🧠 APRENDIZAJES OBTENIDOS
✅ Creación de máquinas virtuales

✅ Instalación de Ubuntu desde cero

✅ Uso de comandos básicos en terminal

✅ Resolución de errores de virtualización

✅ Importancia de Guest Additions



