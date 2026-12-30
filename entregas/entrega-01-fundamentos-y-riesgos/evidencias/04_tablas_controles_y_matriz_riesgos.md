# Controles, matriz de riesgos y priorización

> Organización ficticia. Modelo académico: no representa ninguna red ni institución real.

## 1. Tabla relacional

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002 / CIS) | NIST CSF 2.0 | Origen |
|---|---|---|---|---|---|---|
| ACT-02 | Ransomware | Respaldo conectado | Pérdida de información y parálisis | 27002 8.13, 8.7 / CIS 11.2, 11.4 | PR.DS-11 | Generado |
| ACT-05 | Phishing | Sin segundo factor | Suplantación de cuentas | 27002 8.5, 6.3 / CIS 6.3, 14.2 | PR.AA-03, PR.AT-01 | Generado |
| ACT-03 | Alteración de notas | Cuentas compartidas | Pérdida de integridad | 27002 5.15, 8.15 / CIS 5.4, 8.2 | PR.AA-05, PR.PS-04 | Generado |
| ACT-04 | Ataque web | Portal sin parches | Fuga de datos | 27002 8.8, 8.26 / CIS 7.4 | PR.PS-02 | Generado |
| ACT-06 | Divulgación | Carpeta abierta | Daño a menores y sanción | 27002 5.34, 8.3 / CIS 3.3 | PR.AA-05 | Generado |
| ACT-09 | Interceptación Wi-Fi | Red única | Acceso a la red interna | 27002 8.20, 8.22 | PR.IR-01 | Generado |
| ACT-08 | Intrusión | Credenciales de fábrica | Control del tráfico | 27002 8.9 / CIS 4.7 | PR.PS-01 | Generado |

## 1.1 Justificación de controles prioritarios

| Riesgo | Control elegido | Por qué este |
|---|---|---|
| R-01 Ransomware | Copia desconectada y probada (8.13) | Un antivirus solo reduce la probabilidad. La copia aislada permite recuperar aunque el ataque tenga éxito. Cuesta un segundo disco y unas horas al mes. |
| R-02 Phishing | Segundo factor (8.5) y capacitación (6.3) | Exigir contraseñas más largas no sirve si la persona la entrega. El segundo factor con aplicación suele venir incluido en el correo en la nube. |
| R-03 Alteración de notas | Cuentas por persona (5.15) y bitácora (8.15) | Sin cuentas individuales la bitácora no identifica a nadie. El esfuerzo es de configuración, no de compra. |

## 1.2 Medidas físicas y lógicas

| Tipo | Medida | ISO 27002 | NIST CSF 2.0 |
|---|---|---|---|
| Física | Control de acceso físico: cuarto del servidor con llave y registro de ingreso | 7.2 | PR.AA-06 |
| Física | Protección de equipos: UPS probado y protección eléctrica | 7.8, 7.11 | PR.IR-02 |
| Lógica | Copias de seguridad 3-2-1 con una copia desconectada | 8.13 | PR.DS-11 |
| Lógica | Antivirus o EDR en servidor y computadoras | 8.7 | DE.CM-09 |
| Lógica | Actualización de sistemas con calendario mensual | 8.8 | PR.PS-02 |
| Lógica | Gestión de contraseñas y segundo factor | 5.17, 8.5 | PR.AA-01, PR.AA-03 |
| Organizativa | Políticas de usuarios: cuentas individuales, roles y bajas | 5.15, 5.18 | PR.AA-05 |
| Lógica | Registro de eventos y de cambios de calificaciones | 8.15 | PR.PS-04 |
| Lógica | Segmentación de red: estudiantes separados de oficinas | 8.22 | PR.IR-01 |
| Lógica | Cifrado de expedientes, portátiles y conexión del portal | 8.24 | PR.DS-01, PR.DS-02 |

## 1.3 Políticas internas propuestas

| Política | Regla principal |
|---|---|
| Control de acceso | Una cuenta por persona, acceso según rol y baja el día de salida |
| Contraseñas | Claves únicas, sin compartir, con segundo factor en correo y portal |
| Respaldo | Copia diaria, una desconectada y restauración probada cada mes |
| Uso aceptable | Reglas para USB, instalación de programas y dispositivos personales |
| Incidentes | Avisar de inmediato al encargado de TI y al Rectorado, y registrar lo ocurrido |

## 2. Amenazas

