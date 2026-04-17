/**
 * VINCULA CCHEN 2025 — Creador automático de formulario
 * -------------------------------------------------------
 * Instrucciones:
 * 1. Ve a https://script.google.com y crea un nuevo proyecto.
 * 2. Borra el contenido que aparece por defecto.
 * 3. Pega todo este código y guarda (Ctrl+S).
 * 4. Haz clic en "Ejecutar" (▶) con la función crearFormulario seleccionada.
 * 5. Acepta los permisos que Google solicite.
 * 6. Al terminar, el formulario aparecerá en tu Google Drive.
 *    El enlace también se mostrará en el registro de ejecución (Ver > Registros).
 */

function crearFormulario() {

  // ── CONFIGURACIÓN ────────────────────────────────────────
  var TITULO     = "Vincula CCHEN 2025 — Selección de fecha de presentación";
  var DESCRIPCION =
    "División de Aplicaciones Nucleares · Departamento de Gestión de la Innovación\n\n" +
    "Estimado/a investigador/a, operador/a o especialista de la DIAN:\n\n" +
    "Con el fin de organizar el calendario del ciclo Vincula CCHEN 2025, le solicitamos " +
    "completar este formulario indicando su preferencia de fecha para la presentación de " +
    "su trabajo y el nombre tentativo de su charla.\n\n" +
    "📅  Plazo de respuesta: 8 de mayo de 2025\n" +
    "📧  Consultas: dian@cchen.cl";

  // ── FECHAS DISPONIBLES (27 miércoles, jun–dic 2025) ──────
  var FECHAS = [
    "Miércoles 4 de junio de 2025",
    "Miércoles 11 de junio de 2025",
    "Miércoles 18 de junio de 2025",
    "Miércoles 25 de junio de 2025",
    "Miércoles 2 de julio de 2025",
    "Miércoles 9 de julio de 2025",
    "Miércoles 16 de julio de 2025",
    "Miércoles 23 de julio de 2025",
    "Miércoles 30 de julio de 2025",
    "Miércoles 6 de agosto de 2025",
    "Miércoles 13 de agosto de 2025",
    "Miércoles 20 de agosto de 2025",
    "Miércoles 27 de agosto de 2025",
    "Miércoles 3 de septiembre de 2025",
    "Miércoles 10 de septiembre de 2025",
    "Miércoles 17 de septiembre de 2025",
    "Miércoles 24 de septiembre de 2025",
    "Miércoles 1 de octubre de 2025",
    "Miércoles 8 de octubre de 2025",
    "Miércoles 15 de octubre de 2025",
    "Miércoles 22 de octubre de 2025",
    "Miércoles 29 de octubre de 2025",
    "Miércoles 5 de noviembre de 2025",
    "Miércoles 12 de noviembre de 2025",
    "Miércoles 19 de noviembre de 2025",
    "Miércoles 26 de noviembre de 2025",
    "Miércoles 3 de diciembre de 2025"
  ];

  // ── CREAR EL FORMULARIO ───────────────────────────────────
  var form = FormApp.create(TITULO);
  form.setDescription(DESCRIPCION);
  form.setCollectEmail(false);
  form.setAllowResponseEdits(true);
  form.setShowLinkToRespondAgain(false);
  form.setConfirmationMessage(
    "¡Gracias! Hemos recibido tu selección. El equipo del DGIn se contactará contigo " +
    "para confirmar la fecha asignada. Consultas: dian@cchen.cl"
  );

  // ── SECCIÓN 1: DATOS DEL EXPOSITOR/A ─────────────────────
  form.addSectionHeaderItem()
    .setTitle("1. Datos del expositor/a")
    .setHelpText("Complete sus datos de identificación.");

  form.addTextItem()
    .setTitle("Nombre completo")
    .setRequired(true);

  form.addTextItem()
    .setTitle("Unidad / Centro de pertenencia")
    .setHelpText("Ej: CINAS, METS, CEFNEN, P²mc, CTNEV, RECH-1, PEC, DRTeC")
    .setRequired(true);

  form.addTextItem()
    .setTitle("Correo electrónico de contacto")
    .setRequired(true);

  // ── SECCIÓN 2: FECHA PREFERIDA ────────────────────────────
  form.addPageBreakItem()
    .setTitle("2. Selección de fecha preferida");

  form.addSectionHeaderItem()
    .setTitle("Fecha preferida")
    .setHelpText(
      "Seleccione la fecha en que prefiere realizar su presentación. " +
      "La asignación definitiva se confirmará según disponibilidad y orden de recepción. " +
      "Todas las sesiones son los miércoles a las 15:00 hrs. en modalidad presencial + Google Meet."
    );

  form.addListItem()
    .setTitle("¿Cuál es su fecha preferida?")
    .setChoiceValues(FECHAS)
    .setRequired(true);

  form.addListItem()
    .setTitle("¿Tiene una fecha alternativa?")
    .setHelpText("Opcional, pero nos ayuda a organizar mejor el calendario.")
    .setChoiceValues(["No tengo alternativa"].concat(FECHAS))
    .setRequired(false);

  // ── SECCIÓN 3: TÍTULO TENTATIVO ───────────────────────────
  form.addPageBreakItem()
    .setTitle("3. Nombre tentativo de la presentación");

  form.addSectionHeaderItem()
    .setTitle("Título de su charla")
    .setHelpText(
      "No es definitivo. Podrá ajustarlo hasta una semana antes de la fecha asignada. " +
      "Se usará para elaborar el afiche y la convocatoria dirigida a asistentes externos."
    );

  form.addTextItem()
    .setTitle("Título tentativo de su presentación")
    .setRequired(true);

  form.addParagraphTextItem()
    .setTitle("Descripción breve (máximo 3 líneas)")
    .setHelpText(
      "Describa en pocas palabras de qué tratará su presentación. " +
      "Esta información ayudará a preparar la convocatoria para pares científicos externos."
    )
    .setRequired(false);

  // ── SECCIÓN 4: INVESTIGADOR/A EXTERNO/A SUGERIDO/A ───────
  form.addPageBreakItem()
    .setTitle("4. ¿Conoce a un/a investigador/a externo/a que podría presentar?");

  form.addSectionHeaderItem()
    .setTitle("Sugerencia de expositor/a externo/a")
    .setHelpText(
      "Vincula CCHEN está abierto a expositores/as externos/as con grado de Magister o Doctor " +
      "en ejercicio activo. Si conoce a algún/a colega de otra institución cuyo trabajo sea " +
      "afín a las líneas de la DIAN, le invitamos a sugerirlo/a. El equipo del DGIn tomará " +
      "contacto para explorar su participación. Esta sección es completamente opcional."
    );

  form.addMultipleChoiceItem()
    .setTitle("¿Desea sugerir a un/a investigador/a externo/a?")
    .setChoiceValues(["Sí, tengo una sugerencia", "No por el momento"])
    .setRequired(false);

  form.addTextItem()
    .setTitle("Nombre completo del/la investigador/a sugerido/a")
    .setRequired(false);

  form.addTextItem()
    .setTitle("Institución y cargo")
    .setRequired(false);

  form.addTextItem()
    .setTitle("Correo electrónico de contacto del/la investigador/a sugerido/a")
    .setRequired(false);

  form.addTextItem()
    .setTitle("Área temática o línea de investigación")
    .setHelpText("Ej: radiofármacos, física de plasmas, sostenibilidad ambiental…")
    .setRequired(false);

  form.addParagraphTextItem()
    .setTitle("¿Desea sugerir a más de un/a colega? Indique sus datos aquí")
    .setHelpText("Nombre, institución y correo de cada persona adicional.")
    .setRequired(false);

  // ── RESULTADO ─────────────────────────────────────────────
  var url = form.getPublishedUrl();
  var editUrl = form.getEditUrl();

  Logger.log("✅ Formulario creado exitosamente.");
  Logger.log("🔗 Enlace para responder (comparte este): " + url);
  Logger.log("✏️  Enlace de edición (solo para ti): " + editUrl);

  // Muestra un mensaje emergente en el editor
  var ui = SpreadsheetApp.getUi ? SpreadsheetApp.getUi() : null;
  Browser.msgBox(
    "✅ Formulario creado",
    "Enlace para compartir:\n" + url + "\n\nTambién lo encontrarás en tu Google Drive.",
    Browser.Buttons.OK
  );
}
