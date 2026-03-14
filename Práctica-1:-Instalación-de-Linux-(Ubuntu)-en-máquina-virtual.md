Welcome to the practicas-ti-google wiki!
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
  sudo reboot

💻 COMANDOS APRENDIDOS
Comando	Descripción
pwd	Muestra el directorio actual
ls	Lista archivos y carpetas
cd	Cambia de directorio
mkdir	Crea una carpeta
touch	Crea un archivo vacío


rm	Elimina archivos
cp	Copia archivos
mv	Mueve o renombra
sudo	Ejecuta como superusuario
apt	Gestor de paquetes