| Amenaza | Origen | En la organización | Riesgos |
|---|---|---|---|
| Malware | Externa | Adjuntos y memorias USB | R-01, R-08 |
| Phishing | Externa | Correos que piden contraseñas | R-02 |
| Accesos no autorizados | Interna y externa | Estudiantes en la red o cuentas compartidas | R-03, R-05 |
| Pérdida de información | Interna | Daño del servidor o del disco | R-01, R-11 |
| Robo de credenciales | Externa | Claves reutilizadas o anotadas | R-02 |
| Ingeniería social | Externa | Llamadas que suplantan a un representante o proveedor | R-02, R-06 |
| Errores humanos | Interna | Enlaces públicos o borrado accidental | R-12, R-09 |
| Fallas de configuración | Interna | Router de fábrica y permisos amplios | R-14, R-06 |
| Ataques a servicios web | Externa | Control de acceso roto en el portal | R-04 |
| Ataques a bases de datos | Externa | Inyección SQL desde el portal | R-04 |
| Interceptación en redes inalámbricas | Externa | Clave Wi-Fi compartida | R-05 |

## Perfiles de atacantes

| Perfil | Motivación | Ejemplo |
|---|---|---|
| Interno negligente | Error o descuido | Docente que comparte un enlace público |
| Interno malintencionado | Obtener ventaja o represalia | Persona que intenta cambiar notas |
| Externo | Acceder sin permiso | Intruso desde la calle en el Wi-Fi |
| Ciberdelincuente | Dinero | Campaña de ransomware o phishing |
| Bot automatizado | Explotar equipos expuestos | Pruebas masivas contra router y portal |
| Competidor desleal | Captar familias | Uso de datos de contacto filtrados (poco probable) |
| Oportunista | Aprovechar un descuido | Quien halla un portátil o una sesión abierta |

## 3. Matriz de riesgos 5×5

P e I de 1 a 5. NR = P×I. Crítico 16-25, Alto 10-15, Moderado 5-9, Bajo 1-4.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
|---|---|---|---|---|---|---|---|---|---|---|
| R-01 | ACT-02 | Ransomware cifra el servidor y el respaldo | Único respaldo en USB siempre conectado; sin prueba de restauración | 4 | 5 | 20 | Crítico | Mitigar: respaldo 3-2-1 con copia desconectada y prueba de restauración; antimalware | 0-30 días | Generado / juicio |
| R-02 | ACT-05 | Phishing y robo de credenciales | Sin segundo factor; sin capacitación | 5 | 4 | 20 | Crítico | Mitigar: MFA en correo y portal; capacitación breve | 0-30 días | Generado / juicio |
| R-03 | ACT-03 | Alteración no autorizada de notas | Cuentas compartidas en secretaría; sin registro de cambios | 4 | 4 | 16 | Crítico | Mitigar: cuentas individuales, roles y bitácora de cambios | 0-30 días | Generado / juicio |
| R-04 | ACT-04 | Ataque web (inyección SQL o control de acceso roto) | Portal sin actualizaciones ni revisión de seguridad | 3 | 5 | 15 | Alto | Mitigar: actualizar, exigir parches al proveedor, HTTPS; revisión en la Entrega 02 | 1-3 meses | Generado / juicio |
| R-05 | ACT-09 | Acceso no autorizado e interceptación por Wi-Fi | Red única con clave compartida para estudiantes y oficinas | 4 | 3 | 12 | Alto | Mitigar: separar red de invitados/estudiantes y cambiar la clave | 0-30 días | Generado / juicio |
| R-06 | ACT-06 | Divulgación de expedientes del DECE | Carpeta compartida sin restricción por rol | 3 | 5 | 15 | Alto | Mitigar: acceso solo para DECE y cifrado | 0-30 días | Generado / juicio |
| R-07 | ACT-02 | Explotación de software sin parches | Sistema operativo y servicios sin calendario de actualización | 3 | 4 | 12 | Alto | Mitigar: calendario mensual de parches y retiro de servicios sin uso | 1-3 meses | Generado / juicio |
| R-08 | ACT-01 | Malware por memorias USB y software no autorizado | Usuarios del laboratorio con permisos de administrador | 4 | 3 | 12 | Alto | Mitigar: cuentas sin privilegios, antimalware, bloqueo de autoejecución | 1-3 meses | Generado / juicio |
| R-09 | ACT-07 | Fraude o error en registros de pensiones | Una sola persona registra y concilia; hoja de cálculo sin control | 2 | 4 | 8 | Moderado | Mitigar: conciliación por una segunda persona y control de versiones | 1-3 meses | Generado / juicio |
| R-10 | ACT-10 | Pérdida o robo de dispositivo personal | Sin bloqueo obligatorio ni reglas de uso | 3 | 3 | 9 | Moderado | Mitigar: política de uso, bloqueo de pantalla y cifrado | 1-3 meses | Generado / juicio |
| R-11 | ACT-14 | Corte de energía o daño físico | UPS sin pruebas; cuarto sin control de acceso | 3 | 3 | 9 | Moderado | Mitigar: cerrar con llave, probar UPS y apagado ordenado | 3-6 meses | Generado / juicio |
| R-12 | ACT-11 | Exposición por enlaces públicos en la nube | Compartición sin revisión; cuentas de exempleados activas | 3 | 4 | 12 | Alto | Mitigar: restringir enlaces externos y dar de baja cuentas | 1-3 meses | Generado / juicio |
| R-13 | ACT-12 | Caída o incidente del proveedor del aula virtual | Sin plan alterno ni cláusulas de seguridad revisadas | 2 | 3 | 6 | Moderado | Transferir y aceptar: revisar contrato y exportar notas cada periodo | 3-6 meses | Generado / juicio |
| R-14 | ACT-08 | Intrusión por configuración por defecto del router | Contraseña de fábrica y administración remota sin revisar | 3 | 4 | 12 | Alto | Mitigar: cambiar credenciales, desactivar gestión remota y actualizar | 0-30 días | Generado / juicio |

