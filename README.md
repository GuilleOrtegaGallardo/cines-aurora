# Cines Aurora — Sala de cine 3D

Demo interactiva de reserva de butacas de cine en 3D.

- Vestíbulo con Sala 1, Sala 2 y Sala 3, cada una con tres sesiones a distintas horas.
- Dentro de cada sala se puede cambiar de sesión arriba; las butacas reservadas, libres y los precios cambian según la hora.
- Vista de la pantalla desde la butaca elegida.
- Cuentas de cliente y de administrador solo por invitación (máximo dos administradores; el correo del dueño está preautorizado y el segundo se invita desde el panel).
- El cliente reserva a su nombre y gestiona sus reservas.
- El administrador no reserva: ve el plano y la lista de reservas por sala y sesión, libera reservas y cambia película por sala, horas y precios.

## Tecnología

- **HTML5, CSS3 y JavaScript vanilla** en un único `index.html`
  autocontenido, sin frameworks.
- **Three.js / WebGL**: sala de cine 3D con butacas en grada, pantalla
  iluminada y cámara que vuela hasta la butaca elegida para mostrar la
  vista desde ese asiento. Render bajo demanda para que vaya fluido en
  móvil y escritorio.
- **localStorage**: en la demo guarda cuentas, reservas, precios, horas y
  películas en el navegador de cada persona.
- **GitHub Pages**: alojamiento estático de la página.
- **Supabase (PostgreSQL)**, pendiente: base de datos online gratuita para
  cuentas y reservas compartidas de verdad entre todos los visitantes.

## Uso

Abre `index.html` en el navegador. En esta versión demo, las cuentas, reservas y cambios se guardan en el navegador de cada persona.

## Pendiente

Conectar una base de datos online gratuita (Supabase) para que cuentas, reservas y cambios sean compartidos entre todos los visitantes.
