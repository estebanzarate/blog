---
type: post
title: Cross-site request forgery (CSRF)
description: Permite a un atacante provocar que un usuario autenticado realice acciones en una aplicación web sin su consentimiento.
lang: es
draft: false
featured: false
---

El ataque aprovecha la confianza que una aplicación deposita en las solicitudes que recibe del navegador. Si un usuario inició sesión en un sitio y posteriormente visita una página controlada por un atacante, esta puede intentar provocar que su navegador envíe solicitudes al sitio legítimo utilizando automáticamente sus credenciales de sesión.

Para que un ataque CSRF sea posible, generalmente deben cumplirse tres condiciones:

1. **Una acción relevante:** la aplicación permite realizar una acción que puede beneficiar al atacante, como modificar el correo electrónico asociado a una cuenta.
2. **Autenticación basada en cookies:** el servidor identifica al usuario mediante una cookie de sesión que el navegador adjunta automáticamente a las solicitudes.
3. **Ausencia de validaciones adicionales:** la solicitud no requiere tokens u otros parámetros impredecibles que permitan comprobar que fue iniciada legítimamente por el usuario.

## Ejemplo: modificación del correo electrónico

Imaginemos que un usuario inicia sesión en Mercado Pago (`mercadopago.com.ar`) y quiere modificar el correo electrónico asociado a su cuenta.

Al guardar el cambio, el navegador envía una solicitud similar a esta:

```http
POST /account/email/change HTTP/1.1

Host: mercadopago.com.ar
Content-Type: application/x-www-form-urlencoded
Cookie: session=abc123

email=usuario@gmail.com
```

El servidor recibe la solicitud, identifica al usuario mediante su cookie de sesión y actualiza el correo electrónico.

El problema aparece cuando la aplicación no implementa mecanismos para verificar que esa solicitud fue iniciada desde su propia interfaz.

Un atacante podría crear una página HTML con un formulario oculto:

```html
<!DOCTYPE html>
<html>
<body>
    <form action="https://mercadopago.com.ar/account/email/change" method="POST">
        <input type="hidden" name="email" value="melvin@melvin.com">
    </form>

    <script>
        document.forms[0].submit();
    </script>
</body>
</html>
```

Si el usuario tiene una sesión activa en Mercado Pago y visita la web maliciosa, el navegador intentará enviar el formulario al dominio legítimo.

Si la cookie de sesión se incluye en la solicitud y el servidor no cuenta con protecciones CSRF, podría interpretar que el propio usuario solicitó el cambio de correo electrónico.

Como resultado, el correo asociado a la cuenta podría pasar a ser `melvin@melvin.com`, sin que el usuario haya realizado esa acción conscientemente.

Esto podría permitir que el atacante intente tomar el control de la cuenta mediante los mecanismos de recuperación de contraseña.

El ataque no siempre funciona. Que una aplicación utilice cookies de sesión y no tenga un token CSRF no significa necesariamente que sea vulnerable.

Los navegadores modernos implementan mecanismos que pueden impedir este tipo de solicitudes.

Uno de los más importantes es **SameSite**, un atributo de las cookies que controla cuándo pueden enviarse en solicitudes originadas desde otros sitios.

Por ejemplo:

- `SameSite=Strict`: la cookie no se envía en solicitudes iniciadas desde otros sitios.
- `SameSite=Lax`: restringe el envío de cookies en solicitudes cross-site, permitiéndolo en determinados contextos de navegación, como algunos accesos mediante GET.
- `SameSite=None`: permite enviar la cookie en contextos cross-site, pero requiere también el atributo `Secure`.

Por lo tanto, si la cookie utiliza `SameSite=Lax`, el formulario POST del ejemplo normalmente no incluirá la cookie de sesión y el ataque no podrá autenticarse correctamente.

También existen otros mecanismos de protección, como la validación de los encabezados `Origin` y `Sec-Fetch-Site`, que permiten al servidor identificar el origen de una solicitud.

El atributo `HttpOnly` no protege contra CSRF. Este atributo impide que JavaScript acceda directamente al contenido de la cookie, pero no evita que el navegador la envíe automáticamente cuando las políticas correspondientes lo permiten.

## ¿Cómo prevenir CSRF?

- **CSRF Tokens:** generar tokens impredecibles y validar su presencia en cada solicitud que modifica información. El navegador no debe agregarlos automáticamente como hace con las cookies.
- **SameSite Cookies:** configurar las cookies de sesión con `SameSite=Lax` o `SameSite=Strict`, según las necesidades de la aplicación.
- **Validación de origen:** comprobar los encabezados `Origin` y `Sec-Fetch-Site` para rechazar solicitudes provenientes de contextos no autorizados.
- **Reautenticación:** solicitar nuevamente la contraseña o un segundo factor de autenticación para acciones sensibles, como modificar el correo principal.
