# Guion del video

Duración estimada: 5:30 a 130 palabras por minuto (717 palabras).

## Lámina 1: Portada (0:00 – 0:15)

**En pantalla:** diapositiva 1.

**Digo:** Hola. Este es el primer avance del proyecto de Seguridad Informática. Voy a presentar el caso, la forma en que clasifiqué sus activos, los riesgos que encontré y el tratamiento del más urgente.

## Lámina 2: El caso (0:15 – 0:45)

**En pantalla:** diapositiva 2.

**Digo:** El caso es la Unidad Educativa Nuevo Horizonte Andino. Es una institución ficticia: la creé para este trabajo y todos sus datos son inventados. Tiene unos seiscientos cincuenta estudiantes, treinta y ocho docentes y nueve personas administrativas. Usa un sistema académico en un servidor local, un portal web, correo y aula virtual. Para todo eso cuenta con una sola persona de tecnología a tiempo parcial.

## Lámina 3: Lo que más preocupa (0:45 – 1:13)

**En pantalla:** diapositiva 3.

**Digo:** La institución maneja datos de menores, información de salud del departamento de consejería estudiantil y registros de pago. Hay cuatro debilidades que se repiten en el análisis. La única copia de respaldo está en un disco conectado al servidor. No existe segundo factor de autenticación. En secretaría se comparten cuentas. Y hay una sola red Wi-Fi para estudiantes, docentes y oficinas.

## Lámina 4: Activos CID (1:13 – 1:45)

**En pantalla:** diapositiva 4.

**Digo:** Identifiqué catorce activos y califiqué cada uno de uno a tres en confidencialidad, integridad y disponibilidad. La suma define su criticidad. De los catorce, 9 resultaron críticos, 5 altos. Ninguno quedó en nivel medio o bajo, porque casi todos guardan o transportan información sensible. Por ejemplo, el servidor y la base de datos académica obtienen nueve puntos, porque concentran notas y matrículas y no hay un equipo de reserva.

## Lámina 5: Entorno actual (1:45 – 2:13)

**En pantalla:** diapositiva 5.

**Digo:** Este diagrama muestra el entorno actual como modelo académico. Internet llega por el router del proveedor, que solo ofrece un filtrado básico. Desde ahí salen la red cableada y la red inalámbrica. En la red cableada están el servidor, las oficinas, el departamento de consejería y el laboratorio. No hay firewall dedicado, ni registro de eventos, ni copia fuera de línea.

## Lámina 6: Estándares y controles (2:13 – 2:43)

**En pantalla:** diapositiva 6.

**Digo:** Para elegir los controles usé la norma ISO veintisiete mil dos, versión dos mil veintidós, y el marco de ciberseguridad del NIST, versión dos. Por ejemplo, el respaldo corresponde al control ocho punto trece. El segundo factor, al ocho punto cinco. El acceso según el rol, al cinco punto quince. La capacitación, al seis punto tres. Y separar la red Wi-Fi, al ocho punto veintidós.

## Lámina 7: Matriz de riesgos (2:43 – 3:24)

**En pantalla:** diapositiva 7.

**Digo:** En la matriz multipliqué la probabilidad por el impacto, ambos de uno a cinco. Obtuve catorce riesgos: 3 críticos, 7 altos y 4 moderados. Los críticos son el ransomware sobre el servidor, el robo de credenciales por phishing y la alteración de notas. Los ordené por nivel, por impacto sobre las personas y la operación, y por el esfuerzo que cuesta corregirlos. Por eso, algunos riesgos altos, como el router con su contraseña de fábrica o los expedientes de consejería, se atienden en el primer mes: corregirlos cuesta poco.

## Lámina 8: Riesgo R-01 (3:24 – 4:05)

**En pantalla:** diapositiva 8.

**Digo:** El riesgo prioritario que voy a explicar es el ransomware, un programa que cifra la información y pide un pago para devolverla. Puede entrar por un adjunto de correo o por una memoria USB. Le di una probabilidad de cuatro, porque hoy no hay filtrado ni capacitación, y un impacto de cinco, porque el disco de respaldo está conectado al mismo servidor y también podría quedar cifrado. El resultado es veinte, nivel crítico. En la práctica, la institución podría perder notas, matrículas y archivos, justo cuando más los necesita.

## Lámina 9: Tratamiento (4:05 – 4:49)

**En pantalla:** diapositiva 9.

**Digo:** El tratamiento es mitigar. La medida principal es el respaldo tres, dos, uno: tres copias de los datos, en dos medios distintos y una fuera del sitio. Al menos una debe estar desconectada o no permitir cambios, para que el ataque no la alcance. Además, cada mes se prueba la restauración, porque una copia que nunca se ha restaurado no garantiza nada. Se suman el antimalware y las actualizaciones, que reducen la probabilidad. El plazo es de cero a treinta días. Pagar un rescate no forma parte del plan, porque pagar no asegura recuperar los datos.

## Lámina 10: Plan y conclusiones (4:49 – 5:30)

**En pantalla:** diapositiva 10.

**Digo:** Para terminar, el plan tiene tres etapas. En el primer mes: respaldo, segundo factor, cuentas individuales, red Wi-Fi separada, permisos de consejería y configuración del router. De uno a tres meses: actualizaciones, portal, laboratorio, dispositivos móviles y nube. De tres a seis meses: energía y proveedor del aula virtual. La conclusión principal es que la institución necesita primero poder recuperar su información y saber quién accede a ella. Las valoraciones son mi juicio sobre un caso ficticio, y en una institución real habría que confirmarlas. Gracias por su atención.
