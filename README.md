<div align="center">

<img src="logo.png" width="190" alt="Blackie, un schnauzer, abrazando su peluche negro de ojos verdes">

# BlackieApp

**Tu iPhone, donde tú quieras.** Sin PC conectado y sin jailbreak.

[![Descargar IPA](https://img.shields.io/badge/⬇_Descargar-BlackieApp.ipa-E0304E?style=for-the-badge)](https://github.com/Porras266/BlackieApp/releases/latest/download/BlackieApp.ipa)

[![Versión](https://img.shields.io/github/v/release/Porras266/BlackieApp?label=versi%C3%B3n&color=8A2BE2)](https://github.com/Porras266/BlackieApp/releases/latest)
![iOS 27](https://img.shields.io/badge/iOS-27-black?logo=apple)
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?logo=swift&logoColor=white)

[Descargas](#-descargas) · [Instalación](#-instalación-paso-a-paso) · [Cómo se usa](#-cómo-se-usa) · [Problemas](#-si-algo-falla) · [Seguridad](#-seguridad-y-privacidad)

</div>

---

## ✨ Qué hace

| Función | Qué hace |
|---|---|
| 📍 **Saltar** | Toca el mapa o busca una dirección y tu iPhone aparece ahí. |
| 🛵 **Recorridos** | Salida, paradas y destino por calles reales, con velocidad fija o variable. |
| 🕹️ **Joystick** | Muévete en la dirección que quieras. |
| ⏱️ **Temporizador flotante** | Vuelve sola a tu ubicación real a la hora que elijas. |
| 🟢 **Estado siempre visible** | Se comprueba cada 10 segundos, se reconecta y te avisa si falla. |
| 🌙 **Segundo plano** | Sigue activa con el iPhone bloqueado o usando otras apps. |
| 🔐 **Bloqueo** | Ábrela solo tú, con Face ID, Touch ID o el código. |
| 😈 **Desorden** | Lluvia de demonios en cada cambio de ubicación. |

## 📥 Descargas

| Qué | Para qué | Enlace |
|---|---|---|
| **BlackieApp** | La app | **[BlackieApp.ipa](https://github.com/Porras266/BlackieApp/releases/latest/download/BlackieApp.ipa)** |
| **Sideloadly** | Instalarla desde el PC | [Windows 64 bits](https://sideloadly.io/SideloadlySetup64.exe) · [macOS](https://sideloadly.io/SideloadlySetup.dmg) · [Web oficial](https://sideloadly.io) |
| **iTunes** (solo Windows) | Que el PC reconozca el iPhone | [iTunes 64 bits, de Apple](https://www.apple.com/itunes/download/win64) |
| **LocalDevVPN** | Conectar el iPhone consigo mismo | [App Store](https://apps.apple.com/app/localdevvpn/id6755608044) · [Proyecto](https://github.com/jkcoxson/LocalDevVPN) |

> [!IMPORTANT]
> **Sideloadly pide las versiones web de iTunes e iCloud.** Si las tienes de la Microsoft Store, desinstálalas antes.

> [!NOTE]
> **Apple retiró LocalDevVPN de la App Store.** Si ya la habías descargado, búscala en App Store > tu perfil > Apps > Comprado.
>
> <details>
> <summary>No la tengo, ¿qué hago?</summary>
>
> Otros proyectos usan [Clash Mi](https://apps.apple.com/app/clash-mi/id6744321968) con el perfil [loopback.yaml](https://github.com/StikDebug/StikDebug/blob/main/loopback.yaml) de StikDebug, que usa la misma dirección (`10.7.0.1`). **No lo hemos probado con BlackieApp.** Además, la app podría seguir indicando que la VPN está apagada, porque solo reconoce LocalDevVPN.
> </details>

## 🚀 Instalación paso a paso

Necesitas un iPhone con **iOS 27**, un PC o Mac, un cable, Wi-Fi y un Apple ID. Vale uno gratuito.

### 1. Instala la app desde el PC

1. Instala **iTunes** (solo en Windows) y **Sideloadly**.
2. Descarga **[BlackieApp.ipa](https://github.com/Porras266/BlackieApp/releases/latest/download/BlackieApp.ipa)**.
3. Conecta el iPhone por cable, desbloquéalo y pulsa **Confiar**.
4. Abre Sideloadly, arrastra `BlackieApp.ipa`, escribe tu Apple ID y pulsa **Start**.

### 2. Autorízala en el iPhone

1. En **Ajustes > General > VPN y gestión de dispositivos**, toca tu Apple ID y pulsa **Confiar**.
2. En **Ajustes > Privacidad y seguridad > Modo de desarrollador**, actívalo y reinicia el iPhone.

### 3. Prepárala, solo la primera vez

1. Conéctate a una red **Wi-Fi** y abre BlackieApp. La guía de inicio te acompaña.
2. En **Ajustes** de la app, enciende **LocalDevVPN**.
3. Pulsa **Emparejar este iPhone** y escribe el código en **Ajustes del iPhone > Privacidad y seguridad > Modo de desarrollador > BlackieApp**.
4. Permite la ubicación **Siempre**.

**Listo para el desorden** 😈 Desde aquí ya no necesitas el PC, salvo para renovarla.

### 4. Renuévala cada 7 días

Con un Apple ID gratuito, Apple hace que la app **caduque a los 7 días** y solo permite 3 apps instaladas así. BlackieApp muestra la fecha exacta en **Ajustes > Acerca de** y te avisa un día antes.

- **Sola:** al instalarla, deja activada la [renovación automática de Sideloadly](https://sideloadly.io/faq). El PC tiene que estar encendido y detectar el iPhone por cable o por la misma Wi-Fi.
- **A mano:** repite el paso 1 con el mismo Apple ID, **sin borrar la app**. Conservas el emparejamiento y los favoritos.

Con una cuenta de desarrollador de pago dura hasta un año.

## 🎮 Cómo se usa

| Quiero… | Hago esto |
|---|---|
| Cambiar mi ubicación | Modo **Saltar** y toco el mapa |
| Simular un viaje | Modo **Recorrido**, marco los puntos, elijo la velocidad y pulso **Iniciar** |
| Que termine a una hora | Toco el **reloj flotante** y elijo la duración o la hora exacta |
| Guardar un sitio o recorrido | **Lugares** ⭐ |
| Volver a la normalidad | **Ubicación real** |

Puedes bloquear el iPhone, abrir la cámara o usar otras apps. **No cierres BlackieApp deslizándola** en el selector de apps.

## 🛟 Si algo falla

<details>
<summary><b>Sideloadly no ve el iPhone</b></summary>

Usa iTunes de la web de Apple, no el de la Microsoft Store. Ábrelo una vez con el iPhone conectado y desbloqueado, pulsa **Confiar** y reinicia Sideloadly.
</details>

<details>
<summary><b>Error 0xe8008021 al instalar</b></summary>

Ya tienes 3 apps instaladas con tu Apple ID gratuito. Borra una y vuelve a intentarlo.
</details>

<details>
<summary><b>Error 10054 al iniciar sesión en Sideloadly</b></summary>

Se cortó la conexión con Apple. Vuelve a pulsar **Start**; si sigue igual, prueba con otra red.
</details>

<details>
<summary><b>No conecta con datos móviles</b></summary>

Apaga los datos unos segundos **sin apagar la VPN**. La app conecta sola y te avisa cuando puedes volver a encenderlos.
</details>

<details>
<summary><b>Reinicié el iPhone y no funciona</b></summary>

Conéctate a una red Wi-Fi esa primera vez. Puede descargar unos 20 MB para preparar el iPhone.
</details>

<details>
<summary><b>Se perdió la ubicación simulada</b></summary>

Abre la app y pulsa **Reintentar**. Si iOS la cerró, recibes un aviso en unos 90 segundos y al abrirla recupera la última ubicación.
</details>

## 🧠 Cómo funciona

iOS incluye un servicio para que los desarrolladores prueben sus apps en otros lugares. Lo normal es usarlo desde Xcode con un Mac. BlackieApp lo usa **desde el propio iPhone**.

```mermaid
sequenceDiagram
    participant A as BlackieApp
    participant V as LocalDevVPN
    participant I as Servicios de iOS
    A->>I: Emparejar con un código (una sola vez)
    A->>V: Conectar con 10.7.0.1
    V->>I: El tráfico vuelve al mismo iPhone
    A->>I: Abrir un túnel cifrado
    A->>I: Instalar el disco de desarrollo si falta
    A->>I: Fijar la ubicación (DVT LocationSimulation)
    I-->>A: iOS confirma la ubicación simulada
```

## 🔒 Seguridad y privacidad

- **Sin servidores ni cuentas.** BlackieApp no recoge datos. Las búsquedas y las rutas usan Apple Maps.
- **Emparejamiento protegido.** La clave se guarda en el llavero de iOS, no sale en las copias a otros dispositivos y solo se crea desde tu propio iPhone.
- **Bloqueo opcional** con Face ID, Touch ID o el código. También oculta la app en el selector de apps.
- **Historial opcional.** Puedes borrarlo o desactivarlo.
- **Descarga comprobable.** Cada [versión](https://github.com/Porras266/BlackieApp/releases/latest) incluye la huella SHA-256 del IPA. En Windows, compárala con:

  ```powershell
  Get-FileHash BlackieApp.ipa
  ```

> [!WARNING]
> Descarga BlackieApp **solo desde esta página**. Una copia de otro sitio podría estar modificada.

## ⚠️ Limitaciones

- La ubicación cambia para **todo el iPhone**: el servicio de Apple no permite elegir apps.
- **iOS marca la ubicación como simulada.** Las apps pueden detectarlo y este proyecto no intenta ocultarlo.
- La VPN va aparte: integrarla exige una cuenta de desarrollador de pago.
- iOS puede cerrar cualquier app en segundo plano. BlackieApp lo reduce y avisa, pero no puede impedirlo.

Es un proyecto universitario para aprender y probar apps. Úsalo en tu propio iPhone y respeta las normas de cada servicio.

## 💜 Créditos

- [idevice](https://github.com/jkcoxson/idevice) y [LocalDevVPN](https://github.com/jkcoxson/LocalDevVPN), de Jackson Coxson. BlackieApp incluye idevice con licencia MIT, que puedes leer en **Ajustes > Licencias**.
- [DeveloperDiskImage](https://github.com/doronz88/DeveloperDiskImage), origen del disco de desarrollo de Apple.
- [StikDebug](https://github.com/StikDebug/StikDebug) y [Mirage](https://github.com/xXWapixelXx/Mirage-updates), que mostraron que era posible.
- **Blackie** 🐶, director de desorden.