### Justificación de P e I

| ID | Justificación |
|---|---|
| R-01 | P: llega por adjuntos o USB y no hay filtrado. I: se pierden sistema, archivos y la única copia |
| R-02 | P: el correo es público y nadie ha sido capacitado. I: acceso a notas y correo |
| R-03 | P: hay incentivo en cierres de periodo y no se sabe quién cambia. I: afecta promoción y confianza |
| R-04 | P: está expuesto a Internet, pero requiere un atacante que lo pruebe. I: fuga masiva de datos de menores |
| R-05 | P: la clave circula entre estudiantes. I: permite llegar a equipos internos |
| R-06 | P: depende de un error o curiosidad interna. I: daño a menores y sanciones por datos personales |
| R-07 | P: requiere acceso a la red o exposición. I: compromete el servidor |
| R-08 | P: uso diario de USB por estudiantes. I: afecta clases y puede propagarse |
| R-09 | P: poco frecuente. I: pérdida económica y reclamos |
| R-10 | P: los equipos salen a diario. I: expone listas y notas de algunos cursos |
| R-11 | P: cortes ocasionales. I: interrupción de horas |
| R-12 | P: error habitual al compartir. I: documentos con datos personales |
| R-13 | P: poco frecuente. I: retrasa actividades, hay clases presenciales |
| R-14 | P: búsquedas automatizadas de equipos expuestos. I: control del tráfico de la red |

### Mapa de calor

![Mapa de calor](mapa_de_calor.png)

## 4. Priorización

Se ordena por nivel de riesgo (P×I). En empate va primero el de mayor impacto y, para programar los plazos, se consideran el efecto sobre menores y la operación, y el costo y esfuerzo del control. R-01 y R-02 (20) van primero: el ransomware puede eliminar a la vez el sistema y su única copia, y el phishing es la puerta de entrada más probable. R-03 (16) sigue porque daña la integridad de las notas y se corrige sin compras. R-06 y R-14 tienen nivel Alto pero entran en los primeros 30 días porque son baratos de corregir; R-05 entra en el mismo plazo por la misma razón. R-04 (15) pasa a 1-3 meses porque depende del proveedor del portal.

| Gestión | Riesgos | Cómo |
|---|---|---|
| Atención inmediata (nivel crítico) | R-01, R-02, R-03 | Corregir en 0-30 días |
| Preventivos | R-04, R-05, R-06, R-07, R-08, R-10, R-12, R-14 | Parches, permisos, segmentación, configuración |
| Correctivos | R-01, R-11, R-13 | Restaurar copias, energía de respaldo, exportación de notas |
| De monitoreo | R-02, R-03, R-09 | Alertas de inicio de sesión, bitácora de cambios y conciliación |

| Horizonte | Riesgos | Acciones |
|---|---|---|
| 0-30 días | R-01, R-02, R-03, R-05, R-06, R-14 | Copia desconectada, MFA, cuentas individuales, Wi-Fi separada, permisos DECE, router |
| 1-3 meses | R-04, R-07, R-08, R-09, R-10, R-12 | Parches, portal, equipos del laboratorio, conciliación, móviles, nube |
| 3-6 meses | R-11, R-13 | UPS y cuarto del servidor, contrato del aula virtual |
