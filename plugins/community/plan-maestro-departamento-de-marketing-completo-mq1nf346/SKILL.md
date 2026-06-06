# 🚀 PLAN MAESTRO — DEPARTAMENTO DE MARKETING COMPLETO
## IA MotorsHub × Toyota Plan Bahía Blanca · Junio 2026
## Fuentes: NLM [KB BASE IA] 1e53b46a · NLM [INVESTIGACIÓN] 986f12cd · NLM [DISEÑO] 42ca4578

---

## 🔴 URGENTE MAÑANA — REUNIÓN CON ZETA/TOYOTA

### Presentaciones a tener listas HOY:
1. **Corporativa** (`presentacion_corporativa_toyota.html`) — para Marcelo Argañaraz + Toyota Argentina
   - Logos: Toyota ✅ · Toyota Plan ✅ · Autos del Sur (buscar) · IAMotorsHub ✅
   - Tono: sobrio, datos, proyecciones, garantías
   - Costos: IAMotorsHub absorbe $7.210 USD (3 meses) · Solo piden $1M ARS para ads
   
2. **Interna** (`presentacion_interna_vuelve_el_diego.html`) — para Franco + Eze
   - Foto Diego + Guillote en portada (guardar como `03_MATERIALES/diego_guillote_portada.jpg`)
   - Costos detallados internos · Google Startup $2.000 USD

3. **Reporte semanal** (template para entregar cada viernes)

---

## 📸 INSTAGRAM — CUENTA NUEVA

### Nombre recomendado: `@plandeahorrobahiablanca`
**Alternativas:**
- `@toyotaplanbahiablanca` — genérico, no pisa a ADS
- `@planestoyotabb` — corto, claro
- `@planahorrotoyotabb` — educativo

**NO usar:** "Autos del Sur" en el nombre → pisa al dealer oficial
**REGLA:** Contenido de Toyota Plan (nacional) → no mencionar ADS directamente → usar "concesionario oficial Bahía Blanca"

### Bio de Instagram:
```
🚗 Plan de Ahorro Toyota · Bahía Blanca
Sin banco • Sin garante • Manejás en cuota 5
📍 Zona sur · Neuquén · Patagonia
📲 Consultá: [link bio → WhatsApp]
```

### Estrategia de crecimiento orgánico:
- **Fase 1 (semanas 1-4)**: Contenido educativo · Construir audiencia local
  - 3 posts/semana + 5 stories/semana
  - Carruseles explicativos ("¿Qué es Toyota Plan?")
  - Stories interactivas (encuestas, preguntas, sliders)
  
- **Fase 2 (semanas 5-8)**: Social proof + urgencia
  - Testimoniales (sin nombres reales si no hay permiso)
  - "Cuota del día" en stories
  - Countdown deals semanales
  
- **Fase 3 (mes 3+)**: Viralización
  - Reels cortos (30-60 seg) con guión
  - Colaboraciones con páginas locales BsAs
  - UGC (user generated content) de compradores

---

## 🤖 DEPARTAMENTO DE IA MARKETING — 16 AGENTES
### Fuente: NLM [KB BASE IA] 1e53b46a · CrewAI framework · persona-carousel skill

### Stack tecnológico (fuente NLM):
```
Orquestación: CrewAI (Python) — equipos de agentes autónomos
Trend research: Serper API + Browserless → detecta tendencias IG en tiempo real
Content: Claude Sonnet API (escritura) + Haiku (clasificación)
Diseño: persona-carousel skill → 4×1080px JPGs en <30 min
Publicación: Buffer API → programa horarios óptimos automáticamente
CRM: N8N self-hosted → actualiza Google Sheet
Voz: VAPI + ElevenLabs Creator ($22/mes)
Scraping: Firecrawl → assets Toyota Plan oficial
WhatsApp: ManyChat → WhatsApp Business API (ya planeado)
```

