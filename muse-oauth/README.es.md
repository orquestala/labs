# Meta Muse desde WhatsApp. El usuario autoriza, pero nunca llega el POST de canje

[English](README.md) · [Informe original](informe.pdf) · Equipo de Orquestala · 12 de diciembre de 2026

Si ves un 400 después de aprobar la conexión, **revisa primero qué ruta lo devolvió**. En nuestro caso era un segundo envío del formulario de consentimiento. Durante casi 25 minutos el servidor no recibió una sola solicitud al endpoint de token.

| Momento | Lo que registró Orquestala |
|---|---|
| Antes del cambio | POST de consentimiento → 303. Cuatro segundos después, otro POST al formulario → 400. |
| Después del cambio | POST de consentimiento → página HTML 200. Unos dos segundos después del consentimiento, canje → 200. |
| Verificación en WhatsApp | El conector leyó el catálogo y un proyecto autorizado. El titular confirmó que las tareas y sus fechas coincidían. |

## Qué cambiamos

Conservamos el POST que valida origen, sesión y protección CSRF y guarda una sola decisión. Para el cliente piloto que aceptaba HTML, respondimos con una página 200. Desde esa página el navegador inició una nueva navegación GET al callback. Los demás clientes conservaron el 303.

El servidor construyó el destino con la URI exacta registrada y validada para el cliente. Al aprobar, añadió un código de un solo uso y el state original. Al cancelar, devolvió el error de autorización sin emitir código. Conservamos PKCE S256 y la misma redirect_uri durante el canje.

Este fragmento ilustrativo muestra la parte visible de la página. Las variables requieren una plantilla con escape automático de atributos HTML. El servidor genera un nonce nuevo por respuesta y lo autoriza en la política CSP. Nunca tomes el destino directamente de un parámetro del navegador.

```html
<a id="return" href="{{ validatedCallbackUrl }}">Volver a Muse</a>
<script nonce="{{ nonce }}">
  window.location.replace(document.getElementById("return").href);
</script>
```

El enlace permite volver manualmente si el script no se ejecuta. Servimos la página sin recursos externos y con estas cabeceras. La política CSP es un ejemplo para esta página aislada.

```http
Cache-Control: no-store
Referrer-Policy: no-referrer
Content-Security-Policy: default-src 'none'; script-src 'nonce-{{ nonce }}'; base-uri 'none'; frame-ancestors 'none'
```

## Cómo comprobarlo

1. Con un receptor de prueba, verifica que code y state lleguen intactos y que haya un solo canje y una lectura autorizada.
2. Cancela y comprueba que haya cero canjes. Reenvía una decisión consumida y verifica que no se emita otro código.
3. Prueba por separado una URI distinta en el canje y la URI original. En nuestro ensayo recibimos 400 y 200 respectivamente.
4. Usa marcadores ficticios para revisar los registros de acceso y las advertencias del proxy al interrumpir una respuesta. En nuestro ensayo una advertencia conservó un marcador incluso después de filtrar el registro de acceso.
5. En producción correlaciona hora, método, categoría de ruta y estado HTTP. Evita registrar consultas, cabeceras sensibles y mensajes que puedan contener credenciales. Confirma el resultado con una lectura permitida desde WhatsApp.

## Qué quedó abierto

En una consulta pública vimos que agent.meta.ai redirigía a muse.ai. En Chrome pudimos observar un bloqueo del segundo salto por la política del formulario. Nos faltó una traza del teléfono para determinar la causa original. Una cuenta y una consulta a petición confirmaron la recuperación. Los avisos automáticos quedaron fuera de la prueba.

La experiencia de [Kaia con MuseMail](https://www.kaiaz.me/blog/2026-10-04-the-reviewer-in-the-empty-restaurant.html) inspiró el ensayo. No confirmamos el error missing_user en nuestro caso.

[PKCE · RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) · [Seguridad de OAuth · RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
