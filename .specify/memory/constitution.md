<!--
Informe de cambios para revisión. Retirar antes del commit.
Versión: 1.1.0 → 1.1.1.
Principio V. Idioma de desarrollo: se aclara el idioma del texto y de los nombres.
Secciones añadidas o eliminadas: ninguna. Pendientes: ninguno.
-->

# Constitución de Home PayTrail

## Principios

### I. Simplicidad

Elige la solución más sencilla que cumpla los requisitos de la primera versión.
Evita añadir pasos o componentes para necesidades futuras.

### II. Alcance definido

Implementa solo lo que figure en la especificación aprobada. Si surge una idea nueva,
anótala como propuesta y espera a que se apruebe y se incorpore a la especificación
antes de implementarla.

### III. Verificación sin conocimientos técnicos

Cada criterio de éxito debe indicar qué hacer en la aplicación y qué resultado observar.
Una persona sin conocimientos técnicos debe poder comprobarlo sin leer código.

### IV. Privacidad

Mantén las claves, las contraseñas y otros secretos fuera del código y del repositorio.
Cuando la aplicación los necesite, proporciónalos mediante una configuración privada.

### V. Idioma de desarrollo

Reserva el castellano exclusivamente para el contenido de las especificaciones de producto
(`spec.md`). Usa el inglés para el código, los comentarios, las pruebas, los mensajes de commit
y la documentación técnica. Nombra en inglés los archivos, las carpetas y las ramas de Git,
como en `specs/001-monthly-expenses/spec.md` y la rama `001-monthly-expenses`.

## Propósito del servicio

Home PayTrail permite a las personas del hogar hacer un seguimiento de sus financiaciones
y consultar en la web los gastos previstos para cada mes.

## Ejemplo de verificación

Si las únicas cuotas previstas para abril son de 30 € y 45 €, al consultar abril en la
aplicación debe aparecer un gasto total de 75 €.

## Gobernanza

Revisa los cinco principios al preparar cada plan y antes de dar por terminado el cambio.
El principio V sustituye la convención anterior de escribir toda la documentación en español.

Para modificar esta constitución, documenta la propuesta y su motivo. Una vez aprobada,
actualiza el texto, la versión y la fecha.

Aumenta la versión mayor si se elimina o redefine un principio, la menor si se añaden
reglas y la de parche si solo se aclara la redacción.

**Versión**: 1.1.1 | **Ratificación**: 2026-12-20 | **Última modificación**: 2026-12-20
