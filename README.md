# Mis Plegarias+ · V1.11 BETA

Proyecto independiente. © 2026 Roberto A. Gigliotti. Todos los derechos reservados. Aplicación gratuita en evaluación; utilizar exclusivamente datos ficticios.

Publicar en un repositorio nuevo `mis-plegarias-pastores`, no en `mis-plegarias-beta`. El almacenamiento, las preferencias, la caché y los formatos de respaldo son independientes. Las fotografías del templo se comprimen localmente.

La transcripción local continúa siendo experimental y depende de la compatibilidad del navegador; en iPhone queda pendiente. Los audios de WhatsApp se importan como archivos.

Inicio: bienvenida, Comenzar, protección si se configuró, elección entre PERSONALES y ECLESIÁSTICAS. Secciones filtradas por tipo de categoría; máximo 20 congregaciones; las categorías personales son independientes. No se elimina una congregación con peticiones.

V1.1: ficha editable con foto, dirección, cargo y contacto; registro manual de comunicaciones por congregación, incluido en respaldos. Los enlaces a mapa, teléfono y SMS son acciones explícitas. No se accede al historial de llamadas o WhatsApp.

V1.2: ubicación GPS voluntaria o dirección por congregación, acceso al mapa, acceso rápido a comunicaciones y traspaso eclesiástico selectivo cifrado. El archivo excluye datos personales y agradecimientos, y permite elegir una o varias congregaciones. Importación sin sobrescribir conflictos, límite de 20 congregaciones. Para retirar datos locales se requiere el mismo archivo, su contraseña, el código comunicado por el colega y confirmación explícita; los datos seleccionados deben coincidir con el contenido entregado. La confirmación no verifica la identidad del destinatario. No borra respaldos externos. Revisar confidencialidad, autorización y pertinencia de datos antes de compartir. Usar datos ficticios hasta completar las pruebas de navegador y dispositivos.


V1.3 (14/12/2026): constancias locales de traspaso, teléfonos internacionales declarados, aceptación explícita del remitente y del receptor en seis idiomas, huella SHA-256 del conjunto de datos y acta de recepción con código de integridad HMAC (secreto compartido por ambas partes). Requiere volver a preparar los traspasos V1.2; no borra sus datos ni modifica el almacenamiento anterior. El archivo de traspaso cifrado se entrega manualmente por un canal elegido; la contraseña debe comunicarse por separado. El remitente confirma el envío, el receptor abre el archivo y acepta o rechaza antes de importar. El receptor copia y comunica el acta; el remitente selecciona el archivo original y pega esa acta para registrar la recepción. Solo luego de 30 días contados desde esa confirmación local se habilita el retiro mediante el mismo archivo, acta y confirmación explícita. Si cambiaron los datos, el retiro no se realiza. No hay borrado automático, ni borrado de archivos o respaldos externos. LEGALES en Configuración conserva las constancias; están incluidas en respaldos generales (usar cifrado). No constituyen una firma digital certificada ni prueba independiente de identidad, entrega o fecha; la fecha depende del reloj local. El rechazo no se comunica automáticamente al remitente. No usar datos reales durante BETA; obtener revisión jurídica y técnica antes de producción. Ley argentina 25.326, en particular arts. 2, 7, 9, 10 y 11, y Ley 25.506.

Pruebas: sintaxis de JS, IDs HTML, diccionarios de seis idiomas, cifrado y descifrado, contraseña incorrecta, selección de congregaciones, preservación de datos personales, validación del acta y rechazo de alteraciones, límite de 30 días mediante reloj simulado, bloqueo ante registros modificados, respaldo cifrado de constancias. La navegación Chromium fue bloqueada por el entorno de ejecución. Quedan pendientes las pruebas completas de interfaz y en dispositivos reales, envío manual y aceptación bilateral.

V1.4: navegación accesible de traspasos, selección explícita de entregar/recibir/estado, acceso a creación cuando no hay congregaciones, campos grandes y mensajes específicos. El protocolo de cifrado y formato V1.3 no cambia. Las constancias anteriores siguen siendo compatibles. Sin transcripción local compatible, se indica la alternativa de resumen manual.


## V1.5 BETA
Acta de recepción exportable como archivo TXT y registrable desde Estado de mis traspasos, sin volver a introducir la contraseña. Para traspasos nuevos se conservan los identificadores de congregación; el retiro comprueba el hash de la selección original, el plazo de 30 días desde el registro local y confirmación expresa. Los anteriores mantienen el procedimiento original de retiro. El acta contiene teléfono y metadatos, no plegarias; compartir en privado. No autentica identidades ni certifica la entrega. La entrega por WhatsApp sigue siendo manual. Solo datos ficticios.

## V1.6 BETA
Acceso a Traspaso pastoral antes de las congregaciones; instrucciones paso a paso; confirmación de aceptación destacada; eliminación del anuncio sobre futuros idiomas del canal de WhatsApp. Se mantienen intactos el cifrado, los formatos V1.3/V1.5, el plazo de 30 días, las constancias y la confirmación de borrado. No cambia la aplicación personal. La transcripción local en iPhone sigue pendiente.

Pruebas V1.6: validación de sintaxis y controles de interfaz en Chromium con sesión ficticia en memoria: acceso al traspaso, campos telefónicos, aceptación, invalidación al modificar teléfono y textos en los seis idiomas. La navegación del sitio fue bloqueada por el entorno; no se verificó el intercambio real entre dispositivos ni el almacenamiento persistente.


V1.8 BETA: identidad visible «PLEGARIAS PASTORES — Ancianos y pastores» y nombres de instalación en seis idiomas. Iconos y datos sin cambios.


## V1.8 BETA
Documentación institucional EM2027 Rev1 en seis idiomas, disponible en Configuración. Borradores de consulta; no se modifica el registro de actas pastorales ni se exige aceptación definitiva.

V1.9: identidad exterior Mis Plegarias+ y subtítulo pastoral en seis idiomas. La denominación oficial V.2 queda reservada al lanzamiento autorizado. Se conserva la documentación jurídica histórica como borrador pendiente de armonización nominal.


Configuración regional: seis complementos jurídicos Rev. 1, en borrador, con selección local de país y versiones disponibles en español y lengua de referencia. No constituye certificación jurídica.

### Música para el alma
Enlace voluntario al canal de YouTube del autor; sin archivos musicales incorporados ni carga automática. Requiere Internet.

### Llamados a la oración — V1.12 BETA
Agenda local opcional de tres o más horarios distintos, guía de alarmas manuales de iPhone y Android, y próximos horarios del día. No programa alarmas nativas ni insignias exteriores.
