# 🏟️ LMB Pro — Guía Completa de Instalación y Despliegue

## ¿Qué tienes aquí?

Una PWA (Progressive Web App) completa con:
- ✅ Dashboard de juegos del día con scores en vivo
- ✅ Picks inteligentes generados por IA (Claude)
- ✅ Standings Norte y Sur
- ✅ Estadísticas avanzadas (AVG, ERA, wRC+, xERA, FIP)
- ✅ Noticias de la liga
- ✅ Analista IA por chat (pregúntale cualquier cosa)
- ✅ Análisis profundo por partido al hacer clic
- ✅ Predicción inning por inning
- ✅ Instalable en iPhone como app nativa

---

## PASO 1 — Obtener tu API Key de Anthropic

1. Ve a **https://console.anthropic.com**
2. Crea una cuenta gratuita
3. Ve a "API Keys" → "Create Key"
4. Copia la key (empieza con `sk-ant-...`)
5. Ábrela en el archivo `index.html`, busca la línea:
   ```
   const API_KEY = 'TU_API_KEY_AQUI';
   ```
6. Reemplaza `TU_API_KEY_AQUI` con tu key real

> ⚠️ IMPORTANTE: Sin la API key, la app funciona en "modo demo" con datos de ejemplo. Con la key, la IA analiza en tiempo real.

---

## PASO 2 — Publicar en Vercel (GRATIS, 5 minutos)

### Opción A: Arrastrar y soltar (más fácil)

1. Ve a **https://vercel.com** y crea cuenta gratuita
2. En el dashboard, haz clic en **"Add New → Project"**
3. Elige **"Deploy without Git"** (o "Browse" para subir archivos)
4. Arrastra toda la carpeta `lmb-pwa` al área de subida
5. Haz clic en **Deploy**
6. En ~30 segundos tendrás una URL como `lmb-pro-abc123.vercel.app`

### Opción B: Con GitHub (recomendado para actualizaciones)

```bash
# 1. Instala Git si no lo tienes: https://git-scm.com
# 2. En tu terminal:
cd lmb-pwa
git init
git add .
git commit -m "Primera versión LMB Pro"

# 3. Crea repo en github.com y conecta:
git remote add origin https://github.com/TU-USUARIO/lmb-pro.git
git push -u origin main

# 4. En Vercel → "Add New" → "Import Git Repository"
# 5. Selecciona tu repo → Deploy automático
```

---

## PASO 3 — Instalar en iPhone

1. Abre **Safari** en tu iPhone (DEBE ser Safari, no Chrome)
2. Ve a tu URL de Vercel: `https://tu-app.vercel.app`
3. Toca el botón **compartir** (📤 cuadrado con flecha hacia arriba)
4. Desplázate y toca **"Agregar a pantalla de inicio"**
5. Ponle el nombre "LMB Pro" → **Agregar**
6. ¡Listo! Aparece en tu pantalla de inicio como app real

---

## PASO 4 — Personalizar datos en tiempo real

### Actualizar juegos manualmente
En `index.html`, busca `const TODAY_GAMES = [` y edita cada partido:

```javascript
{
  away: {name:'Sultanes', city:'Monterrey', record:'28-14'},
  home: {name:'Leones', city:'Yucatán', record:'26-16'},
  status: 'live',      // 'live', 'scheduled', o 'final'
  inning: '7ma',
  score_away: 4,
  score_home: 3,
  venue: 'Estadio Kukulcán',
  time: '',
  pitcher_away: 'Sánchez (2-1)',
  pitcher_home: 'López (3-0)',
  pick_team: 'Sultanes ML',
  pick_conf: 68,        // Porcentaje de confianza
  pick_type: 'med',     // 'high', 'med', o 'low'
  ou: 'OVER 7.5',
  ou_conf: 72
}
```

### Actualizar picks de IA
Busca `const AI_PICKS_DATA = [` y edita cada pick:

```javascript
{
  matchup: 'Pericos @ Diablos Rojos',
  bet: 'Pericos ML',
  desc: 'Tu análisis aquí...',
  conf: 74,
  type: 'high',    // 'high' (>70%), 'med' (60-70%), 'low' (<60%)
  tags: ['VALUE BET', 'PITCHER ADVAN.'],
  tagTypes: ['value', 'over'],
  win_prob: 62,
  ou_pick: 'UNDER 7.5',
  ou_conf: 66,
  inning_pred: [0,1,0,1,1,0,0,0,1]  // Carreras por inning
}
```

---

## PASO 5 — Conectar con Supabase (base de datos)

### ¿Para qué sirve Supabase?
- Guardar historial de picks y resultados
- Que la IA aprenda de sus aciertos/errores
- Actualizar datos desde múltiples dispositivos
- Guardar estadísticas acumuladas

### Configurar Supabase

