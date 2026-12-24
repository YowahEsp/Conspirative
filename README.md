# Conspirative
Noticias sobre conspiraciones, ovnis y teorías alternativas, en español e inglés.

**Web:** https://yowahesp.github.io/Conspirative/

## Cómo funciona
- Todo está en `index.html`, sin dependencias ni compilación.
- Las noticias llegan a través del Worker propio `noticias-proxy` (Cloudflare), que guarda las claves de GNews y NewsAPI. **En este repositorio no debe haber ninguna clave.**
- Solo se descarga el idioma que se está viendo. Cada fuente se guarda 30 minutos en el navegador; si una deja de responder, se muestran sus últimas noticias guardadas (máximo 7 días) y se avisa en «Fuentes activas».

## Etiquetas
- **Fuente alternativa**: medio especializado, sin contrastar.
- **Prensa**: medio generalista.
- **Verificación**: medio que comprueba bulos (Snopes, Maldita, Newtral…).

## Filtro temático
Compara palabras completas y sin tildes. Cada término inequívoco (`fuerte`) suma 4 puntos en el titular y 2 en el resumen; cada término ambiguo (`debil`), 2 y 1. La prensa necesita al menos un término inequívoco y 4 puntos, y se descarta si trata de deporte, ficción, criptomonedas o productos (`RUIDO`). Los usos judiciales de «conspiración» no cuentan (`FALSOS`).

Al cambiar el filtro hay que subir el número de `CACHE_PRE`.

## Añadir o quitar una fuente
Se edita la constante `FUENTES`. El dominio tiene que estar en la lista `ALLOWED_FEED_HOSTS` del Worker.

| Campo | Significado |
|---|---|
| `tipo` | `alternativa` o `desmentido` |
| `min` | Puntuación temática mínima (0 = se acepta todo) |
| `secciones` | Categorías del medio que se aceptan sin mirar la puntuación |
| `dias` | Antigüedad máxima de las noticias |
