<div align="center">

<a href="https://argos.neolisgroup.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/argos-logo-dark.svg">
    <img src="assets/argos-logo-light.svg" alt="Argos, gestor de contraseñas zero-knowledge de Neolis" width="420">
  </picture>
</a>

### Gestor de contraseñas zero-knowledge con terminal SSH integrada

Guarda contraseñas, códigos 2FA, llaves SSH y servidores en una bóveda cifrada de extremo a extremo.<br>
Conéctate a tus servidores con un clic, sin copiar credenciales. Para personas y equipos.

[![Última versión](https://img.shields.io/github/v/release/abel-olguin/argos?filter=v*&label=versi%C3%B3n&color=1F3A5F)](https://github.com/abel-olguin/argos/releases/latest)
[![Fecha de publicación](https://img.shields.io/github/release-date/abel-olguin/argos?filter=v*&label=publicada&color=1F3A5F)](https://github.com/abel-olguin/argos/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/abel-olguin/argos/total?label=descargas&color=005F98)](https://github.com/abel-olguin/argos/releases)
[![Tests](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fabel-olguin%2Fargos%2Fbadges%2Ftests.json)](#soporte-y-seguridad)
[![Servicio](https://img.shields.io/website?url=https%3A%2F%2Fargos.neolisgroup.com%2Fapi%2Fhealth&label=servicio&up_message=en%20l%C3%ADnea&down_message=ca%C3%ADdo)](https://argos.neolisgroup.com)
<br>
[![Plataformas](https://img.shields.io/badge/plataformas-Windows%20%7C%20macOS%20%7C%20Linux-3D9BDB)](#descargar)
[![Cifrado](https://img.shields.io/badge/cifrado-AES--256--GCM%20%2B%20Argon2id-2B3745)](https://argos.neolisgroup.com/seguridad)
[![Zero-knowledge](https://img.shields.io/badge/zero--knowledge-s%C3%AD-2B3745)](#cómo-funciona-el-cifrado)
[![Hecho con Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white)](https://tauri.app)
[![Hecho con Rust](https://img.shields.io/badge/Rust-SSH%20nativo-B7410E?logo=rust&logoColor=white)](https://www.rust-lang.org)

**[Descargar](#descargar)** · **[Abrir en el navegador](https://argos.neolisgroup.com/app)** · **[Sitio web](https://argos.neolisgroup.com)** · **[Precios](https://argos.neolisgroup.com/precios)** · **[Seguridad](https://argos.neolisgroup.com/seguridad)**

</div>

---

## Contenido

- [¿Qué es Argos?](#qué-es-argos)
- [Características](#características)
- [Descargar](#descargar)
- [Instalación](#instalación)
- [Extensión de navegador](#extensión-de-navegador)
- [Cómo funciona el cifrado](#cómo-funciona-el-cifrado)
- [Planes](#planes)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Soporte y seguridad](#soporte-y-seguridad)

## ¿Qué es Argos?

**Argos** es un gestor de contraseñas y accesos para personas y empresas desarrollado por [Neolis](https://argos.neolisgroup.com). Funciona con un modelo **zero-knowledge**: tus datos se cifran en tu dispositivo antes de salir, por lo que ni Neolis ni nadie con acceso al servidor puede leerlos.

Además de contraseñas, Argos administra los accesos técnicos de un equipo: **llaves SSH, servidores y perfiles VPN**. La app de escritorio incluye una **terminal SSH integrada** que inicia sesión en tus servidores directamente desde la bóveda.

Este repositorio publica los **instaladores oficiales de la app de escritorio** para Windows, macOS y Linux y la **extensión de navegador** para Chrome, Edge, Brave y Opera.

## Características

### Bóveda cifrada
- Contraseñas, códigos de verificación en dos pasos (**TOTP**), tarjetas, notas seguras y campos personalizados.
- **Salud de contraseñas**: detecta contraseñas débiles, repetidas o [filtradas en brechas](https://argos.neolisgroup.com/contrasena-filtrada).
- [Generador de contraseñas](https://argos.neolisgroup.com/generador-de-contrasenas) seguro y configurable.
- Importa desde otros gestores y exporta tu bóveda cuando quieras.

### SSH y servidores
- **Terminal SSH integrada** con pestañas: abre una sesión con un clic, sin copiar usuario ni contraseña.
- **Llaves SSH** Ed25519 y RSA: genéralas, guárdalas cifradas y úsalas para autenticarte.
- **Huella del host fijada** (TOFU): si la llave del servidor cambia, Argos bloquea la conexión antes de enviar credenciales.
- Rol de **solo uso**: un colaborador puede conectarse a un servidor sin ver nunca la contraseña.

### VPN
- Guarda perfiles **OpenVPN**, **WireGuard**, **Cisco AnyConnect / Secure Client** y **FortiClient** cifrados en la bóveda y compártelos con tu equipo.
- **WireGuard directo en Argos**: la app crea el túnel por sí misma, sin instalar nada más (driver oficial wireguard-nt en Windows). Pide permiso de administrador al conectar y el túnel se cierra solo si Argos se cierra.
- **O con tu cliente instalado**: Argos entrega el perfil y las credenciales al cliente oficial. AnyConnect conecta completo; en Linux también OpenVPN y WireGuard vía NetworkManager. En los demás casos abre el cliente y copia la contraseña con borrado automático.

### Trabajo en equipo
- **Colecciones compartidas** con roles: solo autocompletar, ver, editar y administrar.
- Equipos, **accesos temporales** y **auditoría** de quién vio o copió cada secreto.
- **Rotación al dar de baja**: Argos lista qué contraseñas cambiar cuando alguien deja la empresa.
- **Envíos cifrados**: comparte un secreto con un enlace que caduca, sin mandarlo por correo o chat.
- Políticas de seguridad por organización.
- **Correos con tu marca** (planes de pago): tu logo, colores, sitio y correo de soporte en invitaciones y envíos.

### Donde lo necesites
- App de escritorio para **Windows, macOS y Linux**.
- [Aplicación web](https://argos.neolisgroup.com/app) desde cualquier navegador.
- [Extensión](#extensión-de-navegador) para **Chrome, Edge, Brave, Opera y Firefox** con autocompletado.
- Nube de Neolis o **instalación en tus propios servidores**.

### Próximamente
- Conexión directa para AnyConnect, FortiGate, GlobalProtect y OpenVPN, sin cliente externo.
- Agente SSH con aprobación por uso.
- Desbloqueo con biometría del sistema y actualización automática.

## Descargar

Descarga la última versión desde **[Releases](https://github.com/abel-olguin/argos/releases/latest)**.

| Sistema | Archivo | Notas |
|---|---|---|
| **Windows 10/11** (64 bits) | `Argos_x.y.z_x64-setup.exe` | Recomendado. También disponible como `.msi` para despliegue empresarial. |
| **macOS** | `Argos_x.y.z_universal.dmg` | Intel y Apple Silicon en un solo archivo. |
| **Linux** | `Argos_x.y.z_amd64.AppImage` | Cualquier distribución. |
| **Debian / Ubuntu** | `Argos_x.y.z_amd64.deb` | `sudo apt install ./Argos_*.deb` |

> [!TIP]
> ¿No quieres instalar nada? Usa Argos directo en el navegador: **[argos.neolisgroup.com/app](https://argos.neolisgroup.com/app)**.

## Instalación

### Windows

1. Ejecuta `Argos_x.y.z_x64-setup.exe`.
2. Si aparece **"Windows protegió tu PC"**, haz clic en **Más información → Ejecutar de todas formas**.

> [!NOTE]
> Los instaladores aún no tienen firma de código, por eso Windows SmartScreen muestra ese aviso. Descarga Argos solo desde este repositorio o desde [argos.neolisgroup.com](https://argos.neolisgroup.com).

### macOS

1. Abre el `.dmg` y arrastra **Argos** a **Aplicaciones**.
2. Si macOS indica que no puede verificar al desarrollador, ve a **Configuración del sistema → Privacidad y seguridad** y pulsa **Abrir de todas formas**.

### Linux

```bash
# AppImage
chmod +x Argos_*.AppImage
./Argos_*.AppImage

# Debian / Ubuntu
sudo apt install ./Argos_*_amd64.deb
```

## Extensión de navegador

Autocompleta tus contraseñas y guarda las nuevas al iniciar sesión. Se descarga desde **[Releases](https://github.com/abel-olguin/argos/releases?q=extension&expanded=true)** (busca las versiones `extension-v…`).

| Navegador | Archivo |
|---|---|
| **Chrome, Edge, Brave, Opera** | `Argos_extension_x.y.z_chromium.zip` |
| **Firefox 128+** | Próximamente en Firefox Add-ons |

**Instalación en Chrome / Edge / Brave:**

1. Descomprime el `.zip` en una carpeta que no vayas a borrar.
2. Abre `chrome://extensions` (en Edge, `edge://extensions`) y activa el **Modo de desarrollador**.
3. Pulsa **Cargar descomprimida** y elige la carpeta.
4. Fija el ícono de Argos en la barra e inicia sesión con tu cuenta.

> [!NOTE]
> Cada release incluye `SHA256SUMS.txt` para verificar que el archivo no fue alterado. Para actualizar, reemplaza el contenido de la carpeta y pulsa **Actualizar** en la página de extensiones.

## Cómo funciona el cifrado

| Componente | Detalle |
|---|---|
| Derivación de la llave | **Argon2id** a partir de tu contraseña maestra, en tu dispositivo |
| Cifrado de datos | **AES-256-GCM** con una llave distinta por elemento |
| Compartir | Llaves de colección selladas con criptografía de clave pública por usuario |
| Servidor | Solo guarda datos cifrados; nunca recibe tu contraseña maestra |

Detalles completos, controles de acceso y modelo de amenazas en **[argos.neolisgroup.com/seguridad](https://argos.neolisgroup.com/seguridad)**.

## Planes

| Plan | Precio | Para quién |
|---|---|---|
| **Gratis** | $0 | Uso personal básico |
| **Personal** | $49 MXN/mes, IVA incluido | Llaves y servidores SSH, envíos cifrados ampliados y correos con tu marca |
| **Empresa** | $109 MXN por usuario al mes + IVA | Todo lo de Personal más equipos, políticas y auditoría |

Consulta el detalle actualizado en **[argos.neolisgroup.com/precios](https://argos.neolisgroup.com/precios)**.

## Preguntas frecuentes

<details>
<summary><strong>¿Argos es gratis?</strong></summary>

Sí. El plan gratuito cubre el uso personal básico. Los planes Personal y Empresa agregan SSH, trabajo en equipo, políticas y auditoría.
</details>

<details>
<summary><strong>¿Necesito la app de escritorio?</strong></summary>

No. Todo lo de la bóveda funciona en el navegador. La app de escritorio agrega la terminal SSH integrada y, próximamente, la conexión a VPN.
</details>

<details>
<summary><strong>¿Neolis puede ver mis contraseñas?</strong></summary>

No. Argos es zero-knowledge: los datos se cifran en tu dispositivo con una llave derivada de tu contraseña maestra, que nunca se envía al servidor.
</details>

<details>
<summary><strong>¿Qué pasa si olvido mi contraseña maestra?</strong></summary>

Puedes recuperar la cuenta con el código de recuperación que se genera al crearla. Sin la contraseña maestra ni ese código, nadie puede descifrar la bóveda.
</details>

<details>
<summary><strong>¿Puedo instalar Argos en mis propios servidores?</strong></summary>

Sí. Argos se puede autohospedar para que los datos nunca salgan de tu infraestructura. Escríbenos desde [soporte](https://argos.neolisgroup.com/soporte).
</details>

<details>
<summary><strong>¿Por qué Windows muestra un aviso al instalar?</strong></summary>

Los instaladores todavía no tienen firma de código. Es un aviso genérico de SmartScreen para software nuevo; no indica un problema con el archivo si lo descargaste de este repositorio.
</details>

## Soporte y seguridad

- **¿Problemas con la app?** Abre un [issue](https://github.com/abel-olguin/argos/issues/new/choose) o visita [soporte](https://argos.neolisgroup.com/soporte).
- **¿Encontraste una vulnerabilidad?** No abras un issue público: sigue la [política de seguridad](SECURITY.md).

---

<details>
<summary><strong>English</strong></summary>

**Argos** is an end-to-end encrypted, **zero-knowledge password manager** for individuals and teams by Neolis. It stores passwords, TOTP codes, cards, secure notes, **SSH keys and servers**, and its desktop app includes a **built-in SSH terminal** that logs into your servers straight from the vault, with host-key pinning. Teams get shared collections with roles, temporary access, audit logs and password rotation on offboarding. Available on **Windows, macOS, Linux**, the web and as a browser extension for Chrome, Edge and Firefox. VPN profiles (OpenVPN, WireGuard, Cisco AnyConnect, FortiClient) are coming soon.

[Download the latest release](https://github.com/abel-olguin/argos/releases/latest) · [Website](https://argos.neolisgroup.com)
</details>

<div align="center">
<sub>© Neolis Group · Software propietario; su uso está sujeto a los <a href="https://argos.neolisgroup.com/terminos">términos del servicio</a> y al <a href="https://argos.neolisgroup.com/privacidad">aviso de privacidad</a>.</sub>
</div>
