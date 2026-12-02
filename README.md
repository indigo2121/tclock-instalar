# TClock by PRESIONLAB · instalador

> **En preparación.** Los instaladores se publicarán aquí cuando estén listos.

Necesitas el **código de acceso** que te entrega PRESIONLAB. El asistente lo pide, lo comprueba e instala
TClock. Si ya está instalado, te ofrece actualizarlo, repararlo o desinstalarlo. Al terminar abres
`http://IP:8000` en el navegador.

## Windows (una sola PC)

Abre **PowerShell como administrador** y pega esta línea:

```powershell
irm https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/instalar.ps1 | iex
```

Si hace falta, instala Docker por ti. Si Windows pide reiniciar, el asistente continúa solo al volver a entrar.

## Debian, Ubuntu, Arch o Proxmox

En la terminal (en Proxmox: **Datacenter → tu nodo → Shell**) pega esta línea:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/instalar.sh)"
```

- **Debian, Ubuntu o Arch:** se instala en esa misma computadora (sirve igual en una PC de uso diario o en un servidor).
- **Proxmox:** crea un contenedor nuevo con TClock, sin tocar tus otros contenedores.

Uso solo con autorización de PRESIONLAB. © 2026 PRESIONLAB. Todos los derechos reservados.
