# MesaLista · despliegue con Ansible

Instala o actualiza **MesaLista** en una máquina **Ubuntu Server 24.04 de Azure**, por
SSH y con una sola orden: el servidor, la web y los servicios externos (**PayPal**
sandbox, **correo** de Azure y **Firebase**).

| Parte | Repositorio |
|---|---|
| API REST, base de datos y nginx | [Servidor](https://github.com/LXAST-MesaLista/Servidor) |
| Web de clientes y panel del restaurante | [WEB](https://github.com/LXAST-MesaLista/WEB) |
| App Android de los clientes | [App-Android-Antonio](https://github.com/LXAST-MesaLista/App-Android-Antonio) |
| Despliegue automático | [despliegue-mesalista-ansible](https://github.com/LXAST-MesaLista/despliegue-mesalista-ansible) |

```
Tu ordenador (Ansible)  ──SSH──►  Máquina de Azure (Ubuntu 24.04)
                                    ├── git clone Servidor → despliegue/install.sh --no-interactivo
                                    ├── mesalista paypal / correo / push
                                    ├── git clone WEB      → despliegue/instalar.sh --no-interactivo
                                    └── mesalista estado
```

Ansible ejecuta los instaladores de cada repositorio con los datos de `group_vars/`.
Se puede repetir tantas veces como haga falta: actualiza el código y no borra datos.

## Desplegar

Hace falta la máquina con IP estática, etiqueta DNS y los puertos 80 y 443 abiertos (el
22, solo para tu IP), y Ansible (ansible-core 2.14 o posterior) en Linux, macOS o WSL.

```bash
git clone https://github.com/LXAST-MesaLista/despliegue-mesalista-ansible.git
cd despliegue-mesalista-ansible
nano inventario.yml                              # máquina, usuario y clave SSH
nano group_vars/all/main.yml                     # dominio, correos…
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
nano group_vars/all/vault.yml                    # secretos
ansible-vault encrypt group_vars/all/vault.yml
ansible-playbook desplegar.yml --ask-vault-pass
```

En `main.yml` es obligatorio poner tu correo en `mesalista_correo_letsencrypt`; en
`vault.yml`, la contraseña del administrador y el PIN de «Cerrar local». PayPal y el
correo son opcionales, igual que Firebase (`files/firebase-cuenta-servicio.json`).

| Quieres… | Orden |
|---|---|
| Actualizar tras un cambio en GitHub | La misma orden de desplegar |
| Solo una parte | Añade `--tags servidor`, `--tags integraciones` o `--tags web` |
| Solo comprobar el estado | `ansible-playbook comprobar.yml --ask-vault-pass` |
| Empezar de cero (**borra todas las reservas y cuentas**) | Añade `-e mesalista_borrar_base_de_datos=true` |

## Archivos

| Archivo | Qué hay |
|---|---|
| `inventario.yml` · `inventario-local.yml` | La máquina, por SSH o desde dentro de ella |
| `group_vars/all/main.yml` | Parámetros: dominio, correos, repositorios y ramas |
| `group_vars/all/vault.yml` | Secretos **cifrados** (no se sube a Git); modelo en `vault.yml.example` |
| `desplegar.yml` · `comprobar.yml` | Despliegue completo · solo comprobar, sin cambiar nada |
| `roles/` | `base`, `servidor`, `web` y `comprobacion` |

## Documentación

| Documento | Qué explica |
|---|---|
| [manual-despliegue.md](docs/manual-despliegue.md) | Desde tu ordenador: WSL, parámetros, secretos, órdenes y errores |
| [manual-despliegue-en-la-maquina.md](docs/manual-despliegue-en-la-maquina.md) | Desde dentro de la máquina, sin WSL |
| [integracion-tecnologias.md](docs/integracion-tecnologias.md) | Todas las tecnologías del proyecto, con diagramas |
