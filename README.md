# Argos: gestor de contraseñas, accesos SSH y VPN para equipos

**Argos** es un gestor de contraseñas con cifrado de extremo a extremo (*zero-knowledge*) para personas y empresas. Guarda contraseñas, códigos 2FA, tarjetas, notas seguras, llaves SSH y servidores en una bóveda cifrada que solo tú puedes abrir. Ni siquiera nuestro servidor puede leer tus datos.

Este repositorio publica los **instaladores de la app de escritorio de Argos** para Windows, macOS y Linux.

👉 **[Descargar la última versión](https://github.com/abel-olguin/argos/releases/latest)** · [Sitio web](https://argos.neolisgroup.com) · [Precios](https://argos.neolisgroup.com/precios) · [Seguridad](https://argos.neolisgroup.com/seguridad)

---

## ¿Qué hace Argos?

- **Bóveda cifrada**: contraseñas, códigos de verificación en dos pasos (TOTP), tarjetas, notas seguras y campos personalizados.
- **Cifrado zero-knowledge**: tu contraseña maestra nunca sale de tu dispositivo. Usamos Argon2id y AES-256-GCM; el servidor solo guarda datos cifrados.
- **Terminal SSH integrada** (app de escritorio): guarda tus servidores con usuario, contraseña o llave SSH y abre una terminal con un clic, sin copiar credenciales. Fija la huella del host para detectar ataques de intermediario.
- **Llaves SSH**: genera llaves Ed25519 o RSA, guárdalas cifradas y úsalas para entrar a tus servidores.
- **Compartir en equipo**: colecciones compartidas con roles (solo autocompletar, ver, editar, administrar), equipos, accesos temporales y auditoría.
- **Rotación al dar de baja**: Argos te dice qué contraseñas cambiar cuando alguien deja la empresa.
- **Envíos cifrados**: comparte un secreto con un enlace que caduca, sin mandarlo por correo o chat.
- **Salud de contraseñas**: detecta contraseñas débiles, repetidas o filtradas.
- **Extensión de navegador** para autocompletar en Chrome, Edge y Firefox.
- **Nube o autohospedado**: usa la nube de Neolis o instálalo en tus propios servidores.

## Descargas

| Sistema | Archivo |
|---|---|
| Windows 10/11 | `Argos_x.y.z_x64-setup.exe` (recomendado) o `.msi` |
| macOS (Intel y Apple Silicon) | `Argos_x.y.z_universal.dmg` |
| Linux | `.AppImage` (cualquier distribución) o `.deb` (Debian/Ubuntu) |

Encuéntralos en **[Releases](https://github.com/abel-olguin/argos/releases)**.

### Aviso al instalar en Windows

Los instaladores aún no tienen firma de código. Windows SmartScreen puede mostrar *"Windows protegió tu PC"*: haz clic en **Más información → Ejecutar de todas formas**. Verifica que descargaste el archivo desde este repositorio.

### Aviso al abrir en macOS

Si macOS indica que no puede verificar al desarrollador, abre **Configuración del sistema → Privacidad y seguridad** y pulsa **Abrir de todas formas**.

## Preguntas frecuentes

**¿Argos es gratis?**
Sí, hay un plan gratuito para uso personal. Los planes Personal y Empresa agregan llaves y servidores SSH, compartir con tu equipo, políticas y auditoría. Consulta los [precios](https://argos.neolisgroup.com/precios).

**¿Necesito la app de escritorio?**
No. Argos funciona en el navegador en [argos.neolisgroup.com](https://argos.neolisgroup.com). La app de escritorio agrega la terminal SSH integrada y, próximamente, conexión a VPN (OpenVPN, WireGuard, Cisco AnyConnect, FortiClient).

**¿Dónde se guardan mis datos?**
Cifrados en la nube de Neolis o en tus propios servidores. Sin tu contraseña maestra nadie puede descifrarlos.

**¿Cómo reporto una vulnerabilidad?**
Consulta la [política de divulgación responsable](https://argos.neolisgroup.com/seguridad#divulgacion).

## Soporte

¿Problemas para instalar? Abre un [issue](https://github.com/abel-olguin/argos/issues) o visita [soporte](https://argos.neolisgroup.com/soporte).

---

### English

**Argos** is an end-to-end encrypted (zero-knowledge) password manager for individuals and teams, with a built-in **SSH terminal**, SSH key management, encrypted sharing, TOTP codes, and soon **VPN** profiles. This repository hosts the desktop app installers for **Windows, macOS and Linux**. [Download the latest release](https://github.com/abel-olguin/argos/releases/latest).

© Neolis Group. Software propietario; su uso está sujeto a los [términos del servicio](https://argos.neolisgroup.com/terminos).
