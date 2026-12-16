<p align="center">
  <img src="logo.png" alt="UCM Activar Windows" width="130" />
</p>

<h1 align="center">UCM Activar Windows</h1>
<p align="center"><strong>Activación en un clic menos.</strong></p>

<p align="center">
  <a href="https://unclicmenos.com">unclicmenos.com</a>
</p>

---

**UCM Activar Windows** es una aplicación de escritorio para Windows que te permite activar Windows, activar Office y eliminar la licencia actual desde una ventana sencilla, sin consolas ni comandos.

La app hace todo el trabajo: descarga el activador, elige el mejor método para tu equipo y te muestra el proceso en tiempo real.

## Características

- **Un solo clic**: pulsa «Activar Windows» y la app decide automáticamente el método más conveniente.
- **Activación permanente**: intenta primero HWID (ligada al hardware) y, si no es posible, usa TSforge como alternativa.
- **Office incluido**: si detecta Office instalado, habilita su activación; si no está instalado, no ofrece nada que no puedas usar.
- **Eliminar licencia**: quita la clave y el KMS para volver a activar desde cero (solo se habilita si hay una licencia activa).
- **Estado en tiempo real**: muestra si Windows y Office están activados, temporales o sin activar.
- **Registro de actividad**: ves lo que hace la app paso a paso y cuánto tardó en terminar.
- **Sin consolas**: todo ocurre en segundo plano dentro de la interfaz.
- **Permisos de administrador**: la app los solicita automáticamente al abrirse.

## Requisitos

- Windows 10 u 11 (64 bits).
- Conexión a internet (para descargar el activador y para los métodos que la requieren).
- Permisos de administrador (el aviso de UAC al abrir la app).

## Descarga e instalación

1. Ve a la sección **Releases** de este repositorio.
2. Descarga el instalador, por ejemplo:
   `UCM Activar Windows_1.0.0_x64-setup.exe`
3. Ejecútalo y sigue las instrucciones.
4. Abre **UCM Activar Windows** desde el acceso directo o el menú Inicio.

La instalación es por usuario (no necesitas ser administrador para instalar). Al abrir la app, Windows te pedirá permisos de administrador.

## Cómo se usa

1. Abre **UCM Activar Windows** y acepta el aviso de administrador.
2. Revisa el estado de **Windows** y **Office** en la parte superior.
3. Pulsa **Activar Windows**.
4. Mira el panel **Actividad**: ahí se muestra todo el proceso y el tiempo total.
5. Listo: el estado cambia a **Activado**.

### Activar Office

Si Office está instalado en el equipo, aparece habilitado el botón **Activar Office** (método Ohook, permanente). Si no está instalado, la opción queda deshabilitada.

### Eliminar licencia

La sección **Eliminar licencia** solo se habilita si detecta una licencia activa. Quita la clave de Windows, el servidor KMS, la activación de Office y las tareas de renovación, y reinicia el estado de activación. Después puedes volver a activar.

> Nota: la activación **por hardware (HWID)** es una licencia digital permanente ligada al equipo y no se puede quitar. **TSforge** sí es removible.

## Métodos de activación

La app elige automáticamente el método, en este orden:

| Orden | Método | Qué hace |
|-------|--------|----------|
| 1 | **HWID** | Licencia digital permanente ligada al hardware. Requiere internet. |
| 2 | **TSforge (Auto)** | En builds antiguas usa ZeroCID (offline); en Windows 11 24H2 en adelante usa StaticCID (con internet). |
| 3 | **TSforge (KMS4k)** | Respaldo offline para ediciones de volumen; activación efectiva de larga duración. |

El registro de actividad indica qué método se usó y el resultado.

## Preguntas frecuentes

**¿Necesito descargar algo más?**
No. La app descarga el activador oficial internamente y se encarga de todo.

**¿Tengo que elegir entre HWID y TSforge?**
No. Pulsas un solo botón y la app decide. En el registro puedes ver qué método utilizó.

**¿Se desactiva si formateo y reinstalo Windows?**
Si usas HWID, no: al reinstalar la misma edición en el mismo equipo y con internet, Windows se reactiva solo. Si cambias de edición o de hardware, tendrás que activar de nuevo.

**¿Funciona en máquinas virtuales?**
Sí. Con HWID la licencia queda ligada al hardware de la VM (mismo UUID). TSforge no depende del hardware.

**¿Por qué el antivirus muestra un aviso?**
Algunos antivirus son sensibles a las herramientas de activación. Si ocurre, añade la carpeta del programa a las exclusiones.

**¿Por qué a veces veo «Activado (temporal)»?**
Algunos métodos (KMS) muestran una ventana de renovación de 180 días. Lo que vale es lo que indique el estado tras finalizar la activación y el método registrado.

**¿La app se cierra al reiniciar desde ella?**
Sí. Si usas «Reiniciar ahora» tras eliminar la licencia, la app se cierra para no interferir con el reinicio del equipo.

## Créditos

Hecho por **Un Clic Menos**.

La activación se apoya en el proyecto de código abierto **Microsoft Activation Scripts (MAS)** — [massgrave.dev](https://massgrave.dev).

## Enlaces

- Web: [unclicmenos.com](https://unclicmenos.com)

---

Herramienta gratuita con fines educativos y de uso personal. Úsala bajo tu responsabilidad.