1. Ve a **https://supabase.com** → crear cuenta gratis
2. "New Project" → elige nombre y región (us-east-1 es bueno para México)
3. Ve a **SQL Editor** y ejecuta:

```sql
-- Tabla de partidos
CREATE TABLE games (
  id SERIAL PRIMARY KEY,
  game_date DATE NOT NULL,
  away_team TEXT, home_team TEXT,
  away_score INT, home_score INT,
  status TEXT DEFAULT 'scheduled',
  venue TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabla de picks IA
CREATE TABLE picks (
  id SERIAL PRIMARY KEY,
  game_id INT REFERENCES games(id),
  pick_text TEXT, confidence INT,
  pick_type TEXT, ou_pick TEXT,
  result TEXT DEFAULT 'pending',  -- 'win', 'loss', 'pending'
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabla de estadísticas de modelo
CREATE TABLE model_accuracy (
  id SERIAL PRIMARY KEY,
  total_picks INT DEFAULT 0,
  wins INT DEFAULT 0,
  losses INT DEFAULT 0,
  accuracy DECIMAL(5,2),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

4. Ve a **Settings → API** y copia:
   - `URL del proyecto`
   - `anon/public key`

5. En `index.html`, agrega al inicio del script:

```javascript
const SUPABASE_URL = 'https://TU-PROYECTO.supabase.co';
const SUPABASE_KEY = 'TU-ANON-KEY';

async function savePick(pickData) {
  await fetch(`${SUPABASE_URL}/rest/v1/picks`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'apikey': SUPABASE_KEY,
      'Authorization': `Bearer ${SUPABASE_KEY}`
    },
    body: JSON.stringify(pickData)
  });
}
```

---

## PASO 6 — Automatizar datos con APIs

### API de béisbol (SportRadar — mejor opción para LMB)
- Sitio: https://developer.sportradar.com
- Plan gratis de prueba disponible
- Endpoint para béisbol de México disponible

### Alternativa gratuita: ESPN API (no oficial)
```javascript
// Ejemplo de fetch de scores (no requiere key)
async function fetchScores() {
  const res = await fetch(
    'https://site.api.espn.com/apis/site/v2/sports/baseball/lmb/scoreboard'
  );
  const data = await res.json();
  // Procesar data.events
}
```

### Alternativa: The Sports DB (gratis)
```javascript
async function fetchTeams() {
  const res = await fetch(
    'https://www.thesportsdb.com/api/v1/json/3/search_all_teams.php?l=Mexican Baseball League'
  );
  const data = await res.json();
  return data.teams;
}
```

---

## PASO 7 — Agregar icono real a la app

Para que la app tenga un icono bonito en el iPhone:

1. Ve a **https://favicon.io** o **https://realfavicongenerator.net**
2. Crea un ícono con ⚾ y el fondo oscuro (#0a0e1a)
3. Descarga como PNG en tamaños 192x192 y 512x512
4. Ponlos en la carpeta `lmb-pwa/` con nombres `icon-192.png` y `icon-512.png`
5. Sube a Vercel

---

## PASO 8 — Automatizar actualizaciones (avanzado)

### Con GitHub Actions (gratis)
Crea el archivo `.github/workflows/update.yml`:

```yaml
name: Actualizar datos LMB
on:
  schedule:
    - cron: '0 18 * * *'  # Todos los días a las 12pm CST
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Actualizar datos
        run: node scripts/fetch-games.js
      - name: Commit y push
        run: |
          git add .
          git commit -m "Datos actualizados $(date)"
          git push
```

---

## Estructura final del proyecto

```
lmb-pwa/
├── index.html      ← App principal (TODO el código aquí)
├── manifest.json   ← Configuración PWA para iPhone
├── sw.js           ← Service Worker (modo offline)
├── vercel.json     ← Configuración de despliegue
├── icon-192.png    ← Ícono para iPhone (agregar tú)
├── icon-512.png    ← Ícono grande (agregar tú)
└── GUIA.md         ← Este archivo
```

---

## Preguntas frecuentes

**¿Cuánto cuesta?**
- Vercel: GRATIS (hasta 100GB de ancho de banda/mes)
- Supabase: GRATIS (hasta 500MB de base de datos)
- Anthropic API: ~$0.003 por análisis (muy barato)

**¿Funciona sin internet?**
Sí, el Service Worker guarda una copia en caché para uso offline básico.

**¿Puedo agregar más equipos o ligas?**
Sí, edita los arrays `LMB_TEAMS` y `TODAY_GAMES` en `index.html`.

**¿La IA aprende sola?**
Con Supabase configurado, puedes guardar resultados y comparar con picks para medir la precisión del modelo. La IA usa esos datos en el contexto del chat.

---

## Soporte

Si tienes problemas, pregúntale directamente a Claude:
"Tengo este error en mi app LMB Pro: [pega el error]"
