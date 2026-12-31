# Mandadito

Prototipo de un marketplace con delivery: clientes, tiendas, motorizados y un administrador en una sola app web. Todos los datos son de ejemplo y los pagos son simulados.

Sitio: https://wuiljosefp.github.io/mandadito/ (también funciona como prototipo en el celular: abrilo y elegí Cliente, Tienda, Motorizado o Admin arriba)

## El mapa

- **Sin clave:** la app usa el mapa gratis de OpenStreetMap (con Leaflet).
- **Con tu clave de Google Maps:** la app usa Google Maps.

La clave se pega en `config.js`. Mientras ese archivo tenga el texto de ejemplo, se queda OpenStreetMap.

## Cómo crear tu clave de Google Maps

1. Entrá a https://console.cloud.google.com con tu cuenta de Google y creá un proyecto nuevo, por ejemplo "Mandadito".
2. En **Facturación**, vinculá una cuenta de facturación con tu tarjeta. Google da un uso gratis cada mes (hasta 10,000 cargas por producto) y cobra lo que pase de ahí.
3. En **Facturación > Presupuestos y alertas**, creá un presupuesto pequeño (por ejemplo US$ 5) para que te avise si empieza a cobrar.
4. En **APIs y servicios > Biblioteca**, buscá **Maps JavaScript API** y tocá **Habilitar**.
5. En **APIs y servicios > Credenciales**, tocá **Crear credenciales > Clave de API**.
6. Editá la clave nueva:
   - **Restricciones de aplicación:** elegí **Sitios web** y agregá `https://wuiljosefp.github.io/*`.
   - **Restricciones de API:** elegí **Restringir clave** y marcá solo **Maps JavaScript API**.
   - Guardá.
7. En GitHub abrí este repositorio, entrá a `config.js`, tocá el lápiz (**Edit**), cambiá `PEGA_AQUI_TU_CLAVE_DE_GOOGLE_MAPS` por tu clave (dejá las comillas) y tocá **Commit changes**.
8. Esperá uno o dos minutos y recargá el sitio.

Una clave de Google Maps para páginas web siempre queda visible en el código de la página. Lo que la protege es la restricción del paso 6: solo funciona en tu sitio.

## GPS del motorizado

En la vista **Motorizado**, el botón **Usar mi GPS** pide permiso al navegador y pone tu ubicación real en el mapa. Solo funciona mientras la página está abierta en pantalla. Si no das permiso, el recorrido se simula.

## Dónde se guardan los pedidos

En esta versión los pedidos, pagos y ubicaciones se guardan en el navegador. Se ven entre pestañas del mismo navegador, pero no entre celulares distintos.

Para que el cliente, la tienda y el motorizado se vean desde celulares distintos hace falta una base de datos en línea, por ejemplo Firebase (Firestore, con plan gratis para empezar) o Supabase.
