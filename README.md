# FerroSpotter España

App web móvil (un único `index.html`, funciona sin conexión) para anotar avistamientos de material ferroviario en España.

- Cuaderno de entrada por lotes, resumen con contador de avistamientos y catálogo de series.
- Reconoce matrículas UIC (`337001`) y clásicas (`1615` → `316-015`).
- Muestra la empresa operadora y la subserie de cada unidad, con los listados aportados por el autor.
- Los logotipos de las principales empresas van incrustados en `index.html`; los `logo_*.png` de esta carpeta son copias por si se quieren usar en la raíz del proyecto.

## Uso
Abre `index.html` en el navegador del móvil, o empaquétalo con Capacitor / WebView para Google Play.

## Cuentas y grupos (opcional)
Con un proyecto gratuito de Firebase la app permite crear una cuenta, guardar los avistamientos en la nube de forma privada y crear grupos con código de invitación. Cada usuario decide con qué grupos comparte.

1. Crea un proyecto en console.firebase.google.com y activa Authentication (correo y contraseña).
2. Crea una base de datos Firestore y pega `firestore.rules` en la pestaña Reglas.
3. Añade una app web al proyecto y copia sus datos en `cloud-config.js`.

Sin esa configuración, la app funciona igual, solo en el móvil.

## Datos
Los listados de unidades proceden de archivos Excel del autor y no están verificados. Importa más datos desde la pestaña Catálogo con "Importar CSV" (matrícula, empresa, estado).

## Aviso
Los logotipos son marcas de sus respectivas empresas. Úsalos solo si tienes permiso para ello.