### Equipo de agentes (ver SISTEMA_16_AGENTES.md para detalles):
- **A1 Scout FB/IG**: Detecta comentarios Toyota Plan 72hs/24hs → leads calientes
- **A2 Scout Google Maps**: Scrapa empresas BsAs semanalmente → leads B2B
- **A3 Investigador Competencia**: Monitor dealers zona sur
- **A4 Comprador Leads**: Contacta Infoleads, MercadoLibre, concesionarios
- **B1 TOMY Voz**: 50 llamadas/día (ya existe prompt completo)
- **B2 Lead Qualifier**: Score 1-10 automático
- **B3 Data Enricher**: LinkedIn + búsqueda Google
- **B4 CRM Updater**: Google Sheet automático post-llamada
- **C1 Content Creator IG**: 2 carruseles + 3 stories/semana
- **C2 Ad Copy Generator**: 5 variantes por campaña A/B
- **C3 WA Story Creator**: Para base clientes activos (lunes y jueves)
- **C4 Creativo Visual Briefer**: Brief para OpenDesign/Stitch
- **D1 Campaign Analyst**: Métricas Meta+Google en tiempo real
- **D2 Report Generator**: PDF viernes 12-16hs → WhatsApp Eze
- **D3 Market Researcher**: Consulta NLM notebooks automáticamente

### Human-in-the-loop (fuente NLM):
El Orquestador manda notificación Slack/WA con contenido generado
→ Franco o Eze aprueban → Distribution Manager publica
3x output sin staff adicional (verificado NLM fuente c8f76470)

---

## 📱 WHATSAPP — ESTRATEGIA
### Fuente: NLM [KB BASE IA] 1e53b46a · Stack confirmado proyecto

**WhatsApp Cloud API (Meta):**
- Free tier: 1.000 conversaciones/mes gratis (verificar con Meta Developers)
- Pago: ~USD $0.05-0.10 por conversación después del free tier
- Integración: ManyChat → WhatsApp Business API (número pendiente con ADS)
- Automatización: N8N webhook → WA reply automático

**WhatsApp Stories para clientes activos:**
- Formato: 9:16 · 1080×1920px
- Lunes: Preview semana / precio actualizado
- Jueves: Urgencia / cupo disponible
- Viernes: Story con resumen del reporte de la semana

---

## 🕷️ SCRAPING STRATEGY
### Fuente: Firecrawl MCP (api key en CLAVES_Y_ACCESOS.md)

**Sitios a scrapear regularmente:**
1. `toyotaplan.com.ar` → precios, promos, brand assets, logos oficiales
2. `toyota.com.ar/toyota-plan` → imágenes oficiales, contenido editorial
3. Instagram oficial `@toyotaargentina` → qué están publicando (para no repetir)
4. Autos del Sur Instagram `@autosdelsursa` → ver su contenido, no pisar
5. Grupos FB "autos bahia blanca" → comentarios con intent de compra (72hs)
6. Google Maps "empresas bahia blanca" → leads B2B semanales

**Assets a acumular de Toyota:**
- Fotos oficiales autos (alta resolución) → para creativos con opacidad
- Logos en todas las variantes
- Paleta de colores oficial
- Tipografía Toyota Type (ya tenemos CDN)
- Videos/reels publicados (para inspiración y reutilización legal)

---

## 💰 COSTOS COMPLETOS — STACK DE MARKETING

### IA & Tech (fuente NLM [Google Cloud] e4fa0582 + [ElevenLabs] 0a4629be):
| Herramienta | Plan | USD/mes | ARS/mes (TC 1480) |
|-------------|------|---------|------------------|
| VAPI (voz IA · 2.280 min) | pay-as-you-go | $228 | $337K |
| **Alt: Google TTS WaveNet** | 1M chars FREE | $0 | $0 |
| **Alt: Google STT** | $0.016/min | $36 | $53K |
| **Alt: Twilio (llamadas)** | $0.013/min | $30 | $44K |
| ElevenLabs Creator | voz clonada real | $22 | $33K |
| Claude API (Sonnet+Haiku) | pay per use | $11 | $16K |
| N8N | self-hosted IAM | $0 | $0 |
| Supabase | free tier | $0 | $0 |
| Google Workspace | 1 usuario | $6 | $9K |
| Firecrawl | ~100 scrapes/mes | ~$5 | $7K |
| Buffer/Hootsuite | social media | $6 | $9K |
| CrewAI | open source | $0 | $0 |
| **TOTAL STACK ULTRA-AJUSTADO** | | **~$116** | **~$172K** |

