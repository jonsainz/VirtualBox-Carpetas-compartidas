# VirtualBox Guest Additions Installer (Probado en Ubuntu Server)

Este proyecto contiene un script automatizado para instalar **VirtualBox Guest Additions** en máquinas virtuales **Debian**. 
Permite activar:

- Carpetas compartidas 
- Portapapeles bidireccional 
- Acceder a carpetas compartidas sin usar 'sudo'

---

## Requisitos

### En el sistema anfitrión (tu PC con VirtualBox):
- VirtualBox instalado 
- ISO de Guest Additions (VirtualBox la descarga automáticamente). Si no descarga automaticamente, mas abajo hay solucion.

### En la máquina virtual:
- Distribuciones Debian
- Acceso a internet 

---

##  1. Configuración necesaria en VirtualBox

Antes de usar el script, debes configurar la VM correctamente.

### **A) Carpetas compartidas**
1. Apaga la VM. 
2. Ve a: **Configuración → Carpetas compartidas** 
3. Pulsa **Añadir carpeta compartida (+)** 
4. Selecciona: 
   - **Ruta**: carpeta de tu PC 
   - **Nombre**: ejemplo: 'github' 
5. Marca: 
   ✔️ **Automontar** 
   ✔️ **Hacer permanente**

La carpeta se montará en:
/media/sf_NOMBRE

### **B) Insertar Guest Additions**
Una vez arrancada la VM:

En el menú superior:

**Dispositivos → Insertar imagen de CD de los complementos del invitado...**

VirtualBox puede pedir descargar la ISO:
→ Acepta.

Si no se descarga automaticamente, despues explico como desacrgarlo

## 2. Instalacion de paquetes y dependencias

	bash
	sudo apt update
	sudo apt install -y build-essential dkms linux-headers-$(uname -r)

**La ISO estara en /mnt/ **
**Si esta, salta al paso 3, si no al paso A)**

### A)
**Aqui vemos la version que tenemos de VB en nuestro ordenador**
	

	bash 
	virtualbox --help


**Descargamos la ISO VBox Guest Adittions**

	bash
	mkdir Descargas
	cd ~/Descargas
	sudo apt install wget
	wget https://download.virtualbox.org/virtualbox/X.X.XX/VBoxGuestAdditions_X.X.XX.iso
	
(Cambiar X por la version del VirtualBox que tenemos)

**Montamos el CD que ejecuta el instalador**

	bash
	sudo mkdir /mnt/cdrom
	sudo mount VBoxGuestAdditions_X.X.XX.iso /mnt/cdrom
	

## 3. Ejecutamos el instalador

	bash
	sudo /mnt/XXXX/VBoxLinuxAdditions.run

(Donde XXXX es el nombre de donde se a montado la ISO)

**Reiniciamos la VM**

	bash
	sudo reboot
	

**Damos permisos y liompiamos:**

	bash
	sudo usermod -a -G vboxsf "$USER"
	sudo apt autoclean
	sudo reboot

**La carpeta compartida estara dentro de /media/sf_******





