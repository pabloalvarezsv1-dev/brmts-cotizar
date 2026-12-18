# BR Mobile Tire Service: Cotizar

App para cotizar un servicio. Escribes las millas, las llantas, la mano de obra y si es de día o de noche, y te da el precio para el cliente y la ganancia.

---

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app |
| `manifest.json` | Le dice al teléfono el nombre, el ícono y el color de la app |
| `sw.js` | El "service worker": guarda la app en el teléfono para que abra sin internet |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | Íconos para Android |
| `icon-180.png` | Ícono para iPhone |
| `logo.webp` | El logo de la empresa que sale arriba |
| `recibo.html` | El recibo que se llena con el subtotal de la cotización |
| `README.md` | Estas instrucciones |

Todos los archivos tienen que quedar sueltos en la **raíz** del repositorio, no dentro de otra carpeta.

---

## Cómo subirla a GitHub Pages (gratis)

### 1. Crea el repositorio
1. Entra a [github.com](https://github.com) con tu cuenta.
2. Arriba a la derecha toca **+** y luego **New repository**.
3. En **Repository name** escribe `brmts-cotizar` (o el nombre que quieras; va a salir en el link).
4. Déjalo en **Public**. GitHub Pages es gratis solo con repositorios públicos en la cuenta gratuita.
5. Toca **Create repository**.

### 2. Sube los archivos
1. En la página del repositorio nuevo, toca el link **uploading an existing file**.
2. Arrastra **todos** los archivos de esta carpeta (son 10 archivos).
3. Abajo, en "Commit changes", toca **Commit changes**.

### 3. Activa GitHub Pages
1. En el repositorio, toca **Settings** (el engranaje de arriba).
2. En el menú de la izquierda, toca **Pages**.
3. En **Source** elige **Deploy from a branch**.
4. En **Branch** elige **main** y la carpeta **/ (root)**, y toca **Save**.
5. Espera 1 o 2 minutos y recarga la página. Arriba sale el link, algo así:
   `https://TU-USUARIO.github.io/brmts-cotizar/`

Ese es el link que les das a los trabajadores.

---

## Cómo instalarla en el celular

**iPhone (tiene que ser Safari):**
1. Abre el link en Safari.
2. Toca el botón de **Compartir** (el cuadro con la flecha hacia arriba).
3. Toca **Agregar a pantalla de inicio** y luego **Agregar**.

**Android (Chrome):**
1. Abre el link en Chrome.
2. Toca los **tres puntitos** de arriba a la derecha.
3. Toca **Instalar app** o **Agregar a la pantalla principal**.

Después de abrirla una vez con internet, funciona aunque no haya señal.

---

## Cotización en PDF y recibo

Al final de la cotización hay tres botones:

- **Hacer recibo con este subtotal →** abre `recibo.html` con el **Costo de servicio** ya puesto (el subtotal); la descripción queda vacía para escribirla. El dueño llena los datos del cliente y, si quiere, cambia el monto. Con **Ver recibo y enviar PDF** se manda el recibo (en inglés) por mensaje.
- **Hacer recibo sin este subtotal** abre un recibo en blanco para llenarlo todo a mano.
- **Crear PDF de la cotización** hace un PDF de la cotización completa tal como se ve en la pantalla (negro y naranja), con el nombre del cliente y la fecha arriba. Ojo: incluye la ganancia y los costos internos. Se toca una vez para prepararlo y otra para enviarlo.
- **Copiar cotización** copia el texto.

El recibo vive dentro de esta misma app para que el subtotal pase bien en el iPhone.

## Cómo se calcula la cotización

| Parte | Fórmula | Valor inicial |
|---|---|---|
| **Llantas** | costo de la llanta × (1 + ganancia %) × cantidad | 100% de ganancia |
| **Mano de obra** | lo que escribas (ya incluye la instalación, el balanceo y la visita) | $80 |
| **Recargo de noche** | mano de obra × 1.5 | ×1.5 |
| **Cargo por servicio** | desgaste + mantenimiento + diésel | (ver abajo) |
| ↳ Desgaste de la van | millas × $ por milla | $0.75 por milla |
| ↳ Mantenimiento | % del desgaste (aceite, frenos, llantas, piezas) | 20% |
| ↳ Diésel | millas ÷ MPG × precio del galón | 16 MPG (Ford Transit 350 2016, 3.2L diésel), $5.02 el galón |
| **Tax estatal** | subtotal × 5% | 5% |
| **Tax de parroquia** | subtotal × 5.5% | 5.5% |

La app pregunta si las millas ya incluyen la ida y la vuelta: si dices **Sí**, se usan tal cual; si dices **No**, se multiplican ×2.
Todos los valores se cambian en **"Ajustes del negocio"** y el teléfono los recuerda.

---

## Cómo cambiar algo más adelante

1. En GitHub, abre `index.html`, toca el lápiz (✏️ Edit), haz el cambio y toca **Commit changes**.
2. Abre `sw.js` y sube el número de la versión (ahora va en `brmts-cotizar-v11`; la próxima sería `brmts-cotizar-v12`, y así cada vez). Si no, algunos teléfonos se quedan con la versión vieja guardada.
3. En 1 o 2 minutos el link ya tiene la versión nueva. Los teléfonos la bajan la próxima vez que abran la app con internet.

---

## Bueno saber

- **Los ajustes se guardan solo en ese teléfono.** Cada trabajador tiene los suyos.
- **El total ya incluye taxes:** 5% estatal y 5.5% de parroquia, sobre el subtotal. Las tasas se cambian en "Ajustes del negocio".
- **El diésel cambia seguido.** El precio inicial ($5.02) fue el promedio más alto de Louisiana el 17 de diciembre de 2026; actualízalo en "Ajustes del negocio".
- El botón **Copiar cotización** la copia para pegarla en un mensaje al cliente.
