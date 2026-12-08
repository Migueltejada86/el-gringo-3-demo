# Ferretería El Gringo 3.0 — Demo

Demo pública de un catálogo de ferretería con búsqueda moderna, stock en vivo, envío, club de socios y checkout.

**Repo:** https://github.com/Migueltejada86/el-gringo-3-demo  
**Demo online (GitHub Pages):** https://migueltejada86.github.io/el-gringo-3-demo/

---

## Problemas detectados en el sistema original (cssventa.com)

Análisis realizado sobre el frontend público de El Gringo AG.

### Seguridad
- **CSP muy débil** (`upgrade-insecure-requests` solamente).
- Cookie de sesión sin `HttpOnly` ni `SameSite`.
- Faltan headers: HSTS, X-Frame-Options, X-Content-Type-Options.
- Lógica de negocio (precios, totales, fiado) en el cliente.
- Consulta de saldo / Club Gringo por DNI sin autenticación fuerte visible (riesgo de enumeración e IDOR).
- Mucho JavaScript inline → superficie de XSS mayor.

### UX / Búsqueda
- Sin autocomplete / predictivo mientras se escribe.
- Flujo de 2 pasos: hay que elegir de una grilla para que el código vuelva al buscador.
- No hay menú de categorías navegable en la home.
- Ofertas casi invisibles (solo aparecen como categoría ocasional).
- “Buscador Inteligente” con matching pobre (ej. “aparato del baño” → mosquito).
- Link “Precios controlados” devolvía 404.
- Categorías con typos y mezcla de mayúsculas.

### Rendimiento
- Carga inicial aceptable (~0.5 s), pero HTML pesado por JS inline y librerías cargadas siempre (QR).

---

## Mejoras implementadas en esta demo

| Mejora | Estado |
|--------|--------|
| Autocomplete / predictivo al escribir | ✅ |
| Menú de categorías claro | ✅ |
| Agregar directo al carrito (sin paso intermedio) | ✅ |
| Sección de Ofertas visible | ✅ |
| Stock claro (ok / últimas / sin stock) | ✅ |
| Opciones de envío (retiro / moto / flete) | ✅ |
| Club de Socios (consulta de saldo) | ✅ |
| Checkout con formulario | ✅ |
| Buscador inteligente de listas (textarea) | ✅ |
| Usuarios de prueba (simulación de backend) | ✅ |
| Chatbot placeholder (futuro) | ✅ |
| Colores más profesionales (navy + orange) | ✅ |
| Responsive | ✅ |

---

## Usuarios de prueba

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `admin123` | Administrador |
| `socio` | `socio123` | Socio (Club) |
| `invitado` | *(sin login)* | Cliente público |

> Nota: esta demo usa **localStorage** para simular usuarios y carrito. Un backend real (PHP, Node, etc.) reemplazaría esta capa.

---

## Cómo correr localmente

1. Cloná el repo.
2. Abrí `index.html` en el navegador.
3. O serví con cualquier servidor estático:
   ```bash
   npx serve .
   ```

---

## Próximos pasos sugeridos (producción)

1. Backend real con autenticación segura (sesiones o JWT).
2. Base de datos de productos con stock en tiempo real.
3. Integración Mercado Pago / transferencia.
4. Mejorar el matching del buscador inteligente (embeddings o reglas + sinónimos).
5. Chatbot real (WhatsApp Business API o widget).
6. CSP estricta + headers de seguridad.
7. Validación de precios y stock **siempre en el servidor**.

---

## Licencia

Demo de uso libre para fines educativos y de mejora.  
No afiliado al sistema original de cssventa.com.
