# TClock by PRESIONLAB · instalador

Necesitas el **código de acceso** que te entrega PRESIONLAB. El asistente lo pide, lo comprueba e instala
TClock. Si ya está instalado, te ofrece actualizarlo. Al terminar abres `http://IP:8000` en el navegador.

## Proxmox VE

En Proxmox, **Datacenter → tu nodo → Shell**, pega esta línea y sigue el asistente:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/tclock-instalar/main/proxmox.sh)"
```

Crea un contenedor nuevo con TClock, sin tocar tus otros contenedores ni máquinas. Para actualizar más
adelante, pega la misma línea: el asistente encuentra tu TClock y te ofrece actualizarlo.

## Debian, Ubuntu o Arch

> En preparación.

## Windows

> En preparación. Podrás elegir entre instalarlo directo en Windows (recomendado) o con Docker.

Uso solo con autorización de PRESIONLAB. © 2026 PRESIONLAB. Todos los derechos reservados.