### Google Cloud Startup Program (fuente NLM e4fa0582):
- **Cuenta nueva**: $300 USD FREE
- **Tier "Start" (aplica IAM como pre-funded)**: $2.000 USD
- **+Google Workspace 12 meses GRATIS**
- → IA Stack = **$0 primeros 17 meses** aproximadamente
- URL: cloud.google.com/startup → Apply NOW

### IAMotorsHub aporta (3 meses):
| Ítem | Valor mercado |
|------|--------------|
| Arquitectura sistema IA | $2.000 USD |
| Implementación TOMY + workflows | $1.500 USD |
| Config VAPI + ElevenLabs + N8N | $800 USD |
| Integración CRM + dashboard | $700 USD |
| Setup Google Cloud + RAG | $500 USD |
| Server VPS + dominio | $60 USD |
| Mantenimiento 3 meses | $1.200 USD |
| Soporte técnico | $450 USD |
| **TOTAL APORTADO** | **$7.210 USD** |
| **En ARS** | **~$10.7M ARS** |

### Publicidad (solo lo que pide a ADS):
- $1.000.000 ARS/mes = 100% para Meta + Google
- 5 campañas segmentadas → ~315 leads/mes
- Objetivo Mes 1: 20 planes cerrados
- CPL promedio: $3.200 ARS

---

## 🎯 CAMPAÑAS META + GOOGLE
### $1.000.000 ARS SOLO PARA ADS · Distribución:

| Campaña | Plataforma | Budget | CPL est. | Leads/mes | 🔥 Calientes |
|---------|-----------|--------|---------|-----------|-------------|
| "Toyota en cuotas sin banco" | Meta | $300K | $3.000 | 100 | 25 |
| "La Hilux que trabaja" | Meta+Google | $200K | $4.000 | 50 | 10 |
| Búsqueda activa | Google Ads | $200K | $7.000 | 28 | 10 |
| Remarketing | Meta+Google | $150K | $1.500 | 100 | 40 |
| Neuquén · Petroleros | Meta | $150K | $4.000 | 37 | 7 |
| **TOTAL** | | **$1M** | $3.200 avg | **315** | **92** |

→ 92 calientes × 15% cierre = **13-14 planes de ads**
→ + Jugada Maestra (taller + rescindidos) = **+6-8 planes**
→ **Total Mes 1: ~20 planes** ← objetivo alcanzable

---

## 📊 MÉTRICAS — TODO MEDIBLE (fuente: arquitectura interna)

### Dashboard viernes 12-16hs:
- Planes cerrados / objetivo · Comisión acumulada
- CPL real por campaña · CTR · ROAS
- Llamadas TOMY: realizadas/conectadas/score/cierre
- Engagement IG: alcance/saves/DMs
- Leads por fuente: ads/orgánico/taller/rescindidos

### KPIs semana 1:
| KPI | Target |
|-----|--------|
| Engagement IG | >3% |
| DMs generados | 20+ |
| Alcance orgánico | 500+ |
| Saves en carruseles | 50+ |
| CPL Meta | <$4.000 ARS |

---

## 🗓️ ORDEN DE EJECUCIÓN

### HOY (3 junio):
- [x] Logos IAMotorsHub descargados en 07_LOGOS/
- [x] Presentación interna v4 actualizada
- [x] Presentación Toyota GR Premium v1 creada
- [x] Sistema 16 agentes arquitectura documentada
- [x] Contenido Instagram semana 1 completo
- [x] Cold Outreach sistema HTML
- [x] CLAVES Y ACCESOS guardado
- [ ] Logos en presentaciones (integrar rutas locales)
- [ ] Firecrawl Toyota Plan assets (scraping)
- [ ] Drive sync ordenado

### MAÑANA (4 junio — ANTES DE REUNIÓN ZETA):
- [ ] Presentación corporativa FINAL con logos
- [ ] Presentación interna FINAL con foto Diego+Guillote
- [ ] Reporte template semanal terminado
- [ ] Google Startup Program: APLICAR (cloud.google.com/startup)

