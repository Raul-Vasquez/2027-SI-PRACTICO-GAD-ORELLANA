---
marp: true
size: 16:9
paginate: true
style: |
  :root { --ink:#142238; --muted:#607086; --paper:#f4f7fa; --white:#fff; --teal:#087f8c; --mint:#dff4ef; --amber:#f2b84b; --coral:#df6b55; --line:#dce4ec; --navy:#10243a; }
  section { box-sizing:border-box; width:1280px; height:720px; padding:56px 68px; background:var(--paper); color:var(--ink); font-family:"Aptos","Arial",sans-serif; font-size:24px; }
  h1 { margin:0 0 18px; color:var(--navy); font-size:46px; letter-spacing:-1.3px; }
  h2 { margin:0 0 10px; font-size:26px; }
  p { color:var(--muted); line-height:1.35; }
  .cover { background:var(--navy); color:#fff; }
  .cover h1 { color:#fff; font-size:58px; max-width:650px; }
  .cover p { color:#c8d6e4; }
  .eyebrow { color:var(--teal); font-weight:700; font-size:16px; letter-spacing:2px; text-transform:uppercase; }
  .cover .eyebrow { color:#63d2c1; }
  .sub { font-size:21px; }
  .row { display:flex; gap:18px; align-items:stretch; }
  .card { background:var(--white); border:1px solid var(--line); border-radius:18px; padding:22px 24px; box-shadow:0 8px 20px #1422380a; }
  .card h2 { color:var(--navy); }
  .card p,.small { font-size:18px; line-height:1.35; }
  .grow { flex:1; }
  .metric { font-size:52px; font-weight:800; color:var(--teal); line-height:1; }
  .tag { display:inline-block; padding:7px 12px; border-radius:999px; background:var(--mint); color:#075d66; font-size:16px; font-weight:700; }
  .amber { background:#fff1d2; color:#7a5411; }
  .coral { background:#fae3de; color:#903d31; }
  .foot { position:absolute; bottom:24px; left:68px; color:#8391a2; font-size:14px; }
  .cover .foot { color:#9fb0c2; }
  .two { display:grid; grid-template-columns:1fr 1fr; gap:18px; }
  .three { display:grid; grid-template-columns:repeat(3,1fr); gap:18px; }
  .mini { font-size:16px; color:var(--muted); }
  table { width:100%; border-collapse:collapse; font-size:17px; }
  th { text-align:left; color:var(--teal); border-bottom:2px solid var(--line); padding:10px; }
  td { border-bottom:1px solid var(--line); padding:10px; }
  section.cover svg { position:absolute; right:40px; top:130px; width:420px; }
---

<!-- _class: cover -->
<p class="eyebrow">Seguridad informática · Guía de prácticas 01</p>
<h1>Fundamentos,<br>activos y riesgos</h1>
<p class="sub">GAD Municipal Francisco de Orellana</p>
<p><span class="tag">Entrega académica · Secciones 1–3</span></p>
<svg viewBox="0 0 420 340" role="img" aria-label="Ilustración vectorial de seguridad y datos">
  <circle cx="210" cy="170" r="132" fill="#183752" stroke="#31516c" stroke-width="2"/>
  <circle cx="210" cy="170" r="98" fill="none" stroke="#63d2c1" stroke-width="3" stroke-dasharray="4 10"/>
  <path d="M210 78 L275 101 V158 C275 207 245 243 210 260 C175 243 145 207 145 158 V101 Z" fill="#087f8c"/>
  <path d="M210 99 L257 116 V158 C257 194 236 221 210 236 C184 221 163 194 163 158 V116 Z" fill="#dff4ef"/>
  <path d="M188 163 l16 17 33-38" fill="none" stroke="#087f8c" stroke-width="9" stroke-linecap="round" stroke-linejoin="round"/>
  <circle cx="74" cy="106" r="12" fill="#f2b84b"/><circle cx="343" cy="134" r="9" fill="#df6b55"/>
  <circle cx="91" cy="260" r="8" fill="#63d2c1"/><circle cx="326" cy="250" r="13" fill="#f2b84b"/>
  <path d="M86 108 L145 130 M276 137 L334 135 M99 255 L150 220 M275 224 L320 248" stroke="#6b8aa3" stroke-width="2"/>
</svg>
<p class="foot">Fuentes públicas y supuestos académicos claramente diferenciados · 2026</p>

---

<p class="eyebrow">01 · Alcance y método</p>
<h1>Un caso real, tratado con límites claros</h1>
<div class="three">
  <article class="card grow"><span class="tag">Público verificado</span><h2>Fuentes oficiales</h2><p>Portal municipal, LOTAIP, misión institucional, organigrama y catálogo de servicios.</p></article>
  <article class="card grow"><span class="tag amber">Modelo académico</span><h2>Datos construidos</h2><p>Activos, configuraciones internas, arquitectura y valoraciones de riesgo no publicadas.</p></article>
  <article class="card grow"><span class="tag coral">Límite ético</span><h2>Sin pruebas reales</h2><p>No se realizaron escaneos, autenticaciones, pruebas de vulnerabilidad ni acceso interno.</p></article>
</div>
<p class="foot">El análisis describe información pública; no atribuye controles ni fallas técnicas al municipio.</p>

---

<p class="eyebrow">02 · Contexto institucional</p>
<h1>Qué permiten afirmar las fuentes</h1>
<div class="row">
  <article class="card grow"><span class="metric">01</span><h2>Transparencia</h2><p>El portal LOTAIP organiza publicaciones por períodos y literales.</p></article>
  <article class="card grow"><span class="metric">02</span><h2>Servicios</h2><p>Se publican trámites, formularios, requisitos y canales de atención.</p></article>
  <article class="card grow"><span class="metric">03</span><h2>Gestión</h2><p>La información institucional presenta áreas y funciones municipales.</p></article>
</div>
<p class="mini">La existencia de un servicio público no revela las aplicaciones, bases de datos ni infraestructura que lo soportan.</p>
<p class="foot">Base documental: orellana.gob.ec · LOTAIP y publicaciones institucionales</p>

---

<p class="eyebrow">03 · Activos y clasificación CID</p>
<h1>Trece activos funcionales priorizados</h1>
<div class="row">
  <article class="card grow"><span class="metric">09</span><p>Críticos<br><span class="mini">CIA total 8–9</span></p></article>
  <article class="card grow"><span class="metric" style="color:#c28413">04</span><p>Altos<br><span class="mini">CIA total 6–7</span></p></article>
  <article class="card grow"><span class="metric" style="color:#607086">00</span><p>Medios / bajos<br><span class="mini">CIA total 3–5</span></p></article>
</div>
<div class="two" style="margin-top:18px">
  <article class="card"><h2>Prioridad de información</h2><p>Publicaciones LOTAIP · resoluciones · datos potenciales de trámites.</p></article>
  <article class="card"><h2>Prioridad tecnológica</h2><p>Cuentas · aplicaciones y bases de datos · respaldos · servicios en nube.</p></article>
</div>
<p class="foot">C, I y D se califican de 1 a 3; los activos internos son supuestos y no un inventario institucional.</p>

---

<p class="eyebrow">04 · Arquitectura funcional</p>
<h1>Modelo inicial — no es la red real</h1>
<svg viewBox="0 0 1120 420" width="100%" role="img" aria-label="Diagrama vectorial de arquitectura académica">
  <defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#73869a"/></marker></defs>
  <g font-family="Arial" text-anchor="middle">
    <g fill="#fff" stroke="#dce4ec" stroke-width="2">
      <rect x="8" y="165" width="145" height="86" rx="18"/><rect x="190" y="165" width="135" height="86" rx="18"/>
      <rect x="390" y="45" width="160" height="78" rx="18"/><rect x="390" y="165" width="160" height="86" rx="18"/>
      <rect x="390" y="305" width="160" height="78" rx="18"/><rect x="610" y="305" width="180" height="78" rx="18"/>
      <rect x="825" y="165" width="170" height="86" rx="18"/><rect x="1015" y="45" width="100" height="78" rx="18"/>
      <rect x="1015" y="285" width="100" height="78" rx="18"/>
    </g>
    <g fill="#dff4ef" stroke="#087f8c"><rect x="390" y="45" width="160" height="78" rx="18"/><rect x="390" y="165" width="160" height="86" rx="18"/></g>
    <g fill="#fae3de" stroke="#df6b55"><rect x="610" y="305" width="180" height="78" rx="18"/></g>
    <g fill="#142238" font-size="18" font-weight="700">
      <text x="80" y="199">Ciudadanía</text><text x="80" y="225">y áreas</text>
      <text x="257" y="199">Internet</text><text x="257" y="225">público</text>
      <text x="470" y="78">Portal web</text><text x="470" y="103">Público verificado</text>
      <text x="470" y="202">Trámites</text><text x="470" y="228">Sistema no confirmado</text>
      <text x="470" y="337">LAN / Wi-Fi</text><text x="470" y="362">Supuesto académico</text>
      <text x="700" y="337">Firewall / MFA</text><text x="700" y="362">No confirmados</text>
      <text x="910" y="199">Servidores / apps</text><text x="910" y="225">Supuesto académico</text>
      <text x="1065" y="78">Bases</text><text x="1065" y="103">No conf.</text>
      <text x="1065" y="318">Backups</text><text x="1065" y="343">No publ.</text>
    </g>
    <g fill="none" stroke="#73869a" stroke-width="3" marker-end="url(#arrow)">
      <path d="M153 208 H185"/><path d="M325 190 C350 190 356 84 385 84"/>
      <path d="M325 220 C350 220 355 208 385 208"/>
      <path d="M550 84 C680 84 690 150 820 190"/><path d="M550 208 H820"/>
      <path d="M550 344 H605"/><path d="M790 344 C812 344 800 238 820 220"/>
      <path d="M995 184 C1012 165 1015 112 1020 112"/><path d="M995 232 C1012 250 1015 303 1020 303"/>
    </g>
  </g>
</svg>
<p><span class="tag">Verde: público</span> <span class="tag amber">Ámbar: supuesto</span> <span class="tag coral">Coral: control no confirmado</span></p>
<p class="foot">Modelo académico, no representa la red real. Controles de red y acceso pendientes de confirmación.</p>

---

<p class="eyebrow">05 · Fundamentos y estándares</p>
<h1>De principios a controles medibles</h1>
<div class="two">
  <article class="card"><h2>Tríada de seguridad</h2><p><b>Confidencialidad</b> · limitar acceso a expedientes.<br><b>Integridad</b> · revisar y versionar publicaciones.<br><b>Disponibilidad</b> · restaurar trámites y servicios.</p></article>
  <article class="card"><h2>Controles de gestión</h2><p>Autenticación · autorización · trazabilidad · no repudio · continuidad.</p></article>
</div>
<div class="three" style="margin-top:18px">
  <article class="card"><span class="tag">ISO</span><p class="small">27001: SGSI y riesgos<br>27002: catálogo de controles</p></article>
  <article class="card"><span class="tag">NIST</span><p class="small">CSF 2.0: Govern · Identify · Protect · Detect · Respond · Recover</p></article>
  <article class="card"><span class="tag">CIS / Ecuador</span><p class="small">CIS IG1 · EGSI · LOPDP · LOTAIP</p></article>
</div>
<p class="foot">Marco académico de referencia; no implica certificación ni declaración de cumplimiento institucional.</p>

---

<p class="eyebrow">06 · Evaluación de riesgos</p>
<h1>Priorización cualitativa P × I</h1>
<div class="row">
  <div class="card" style="width:590px">
    <p class="mini">Impacto ↑ · Probabilidad →</p>
    <table>
      <tr><th>I\P</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th></tr>
      <tr><th>5</th><td>5</td><td>10</td><td>15</td><td style="background:#df6b55;color:white"><b>20<br>R-01/02</b></td><td>25</td></tr>
      <tr><th>4</th><td>4</td><td>8</td><td style="background:#f2b84b">12</td><td>16</td><td>20</td></tr>
      <tr><th>3</th><td>3</td><td>6</td><td>9</td><td>12</td><td>15</td></tr>
      <tr><th>2</th><td>2</td><td>4</td><td>6</td><td>8</td><td>10</td></tr>
      <tr><th>1</th><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr>
    </table>
  </div>
  <div class="card grow"><span class="tag coral">R-01 · 20</span><h2>Phishing y toma de cuenta</h2><p>Probabilidad 4 × impacto 5. Riesgo crítico en el escenario académico.</p><hr><span class="tag amber">R-02 · 20</span><p>Ransomware también aparece como crítico; la valoración debe validarse con información autorizada.</p></div>
</div>
<p class="foot">Crítico 16–25 · Alto 10–15 · Moderado 5–9 · Bajo 1–4</p>

---

<p class="eyebrow">07 · Tratamiento prioritario</p>
<h1>Cerrar brechas con medidas proporcionales</h1>
<div class="three">
  <article class="card"><span class="tag coral">Identidad</span><h2>MFA + recuperación</h2><p>Reduce la probabilidad de toma de cuenta. Bajo costo frente a reemplazar plataformas.</p></article>
  <article class="card"><span class="tag amber">Continuidad</span><h2>Copias 3-2-1</h2><p>Pruebas de restauración verifican que el respaldo realmente permite recuperarse.</p></article>
  <article class="card"><span class="tag">Integridad</span><h2>Doble revisión</h2><p>Aprobación y versionado reducen errores o alteraciones en publicaciones públicas.</p></article>
</div>
<div class="two" style="margin-top:18px">
  <article class="card"><h2>Protección de datos</h2><p>RBAC · cifrado · minimización · revisión de autorizaciones.</p></article>
  <article class="card"><h2>Operación segura</h2><p>Capacitación · registros · segmentación diseñada y validada en laboratorio.</p></article>
</div>
<p class="foot">Riesgo elegido para exposición oral: R-01 (phishing). R-02 se conserva en la matriz como segundo crítico.</p>

---

<p class="eyebrow">08 · Hoja de ruta</p>
<h1>Implementación gradual y verificable</h1>
<div class="three">
  <article class="card"><span class="tag coral">0–30 días</span><h2>Reducir exposición</h2><p>MFA · revisión de cuentas · respaldo inicial · prueba de restauración · capacitación.</p></article>
  <article class="card"><span class="tag amber">1–3 meses</span><h2>Ordenar controles</h2><p>Roles mínimos · revisión de publicaciones · registros centralizados · baseline.</p></article>
  <article class="card"><span class="tag">3–6 meses</span><h2>Mejorar resiliencia</h2><p>Segmentación diseñada · continuidad · revisión de proveedores · gestión móvil.</p></article>
</div>
<p class="mini">Cada acción requiere responsable, evidencia y autorización institucional antes de ejecutarse.</p>
<p class="foot">La secuencia es propuesta académica; no describe un plan aprobado por el GADMFO.</p>

---

<p class="eyebrow">09 · Conclusiones</p>
<h1>Una línea base segura para continuar</h1>
<div class="two">
  <article class="card"><h2>Hallazgo principal</h2><p>Las fuentes públicas orientan el análisis funcional, pero no permiten afirmar cómo está construida la infraestructura interna.</p></article>
  <article class="card"><h2>Decisión de seguridad</h2><p>Transparencia, integridad y privacidad deben tratarse juntas: publicar lo que corresponde y proteger lo que no es público.</p></article>
</div>
<div class="row" style="margin-top:18px">
  <article class="card grow"><span class="metric">01</span><p>Proteger identidades</p></article>
  <article class="card grow"><span class="metric">02</span><p>Probar recuperación</p></article>
  <article class="card grow"><span class="metric">03</span><p>Validar en entornos autorizados</p></article>
</div>
<p class="foot">Siguiente etapa: seguridad web en laboratorio controlado · Gracias</p>
