# Mi Presión

App web personal para registrar la presión arterial, marcar las tomas de remedios y armar un informe para el médico.

- Los datos se guardan solo en el teléfono (localStorage). No hay servidor ni cuentas.
- Se instala en la pantalla de inicio (PWA) y funciona sin internet.
- Recordatorios diarios a través del calendario del teléfono (archivo .ics).
- Carga con foto: toma la hora de los datos EXIF de la foto y, con una clave de API de Anthropic guardada en el teléfono, lee los números de la pantalla del tensiómetro con Claude.
- Copia de seguridad: exportar e importar un archivo JSON desde Ajustes.

Las categorías de presión son las de la American Heart Association (2017). No reemplaza la consulta médica.
