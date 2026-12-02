# TClock by PRESIONLAB · instalador

Necesitas el **código de acceso** que te entrega PRESIONLAB. El asistente lo pide, lo comprueba e instala
TClock. Si ya está instalado, te ofrece actualizarlo, repararlo o desinstalarlo. Al terminar abres
`http://IP:8000` en el navegador.

## Windows 10 y 11

Abre **PowerShell como administrador** (clic derecho en el botón Inicio → *Terminal (Administrador)*) y pega:

```powershell
irm https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/windows.ps1 | iex
```

Podrás elegir:

- **Directo en Windows (recomendado):** liviano, arranca al encender la PC aunque nadie inicie sesión. Funciona también en PCs viejas.
- **Docker:** instala WSL2 y Docker Desktop si faltan; si Windows pide reiniciar, la instalación sigue sola al volver a entrar. Solo aparece disponible si la PC lo soporta.

## Debian, Ubuntu o Arch

En una terminal pega:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/linux.sh)"
```

Se instala en esa misma computadora (sirve igual en una PC de uso diario o en un servidor) y arranca sola al encenderla.

## Proxmox VE

En Proxmox, **Datacenter → tu nodo → Shell**, pega:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/proxmox.sh)"
```

Crea un contenedor nuevo con TClock, sin tocar tus otros contenedores ni máquinas.

---

Para actualizar más adelante, pega la misma línea: el asistente encuentra tu TClock y te ofrece actualizarlo.

Uso solo con autorización de PRESIONLAB. © 2026 PRESIONLAB. Todos los derechos reservados.
