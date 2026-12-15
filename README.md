Este formulario sirve para generar tus propios certificados y clave privada en un archivo .zip para conectar tu sistema web con QZ Tray (útil para impresión silenciosa desde el navegador, como en sistemas POS).

Cómo completar los campos

• *Código de País (2 letras) : Ya está en PE (Perú), déjalo así si estás en Perú.

• Departamento / Estado: Escribe tu departamento, por ejemplo Puno.

• Ciudad / Localidad: Escribe tu ciudad o localidad, por ejemplo Azángaro.

• Área / Unidad: Déjalo en Sistemas o indícalo según tu área (por ejemplo, TI o Facturación).

• *Nombre de la Empresa / Organización : Pon el nombre comercial o razón social de tu negocio (por ejemplo, Mi Empresa S.A.C.).

• Nombre de la Autoridad Raíz (Root CA Common Name): Puedes dejarlo vacío para que use [Organización] Root CA, o escribir un nombre identificador para tu CA interna.

• *Dominio o Host del Certificado (Common Name) : Escribe el dominio o host exacto desde donde se abrirá tu aplicación web (por ejemplo, pos.miempresa.com o localhost). Si usas varios subdominios o puertos, asegúrate de que coincida con el origen que se conecta a QZ Tray.

• Correo Electrónico de Contacto: Ingresa un correo de soporte o administración (por ejemplo, soporte@miempresa.com).

• Vigencia Root CA (días): 3650 (10 años) es un valor estándar y cómodo para una CA interna.

• Vigencia Certificado Firma (días): 1825 (5 años) suele ser suficiente para el certificado de firma.

Después de descargar el ZIP

1. Haz clic en Generar y Descargar ZIP.
2. Instala el certificado Root CA como autoridad de confianza en los equipos clientes donde correrá QZ Tray (y configúralo en QZ Tray según tu flujo).
3. Usa el certificado público y la clave privada en tu backend/aplicación web para firmar las solicitudes hacia QZ Tray.
Si me compartes cómo está alojado tu sistema (dominio en la nube, IP local o localhost) y en qué lenguaje está tu backend, puedo orientarte sobre qué poner en el dominio y cómo firmar las peticiones.

https://jcjj.github.io/qz/

https://qz.io/
