<div align="center">

  <img src="https://nuvio.tv/assets/nuvio-app-logo-wordmark.webp" alt="Nuvio" width="320" />

  <h3>Nuvio itBasl</h3>

  <p>
    نسخة معدلة من تطبيق Nuvio مفتوح المصدر (GPL-3.0) مع كم تعديل بسيط لحماية البروفايلات ووضع ملء الشاشة.
    <br />
    Custom build of open-source Nuvio with a few personal tweaks, synced with the official <code>api.nuvio.tv</code> backend.
  </p>

  [GitHub Releases](https://github.com/itBasl/NuvioDesktop/releases/latest) · [Issues](https://github.com/itBasl/NuvioDesktop/issues) · [Official Nuvio](https://nuvio.tv)

</div>

---

<div dir="rtl">

<h2>العربية</h2>

<p>نسخة معدلة من تطبيق Nuvio مفتوح المصدر (GPL-3.0). ما عدّلت فيها كثير، بس أضفت كم تعديل أنا بنفسي أحتاجه، ومتصلة مباشرة بسيرفر نوفيو الرسمي للمزامنة بين أجهزتك.</p>

<h3>التعديلات</h3>
<ul>
  <li>على ويندوز يفتح التطبيق بوضع ملء الشاشة تلقائيا (تقدر تطلع بـ <code>F11</code> أو <code>Esc</code>)</li>
  <li>ما تقدر تحذف أي بروفايل عليه رمز PIN قبل ما تشيل القفل أول</li>
  <li>إنشاء بروفايل جديد يطلب رمز الـ PIN حق البروفايل الأول (الرئيسي)</li>
  <li>مربوط بسيرفر نوفيو الرسمي <code>api.nuvio.tv</code> لتسجيل الدخول والمزامنة</li>
</ul>

<h3>التحميل</h3>
<p>حمّل آخر إصدار من <a href="https://github.com/itBasl/NuvioDesktop/releases/latest">GitHub Releases</a>:</p>
<ul>
  <li><strong>ويندوز</strong> (<code>Nuvio-itBasl-windows.msi</code>): ثبته بشكل طبيعي على الجهاز</li>
  <li><strong>أندرويد جوال</strong> (<code>Nuvio-itBasl-android.apk</code>): ثبته على جوالك مع تفعيل التثبيت من مصادر غير معروفة</li>
  <li><strong>شاشات أندرويد تي في</strong> (<code>Nuvio-itBasl-tv.apk</code>): انقله للشاشة وثبته مع تفعيل التثبيت من مصادر غير معروفة</li>
</ul>

<h3>التحديثات</h3>
<p>عشان يوصلك تنبيه أول ما ينزل إصدار جديد اضغط <strong>Watch ← Custom ← Releases</strong> أعلى الصفحة. ملاحظة: لا تثبّت تحديثات نوفيو الرسمية فوق هذي النسخة عشان ما تروح التعديلات.</p>

<p>إذا عندكم أي تعديلات تبونها، أو اقتراح، أو واجهتكم مشكلة افتحوا تكت هنا: <a href="https://github.com/itBasl/NuvioDesktop/issues">Issues</a></p>

</div>

---

## English

Custom build of open-source Nuvio (GPL-3.0). I didn't change much—just added a few tweaks I personally needed, connected straight to the official Nuvio server so everything stays synced across your devices.

### What changed
- Windows launches directly in fullscreen (press `F11` or `Esc` to exit)
- You can't delete any PIN-locked profile until you remove the PIN first
- Creating a new profile requires the primary profile's PIN
- Uses the official `api.nuvio.tv` backend for sign-in and sync

### Downloads
Download the latest build from [GitHub Releases](https://github.com/itBasl/NuvioDesktop/releases/latest):
- **Windows** (`Nuvio-itBasl-windows.msi`): run the installer as usual
- **Android Mobile** (`Nuvio-itBasl-android.apk`): install on your phone (allow installs from unknown sources)
- **Android TV** (`Nuvio-itBasl-tv.apk`): sideload on your TV (allow installs from unknown sources)

### Updates
Click **Watch → Custom → Releases** at the top of the repo to get notified when a new version drops. Note: installing official Nuvio updates over this build will overwrite these tweaks.

If there are any tweaks you'd like added, suggestions, or bugs, open an issue here: [Issues](https://github.com/itBasl/NuvioDesktop/issues)

---

## Español

Compilación personalizada de Nuvio de código abierto (GPL-3.0). No cambié mucho, solo agregué algunos ajustes que yo mismo necesitaba, conectada directamente al servidor oficial de Nuvio para sincronizar entre dispositivos.

### Cambios
- En Windows se abre directamente en pantalla completa (pulsa `F11` o `Esc` para salir)
- No se puede borrar un perfil con PIN hasta quitar primero el bloqueo
- Para crear un perfil nuevo pide el PIN del perfil principal
- Usa el servidor oficial `api.nuvio.tv` para iniciar sesión y sincronizar

### Descargas
Descarga el archivo para tu dispositivo en [GitHub Releases](https://github.com/itBasl/NuvioDesktop/releases/latest):
- **Windows** (`Nuvio-itBasl-windows.msi`): instala el archivo normalmente
- **Android móvil** (`Nuvio-itBasl-android.apk`): instálalo en tu móvil permitiendo fuentes desconocidas
- **Android TV** (`Nuvio-itBasl-tv.apk`): instálalo en la TV permitiendo fuentes desconocidas

### Actualizaciones
Pulsa **Watch → Custom → Releases** arriba para recibir avisos cuando salga una nueva versión. Nota: instalar actualizaciones oficiales de Nuvio encima sobrescribirá estos ajustes.

Si quieren que agregue algún cambio, tienen una sugerencia o encuentran un problema, abran un issue aquí: [Issues](https://github.com/itBasl/NuvioDesktop/issues)

---

## Build from source

```bash
git clone [https://github.com/itBasl/NuvioDesktop.git](https://github.com/itBasl/NuvioDesktop.git)
cd NuvioDesktop
```

### Run the app

```bash
./gradlew :composeApp:run
```

On Windows PowerShell:

```powershell
.\gradlew.bat :composeApp:run
```

### Package the app

Windows PowerShell:

```powershell
.\gradlew.bat :composeApp:packageReleaseMsi --rerun-tasks
```

The shared app is built with Kotlin Multiplatform and Compose Multiplatform.

## License & Source

Based on [NuvioDesktop](https://github.com/NuvioMedia/NuvioDesktop) and [NuvioTV](https://github.com/NuvioMedia/NuvioTV).

[GNU General Public License v3.0](./LICENSE)
