# Guía de configuración

## 1. Crear el primer usuario administrador

1. Corré la app (`npm run dev`) o entrá a la URL donde la desplegaste.
2. Como todavía no hay ningún administrador, vas a ver un formulario para
   crear la primera cuenta. Completalo con tu nombre, tu email y una
   contraseña.
3. Con esa cuenta ya podés cargar profesionales, pacientes, turnos, y desde
   "Equipo" invitar a los demás usuarios (secretaría, otros profesionales).

## 2. Probar los recordatorios ya mismo con el Sandbox de Twilio (gratis)

Esto te deja mandando recordatorios de WhatsApp en minutos, pero solo a
números que se "sumen" al sandbox — sirve para probar el sistema, no para
mandarle recordatorios a pacientes reales todavía (ver paso 3).

1. Creá una cuenta en [twilio.com](https://www.twilio.com/try-twilio) (tiene
   un plan de prueba gratuito con crédito).
2. En la consola de Twilio (la consola "clásica"), buscá **Messaging → Try it
   out → Send a WhatsApp message** para entrar al Sandbox de WhatsApp.
3. Vas a ver un número (`+1 415 523 8886`) y un código tipo `join
   palabra-clave`. Desde el WhatsApp de cada persona que quiera probar
   (vos, tu secretaria), mandale a ese número el mensaje `join
   palabra-clave`. Van a recibir una confirmación.
4. En la misma pantalla de Twilio vas a ver tu **Account SID** y tu **Auth
   Token** (arriba del todo del dashboard de Twilio también están). Copialos.
5. En la app, andá a **Configuración → WhatsApp (Twilio)** y pegá:
   - Account SID
   - Auth Token
   - Número de WhatsApp remitente: `+14155238886` (el del sandbox)
   - Dejá vacío el campo de "SID de plantilla aprobada"
6. Guardá. Cargá un turno de prueba para dentro de 24 o 2 horas (las ventanas
   por defecto, configurables arriba) con el teléfono de alguien que se haya
   sumado al sandbox, y esperá — el sistema revisa cada 15 minutos y manda el
   WhatsApp automáticamente.

**Limitaciones del sandbox** (por eso es solo para probar): cada persona que
reciba mensajes tiene que sumarse mandando el código de "join", la sesión
vence a los 3 días de sumarse, y hay un límite de un mensaje cada 3 segundos.

## 3. Pasar a producción: remitente de WhatsApp Business propio

Para mandarle recordatorios a tus pacientes reales sin que tengan que sumarse
a nada antes, necesitás un número de WhatsApp Business propio, aprobado por
Meta. Este trámite lo tenés que hacer vos (o pedirle a Twilio que te ayude);
yo no puedo completarlo en tu nombre porque requiere verificar la identidad
de tu consultorio.

1. En la consola de Twilio, seguí la ["Guía de autoregistro para
   WhatsApp"](https://www.twilio.com/docs/whatsapp/self-sign-up) para conectar
   un número de teléfono (puede ser uno que ya tengas, o uno nuevo comprado en
   Twilio) al servicio de WhatsApp Business.
2. Vas a tener que conectar y verificar una cuenta de **Meta Business
   Manager** de tu consultorio (si no la tenés, se crea en el mismo flujo).
   Sin verificar, Meta permite como máximo 2 números; verificada, hasta 20.
3. Mensajes que vos inicies (como un recordatorio, sin que el paciente te
   haya escrito antes) tienen que usar una **plantilla de mensaje
   pre-aprobada** por Meta — no se puede mandar texto libre fuera de una
   conversación activa de 24hs. Creá una plantilla en Twilio (**Content
   Template Builder**, o la Content API) con 4 variables, en este orden:
   paciente, profesional, fecha, hora. Por ejemplo:

   > Hola {{'{{1}}'}}, te recordamos tu turno con {{'{{2}}'}} el {{'{{3}}'}} a
   > las {{'{{4}}'}}.

4. Mandala a aprobación (Meta suele tardar entre unas horas y un par de días
   hábiles). Una vez aprobada, copiá su **Content SID** (empieza con `HX`).
5. En la app, en **Configuración → WhatsApp (Twilio)**, actualizá el número de
   WhatsApp remitente por el tuyo propio y pegá el Content SID de la
   plantilla aprobada en el campo correspondiente. A partir de ahí el sistema
   usa esa plantilla automáticamente en lugar del texto libre.
6. Twilio te va a facturar por mensaje enviado (y Meta cobra por conversación
   según el país) — revisá los precios vigentes en la consola de Twilio antes
   de activarlo con todos tus pacientes.

## Notas de seguridad

Las credenciales de Twilio se guardan en la base de datos del proyecto
(tabla `turnos_integration_settings`), protegidas por Row Level Security: solo
puede leerlas o editarlas un usuario con rol de administrador, y la función
que manda los recordatorios accede con una clave de servicio que no viaja al
navegador. Si más adelante querés un nivel extra de protección, se puede
migrar a Supabase Vault — avisame y lo ajustamos.
