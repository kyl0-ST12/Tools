# pentest-installer

Script en Bash que instala herramientas de pentesting en Arch Linux, Kali y Parrot. Está pensado para preparar un equipo de laboratorio (Hack The Box, CPTS y similares) sin instalar cada herramienta a mano.

No todas las herramientas están en `pacman`, el AUR o `apt`. El script conoce el método que necesita cada una y, si uno falla, prueba el siguiente.

## Características

- Catálogo de más de 120 entradas en 13 categorías.
- Métodos de instalación: `pacman`, AUR (`paru` o `yay`), `apt`, `pipx`, `uv`, gemas de Ruby, Go, repositorios de GitHub con su propio entorno de Python o Ruby, y binarios de GitHub Releases.
- Verificación real: una herramienta se marca como instalada solo si su comando o archivo existe.
- Se salta lo que ya está instalado, así que se puede ejecutar varias veces.
- Menús interactivos o uso directo por parámetros.
- Resumen final con lo instalado, lo que falló y lo que no aplica en Linux.

## Requisitos

- Arch Linux, Kali o Parrot, de 64 bits (x86_64).
- Bash 4 o superior, `curl` y conexión a internet.
- Un usuario normal con `sudo`. No lo ejecutes como root: el AUR no compila así.

En Arch, si no tienes `paru` ni `yay`, el script ofrece instalar `yay`.

## Instalación

```bash
git clone https://github.com/TU_USUARIO/pentest-installer.git
cd pentest-installer
chmod +x pentest-installer.sh
./pentest-installer.sh
```

## Uso

Sin parámetros abre los menús: eliges la distribución, la categoría y si quieres instalar todo o buscar herramientas específicas.

| Comando | Qué hace |
| --- | --- |
| `./pentest-installer.sh` | Abre los menús |
| `./pentest-installer.sh --list` | Muestra el catálogo, con la clave y el método de cada herramienta |
| `./pentest-installer.sh --check` | Lista las claves de lo que ya está instalado |
| `./pentest-installer.sh --only nmap,netexec,linpeas` | Instala solo esas herramientas |
| `./pentest-installer.sh --category web` | Instala una categoría completa |
| `./pentest-installer.sh --file lista.txt` | Instala las claves de un archivo, una por línea |
| `./pentest-installer.sh --all` | Instala todo el catálogo |

Agrega `--yes` para que no haga preguntas. En Arch eso incluye actualizar el sistema con `pacman -Syu`.

## Categorías

| Clave | Contenido | Ejemplos |
| --- | --- | --- |
| `recon` | Escaneo y reconocimiento | Nmap, ffuf, Gobuster, Nuclei, SecLists |
| `web` | Análisis web y explotación | Burp Suite, OWASP ZAP, SQLMap |
| `cracking` | Fuerza bruta y cracking | Hydra, Hashcat, John the Ripper |
| `ad` | Active Directory y Kerberos | NetExec, BloodHound, Kerbrute, Evil-WinRM |
| `impacket` | Suite Impacket | psexec.py, secretsdump.py, ntlmrelayx.py |
| `privesc` | Escalada de privilegios | LinPEAS, WinPEAS, pspy, GodPotato |
| `shells` | Shells, payloads y frameworks | Metasploit, pwncat, pwntools |
| `pivoting` | Pivoting y tunelización | Chisel, Ligolo-ng, sshuttle |
| `traffic` | Análisis de tráfico | Wireshark, tcpdump, tshark |
| `reversing` | Reversing y binarios | Ghidra, pwndbg, GEF, radare2 |
| `transfer` | Transferencia de archivos | curl, wget |
| `text` | Procesamiento de texto | ripgrep, awk, sed |
| `containers` | Contenedores | Docker |

## Dónde queda cada cosa

| Ruta | Contenido |
| --- | --- |
| `~/.local/bin` | Comandos instalados fuera del gestor de paquetes |
| `~/tools` | Repositorios clonados |
| `~/tools/windows` | Binarios de Windows para llevar al objetivo |
| `~/tools/linux` | Binarios de Linux para llevar al objetivo |
| `~/.cache/pentest-installer.log` | Registro de errores |

Si un comando recién instalado no aparece, agrega esto a tu `.zshrc` o `.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Para usar otra carpeta en lugar de `~/tools`:

```bash
PENTEST_TOOLS_DIR=/opt/tools ./pentest-installer.sh
```

La carpeta debe existir y tu usuario debe poder escribir en ella.

## Agregar una herramienta

Cada herramienta es una línea `reg` dentro del script:

```bash
reg <clave> <categoria> <nombre> <verificación> <método_arch> <método_debian> [alternativas]
```

Ejemplo con un método de respaldo, separado por ` || `:

```bash
reg smbmap ad "Smbmap" smbmap "pipx smbmap" "apt smbmap || pipx smbmap"
```

Si el método es igual en todas las distribuciones, usa `regx` y escríbelo una sola vez. La lista completa de métodos está comentada al inicio del catálogo.

## Problemas comunes

- **Falla una herramienta:** el resumen indica qué métodos probó. El detalle está en `~/.cache/pentest-installer.log`.
- **No puede leer un release de GitHub:** GitHub limita las consultas sin cuenta. Inicia sesión con `gh auth login` o define `GITHUB_TOKEN` y vuelve a intentar.
- **Error 404 en Arch:** acepta la actualización del sistema cuando el script la ofrezca.

## Seguridad

- El script descarga software de terceros y no revisa su código. Los paquetes del AUR se instalan sin mostrar el PKGBUILD.
- El binario de Rubeus viene de [Ghostpack-CompiledBinaries](https://github.com/r3motecontrol/Ghostpack-CompiledBinaries), compilado por terceros. El proyecto original no publica binarios.
- Úsalo en una máquina de laboratorio, no en tu equipo personal o de trabajo.

## Aviso legal

Estas herramientas son para laboratorios, estudio y auditorías con autorización por escrito. Usarlas contra sistemas ajenos sin permiso es ilegal. Cada herramienta mantiene la licencia de su autor.
