## Contexto
Cada año, toneladas de ropa en buen estado terminan en la basura o almacenadas sin uso, mientras que múltiples comunidades y fundaciones sociales enfrentan dificultades para recibir y gestionar donaciones. Esta desconexión entre la oferta (personas con ropa disponible para donar) y la demanda (organizaciones y beneficiarios que la necesitan) genera ineficiencias, pérdida de recursos y una baja confianza en los procesos de donación tradicionales.

Con el fin de responder a esta problemática, nuestro equipo ha desarrollado un prototipo de aplicación móvil nativa, abordado desde dos enfoques tecnológicos complementarios:
- Implementación en Android (Java/Kotlin): tres integrantes del grupo se enfocaron en la construcción de vistas y funcionalidades en entorno Android nativo, garantizando compatibilidad con la mayoría de dispositivos y explorando el desarrollo tradicional.
- Implementación en Flutter: dos integrantes del grupo trabajaron en la versión multiplataforma, construyendo las vistas y flujos en Flutter con el fin de demostrar la versatilidad de este framework para generar prototipos funcionales en menor tiempo.

## 1. Valor de la solución. 
Nuestra aplicación móvil de donaciones de ropa aporta valor tanto a donantes, como a fundaciones y a la sociedad en general al facilitar la conexión entre excedentes de ropa y comunidades vulnerables.

### Propuesta de valor
* Para donantes: permite donar de forma rápida, confiable y personalizada, liberando espacio en casa y viendo el impacto social de sus aportes.
* Para fundaciones: simplifica la recepción y clasificación de donaciones, visibiliza campañas y les da herramientas digitales para gestionar voluntarios.
* Para la sociedad: promueve la economía circular, evita el desperdicio y ayuda a comunidades que realmente lo necesitan.

### Smart Features
* Mapa con filtros (FS3): permite encontrar puntos de donación cercanos según causa, accesibilidad y horario → genera conveniencia y precisión.
* Dashboard de impacto (FS7): motiva al usuario al mostrar métricas de su contribución (número de prendas, beneficiarios, etc.) → fomenta la fidelización.
* Notificaciones de campañas (FS4): mantiene a los donantes informados sobre necesidades urgentes → aumenta la participación activa.
* Etiquetado de donaciones (FS9): facilita la clasificación automática → mejora la logística y asegura que la ropa llegue a quien más la necesita.

### CAS Features
* Cloud: almacenamiento en la nube para centralizar información de donaciones y disponibilidad en tiempo real.
* Analytics: métricas de impacto personal y global en el dashboard → fomenta transparencia y confianza.
* Social: conexión con campañas, voluntariado y alianzas con marcas → impulsa la colaboración y el alcance.

## 2. UI/UX aplicado en prototipo nativo.

El prototipo fue implementado en Android y Flutter como aplicación nativa y cumple con los principios de diseño:

**Paleta de colores y diseño**
* 	Primario: #003137
* 	Secundario: #6F9AA0
* 	Fondo: #AFC7CA
* 	Tipografía: Montserrat (Google Fonts).
* 	Estilo: minimalista y moderno, con navegación clara mediante BottomNavigationBar.

**Vistas implementadas**

Cada integrante del grupo implementó al menos dos vistas. En total se presentan más de 10 vistas nativas:
1. Mapa con filtros (FS3)
   *       Google Maps integrado.
   *       Filtros dinámicos por causa, accesibilidad y horario.
2. Dashboard de impacto (FS7)
   * 	Tarjetas con métricas.
   * 	Gráficas representando número de donaciones, campañas apoyadas y beneficiarios.
3. Notificaciones de campañas (FS4)
   * 	Lista de campañas activas.
   * 	Posibilidad de acceder a más información.
4. Etiquetado de donación (FS9)
   * 	Campo de texto y chips para clasificar prendas.
   * 	Se almacenan etiquetas seleccionadas.
5. Pantalla de bienvenida/login (opcional)
   * 	Refuerza el flujo de usuario y da inicio al journey de donación.





Cada integrante del grupo implementó al menos dos vistas. En total se presentan más de 10 vistas nativas:
1. Mapa con filtros (FS3)
   *       Google Maps integrado.
   *       Filtros dinámicos por causa, accesibilidad y horario.
2. Dashboard de impacto (FS7)
   * 	Tarjetas con métricas.
   * 	Gráficas representando número de donaciones, campañas apoyadas y beneficiarios.
3. Notificaciones de campañas (FS4)
   * 	Lista de campañas activas.
   * 	Posibilidad de acceder a más información.
4. Etiquetado de donación (FS9)
   * 	Campo de texto y chips para clasificar prendas.
   * 	Se almacenan etiquetas seleccionadas.
5. Pantalla de bienvenida/login (opcional)
   * 	Refuerza el flujo de usuario y da inicio al journey de donación.

