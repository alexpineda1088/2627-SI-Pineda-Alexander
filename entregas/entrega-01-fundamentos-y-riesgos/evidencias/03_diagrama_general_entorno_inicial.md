# Diagrama general inicial

> Organización ficticia. Modelo académico: no representa ninguna red ni institución real. Todo el contenido es generado.

![Diagrama](diagrama_entorno_inicial.png)

```mermaid
flowchart TB
  NET((Internet)) --- RT[Router del proveedor ACT-08<br/>filtrado básico]
  NET --- PW[Portal web ACT-04]
  NET --- NB[Correo y aula virtual ACT-11 ACT-12]
  REP[Representantes] --- NET
  RT --- SW[Conmutadores LAN]
  RT --- WF[Wi-Fi única ACT-09]
  WF --- MOV[Estudiantes, docentes y móviles ACT-10]
  SW --- SRV[Servidor ACT-02 + BD académica ACT-03<br/>Cuarto ACT-14]
  SRV --- USB[Respaldo USB siempre conectado ACT-13]
  SW --- OF[Secretaría y Administración ACT-07]
  SW --- DECE[DECE ACT-06]
  SW --- LAB[Laboratorio ACT-01]
```

**Controles que no existen:** segundo factor, Wi-Fi separada, firewall dedicado, registro de eventos y copia fuera de línea. El router aporta solo filtrado básico.

Versión editable: [diagrama_entorno_inicial.drawio](diagrama_entorno_inicial.drawio)
