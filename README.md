**Español** · [English](README.en.md)

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/logo-oscuro.svg">
    <img alt="Corne ZMK Visualizer" src="docs/logo/logo-claro.svg" width="420">
  </picture>
</h1>

<p align="center">Tu teclado Corne, capa por capa</p>

<p align="center">
  <a href="https://corne-rey.web.app/"><strong>Probar la demo →</strong></a>
</p>

Aplicación web instalable que dibuja tu teclado **Corne** a partir de tu firmware **ZMK**, explica qué hace cada tecla en cada capa y te ayuda a aprenderlo practicando. La hice para no perderme mientras aprendía mi propia distribución, cuya configuración está en [CorneRey-zmk](https://github.com/hrking31/CorneRey-zmk).

[![Revisar y publicar](https://github.com/hrking31/CorneZMKVisualizer/actions/workflows/ci.yml/badge.svg)](https://github.com/hrking31/CorneZMKVisualizer/actions/workflows/ci.yml)

## Capturas

<p align="center">
  <img src="docs/capturas/pc.jpg" alt="El teclado completo en un computador, con la capa Base" width="68%">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/capturas/movil.png" alt="El teclado en un celular, con una mitad encima de la otra" width="22%">
</p>

<details>
<summary><b>Ver más capturas: descripción de una tecla, edición y práctica</b></summary>

![Panel que explica qué hace una tecla de la capa de números](docs/capturas/panel.jpg)

![Edición de la leyenda y la descripción de una tecla](docs/capturas/editor.jpg)

![Modo práctica con una frase y el marcador en las pantallas del teclado](docs/capturas/practica.jpg)

</details>

## Funciones

| | |
|---|---|
| ⌨️ **Tu teclado** | Cargas tu `.keymap` de ZMK y aparecen tus capas (hasta 10) |
| ✏️ **Tus descripciones** | Escribes qué hace cada tecla y se guarda en la nube |
| 🫳 **Capas animadas** | Muestran qué teclas mantener, y en qué orden, para llegar a cada capa |
| 🌈 **Luces** | El efecto arcoíris de ZMK bajo las teclas, como en el teclado real; se pueden apagar |
| 🎯 **Práctica** | Rondas contra el reloj por grupos de teclas, palabras o frases, con récords |
| 💾 **Copia de respaldo** | Tu teclado en un archivo, para restaurarlo cuando quieras |
| 📱 **En cualquier pantalla** | Cabe sin desplazamiento, instalable y sin conexión |
| ♿ **Accesible** | Con ratón, teclado o dedo, y compatible con lectores de pantalla |

Próximamente: otros teclados ZMK y Google Play.

## Tecnologías

React · TypeScript · Vite · CSS · Tailwind CSS · Firebase (Authentication, Firestore y Hosting) · Vitest · GitHub Actions

## Cómo funciona

1. Entras con Google, o tocas **Ver demo** para mirar el Corne de ejemplo de ZMK sin cuenta.
2. Eliges el idioma y el sistema de tu computador y cargas tu `.keymap` (está en tu repositorio `zmk-config`, en la carpeta `config`).
3. La app dibuja tus capas.
4. Escribes qué hace cada tecla y practicas.

## Probar en local

Necesitas [Node.js](https://nodejs.org) 22.13 o superior y Git.

```bash
git clone https://github.com/hrking31/CorneZMKVisualizer.git
cd CorneZMKVisualizer
npm install
npm run dev
```

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Comprueba los tipos y compila en `dist/` |
| `npm run preview` | Sirve lo compilado con las cabeceras de seguridad de producción |
| `npm run typecheck` | Comprueba los tipos |
| `npm run lint` | Revisa el código con ESLint |

## Variables de entorno

No usa ninguna. La configuración de Firebase está en `src/firebase/config.ts` y es pública por diseño: los datos los protegen las reglas de `firestore.rules`. Para usar tu propio proyecto, cambia ese archivo, `.firebaserc` y el dominio de Firebase de `firebase.json`, y publica las reglas.

## Uso

En el celular, «Añadir a pantalla de inicio» la deja instalada como una app.

- **Ver una capa:** toca su botón; las teclas que hay que mantener se animan.
- **Luces:** ⚙ → **Apagar luces** o **Encender luces**. Se recuerda en ese dispositivo.
- **Editar:** ⚙ → **Editar**. El nombre se escribe en el título, ✎ cambia el nombre de la capa, 🌐 el idioma y el sistema, y al tocar una tecla escribes qué hace. **✓** termina.
- **Cambiaste tu firmware:** ⚙ → **Actualizar .keymap**. Ves un resumen antes de aplicar y tus descripciones se conservan.
- **Respaldo:** ⚙ → **Copia de respaldo** y **Restaurar copia**. Los récords no van en la copia.
- **Borrar tus datos:** ⚙ → **Borrar mi cuenta**.

<details>
<summary><b>Cómo practicar</b></summary>

1. Conecta tu teclado (cable o Bluetooth) y entra en ⚙ → **Practicar**.
2. En ⚙ → **Qué practicar** elige letras, mayúsculas, números, símbolos, otras teclas, todo, palabras o frases.
3. La primera pulsación comprueba el teclado; la siguiente empieza la cuenta atrás.
4. Cada ronda son 30 teclas, 6 palabras o una frase. Si fallas, la tecla correcta queda encendida, y las que te cuestan salen más.
5. Al terminar ves tu tiempo o tus palabras por minuto. ⚙ → **Récords** muestra tus 10 mejores de cada grupo.

</details>

<details>
<summary><b>Las capas de mi Corne, como ejemplo</b></summary>

| Capa | Contenido |
|---|---|
| **BASE** | Letras y teclas de pulgar |
| **NUM** | Números y atajos de VS Code |
| **SYM** | Símbolos de programación y escritura en español |
| **NAV** | Navegación y control de ventanas |
| **LED** | Control del RGB |
| **FUN** | F1–F12, multimedia y perfiles Bluetooth |

</details>

## Pruebas

| Comando | Qué revisa |
|---|---|
| `npm test` | Datos, lógica y diseño |
| `npm run test:unit` | Solo datos y lógica |
| `npm run test:visual` | Que el diseño no cambie sin querer |
| `npm run test:reglas` | Las reglas de seguridad de Firestore (necesita Java 21) |

Antes de la primera prueba visual: `npx playwright install --only-shell chromium`.

## Licencia

El código se publica bajo la licencia [MIT](LICENSE). © 2026 Hernando Rey.

El teclado de ejemplo (`src/assets/zmk-corne.keymap`) viene del proyecto [ZMK](https://github.com/zmkfirmware/zmk) y conserva su propia licencia.

---

<p align="center">
  <a href="https://hernandorey-31.web.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/firma-es-oscuro.svg">
      <img alt="Hernando Rey, Desarrollador Full Stack e Ingeniero Electrónico" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/firma-es-claro.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://hernandorey-31.web.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-portafolio-oscuro.svg"><img alt="Portafolio" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-portafolio-claro.svg" height="41"></picture></a>
  <a href="https://www.linkedin.com/in/hernandorey/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-linkedin-oscuro.svg"><img alt="LinkedIn" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-linkedin-claro.svg" height="41"></picture></a>
  <a href="https://github.com/hrking31"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-github-oscuro.svg"><img alt="GitHub" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-github-claro.svg" height="41"></picture></a>
  <a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=hrking31@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-correo-oscuro.svg"><img alt="hrking31@gmail.com" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-correo-claro.svg" height="41"></picture></a>
</p>