### SEMANA 1 (3-9 junio):
- [ ] Instagram: crear cuenta @plandeahorrobahiablanca
- [ ] Publicar contenido semana 1 (ya está listo)
- [ ] Agente A1 Scout FB/IG: implementar con CrewAI
- [ ] WhatsApp Business API: coordinar número con ADS
- [ ] N8N Workflow 1 testar (JSON existe)

### SEMANA 2-3:
- [ ] Agente B2 Lead Qualifier: Python/Claude API
- [ ] Agente C1 Content Creator: CrewAI + persona-carousel
- [ ] Google Maps scraper: implementar A2
- [ ] CRM Google Sheet conectar a dashboard

---

## 🔑 CLAVES Y ACCESOS (ver CLAVES_Y_ACCESOS.md)

**Firecrawl**: `fc-c33ce4a76b284434961f1e09ef6b8bee` (iamotorshub@gmail.com)
**Google Cloud KEY1**: `AIzaSyBqo9FklTor10gsrXzYfJq6tAdYbwfg3Hc`
**N8N**: https://n8n.iamotorshub.com
**Drive maestro**: https://drive.google.com/drive/folders/1meizjn-1HX_0BEQggvXc6R2FPGMjfrJX

---

## 📂 ESTRUCTURA DRIVE (lo que debe estar ordenado para Zeta)

```
📁 TOYOTA PLAN CALL CENTER — MAESTRO
├── 📁 01_AGENTES_IA/
│   ├── TOMY_V3_TOYOTA_PLAN.md ✅
│   └── SISTEMA_16_AGENTES.md ✅ (nuevo)
├── 📁 02_VENTAS/
│   ├── MANUAL_VENDEDOR_CALLCENTER_TOYOTA.md ✅
│   └── COLD_OUTREACH_SISTEMA.html ✅ (nuevo)
├── 📁 03_MATERIALES/
│   ├── CONTENIDO_INSTAGRAM_SEMANA1.html ✅ (nuevo)
│   ├── 12 gestionadores PNG ✅
│   └── diego_guillote_portada.jpg ← FALTA (agregar manual)
├── 📁 04_DASHBOARDS/
│   └── DASHBOARD_OPERATIVO_FINAL.html ✅
├── 📁 05_PRESENTACIONES/
│   ├── presentacion_interna_vuelve_el_diego.html ✅ (v4)
│   ├── presentacion_toyota_gr_premium_v1.html ✅ (nuevo)
│   ├── presentacion_corporativa_toyota.html → ACTUALIZAR
│   └── presentacion_interna_eze_franco_v3.html (archivo)
├── 📁 06_CRM/
│   └── ToyotaPlan_Pipeline_CRM_v1.xlsx ✅
├── 📁 07_LOGOS/
│   ├── logo_toyota_circulo_rojo.png ✅
│   ├── logo_toyota_plan_oficial.svg ✅
│   ├── LOGO_IAMOTORSHUB_SIN_FONDO_GRANDE.png ✅ (descargado)
│   ├── LOGO_IAMOTORSHUB_FONDO_OSCURO_1.png ✅ (descargado)
│   ├── LOGO_IAMOTORSHUB_FONDO_OSCURO_2.png ✅ (descargado)
│   └── logo_autos_del_sur.png ← FALTA
├── 📁 08_DOCS_INTERNOS/
│   ├── CLAVES_Y_ACCESOS.md ✅ (nuevo — NO subir a Drive público)
│   └── PLAN_MAESTRO_MARKETING_COMPLETO.md ✅ (este archivo)
├── MASTER_STATUS_2junio2026.md
├── CONTEXTO_ABSOLUTO_CALLCENTER_TOYOTA.md
└── ARRANCAR_SESION.md
```

---

*Generado: 3 junio 2026 · IA MotorsHub*
*Fuentes NLM: 1e53b46a · 986f12cd · 42ca4578 · e4fa0582 · 0a4629be*
*Firecrawl API: fc-c33ce4a76b284434961f1e09ef6b8bee*

## Provenance

Formalized by Open Design from candidate cc5af8d5-a1a0-4122-9367-8cc2d7b298aa.
