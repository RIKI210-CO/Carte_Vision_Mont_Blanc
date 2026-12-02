# Carte_Vision_Mont_Blanc
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Voir le Mont Blanc depuis la France</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">
<style>
  :root {
    --bg:#0b131b; --panel:#111c26; --card:#172533; --border:#203142;
    --text:#e8eef3; --muted:#93a4b3; --accent:#7cc4ff;
    --frequent:#3ecf8e; --occasional:#f5b942; --rare:#ef6b6b;
    --c-rail:#c084fc; --c-train:#a78bfa; --c-hwy:#f97316;
    --c-nat:#38bdf8; --c-bike:#22c55e; --c-rest:#0ea5e9;
  }
  * { box-sizing:border-box; }
  html, body {
    margin:0; height:100%; background:var(--bg); color:var(--text);
    font:14.5px/1.45 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    overflow:hidden;
  }
  .app { display:grid; grid-template-columns:405px 1fr; height:100vh; }

  /* Panneau latéral */
  aside {
    background:var(--panel); display:flex; flex-direction:column;
    height:100vh; border-right:1px solid var(--border); overflow:hidden;
  }
  .aside-header { padding:16px 16px 10px; border-bottom:1px solid var(--border); flex:none; }
  h1 { font-size:1.2rem; margin:0 0 4px; display:flex; align-items:center; gap:6px; }
  p.sub { color:var(--muted); margin:0 0 10px; font-size:.82rem; }

  /* Onglets latéraux */
  .tabs {
    display:grid; grid-template-columns:1fr 1fr; gap:6px;
    background:#0d1720; padding:4px; border-radius:10px; border:1px solid #1d2d3d;
  }
  .tabs button {
    border:0; background:transparent; color:var(--muted); padding:7px 8px;
    border-radius:7px; cursor:pointer; font-size:.82rem; font-weight:600; transition:all .15s ease;
  }
  .tabs button[aria-selected="true"] { background:var(--accent); color:#07111a; }

  .aside-body { flex:1; overflow-y:auto; padding:12px 16px 18px; }
  .tab-panel { display:none; }
  .tab-panel.active { display:block; }

  .section-label {
    font-size:.71rem; text-transform:uppercase; letter-spacing:.06em;
    color:var(--muted); margin:0 0 5px; font-weight:700;
  }
  .btn-group { display:flex; gap:5px; flex-wrap:wrap; margin-bottom:12px; }
  .btn-group button {
    border:1px solid #28394a; background:#162330; color:var(--text);
    padding:4px 9px; border-radius:999px; cursor:pointer; font-size:.78rem; transition:all .15s ease;
  }
  .btn-group button:hover { border-color:#44607c; }
  .btn-group button[aria-pressed="true"] {
    background:var(--accent); color:#08121b; border-color:var(--accent); font-weight:600;
  }

  /* Panneau champs de vision */
  .fov-panel {
    background:var(--card); border:1px solid #24374a; border-radius:10px;
    padding:9px 11px; margin-bottom:12px; font-size:.81rem;
  }
  .fov-toggle { display:flex; align-items:center; justify-content:space-between; cursor:pointer; font-weight:600; }
  .fov-toggle label { display:flex; align-items:center; gap:7px; cursor:pointer; }
  .fov-toggle input { accent-color:var(--accent); width:14px; height:14px; cursor:pointer; }
  .fov-sliders {
    display:flex; flex-direction:column; gap:7px; margin-top:8px;
    padding-top:8px; border-top:1px solid #223446;
  }
  .fov-range-row {
    display:flex; align-items:center; justify-content:space-between; gap:8px;
    color:var(--muted); font-size:.77rem;
  }
  .fov-range-row label { min-width:76px; }
  .fov-range-row input[type="range"] { flex:1; accent-color:var(--accent); cursor:pointer; }
  .fov-val { color:var(--accent); font-weight:700; min-width:44px; text-align:right; }

  /* Recherche rapide */
  .search-box { position:relative; margin-bottom:10px; }
  .search-box input {
    width:100%; background:#0e1720; border:1px solid #253647; color:var(--text);
    padding:8px 30px 8px 11px; border-radius:8px; font-size:.84rem; outline:none;
  }
  .search-box input:focus { border-color:var(--accent); }
  .search-clear {
    position:absolute; right:7px; top:50%; transform:translateY(-50%);
    background:transparent; border:0; color:var(--muted); cursor:pointer; font-size:.9rem; display:none;
  }

  /* Liste des points */
  ol { list-style:none; margin:0; padding:0; }
  li button {
    width:100%; text-align:left; background:transparent; border:1px solid transparent; color:inherit;
    padding:8px 8px; border-radius:8px; cursor:pointer; display:flex; gap:9px; align-items:flex-start;
    margin-bottom:2px; transition:background .12s ease;
  }
  li button:hover, li button:focus-visible { background:#182736; outline:none; }
  li button.selected { background:#1b2f43; border-color:#35587a; }
  .dot { width:10px; height:10px; border-radius:50%; margin-top:5px; flex:none; }
  .name { font-weight:600; font-size:.88rem; }
  .meta { color:var(--muted); font-size:.78rem; }
  .mini-mob { color:#7cc4ff; font-size:.74rem; margin-top:2px; display:block; }

  .legend {
    margin-top:12px; padding-top:10px; border-top:1px solid var(--border);
    font-size:.76rem; color:var(--muted); display:flex; flex-wrap:wrap; gap:8px;
  }
  .legend span { display:inline-flex; align-items:center; gap:5px; }

  /* Fiche Mobilité détaillée */
  .mob-empty {
    background:var(--card); border:1px dashed #2b4055; border-radius:10px;
    padding:16px; color:var(--muted); font-size:.85rem; text-align:center;
  }
  .mob-header {
    background:linear-gradient(135deg, #182838 0%, #101c28 100%);
    border:1px solid #294158; border-radius:11px; padding:12px; margin-bottom:10px;
  }
  .mob-title { font-size:1.04rem; font-weight:700; margin:0 0 5px; color:#fff; }
  .mob-badges { display:flex; flex-wrap:wrap; gap:5px; margin-bottom:6px; }
  .badge {
    font-size:.72rem; font-weight:600; padding:2px 8px; border-radius:999px;
    background:#1c2e40; color:#cfe5fa; border:1px solid #2e4863;
  }
  .mob-note { font-size:.8rem; color:var(--muted); margin:0; }

  .mob-cards { display:flex; flex-direction:column; gap:8px; }
  .mob-card {
    background:var(--card); border:1px solid #223548; border-left:3.5px solid var(--accent);
    border-radius:9px; padding:9px 11px;
  }
  .mob-card.rail { border-left-color:var(--c-rail); }
  .mob-card.hwy { border-left-color:var(--c-hwy); }
  .mob-card.nat { border-left-color:var(--c-nat); }
  .mob-card.bike { border-left-color:var(--c-bike); }
  .mob-card.approach { border-left-color:var(--frequent); }

  .mob-card-top { display:flex; justify-content:space-between; align-items:center; gap:6px; margin-bottom:3px; }
  .mob-card-label { font-size:.72rem; text-transform:uppercase; letter-spacing:.04em; font-weight:700; color:var(--muted); }
  .mob-time {
    font-size:.73rem; font-weight:700; padding:1.5px 7px; border-radius:6px;
    background:#101c28; color:#7cc4ff; border:1px solid #263d54; white-space:nowrap;
  }
  .mob-card-main { font-weight:600; font-size:.85rem; color:var(--text); margin-bottom:2px; }
  .mob-card-sub { font-size:.78rem; color:var(--muted); }

  /* Zone carte & barre de calques flottante */
  .map-wrap { position:relative; height:100%; width:100%; }
  #map { height:100%; width:100%; background:#0b131b; }

  .layer-bar {
    position:absolute; top:12px; right:12px; z-index:1000;
    background:rgba(15, 25, 35, 0.93); backdrop-filter:blur(8px);
    border:1px solid #293e52; border-radius:12px; padding:8px 10px;
    box-shadow:0 8px 24px rgba(0,0,0,.48); max-width:calc(100% - 62px);
  }
  .layer-bar-title {
    font-size:.69rem; text-transform:uppercase; letter-spacing:.06em;
    color:var(--muted); font-weight:700; margin-bottom:6px; display:flex; align-items:center; justify-content:space-between;
  }
  .layer-chips { display:flex; flex-wrap:wrap; gap:5px; }
  .layer-chip {
    display:inline-flex; align-items:center; gap:5px; padding:4px 8.5px;
    border-radius:999px; border:1px solid #2c4156; background:#142230;
    color:#cdd8e3; font-size:.75rem; font-weight:600; cursor:pointer; transition:all .15s ease;
  }
  .layer-chip:hover { border-color:#4b6b8a; }
  .layer-chip[aria-pressed="true"] {
    background:#1d3347; color:#fff; border-color:var(--chip-color, #7cc4ff);
    box-shadow:0 0 0 1px var(--chip-color, #7cc4ff) inset;
  }
  .chip-swatch { width:9px; height:9px; border-radius:50%; flex:none; }
  .chip-line { width:14px; height:3px; border-radius:2px; flex:none; }
  .chip-rail {
    width:16px; height:4px; flex:none;
    background:repeating-linear-gradient(90deg, #c084fc 0 4px, #f5d0fe 4px 6px);
    border-radius:1px;
  }

  /* Badges temps de parcours directement sur les voiries */
  .road-time-badge {
    display:inline-flex; align-items:center; gap:3px;
    padding:2px 6px; border-radius:5px;
    font-size:10.5px; font-weight:700; letter-spacing:.01em;
    white-space:nowrap; pointer-events:auto; cursor:pointer;
    box-shadow:0 2px 6px rgba(0,0,0,.6);
    transform:translate(-50%, -50%);
    transition:transform .12s ease;
  }
  .road-time-badge:hover { transform:translate(-50%, -50%) scale(1.08); z-index:9999 !important; }
  .rt-rail { background:rgba(30, 16, 48, 0.92); color:#f5d0fe; border:1px solid #c084fc; }
  .rt-hwy  { background:rgba(36, 18, 8, 0.92); color:#fed7aa; border:1px solid #f97316; }
  .rt-nat  { background:rgba(10, 28, 42, 0.92); color:#bae6fd; border:1px solid #38bdf8; }
  .rt-bike { background:rgba(10, 32, 20, 0.92); color:#bbf7d0; border:1px solid #22c55e; }

  #map:not(.theme-dark) .rt-rail { background:#faf5ff; color:#6b21a8; border-color:#a855f7; }
  #map:not(.theme-dark) .rt-hwy  { background:#fff7ed; color:#9a3412; border-color:#ea580c; }
  #map:not(.theme-dark) .rt-nat  { background:#f0f9ff; color:#075985; border-color:#0284c7; }
  #map:not(.theme-dark) .rt-bike { background:#f0fdf4; color:#166534; border-color:#16a34a; }

  /* Styles Leaflet adaptés au mode sombre/clair */
  .leaflet-popup-content { font-size:.85rem; line-height:1.42; min-width:235px; max-width:310px; }
  #map.theme-dark .leaflet-popup-content-wrapper,
  #map.theme-dark .leaflet-popup-tip {
    background:#13202d; color:#e8eef3; border:1px solid #2b4055;
    box-shadow:0 10px 28px rgba(0,0,0,.72);
  }
  #map.theme-dark .leaflet-popup-close-button { color:#93a4b3; }
  #map.theme-dark .leaflet-popup-close-button:hover { color:#fff; }
  #map.theme-dark .leaflet-control-zoom a {
    background:#14212e; color:#e8eef3; border-color:#2b4055;
  }
  #map.theme-dark .leaflet-control-zoom a:hover { background:#1e3042; }
  #map.theme-dark .leaflet-control-attribution {
    background:rgba(11,19,27,.82); color:#8fa2b2;
  }
  #map.theme-dark .leaflet-control-attribution a { color:#7cc4ff; }

  .popup-mob-grid {
    margin-top:7px; padding-top:7px; border-top:1px solid rgba(147,164,179,.25);
    display:grid; gap:4px; font-size:.78rem;
  }
  .popup-mob-row { display:flex; align-items:flex-start; gap:5px; }
  .popup-btn {
    margin-top:8px; width:100%; padding:5px 8px; border-radius:6px; border:0;
    background:#7cc4ff; color:#08121b; font-weight:700; font-size:.78rem; cursor:pointer;
  }

  .ring-label {
    font-weight:700; font-size:10.5px; padding:1px 5px; border-radius:4px; white-space:nowrap;
  }
  #map.theme-dark .ring-label {
    color:#7cc4ff; background:rgba(11,19,27,.84); border:1px solid rgba(124,196,255,.35);
  }
  #map:not(.theme-dark) .ring-label {
    color:#15538a; background:rgba(255,255,255,.88); border:1px solid rgba(21,83,138,.28);
  }

  /* Icônes infrastructure personnalisées */
  .infra-icon {
    display:flex; align-items:center; justify-content:center;
    border-radius:50%; font-size:12px; box-shadow:0 2px 6px rgba(0,0,0,.55);
    border:1.5px solid #0b131b;
  }
  .infra-station { background:#7c3aed; color:#fff; width:22px; height:22px; }
  .infra-rest { background:#0284c7; color:#fff; width:20px; height:20px; border-radius:6px; font-size:11px; }

  @media (max-width: 840px) {
    .app { grid-template-columns:1fr; grid-template-rows:52vh 48vh; }
    .map-wrap { grid-row:1; }
    aside { grid-row:2; height:48vh; border-right:0; border-top:1px solid var(--border); }
    .layer-bar { top:8px; right:8px; padding:6px 8px; }
    .layer-chip { padding:3px 7px; font-size:.7rem; }
  }
</style>
</head>
<body>
<div class="app">
  <aside>
    <div class="aside-header">
      <h1>🏔️ Voir le Mont Blanc depuis la France</h1>
      <p class="sub">37 belvédères en France (4 806 m), champs de vision géodésiques, réseau ferré et temps de parcours.</p>
      <div class="tabs" role="tablist" aria-label="Navigation panneau">
        <button id="tabBtnList" role="tab" aria-selected="true" aria-controls="panelList">📍 Points de vue (37)</button>
        <button id="tabBtnMob" role="tab" aria-selected="false" aria-controls="panelMob">🧭 Fiche Mobilité</button>
      </div>
    </div>

    <div class="aside-body">
      <!-- ONGLET 1 : LISTE & PARAMÈTRES CARTE -->
      <div id="panelList" class="tab-panel active" role="tabpanel">
        <div class="section-label">Fond de carte (sans clé API)</div>
        <div class="btn-group basemaps" role="group" aria-label="Choisir le fond de carte">
          <button data-base="dark" aria-pressed="true">🌙 Sombre</button>
          <button data-base="darkEsri" aria-pressed="false">🌑 Sombre Esri</button>
          <button data-base="topo" aria-pressed="false">⛰️ Relief</button>
          <button data-base="light" aria-pressed="false">☀️ Clair</button>
        </div>

        <div class="section-label">Visibilité du Mont Blanc</div>
        <div class="btn-group filters" role="group" aria-label="Filtrer par visibilité">
          <button data-f="all" aria-pressed="true">Tous</button>
          <button data-f="frequent" aria-pressed="false">Fréquente</button>
          <button data-f="occasional" aria-pressed="false">Par temps clair</button>
          <button data-f="rare" aria-pressed="false">Rare</button>
        </div>

        <div class="fov-panel">
          <div class="fov-toggle">
            <label><input type="checkbox" id="fovToggle" checked><span>Cônes de vision</span></label>
            <label style="font-weight:500;color:var(--muted)"><input type="checkbox" id="ringsToggle" checked><span>Anneaux km</span></label>
          </div>
          <div class="fov-sliders" id="fovSliders">
            <div class="fov-range-row">
              <label for="fovRange">Portée cône</label>
              <input type="range" id="fovRange" min="10" max="60" step="1" value="28">
              <span class="fov-val" id="fovVal">28 km</span>
            </div>
            <div class="fov-range-row">
              <label for="fovAngleRange">Ouverture FOV</label>
              <input type="range" id="fovAngleRange" min="10" max="60" step="2" value="28">
              <span class="fov-val" id="fovAngleVal">28°</span>
            </div>
          </div>
        </div>

        <div class="search-box">
          <input type="text" id="searchInput" placeholder="Rechercher un lieu, région, gare, Dijon, A40..." aria-label="Rechercher un point de vue">
          <button class="search-clear" id="searchClear" title="Effacer la recherche">✕</button>
        </div>

        <ol id="list"></ol>

        <div class="legend">
          <span><i class="dot" style="background:var(--frequent)"></i>Fréquente</span>
          <span><i class="dot" style="background:var(--occasional)"></i>Par temps clair</span>
          <span><i class="dot" style="background:var(--rare)"></i>Rare</span>
        </div>
      </div>

      <!-- ONGLET 2 : FICHE MOBILITÉ DÉTAILLÉE -->
      <div id="panelMob" class="tab-panel" role="tabpanel">
        <div id="mobilityDetail">
          <div class="mob-empty">
            Cliquez sur un point de vue sur la carte ou dans la liste pour afficher sa fiche mobilité complète : gare principale &amp; rails, autoroute &amp; aire de repos, nationale, voie vélo et approche finale avec temps associés.
          </div>
        </div>
      </div>
    </div>
  </aside>

  <div class="map-wrap">
    <!-- Barre de contrôle des calques d'infrastructure & temps de parcours -->
    <div class="layer-bar" role="region" aria-label="Calques de mobilité et temps de parcours">
      <div class="layer-bar-title">
        <span>Réseaux ferroviaires, voiries &amp; temps de parcours</span>
      </div>
      <div class="layer-chips">
        <button class="layer-chip" data-layer="rails" aria-pressed="true" style="--chip-color:#c084fc">
          <span class="chip-rail"></span>🚆 Rails / Voies ferrées
        </button>
        <button class="layer-chip" data-layer="stations" aria-pressed="true" style="--chip-color:#a78bfa">
          <span class="chip-swatch" style="background:#a78bfa"></span>🚉 Gares (28)
        </button>
        <button class="layer-chip" data-layer="highways" aria-pressed="true" style="--chip-color:#f97316">
          <span class="chip-line" style="background:#f97316"></span>🛣️ Autoroutes
        </button>
        <button class="layer-chip" data-layer="nationals" aria-pressed="true" style="--chip-color:#38bdf8">
          <span class="chip-line" style="background:#38bdf8"></span>🪧 Nationales
        </button>
        <button class="layer-chip" data-layer="bikes" aria-pressed="true" style="--chip-color:#22c55e">
          <span class="chip-line" style="background:#22c55e"></span>🚴 Voies vélos
        </button>
        <button class="layer-chip" data-layer="restAreas" aria-pressed="true" style="--chip-color:#0ea5e9">
          <span class="chip-swatch" style="background:#0ea5e9"></span>🅿️ Aires repos
        </button>
        <button class="layer-chip" id="toggleRoadTimes" aria-pressed="true" style="--chip-color:#fbbf24">
          ⏱️ Temps voiries
        </button>
      </div>
    </div>
    <div id="map" class="theme-dark" role="region" aria-label="Carte des points de vue"></div>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<script>
const MONT_BLANC = [45.8326, 6.8652];

// ============================================================================
// CONSTANTES DES CHAMPS DE VISION GÉODÉSIQUES
// ============================================================================
const DEFAULT_FOV_DEG = 28; // Angle d'ouverture par défaut (degrés)
const DEFAULT_FOV_KM = 28;  // Portée visuelle du cône par défaut (km)

// ============================================================================
// DONNÉES DES 37 POINTS DE VUE VÉRIFIÉS + ACCESSIBILITÉ MULTIMODALE COMPLÈTE
// ============================================================================
const POINTS = [
  {
    name: "Aiguille du Midi", lat: 45.8786, lng: 6.8874, alt: 3842, vis: "frequent",
    note: "Téléphérique depuis Chamonix, face au sommet.",
    mob: {
      rail: "Gare de Chamonix-Mont-Blanc — Ligne Mont-Blanc Express (St-Gervais – Vallorcine)", railTime: "1 h 45 depuis Annecy / 45 min depuis Le Fayet",
      hwy: "A40 Autoroute Blanche (Sortie 30 Les Houches) · Aire de Passy-Mont-Blanc (24 km)", hwyTime: "2 h 15 sur A40 + 15 min accès",
      nat: "N205 Route Blanche (Le Fayet – Chamonix)", natTime: "22 min (20 km) depuis Le Fayet",
      bike: "Voie Verte Chamonix–Vallorcine / Véloroute Vallée de l'Arve", bikeTime: "1 h 30 vélo (22 km)",
      approach: "10 min à pied depuis la gare + 20 min téléphérique (2 tronçons)", totalTime: "~30 min depuis Chamonix"
    }
  },
  {
    name: "Le Brévent", lat: 45.9342, lng: 6.8378, alt: 2525, vis: "frequent",
    note: "Le grand balcon face à la chaîne du Mont-Blanc.",
    mob: {
      rail: "Gare de Chamonix-Mont-Blanc — Ligne Mont-Blanc Express", railTime: "1 h 45 depuis Annecy / 45 min depuis Le Fayet",
      hwy: "A40 Autoroute Blanche (Sortie 30 Les Houches) · Aire de Passy-Mont-Blanc (25 km)", hwyTime: "2 h 15 sur A40 + 18 min accès",
      nat: "N205 Route Blanche jusqu'à Chamonix-Mont-Blanc", natTime: "22 min (20 km) depuis Le Fayet",
      bike: "Voie Verte Chamonix–Vallorcine / Vallée de l'Arve", bikeTime: "1 h 35 vélo (23 km)",
      approach: "15 min à pied + télécabine Planpraz & téléphérique Brévent (15 min) ou 3 h 15 rando", totalTime: "~30 min via remontées"
    }
  },
  {
    name: "Lac Blanc", lat: 45.9817, lng: 6.8908, alt: 2352, vis: "frequent",
    note: "Le reflet du massif dans le lac, randonnée depuis la Flégère.",
    mob: {
      rail: "Gare des Praz-de-Chamonix — Ligne Mont-Blanc Express", railTime: "1 h 50 depuis Annecy / 50 min depuis Le Fayet",
      hwy: "A40 Autoroute Blanche (Sortie 30 Les Houches) · Aire de Passy-Mont-Blanc (27 km)", hwyTime: "2 h 15 sur A40 + 20 min accès",
      nat: "N205 Route Blanche jusqu'aux Praz-de-Chamonix", natTime: "25 min (23 km) depuis Le Fayet",
      bike: "Voie Verte Chamonix–Vallorcine (passage aux Praz)", bikeTime: "1 h 30 vélo (22 km)",
      approach: "Téléphérique de la Flégère (10 min) puis 1 h 15 de marche (350 m D+)", totalTime: "~1 h 30 depuis Les Praz"
    }
  },
  {
    name: "Mont Joly", lat: 45.8592, lng: 6.6861, alt: 2525, vis: "frequent",
    note: "Au-dessus de Saint-Gervais, panorama à 360°.",
    mob: {
      rail: "Gare de Saint-Gervais-les-Bains-Le Fayet (TGV / Léman Express / Mont-Blanc Express)", railTime: "1 h 00 depuis Annecy / 1 h 15 depuis Genève",
      hwy: "A40 Autoroute Blanche (Sortie 21 Passy / St-Gervais) · Aire de Passy-Mont-Blanc (11 km)", hwyTime: "2 h 15 sur A40 + 15 min montée Bettex",
      nat: "N205 sortie Le Fayet puis D902 vers Saint-Gervais", natTime: "18 min depuis Sallanches",
      bike: "Véloroute Vallée de l'Arve + montée Le Bettex (9,5 km à 6,5 %)", bikeTime: "1 h 05 vélo depuis Le Fayet",
      approach: "Télécabine Saint-Gervais – Le Bettex + télésiège Mont Joux + 40 min crête", totalTime: "~1 h 10 depuis St-Gervais"
    }
  },
  {
    name: "Combloux", lat: 45.8967, lng: 6.6417, alt: 1000, vis: "frequent",
    note: "« La perle du Mont-Blanc », vue depuis le village.",
    mob: {
      rail: "Gare de Sallanches-Combloux-Megève (TGV / TER / Léman Express)", railTime: "55 min depuis Annecy / 1 h 10 depuis Genève",
      hwy: "A40 Autoroute Blanche (Sortie 20 Sallanches) · Aire de Passy-Mont-Blanc (9 km)", hwyTime: "2 h 05 sur A40 + 12 min D1212",
      nat: "N205 sortie Sallanches puis D1212", natTime: "12 min depuis Sallanches",
      bike: "Véloroute Vallée de l'Arve + côte de Combloux (420 m D+)", bikeTime: "35 min vélo (7 km) depuis Sallanches",
      approach: "Bus régional Y83 (12 min) puis parking du plan d'eau biotope (2 min à pied)", totalTime: "~15 min depuis Sallanches"
    }
  },
  {
    name: "Cordon", lat: 45.9208, lng: 6.6044, alt: 870, vis: "frequent",
    note: "Village surnommé le balcon du Mont-Blanc.",
    mob: {
      rail: "Gare de Sallanches-Combloux-Megève (TER / Léman Express)", railTime: "55 min depuis Annecy",
      hwy: "A40 Autoroute Blanche (Sortie 20 Sallanches) · Aire de Bonneville (24 km)", hwyTime: "2 h 05 sur A40 + 10 min route de Cordon",
      nat: "N205 sortie Sallanches puis route de Cordon", natTime: "10 min depuis Sallanches",
      bike: "Véloroute Vallée de l'Arve + montée de Cordon (5,2 km)", bikeTime: "30 min vélo (5,5 km) depuis Sallanches",
      approach: "Accès routier direct au parking de l'église baroque de Cordon (panorama immédiat)", totalTime: "~12 min depuis Sallanches"
    }
  },
  {
    name: "Mont Bisanne – Les Saisies", lat: 45.7370, lng: 6.5130, alt: 1939, vis: "frequent",
    note: "Beaufortain, vue frontale sur le massif.",
    mob: {
      rail: "Gare d'Albertville (TGV / TER Sillon Alpin & Tarentaise)", railTime: "45 min depuis Chambéry / 1 h 35 depuis Lyon",
      hwy: "A43 / A430 (Sortie Albertville) · Aire de Sainte-Hélène-sur-Isère (38 km)", hwyTime: "1 h 15 sur A43 + 42 min montée Beaufortain",
      nat: "N90 jusqu'à Albertville puis D925 / D218B (Col des Saisies)", natTime: "40 min depuis Albertville",
      bike: "Route des Grandes Alpes — Col des Saisies depuis Beaufort", bikeTime: "1 h 15 vélo (15 km depuis Beaufort)",
      approach: "Car régional depuis Albertville (42 min) + route d'alpage été ou télésiège des Rosières (10 min)", totalTime: "~55 min depuis Albertville"
    }
  },
  {
    name: "Le Môle", lat: 46.1075, lng: 6.4247, alt: 1863, vis: "frequent",
    note: "Sommet isolé de la vallée de l'Arve.",
    mob: {
      rail: "Gare de Bonneville (TER / Léman Express L3)", railTime: "35 min depuis Genève / 45 min depuis Annecy",
      hwy: "A40 Autoroute Blanche (Sortie 16/17 Bonneville) · Aire de Bonneville (8 km)", hwyTime: "1 h 45 sur A40 + 14 min parking Les Granges",
      nat: "N205 / D1205 vallée de l'Arve", natTime: "15 min depuis Bonneville",
      bike: "Véloroute Vallée de l'Arve jusqu'à Ayze / Marignier", bikeTime: "35 min vélo (8 km) depuis Bonneville",
      approach: "Randonnée depuis le parking de Petit-Châtel / Les Granges (1 h 45, 650 m D+)", totalTime: "~2 h 00 depuis Bonneville"
    }
  },
  {
    name: "Le Salève", lat: 46.1200, lng: 6.1800, alt: 1379, vis: "frequent",
    note: "Téléphérique ; vue sur Genève et le Mont Blanc.",
    mob: {
      rail: "Gare d'Annemasse (TGV / Léman Express L1–L4)", railTime: "1 h 50 depuis Lyon / 15 min depuis Genève",
      hwy: "A40 (Sortie 14 Annemasse) ou A41 (Sortie 19) · Aire de Valleiry (19 km)", hwyTime: "1 h 35 sur A41 + 15 min gare inférieure",
      nat: "N206 / D1206 (Annemasse – Collonges-sous-Salève)", natTime: "15 min depuis Annemasse",
      bike: "ViaRhôna EV17 (Genève) + montée par Monnetier-Mornex", bikeTime: "1 h 05 vélo (14 km) depuis Annemasse",
      approach: "Bus TPG 8 (18 min) + téléphérique du Salève (5 min) ou accès routier col de la Croisette", totalTime: "~25 min depuis Annemasse"
    }
  },
  {
    name: "Mont Veyrier / Mont Baron", lat: 45.9177, lng: 6.1786, alt: 1291, vis: "frequent",
    note: "Au-dessus du lac d'Annecy.",
    mob: {
      rail: "Gare d'Annecy (TGV / TER Sillon Alpin)", railTime: "1 h 55 Sillon Alpin depuis Valence / 40 min depuis Chambéry",
      hwy: "A41 (Sortie 16 Annecy-Centre) · Aire d'Allonzier-la-Caille (22 km)", hwyTime: "1 h 35 sur A41 + 20 min col des Contrebandiers",
      nat: "N508 / D909 rive est du lac d'Annecy", natTime: "15 min depuis Annecy",
      bike: "Voie Verte du Lac d'Annecy (tour du lac)", bikeTime: "1 h 45 vélo (tour 35 km) / 20 min depuis gare",
      approach: "Bus Sibra 6 jusqu'à Veyrier + randonnée depuis le col des Contrebandiers (45 min, 240 m D+)", totalTime: "~1 h 05 depuis Annecy"
    }
  },
  {
    name: "Le Semnoz – Crêt de Châtillon", lat: 45.8053, lng: 6.1006, alt: 1699, vis: "frequent",
    note: "Panorama des Alpes au sud d'Annecy.",
    mob: {
      rail: "Gare d'Annecy (TGV / TER Sillon Alpin)", railTime: "1 h 55 Sillon Alpin / 1 h 50 depuis Lyon",
      hwy: "A41 (Sortie 15.1 Annecy-Sud) · Aire d'Allonzier-la-Caille (31 km)", hwyTime: "1 h 35 sur A41 + 25 min montée du Semnoz",
      nat: "N508 puis D41 (route touristique du Semnoz)", natTime: "28 min depuis Annecy",
      bike: "Voie Verte du Lac d'Annecy + ascension du Semnoz (17 km à 7 %)", bikeTime: "1 h 25 vélo (18 km) depuis Annecy",
      approach: "Bus d'été Sibra (32 min) ou parking sommital au Crêt de Châtillon + 5 min à pied", totalTime: "~35 min depuis Annecy"
    }
  },
  {
    name: "Le Revard", lat: 45.6869, lng: 5.9850, alt: 1537, vis: "frequent",
    note: "Belvédère au-dessus d'Aix-les-Bains.",
    mob: {
      rail: "Gare d'Aix-les-Bains-Le Revard (TGV / TER Sillon Alpin)", railTime: "1 h 15 depuis Lyon / 15 min depuis Chambéry",
      hwy: "A41 (Sortie 14 Aix-les-Bains-Nord) · Aire de Drumettaz / Mouxy (22 km)", hwyTime: "1 h 35 sur A41 + 28 min montée D913",
      nat: "N201 puis D913 (route du Revard)", natTime: "28 min depuis Aix-les-Bains",
      bike: "ViaRhôna EV17 / Lac du Bourget + montée du Revard (20 km)", bikeTime: "1 h 35 vélo (21 km) depuis Aix-les-Bains",
      approach: "Bus Ondéa (30 min) ou parking direct au belvédère et passerelle panoramique (2 min)", totalTime: "~30 min depuis Aix-les-Bains"
    }
  },
  {
    name: "Crêt Chalam – Jura", lat: 46.2833, lng: 5.8389, alt: 1545, vis: "occasional",
    note: "Belvédère sauvage du Haut-Jura dominant la vallée de la Valserine.",
    mob: {
      rail: "Gare de Bellegarde-sur-Valserine (TGV Lyria / Ligne Haut-Bugey)", railTime: "1 h 10 Haut-Bugey depuis Bourg / 1 h 50 depuis Lyon",
      hwy: "A40 (Sortie 10/11 Bellegarde) · Aire de Ceignes-Haut-Bugey (36 km)", hwyTime: "2 h 15 sur A40 + 28 min vers Chézery-Forens",
      nat: "N5 (Col de la Faucille) / D991 vallée de la Valserine", natTime: "25 min depuis Bellegarde",
      bike: "Traversée du Jura à Vélo (GTJ) — secteur Valserine / La Pesse", bikeTime: "1 h 25 vélo (22 km) depuis Bellegarde",
      approach: "Randonnée forestière depuis La Pesse ou Menthières (1 h 15, 360 m D+)", totalTime: "~1 h 45 depuis Bellegarde"
    }
  },
  {
    name: "Grand Colombier", lat: 45.9006, lng: 5.7608, alt: 1534, vis: "occasional",
    note: "Point culminant du Bugey (Ain).",
    mob: {
      rail: "Gare de Culoz (Ligne Lyon – Ambérieu – Genève)", railTime: "1 h 50 Lyon–Genève (1 h 05 depuis Lyon)",
      hwy: "A40 (Sortie 11 Bellegarde) ou A42 · Aire de Ceignes-Haut-Bugey (48 km)", hwyTime: "45 min sur A42 + 40 min vers Culoz",
      nat: "N504 / D904 jusqu'à Culoz", natTime: "25 min depuis Culoz",
      bike: "ViaRhôna EV17 à Culoz + ascension mythique du Grand Colombier (18,3 km)", bikeTime: "1 h 45 vélo (1 255 m D+)",
      approach: "Parking du col du Grand Colombier (1 498 m) puis 15 min de sentier jusqu'à la croix", totalTime: "~45 min depuis Culoz"
    }
  },
  {
    name: "Crêt de la Neige", lat: 46.2706, lng: 5.9406, alt: 1720, vis: "occasional",
    note: "Point culminant du Jura.",
    mob: {
      rail: "Gare de Bellegarde-sur-Valserine (TGV Lyria / Ligne Haut-Bugey)", railTime: "1 h 10 Haut-Bugey / 25 min depuis Genève",
      hwy: "A40 (Sortie 11 Bellegarde ou 13 St-Julien) · Aire de Valleiry (34 km)", hwyTime: "2 h 15 sur A40 + 32 min jusqu'à Lélex",
      nat: "N5 Route Blanche du Jura / D991 Valserine", natTime: "55 min (52 km) sur N5 + D991",
      bike: "Traversée du Jura à Vélo (GTJ) — étape Lélex", bikeTime: "1 h 30 vélo (24 km) depuis Bellegarde",
      approach: "Télécabine de la Catheline (Lélex, 12 min) puis 1 h 10 de marche sur la crête", totalTime: "~1 h 55 depuis Bellegarde"
    }
  },
  {
    name: "Mont Rond – Col de la Faucille", lat: 46.3881, lng: 6.0347, alt: 1534, vis: "occasional",
    note: "Vue sur le Léman et les Alpes.",
    mob: {
      rail: "Gare de Bellegarde-sur-Valserine (TGV Lyria) ou Genève", railTime: "1 h 10 Haut-Bugey depuis Bourg",
      hwy: "A40 (Sortie 13 St-Julien / Genève) · Aire de Valleiry (38 km)", hwyTime: "2 h 15 sur A40 + 35 min via Gex",
      nat: "N5 Route Blanche du Jura (passage direct au col)", natTime: "55 min (52 km) Poligny – Col de la Faucille",
      bike: "Traversée du Jura à Vélo (GTJ) / montée N5 depuis Gex", bikeTime: "55 min vélo (11 km) depuis Gex",
      approach: "Télémix du Mont-Rond depuis le col de la Faucille (8 min) ou 45 min de sentier", totalTime: "~45 min depuis Bellegarde"
    }
  },
  {
    name: "Chamechaude", lat: 45.2878, lng: 5.7883, alt: 2082, vis: "occasional",
    note: "Point culminant de la Chartreuse.",
    mob: {
      rail: "Gare de Grenoble (TGV / Ligne Sillon Alpin)", railTime: "1 h 55 Sillon Alpin / 1 h 20 depuis Lyon",
      hwy: "A48 (Sortie 14 Grenoble-Bastille) · Aire de Voreppe (31 km)", hwyTime: "1 h 35 sur A41 + 28 min Col de Porte",
      nat: "N85 Route Napoléon / D512 via Corenc", natTime: "25 min depuis Grenoble",
      bike: "Voie Verte de l'Isère + montée Col de Porte (17 km à 6,5 %)", bikeTime: "1 h 25 vélo (18 km) depuis Grenoble",
      approach: "Bus Transisère 62 (35 min) + randonnée depuis le Col de Porte (1 h 45, 760 m D+)", totalTime: "~2 h 20 depuis Grenoble"
    }
  },
  {
    name: "Croix de Chamrousse", lat: 45.1269, lng: 5.8916, alt: 2253, vis: "occasional",
    note: "Belledonne, au-dessus de Grenoble.",
    mob: {
      rail: "Gare de Grenoble (TGV / Ligne Sillon Alpin)", railTime: "1 h 55 Sillon Alpin / 1 h 20 depuis Lyon",
      hwy: "A41 (Sortie 25 Domène / Uriage) · Aire d'Allonzier / Grésivaudan (34 km)", hwyTime: "1 h 35 sur A41 + 35 min montée Chamrousse",
      nat: "N85 Route Napoléon / D111 via Uriage-les-Bains", natTime: "40 min depuis Grenoble",
      bike: "Véloroute Grésivaudan + ascension Chamrousse (19 km)", bikeTime: "1 h 55 vélo (30 km) depuis Grenoble",
      approach: "Car Transisère T87 (50 min) + télécabine de la Croix (10 min) ou 1 h 45 rando", totalTime: "~1 h 05 depuis Grenoble"
    }
  },
  {
    name: "Mont d'Or – Doubs", lat: 46.7231, lng: 6.3539, alt: 1463, vis: "occasional",
    note: "Haut-Doubs, falaise face aux Alpes suisses et au Mont Blanc.",
    mob: {
      rail: "Gare de Frasne (Ligne TGV Lyria Dijon – Lausanne) ou Pontarlier", railTime: "1 h 55 (195 km) Dijon – Lausanne via Frasne",
      hwy: "A36 (Sortie 4 Besançon) · Aire de Besançon-Marchaux (82 km)", hwyTime: "2 h 05 sur A36 + 1 h 05 sur N57",
      nat: "N57 Besançon – Pontarlier – Vallorbe (sortie Jougne)", natTime: "1 h 05 (75 km) sur N57",
      bike: "Traversée du Jura à Vélo (GTJ) — étape Métabief", bikeTime: "7 h 30 GTJ (1 h 15 depuis Pontarlier)",
      approach: "Parking du Morond (1 410 m) puis 15 min de marche facile le long des falaises", totalTime: "~40 min depuis Frasne"
    }
  },
  {
    name: "Pic de l'Aigle – Jura", lat: 46.6186, lng: 5.8878, alt: 993, vis: "occasional",
    note: "Belvédère du Jura au-dessus des 4 Lacs (Ilay, Narlay, Petit et Grand Maclu).",
    mob: {
      rail: "Gare de Champagnole (TER Ligne des Hirondelles) ou Lons-le-Saunier", railTime: "45 min depuis Dole (correspondance Dijon–Lausanne)",
      hwy: "A39 Autoroute Verte (Sortie 8 Lons-le-Saunier) · Aire du Jura (52 km)", hwyTime: "1 h 25 sur A39 + 40 min plateau des Lacs",
      nat: "N5 Route Blanche / N83 via Poligny et Champagnole", natTime: "55 min sur N5 + 20 min D75",
      bike: "Traversée du Jura à Vélo (GTJ) / Boucle des 4 Lacs", bikeTime: "1 h 05 vélo (18 km) depuis Champagnole",
      approach: "Parking du belvédère des 4 Lacs (accès immédiat) + 20 min de sentier au Pic de l'Aigle", totalTime: "~45 min depuis Champagnole"
    }
  },
  {
    name: "Mont Poupet – Salins-les-Bains", lat: 46.9708, lng: 5.8753, alt: 853, vis: "occasional",
    note: "Promontoire jurassien isolé dominant Salins-les-Bains et la plaine de Saône.",
    mob: {
      rail: "Gare de Mouchard (Ligne TGV Lyria Dijon – Dole – Frasne)", railTime: "42 min depuis Dijon / 1 h 15 depuis Lausanne",
      hwy: "A39 Autoroute Verte (Sortie 7 Poligny) · Aire du Jura (28 km)", hwyTime: "1 h 25 sur A39 + 25 min vers Salins-les-Bains",
      nat: "N83 Bourg – Lons – Poligny – Besançon (sortie Mouchard)", natTime: "1 h 20 (105 km) sur N83",
      bike: "EuroVelo 6 (Dole) + liaison Salins-les-Bains / Mont Poupet", bikeTime: "1 h 20 vélo (24 km) depuis Dole",
      approach: "Route sinueuse jusqu'au parking sommital (830 m) puis 5 min à pied jusqu'à la croix", totalTime: "~25 min depuis Mouchard"
    }
  },
  {
    name: "Mont Saint-Cyr – Mâconnais", lat: 46.3653, lng: 4.7136, alt: 771, vis: "occasional",
    note: "Point culminant du Mâconnais, panorama sur la Bresse et le Mont Blanc.",
    mob: {
      rail: "Gare de Mâcon-Loché TGV / Mâcon-Ville (LGV Sud-Est & Ligne PLM)", railTime: "1 h 40 LGV Dijon–Lyon / 1 h 45 PLM",
      hwy: "A6 Autoroute du Soleil (Sortie 29 Mâcon-Sud) · Aire de Mâcon-St-Albain (28 km)", hwyTime: "1 h 50 sur A6 + 25 min via N79",
      nat: "N79 RCEA Mâcon – Paray (sortie Dompierre / Tramayes)", natTime: "1 h 05 (85 km) sur N79",
      bike: "Voie Bleue V50 Dijon–Mâcon + Voie Verte Bourgogne du Sud", bikeTime: "6 h 45 V50 + 1 h 25 montée Mâconnais",
      approach: "Parking du col de la Croix d'Auterre puis 15 min de sentier jusqu'à la table", totalTime: "~45 min depuis Mâcon"
    }
  },
  {
    name: "Lyon – Fourvière", lat: 45.7623, lng: 4.8225, alt: 290, vis: "rare",
    note: "Par temps très clair, en hiver, depuis l'esplanade.",
    mob: {
      rail: "Gare de Lyon-Part-Dieu / Perrache (LGV Sud-Est, PLM & Vallée du Rhône)", railTime: "1 h 40 LGV depuis Dijon / 1 h 50 depuis Genève",
      hwy: "A6 / A7 (Sortie Tunnel de Fourvière) · Aire de Limonest (13 km)", hwyTime: "1 h 50 sur A6 + 8 min Vieux-Lyon",
      nat: "N7 Vallée du Rhône / quais de Saône", natTime: "1 h 15 (95 km) Valence – Lyon",
      bike: "ViaRhôna EV17 & Voie Bleue V50 (confluence Rhône-Saône)", bikeTime: "9 h 30 ViaRhôna / 15 min depuis Part-Dieu",
      approach: "Métro D + Funiculaire de Fourvière F2 (3 min) jusqu'à l'esplanade de la basilique", totalTime: "~18 min depuis Part-Dieu"
    }
  },
  {
    name: "Crêt de l'Œillon – Pilat", lat: 45.3889, lng: 4.6164, alt: 1364, vis: "rare",
    note: "Belvédère emblématique du Pilat dominant la vallée du Rhône.",
    mob: {
      rail: "Gare de Saint-Étienne-Châteaucreux (Ligne Massif Central) ou Vienne", railTime: "2 h 25 Clermont–St-Étienne–Lyon",
      hwy: "A7 Vallée du Rhône (Sortie 11 Vienne-Sud) · Aire de St-Rambert (34 km)", hwyTime: "1 h 55 sur A7 + 35 min via Pélussin",
      nat: "N7 Valence – Orange / vallée du Rhône puis D7", natTime: "30 min depuis Vienne / Condrieu",
      bike: "Voie Verte du Pilat + ViaRhôna EV17 (Condrieu)", bikeTime: "2 h 30 vélo (42 km) voie verte Pilat",
      approach: "Parking direct au col de l'Œillon (1 340 m) puis 5 min à pied jusqu'au belvédère", totalTime: "~35 min depuis Vienne"
    }
  },
  {
    name: "Crêt de la Perdrix – Pilat", lat: 45.3603, lng: 4.5986, alt: 1432, vis: "rare",
    note: "Point culminant du Pilat.",
    mob: {
      rail: "Gare de Saint-Étienne-Châteaucreux (Ligne Massif Central)", railTime: "2 h 25 Clermont–St-Étienne–Lyon",
      hwy: "A7 Vallée du Rhône (Sortie 12 Chanas) · Aire de St-Rambert (39 km)", hwyTime: "1 h 55 sur A7 + 35 min via Le Bessat",
      nat: "N88 / D1082 (Col de la République) puis D8", natTime: "30 min depuis Saint-Étienne",
      bike: "Voie Verte du Pilat (42 km) + montée à la Jasserie", bikeTime: "2 h 30 vélo (42 km)",
      approach: "Parking de l'auberge de la Jasserie (1 310 m) puis 25 min de sentier facile", totalTime: "~1 h 00 depuis St-Étienne"
    }
  },
  {
    name: "Montagne de Beaune – Côte-d'Or", lat: 47.0378, lng: 4.8056, alt: 405, vis: "rare",
    note: "Au-dessus du vignoble de Beaune, vue dégagée par air sec.",
    mob: {
      rail: "Gare de Beaune (Ligne PLM Dijon – Lyon)", railTime: "1 h 45 PLM (20 min depuis Dijon)",
      hwy: "A6 Autoroute du Soleil (Sortie 24.1 Beaune-Sud) · Aire de Beaune-Tailly (9 km)", hwyTime: "1 h 50 sur A6 + 12 min vers Bouze-lès-Beaune",
      nat: "N74 / D974 (Route des Grands Crus)", natTime: "12 min depuis Beaune centre",
      bike: "Voie Bleue V50 Dijon–Mâcon / Voie des Vignes", bikeTime: "6 h 45 V50 + 25 min côte de Beaune",
      approach: "Parking de la Montagne Saint-Désiré / table d'orientation (accès immédiat)", totalTime: "~15 min depuis gare Beaune"
    }
  },
  {
    name: "Dijon – Mont Afrique", lat: 47.2858, lng: 4.9372, alt: 600, vis: "rare",
    note: "Belvédère emblématique près de Dijon, panorama réputé sur le massif.",
    mob: {
      rail: "Gare de Dijon-Ville (LGV Sud-Est, PLM & Ligne Dijon–Lausanne)", railTime: "1 h 35 TGV depuis Paris / 1 h 40 depuis Lyon",
      hwy: "A38 / A31 (Sortie Velars-sur-Ouche) · Aire de Gevrey-Chambertin (17 km)", hwyTime: "15 min depuis A31 via Corcelles-les-Monts",
      nat: "N5 / D905 jusqu'à Plombières puis route de Corcelles", natTime: "18 min depuis Dijon centre",
      bike: "Voie Bleue V50 Dijon–Mâcon & Canal de Bourgogne (Velars)", bikeTime: "50 min vélo (12 km) depuis Dijon",
      approach: "Parking de la tour hertzienne / César (580 m) puis 5 min à pied jusqu'à la falaise est", totalTime: "~25 min depuis gare Dijon"
    }
  },
  {
    name: "Dijon – Hauts de Daix / Talant", lat: 47.3489, lng: 4.9964, alt: 395, vis: "rare",
    note: "Depuis les hauteurs nord-ouest de Dijon, par atmosphère limpide.",
    mob: {
      rail: "Gare de Dijon-Ville (LGV Sud-Est, PLM & Dijon–Lausanne)", railTime: "1 h 35 TGV Paris–Dijon / 1 h 40 Dijon–Lyon",
      hwy: "A31 / A38 (Sortie 4 Dijon-Centre / Plombières) · Aire de Dijon-Brognon (16 km)", hwyTime: "10 min depuis A38 jusqu'à Daix",
      nat: "N5 / D971 (route de Troyes via Talant et Daix)", natTime: "10 min depuis Dijon centre",
      bike: "Voie Bleue V50 Dijon–Mâcon + côte de Talant", bikeTime: "22 min vélo (5 km) depuis gare Dijon",
      approach: "Bus Divia L5 / B10 (14 min) puis belvédère de Talant / réservoir de Daix (50 m)", totalTime: "~16 min depuis gare Dijon"
    }
  },
  {
    name: "Haut-Folin – Morvan", lat: 46.9964, lng: 4.0369, alt: 901, vis: "rare",
    note: "Point culminant du Morvan, horizon alpin visible par temps très clair.",
    mob: {
      rail: "Gare d'Autun (TER) ou Le Creusot TGV (LGV Sud-Est)", railTime: "1 h 20 TGV Paris–Le Creusot + 35 min car",
      hwy: "A6 Autoroute du Soleil (Sortie 23 Avallon ou 24 Beaune)", hwyTime: "1 h 50 sur A6 + 50 min traversée Morvan",
      nat: "N81 jusqu'à Autun puis D978 / D500", natTime: "30 min depuis Autun",
      bike: "Grande Traversée du Morvan (GTM) depuis Autun", bikeTime: "1 h 35 vélo (24 km) depuis Autun",
      approach: "Parking forestier de la Croix du Haut-Folin (880 m) puis 5 min à pied", totalTime: "~35 min depuis Autun"
    }
  },
  {
    name: "Mont Ventoux", lat: 44.1741, lng: 5.2789, alt: 1910, vis: "rare",
    note: "Le Géant de Provence, par atmosphère limpide.",
    mob: {
      rail: "Gare d'Avignon TGV (Ligne Vallée du Rhône)", railTime: "2 h 10 Vallée du Rhône Lyon–Avignon",
      hwy: "A7 Vallée du Rhône (Sortie 22 Orange-Sud) · Aire de Mornas (56 km)", hwyTime: "1 h 55 sur A7 + 1 h 05 montée Bédoin",
      nat: "N7 Valence – Orange (1 h 15) puis D974 via Bédoin", natTime: "1 h 15 (95 km) sur N7 + 50 min D974",
      bike: "ViaRhôna EV17 + ascension mythique par Bédoin (21,5 km à 7,5 %)", bikeTime: "1 h 50 vélo depuis Bédoin",
      approach: "Accès routier direct jusqu'au col des Tempêtes / observatoire (2 min à pied)", totalTime: "~1 h 05 depuis Avignon TGV"
    }
  },
  {
    name: "Ballon d'Alsace", lat: 47.8225, lng: 6.8453, alt: 1247, vis: "rare",
    note: "Sud des Vosges, vue lointaine vers les Alpes bernoises et le Mont Blanc.",
    mob: {
      rail: "Gare de Belfort-Montbéliard TGV / Belfort (Ligne Plaine d'Alsace)", railTime: "1 h 15 Strasbourg–Belfort / 2 h 15 depuis Paris",
      hwy: "A36 Beaune–Besançon–Mulhouse (Sortie 13 Belfort) · Aire Porte d'Alsace (41 km)", hwyTime: "2 h 05 sur A36 + 38 min via Giromagny",
      nat: "N66 Mulhouse – Thann – Col de Bussang (sortie St-Maurice)", natTime: "50 min (54 km) sur N66",
      bike: "EuroVelo 6 Dole–Besançon–Mulhouse + montée Ballon (13 km)", bikeTime: "9 h 00 EV6 + 1 h 50 depuis Belfort",
      approach: "Parking du col du Ballon d'Alsace (1 171 m) puis 15 min de sentier facile", totalTime: "~50 min depuis Belfort"
    }
  },
  {
    name: "Grand Ballon – Vosges", lat: 47.9017, lng: 7.0997, alt: 1424, vis: "rare",
    note: "Vosges ; les Alpes apparaissent au-dessus de la brume.",
    mob: {
      rail: "Gare de Mulhouse-Ville / Bollwiller (Ligne Plaine d'Alsace)", railTime: "1 h 15 Strasbourg–Colmar–Mulhouse–Belfort",
      hwy: "A35 Alsace (Sortie 15 Ensisheim) · Aire du Haut-Koenigsbourg (49 km)", hwyTime: "1 h 10 sur A35 + 40 min Route des Crêtes",
      nat: "N66 Mulhouse – Thann puis D431 Route des Crêtes", natTime: "50 min (54 km) sur N66",
      bike: "Véloroute des Vignobles d'Alsace + montée Grand Ballon (16 km)", bikeTime: "5 h 30 Vignobles + 1 h 30 ascension",
      approach: "Parking du col du Grand Ballon (1 343 m) puis 15 min de montée au radar", totalTime: "~45 min depuis Bollwiller"
    }
  },
  {
    name: "Hohneck – Vosges", lat: 48.0375, lng: 7.0164, alt: 1363, vis: "rare",
    note: "Crête vosgienne, visible notamment lors d'inversions thermiques.",
    mob: {
      rail: "Gare de Colmar (TGV / Ligne Plaine d'Alsace) puis TER Munster", railTime: "1 h 15 Plaine d'Alsace + 20 min TER Munster",
      hwy: "A35 Alsace (Sortie 23 Colmar) · Aire du Haut-Koenigsbourg (46 km)", hwyTime: "1 h 10 sur A35 + 45 min col de la Schlucht",
      nat: "N415 / D417 via Colmar, Munster et col de la Schlucht", natTime: "42 min depuis Colmar",
      bike: "Véloroute des Vignobles d'Alsace + montée col de la Schlucht", bikeTime: "5 h 30 Vignobles + 2 h 10 montée",
      approach: "Accès routier direct jusqu'au parking sommital du Hohneck (2 min à pied)", totalTime: "~50 min depuis Colmar"
    }
  },
  {
    name: "Puy de Dôme", lat: 45.7725, lng: 2.9644, alt: 1465, vis: "rare",
    note: "Exceptionnel : rares photos au lever du soleil.",
    mob: {
      rail: "Gare de Clermont-Ferrand (Ligne Massif Central)", railTime: "2 h 25 Clermont–St-Étienne–Lyon",
      hwy: "A89 Clermont–Lyon (Sortie 26 Vulcania) · Aire des Volcans (18 km)", hwyTime: "1 h 45 sur A89 + 20 min Maison de Site",
      nat: "N89 Clermont – Thiers / D941 col de Ceyssat", natTime: "45 min (48 km) sur N89",
      bike: "Voie Verte des Volcans (36 km)", bikeTime: "2 h 15 vélo (36 km)",
      approach: "Navette T2C + train à crémaillère Panoramique des Dômes (15 min) ou 45 min à pied", totalTime: "~40 min depuis Clermont"
    }
  },
  {
    name: "Puy de Sancy", lat: 45.5283, lng: 2.8142, alt: 1885, vis: "rare",
    note: "Point culminant du Massif central, horizon alpin par air très limpide.",
    mob: {
      rail: "Gare de Clermont-Ferrand (Ligne Massif Central) + car TER Mont-Dore", railTime: "2 h 25 Massif Central + 1 h 05 car Mont-Dore",
      hwy: "A89 Clermont–Lyon (Sortie 25 St-Julien-Puy-Lavèze)", hwyTime: "1 h 45 sur A89 + 45 min vers Le Mont-Dore",
      nat: "N89 / D983 via le col de la Croix-Morand", natTime: "50 min depuis Clermont-Ferrand",
      bike: "Voie Verte des Volcans + liaison massif du Sancy", bikeTime: "2 h 15 Volcans + 1 h 40 vers Mont-Dore",
      approach: "Téléphérique du Sancy (4 min) puis 20 min d'escaliers aménagés jusqu'au sommet", totalTime: "~1 h 15 depuis Clermont"
    }
  },
  {
    name: "Plomb du Cantal", lat: 45.0586, lng: 2.7614, alt: 1855, vis: "rare",
    note: "Sommet majeur des monts du Cantal, visibilité record au lever du jour.",
    mob: {
      rail: "Gare du Lioran (TER Aurillac – Clermont-Ferrand)", railTime: "1 h 50 TER depuis Clermont-Ferrand",
      hwy: "A75 (Sortie 28 Massiac) puis N122 vers Le Lioran", hwyTime: "1 h 35 depuis Clermont-Ferrand",
      nat: "N122 (tunnel du Lioran) / N89", natTime: "55 min depuis Massiac / Saint-Flour",
      bike: "Véloroute des Monts du Cantal / Col de Prat-de-Bouc", bikeTime: "1 h 25 vélo depuis Murat",
      approach: "Téléphérique du Plomb du Cantal depuis Le Lioran (5 min) + 10 min à pied", totalTime: "~20 min depuis gare Lioran"
    }
  },
  {
    name: "Puy de Goules – Chaîne des Puys", lat: 45.7950, lng: 2.9717, alt: 1146, vis: "rare",
    note: "Cône volcanique voisin du Puy de Dôme, belvédère circulaire sur les Puys et l'est.",
    mob: {
      rail: "Gare de Clermont-Ferrand (Ligne Massif Central)", railTime: "2 h 25 Clermont–St-Étienne–Lyon",
      hwy: "A89 Clermont–Lyon (Sortie 26 Vulcania) · Aire des Volcans (16 km)", hwyTime: "1 h 45 sur A89 + 18 min parking des Goules",
      nat: "N89 / D941 (route de Limoges jusqu'au parking des Goules)", natTime: "20 min depuis Clermont-Ferrand",
      bike: "Voie Verte des Volcans (36 km — passage au pied des Puys)", bikeTime: "2 h 15 vélo (36 km)",
      approach: "Randonnée facile depuis le parking des Goules (35 min, 170 m D+)", totalTime: "~55 min depuis Clermont"
    }
  }
];

// ============================================================================
// RÉSEAU FERROVIAIRE ("RAILS / VOIES FERRÉES") & VOIRIES AVEC TEMPS DE PARCOURS
// ============================================================================
const RAIL_LINES = [
  {
    name: "LGV Sud-Est (Paris – Montbard – Dijon – Mâcon – Lyon)",
    badge: "LGV · 1h35 / 1h40",
    time: "1h35 (Dijon–Paris) / 1h40 (Dijon–Lyon)",
    dist: "315 km / 195 km",
    speed: "300 km/h",
    cities: "Paris Gare de Lyon · Montbard · Dijon-Ville · Le Creusot TGV · Mâcon-Loché TGV · Lyon-Part-Dieu",
    coords: [[47.63, 4.33], [47.32, 5.03], [46.81, 4.44], [46.28, 4.78], [45.76, 4.86]]
  },
  {
    name: "Ligne Dijon – Dole – Frasne – Vallorbe – Lausanne (TGV Lyria)",
    badge: "Rail · 1h55",
    time: "1h55 (195 km)",
    dist: "195 km",
    speed: "110 km/h",
    cities: "Dijon-Ville · Dole · Mouchard · Frasne · Vallorbe · Lausanne",
    coords: [[47.32, 5.03], [47.09, 5.49], [46.97, 5.80], [46.86, 6.16], [46.71, 6.38], [46.52, 6.63]]
  },
  {
    name: "Ligne du Haut-Bugey (Bourg-en-Bresse – Nantua – Bellegarde – Genève)",
    badge: "Rail · 1h10",
    time: "1h10 (115 km)",
    dist: "115 km",
    speed: "100 km/h",
    cities: "Bourg-en-Bresse · Nurieux · Nantua · Bellegarde-sur-Valserine · Genève",
    coords: [[46.20, 5.21], [46.18, 5.52], [46.15, 5.61], [46.11, 5.82], [46.21, 6.14]]
  },
  {
    name: "Ligne Lyon – Ambérieu – Culoz – Bellegarde – Genève",
    badge: "Rail · 1h50",
    time: "1h50 (165 km)",
    dist: "165 km",
    speed: "95 km/h",
    cities: "Lyon-Part-Dieu · Ambérieu-en-Bugey · Tenay-Hauteville · Culoz · Bellegarde · Genève",
    coords: [[45.76, 4.86], [45.96, 5.34], [45.92, 5.61], [45.85, 5.78], [46.11, 5.82], [46.21, 6.14]]
  },
  {
    name: "Ligne des Alpes & Mont-Blanc Express (Annecy – St-Gervais – Chamonix)",
    badge: "Rail · 1h45",
    time: "1h45 (Annecy–Chamonix)",
    dist: "98 km",
    speed: "65 km/h",
    cities: "Annecy · La Roche-sur-Foron · Bonneville · Sallanches · St-Gervais-Le Fayet · Chamonix · Vallorcine",
    coords: [[45.90, 6.12], [46.07, 6.31], [46.08, 6.41], [45.94, 6.64], [45.91, 6.70], [45.92, 6.87], [46.03, 6.93]]
  },
  {
    name: "Ligne Sillon Alpin (Valence – Grenoble – Chambéry – Aix-les-Bains – Annecy)",
    badge: "Rail · 1h55",
    time: "1h55 (165 km)",
    dist: "165 km",
    speed: "95 km/h",
    cities: "Valence TGV · Romans · Grenoble · Chambéry · Aix-les-Bains · Annecy",
    coords: [[44.99, 4.98], [45.19, 5.71], [45.57, 5.92], [45.69, 5.91], [45.90, 6.12]]
  },
  {
    name: "Ligne PLM Dijon – Beaune – Chalon – Mâcon – Lyon",
    badge: "PLM · 1h45",
    time: "1h45 (197 km)",
    dist: "197 km",
    speed: "120 km/h",
    cities: "Dijon-Ville · Beaune · Chalon-sur-Saône · Tournus · Mâcon-Ville · Villefranche · Lyon",
    coords: [[47.32, 5.03], [47.02, 4.85], [46.78, 4.84], [46.56, 4.91], [46.30, 4.83], [45.99, 4.72], [45.76, 4.86]]
  },
  {
    name: "Ligne Plaine d'Alsace (Strasbourg – Colmar – Mulhouse – Belfort)",
    badge: "Rail · 1h15",
    time: "1h15 (140 km)",
    dist: "140 km",
    speed: "130 km/h",
    cities: "Strasbourg · Sélestat · Colmar · Bollwiller · Mulhouse-Ville · Belfort",
    coords: [[48.58, 7.73], [48.26, 7.44], [48.07, 7.35], [47.86, 7.26], [47.74, 7.34], [47.63, 6.85]]
  },
  {
    name: "Ligne Massif Central (Clermont-Ferrand – Saint-Étienne – Lyon)",
    badge: "Rail · 2h25",
    time: "2h25 (175 km)",
    dist: "175 km",
    speed: "80 km/h",
    cities: "Clermont-Ferrand · Thiers · Noirétable · Montbrison · Saint-Étienne · Givors · Lyon",
    coords: [[45.78, 3.10], [45.85, 3.54], [45.81, 3.76], [45.61, 4.07], [45.44, 4.40], [45.59, 4.77], [45.76, 4.86]]
  },
  {
    name: "Ligne Vallée du Rhône (Lyon – Valence – Montélimar – Avignon)",
    badge: "Rail · 2h10",
    time: "2h10 (230 km)",
    dist: "230 km",
    speed: "115 km/h",
    cities: "Lyon-Part-Dieu · Vienne · Valence-Ville · Montélimar · Orange · Avignon",
    coords: [[45.76, 4.86], [45.52, 4.87], [44.93, 4.89], [44.56, 4.74], [44.14, 4.81], [43.94, 4.81]]
  }
];

const HIGHWAYS = [
  { name: "A40 — Autoroute Blanche", badge: "A40 · 2h15", time: "2h15 · 215 km", dist: "215 km", speed: "110–130 km/h", cities: "Mâcon · Bourg-en-Bresse · Bellegarde · Annemasse · Bonneville · Sallanches · Le Fayet", coords: [[46.30, 4.83], [46.15, 5.45], [46.11, 5.83], [46.18, 6.23], [46.07, 6.41], [45.93, 6.64], [45.90, 6.70]] },
  { name: "A41 — Genève – Annecy – Chambéry – Grenoble", badge: "A41 · 1h35", time: "1h35 · 145 km", dist: "145 km", speed: "110–130 km/h", cities: "Saint-Julien-en-Genevois · Annecy · Aix-les-Bains · Chambéry · Grenoble", coords: [[46.14, 6.10], [45.91, 6.10], [45.69, 5.90], [45.57, 5.91], [45.20, 5.76]] },
  { name: "A43 — Lyon – Chambéry – Maurienne", badge: "A43 · 1h15", time: "1h15 · 110 km", dist: "110 km", speed: "110–130 km/h", cities: "Lyon · Bourgoin-Jallieu · Chambéry · Albertville (A430) · Saint-Michel-de-Maurienne", coords: [[45.72, 4.95], [45.57, 5.91], [45.66, 6.37], [45.21, 6.46]] },
  { name: "A39 — Autoroute Verte (Dijon – Bourg)", badge: "A39 · 1h25", time: "1h25 · 140 km", dist: "140 km", speed: "130 km/h", cities: "Dijon · Dole · Poligny · Lons-le-Saunier · Bourg-en-Bresse", coords: [[47.31, 5.09], [47.08, 5.45], [46.68, 5.51], [46.22, 5.25]] },
  { name: "A6 — Autoroute du Soleil (Dijon – Lyon)", badge: "A6 · 1h50", time: "1h50 · 195 km", dist: "195 km", speed: "130 km/h", cities: "Dijon / Beaune · Chalon-sur-Saône · Mâcon · Villefranche-sur-Saône · Lyon", coords: [[47.32, 5.04], [47.02, 4.85], [46.78, 4.85], [46.30, 4.82], [45.76, 4.82]] },
  { name: "A36 — Beaune – Besançon – Mulhouse", badge: "A36 · 2h05", time: "2h05 · 220 km", dist: "220 km", speed: "130 km/h", cities: "Beaune · Dole · Besançon · Montbéliard · Belfort · Mulhouse", coords: [[47.02, 4.86], [47.25, 6.00], [47.55, 6.85], [47.76, 7.33]] },
  { name: "A42 — Lyon – Pont-d'Ain", badge: "A42 · 45 min", time: "45 min · 70 km", dist: "70 km", speed: "130 km/h", cities: "Lyon · Pérouges · Ambérieu-en-Bugey · Pont-d'Ain (jonction A40)", coords: [[45.78, 4.92], [45.95, 5.29], [46.05, 5.34]] },
  { name: "A7 — Vallée du Rhône (Lyon – Orange)", badge: "A7 · 1h55", time: "1h55 · 205 km", dist: "205 km", speed: "130 km/h", cities: "Lyon · Vienne · Valence · Montélimar · Orange", coords: [[45.75, 4.83], [44.93, 4.89], [44.56, 4.75], [44.14, 4.81]] },
  { name: "A89 — Clermont-Ferrand – Lyon", badge: "A89 · 1h45", time: "1h45 · 175 km", dist: "175 km", speed: "110–130 km/h", cities: "Clermont-Ferrand · Thiers · Balbigny · Tarare · Lyon", coords: [[45.79, 3.12], [45.85, 3.55], [45.82, 4.72]] },
  { name: "A35 — Autoroute d'Alsace", badge: "A35 · 1h10", time: "1h10 · 125 km", dist: "125 km", speed: "110–130 km/h", cities: "Sélestat · Colmar · Ensisheim · Mulhouse · Saint-Louis", coords: [[48.25, 7.45], [48.07, 7.37], [47.76, 7.35]] }
];

const NATIONAL_ROADS = [
  { name: "N205 — Route Blanche (Le Fayet – Chamonix)", badge: "N205 · 22 min", time: "22 min · 20 km", dist: "20 km", speed: "70–90 km/h", cities: "Saint-Gervais-Le Fayet · Servoz · Les Houches · Chamonix-Mont-Blanc", coords: [[45.90, 6.70], [45.89, 6.79], [45.92, 6.87]] },
  { name: "N5 — Poligny – Morez – Col de la Faucille", badge: "N5 · 55 min", time: "55 min · 52 km", dist: "52 km", speed: "65–80 km/h", cities: "Poligny · Champagnole · Saint-Laurent-en-Grandvaux · Morez · Les Rousses · Col de la Faucille", coords: [[46.83, 5.71], [46.74, 5.91], [46.52, 6.01], [46.48, 6.06], [46.37, 6.02]] },
  { name: "N83 — Bourg – Lons – Poligny – Besançon", badge: "N83 · 1h20", time: "1h20 · 105 km", dist: "105 km", speed: "80 km/h", cities: "Bourg-en-Bresse · Lons-le-Saunier · Poligny · Arbois · Mouchard · Besançon", coords: [[46.21, 5.23], [46.67, 5.55], [46.83, 5.71], [46.97, 5.79], [47.23, 6.02]] },
  { name: "N57 — Besançon – Pontarlier – Vallorbe", badge: "N57 · 1h05", time: "1h05 · 75 km", dist: "75 km", speed: "75–90 km/h", cities: "Besançon · Ornans · Pontarlier · Les Hôpitaux-Neufs · Jougne / Vallorbe", coords: [[47.24, 6.02], [46.90, 6.35], [46.76, 6.39]] },
  { name: "N85 — Route Napoléon (Grenoble – Gap)", badge: "N85 · 1h45", time: "1h45 · 105 km", dist: "105 km", speed: "65–80 km/h", cities: "Grenoble · Vizille · Laffrey · La Mure · Corps · Gap", coords: [[45.18, 5.72], [45.07, 5.77], [44.82, 5.95], [44.56, 6.08]] },
  { name: "N79 — RCEA Mâcon – Paray", badge: "N79 · 1h05", time: "1h05 · 85 km", dist: "85 km", speed: "80–110 km/h", cities: "Mâcon · Prissé · Cluny · Charolles · Paray-le-Monial", coords: [[46.30, 4.80], [46.32, 4.65], [46.43, 4.28], [46.45, 4.12]] },
  { name: "N66 — Mulhouse – Thann – Col de Bussang", badge: "N66 · 50 min", time: "50 min · 54 km", dist: "54 km", speed: "70–90 km/h", cities: "Mulhouse · Cernay · Thann · Saint-Amarin · Saint-Maurice-sur-Moselle · Col de Bussang", coords: [[47.75, 7.33], [47.80, 7.10], [47.89, 6.86]] },
  { name: "N89 — Clermont-Ferrand – Thiers", badge: "N89 · 45 min", time: "45 min · 48 km", dist: "48 km", speed: "70–90 km/h", cities: "Col de Ceyssat · Clermont-Ferrand · Pont-du-Château · Lezoux · Thiers", coords: [[45.76, 2.96], [45.77, 3.08], [45.85, 3.54]] },
  { name: "N7 — Valence – Orange", badge: "N7 · 1h15", time: "1h15 · 95 km", dist: "95 km", speed: "80 km/h", cities: "Valence · Loriol · Montélimar · Pierrelatte · Bollène · Orange", coords: [[44.93, 4.89], [44.56, 4.75], [44.14, 4.81]] }
];

const BIKE_ROUTES = [
  { name: "ViaRhôna EV17 (Genève – Lyon)", badge: "Vélo · 9h30", time: "9h30 vélo · 185 km", dist: "185 km", speed: "20 km/h", cities: "Genève · Bellegarde · Seyssel · Culoz (Grand Colombier) · Morestel · Lyon", coords: [[46.20, 6.13], [46.10, 5.83], [45.85, 5.78], [45.76, 5.35], [45.76, 4.84]] },
  { name: "Voie Bleue V50 (Dijon – Mâcon)", badge: "Vélo · 6h45", time: "6h45 vélo · 130 km", dist: "130 km", speed: "19 km/h", cities: "Dijon · Saint-Jean-de-Losne · Chalon-sur-Saône · Tournus · Mâcon", coords: [[47.33, 5.02], [47.10, 5.26], [46.78, 4.86], [46.56, 4.91], [46.30, 4.83]] },
  { name: "EuroVelo 6 (Dole – Besançon – Mulhouse)", badge: "Vélo · 9h00", time: "9h00 vélo · 175 km", dist: "175 km", speed: "20 km/h", cities: "Dole · Besançon · Baume-les-Dames · Montbéliard · Belfort · Mulhouse", coords: [[47.09, 5.49], [47.24, 6.02], [47.51, 6.80], [47.63, 6.86], [47.75, 7.33]] },
  { name: "Voie Verte du Lac d'Annecy", badge: "Vélo · 1h45", time: "1h45 vélo · 35 km", dist: "35 km", speed: "20 km/h", cities: "Annecy · Sevrier · Saint-Jorioz · Doussard · Talloires · Veyrier-du-Lac", coords: [[45.90, 6.13], [45.85, 6.15], [45.79, 6.21], [45.88, 6.18]] },
  { name: "Voie Verte Chamonix – Vallorcine", badge: "Vélo · 1h30", time: "1h30 vélo · 22 km", dist: "22 km", speed: "15 km/h", cities: "Les Houches · Chamonix-Mont-Blanc · Les Praz · Argentière · Col des Montets · Vallorcine", coords: [[45.89, 6.79], [45.92, 6.87], [45.95, 6.90], [45.98, 6.93], [46.03, 6.93]] },
  { name: "Traversée du Jura à Vélo (GTJ)", badge: "Vélo · 7h30", time: "7h30 vélo · 135 km", dist: "135 km", speed: "18 km/h", cities: "Métabief · Mouthe · 4 Lacs · Les Rousses · Lajoux · Lélex · La Pesse", coords: [[46.77, 6.35], [46.62, 5.92], [46.48, 6.06], [46.30, 5.94], [46.28, 5.84]] },
  { name: "Véloroute des Vignobles d'Alsace", badge: "Vélo · 5h30", time: "5h30 vélo · 105 km", dist: "105 km", speed: "19 km/h", cities: "Sélestat · Ribeauvillé · Colmar · Eguisheim · Guebwiller · Cernay · Thann", coords: [[48.25, 7.42], [48.07, 7.31], [47.91, 7.21], [47.80, 7.17]] },
  { name: "Voie Verte du Pilat", badge: "Vélo · 2h30", time: "2h30 vélo · 42 km", dist: "42 km", speed: "17 km/h", cities: "Saint-Étienne · Le Bessat · Col de l'Œillon · Pélussin · Condrieu", coords: [[45.44, 4.40], [45.37, 4.52], [45.39, 4.62], [45.42, 4.76]] },
  { name: "Voie Verte des Volcans", badge: "Vélo · 2h15", time: "2h15 vélo · 36 km", dist: "36 km", speed: "16 km/h", cities: "Clermont-Ferrand · Royat · Col de Ceyssat · Puy de Dôme · Puy de Goules · Vulcania", coords: [[45.78, 3.08], [45.77, 2.97], [45.80, 2.97], [45.82, 2.94]] }
];

const STATIONS = [
  { name: "Gare de Dijon-Ville", lat: 47.3234, lng: 5.0272, lines: "LGV Sud-Est, PLM, Dijon–Lausanne (TGV Lyria / TER)" },
  { name: "Gare de Beaune", lat: 47.0228, lng: 4.8483, lines: "Ligne PLM Dijon – Lyon (TGV / TER)" },
  { name: "Gare de Mâcon-Loché TGV", lat: 46.2828, lng: 4.7789, lines: "LGV Sud-Est Paris – Genève / Alpes" },
  { name: "Gare de Lyon-Part-Dieu", lat: 45.7606, lng: 4.8594, lines: "Hub LGV Sud-Est, PLM, Genève, Alpes & Rhône" },
  { name: "Gare de Saint-Étienne-Châteaucreux", lat: 45.4433, lng: 4.3997, lines: "Ligne Massif Central Clermont – St-Étienne – Lyon" },
  { name: "Gare de Clermont-Ferrand", lat: 45.7789, lng: 3.1006, lines: "Ligne Massif Central & Intercités Paris" },
  { name: "Gare du Lioran", lat: 45.0819, lng: 2.7536, lines: "TER Aurillac – Clermont-Ferrand (accès Plomb du Cantal)" },
  { name: "Gare d'Avignon TGV", lat: 43.9217, lng: 4.7861, lines: "Ligne Vallée du Rhône & LGV Méditerranée" },
  { name: "Gare de Valence TGV", lat: 44.9919, lng: 4.9786, lines: "Ligne Sillon Alpin & Vallée du Rhône" },
  { name: "Gare de Grenoble", lat: 45.1914, lng: 5.7144, lines: "Ligne Sillon Alpin, TGV & Lyon" },
  { name: "Gare de Chambéry - Challes-les-Eaux", lat: 45.5711, lng: 5.9194, lines: "Ligne Sillon Alpin, TGV Paris – Milan" },
  { name: "Gare d'Aix-les-Bains-Le Revard", lat: 45.6881, lng: 5.9094, lines: "Ligne Sillon Alpin & Lyon – Genève" },
  { name: "Gare d'Annecy", lat: 45.9019, lng: 6.1217, lines: "Ligne des Alpes, Sillon Alpin & Léman Express" },
  { name: "Gare d'Annemasse", lat: 46.1992, lng: 6.2364, lines: "Léman Express (L1–L4), TGV & Vallée de l'Arve" },
  { name: "Gare de Bonneville", lat: 46.0772, lng: 6.4094, lines: "Ligne des Alpes & Léman Express L3" },
  { name: "Gare de Sallanches - Combloux - Megève", lat: 45.9358, lng: 6.6361, lines: "Ligne des Alpes (TGV / TER / Léman Express)" },
  { name: "Gare de Saint-Gervais-les-Bains-Le Fayet", lat: 45.9061, lng: 6.7014, lines: "Correspondance Ligne des Alpes & Mont-Blanc Express" },
  { name: "Gare de Chamonix-Mont-Blanc", lat: 45.9228, lng: 6.8736, lines: "Ligne Mont-Blanc Express (St-Gervais – Vallorcine)" },
  { name: "Gare d'Albertville", lat: 45.6731, lng: 6.3831, lines: "TER Tarentaise (accès Mont Bisanne / Les Saisies)" },
  { name: "Gare de Culoz", lat: 45.8450, lng: 5.7783, lines: "Ligne Lyon – Ambérieu – Culoz – Genève" },
  { name: "Gare de Bellegarde-sur-Valserine", lat: 46.1097, lng: 5.8239, lines: "Ligne du Haut-Bugey & TGV Lyria Genève" },
  { name: "Gare de Mouchard", lat: 46.9764, lng: 5.7989, lines: "Ligne Dijon – Dole – Frasne – Lausanne (accès Mont Poupet)" },
  { name: "Gare de Champagnole", lat: 46.7469, lng: 5.9061, lines: "TER Ligne des Hirondelles (accès Pic de l'Aigle)" },
  { name: "Gare de Frasne", lat: 46.8561, lng: 6.1583, lines: "Ligne Dijon – Frasne – Vallorbe – Lausanne (TGV Lyria)" },
  { name: "Gare de Besançon-Viotte", lat: 47.2469, lng: 6.0219, lines: "TGV & TER Franche-Comté" },
  { name: "Gare de Belfort-Montbéliard TGV", lat: 47.5853, lng: 6.8975, lines: "TGV Rhin-Rhône & Ligne Plaine d'Alsace" },
  { name: "Gare de Mulhouse-Ville", lat: 47.7422, lng: 7.3431, lines: "Ligne Plaine d'Alsace & TGV Rhin-Rhône" },
  { name: "Gare de Colmar", lat: 48.0731, lng: 7.3472, lines: "Ligne Plaine d'Alsace & TER Munster" }
];

const REST_AREAS = [
  { name: "Aire de Passy-Mont-Blanc", hwy: "A40", lat: 45.9150, lng: 6.6780, services: "Carburant, restauration, vue directe sur le massif du Mont-Blanc" },
  { name: "Aire de Bonneville", hwy: "A40", lat: 46.0710, lng: 6.3950, services: "Station-service 24/24, recharge électrique rapide, boutique" },
  { name: "Aire de Valleiry", hwy: "A40", lat: 46.1120, lng: 5.9650, services: "Aire de service, restauration, accès Salève & Haut-Jura" },
  { name: "Aire de Ceignes-Haut-Bugey", hwy: "A40", lat: 46.1220, lng: 5.4980, services: "Panorama viaduc de Sylans, carburant, espace pique-nique" },
  { name: "Aire d'Allonzier-la-Caille", hwy: "A41", lat: 46.0080, lng: 6.1120, services: "Carburant, restauration, vue pont de la Caille" },
  { name: "Aire de Drumettaz / Mouxy", hwy: "A41", lat: 45.6620, lng: 5.9120, services: "Aire de repos, accès Aix-les-Bains & Le Revard" },
  { name: "Aire de Sainte-Hélène-sur-Isère", hwy: "A430", lat: 45.6120, lng: 6.3150, services: "Carburant, bornes IRVE, porte d'entrée Beaufortain" },
  { name: "Aire de Voreppe", hwy: "A48", lat: 45.2850, lng: 5.6350, services: "Carburant, restauration, porte de la Chartreuse" },
  { name: "Aire de Limonest / Porte de Lyon", hwy: "A6", lat: 45.8380, lng: 4.7750, services: "Grande aire de service nord Lyon, recharge rapide" },
  { name: "Aire de Mâcon-Saint-Albain", hwy: "A6", lat: 46.4250, lng: 4.8650, services: "Station-service, restauration, accès Mâconnais" },
  { name: "Aire de Beaune-Tailly", hwy: "A6", lat: 46.9750, lng: 4.8350, services: "Carburant, espace détente vignoble de Beaune" },
  { name: "Aire de Gevrey-Chambertin", hwy: "A31", lat: 47.2250, lng: 5.0150, services: "Aire de repos, accès côte dijonnaise & Mont Afrique" },
  { name: "Aire du Jura", hwy: "A39", lat: 46.8450, lng: 5.5650, services: "Maison du Comté, carburant, recharge rapide, accès Jura" },
  { name: "Aire de Besançon-Marchaux", hwy: "A36", lat: 47.3150, lng: 6.1250, services: "Station-service, restauration, accès Haut-Doubs & Mont d'Or" },
  { name: "Aire du Haut-Koenigsbourg", hwy: "A35", lat: 48.2480, lng: 7.4250, services: "Carburant, vue château & Vosges, accès Hohneck" },
  { name: "Aire des Volcans d'Auvergne", hwy: "A89", lat: 45.8450, lng: 2.8650, services: "Station-service, vue Chaîne des Puys & Puy de Dôme" }
];

const COLORS = { frequent:"#3ecf8e", occasional:"#f5b942", rare:"#ef6b6b" };
const LABELS = { frequent:"Fréquente", occasional:"Par temps clair", rare:"Rare" };

// ============================================================================
// FONCTIONS GÉODÉSIQUES
// ============================================================================
function distanceKm(a, b) {
  const R = 6371, toRad = d => d * Math.PI / 180;
  const dLat = toRad(b[0] - a[0]), dLng = toRad(b[1] - a[1]);
  const h = Math.sin(dLat/2)**2 + Math.cos(toRad(a[0])) * Math.cos(toRad(b[0])) * Math.sin(dLng/2)**2;
  return 2 * R * Math.asin(Math.sqrt(h));
}

function bearingDeg(a, b) {
  const toRad = d => d * Math.PI / 180, toDeg = r => r * 180 / Math.PI;
  const lat1 = toRad(a[0]), lat2 = toRad(b[0]), dLng = toRad(b[1] - a[1]);
  const y = Math.sin(dLng) * Math.cos(lat2);
  const x = Math.cos(lat1) * Math.sin(lat2) - Math.sin(lat1) * Math.cos(lat2) * Math.cos(dLng);
  return (toDeg(Math.atan2(y, x)) + 360) % 360;
}

function cardinalDir(deg) {
  const dirs = ["N", "NNE", "NE", "ENE", "E", "ESE", "SE", "SSE", "S", "SSO", "SO", "OSO", "O", "ONO", "NO", "NNO"];
  return dirs[Math.round(deg / 22.5) % 16];
}

function destinationPoint(lat, lng, distKm, bearing) {
  const R = 6371, toRad = d => d * Math.PI / 180, toDeg = r => r * 180 / Math.PI;
  const d = distKm / R, brng = toRad(bearing);
  const lat1 = toRad(lat), lng1 = toRad(lng);
  const lat2 = Math.asin(Math.sin(lat1) * Math.cos(d) + Math.cos(lat1) * Math.sin(d) * Math.cos(brng));
  const lng2 = lng1 + Math.atan2(Math.sin(brng) * Math.sin(d) * Math.cos(lat1), Math.cos(d) - Math.sin(lat1) * Math.sin(lat2));
  return [toDeg(lat2), toDeg(lng2)];
}

function buildFovPolygon(p, globalRadiusKm, globalAngleDeg) {
  const effectiveKm = Math.min(p.fovKm ?? globalRadiusKm, p.km);
  const angleDeg = p.fov ?? globalAngleDeg;
  const half = angleDeg / 2;
  const steps = Math.max(10, Math.round(angleDeg / 2));
  const coords = [[p.lat, p.lng]];
  for (let i = 0; i <= steps; i++) {
    const angle = p.azimut - half + (angleDeg * i) / steps;
    coords.push(destinationPoint(p.lat, p.lng, effectiveKm, angle));
  }
  coords.push([p.lat, p.lng]);
  return coords;
}

// Calcul du point milieu d'une polyligne pour placer le badge de temps de parcours
function getPolylineMidpoint(coords) {
  if (!coords || coords.length === 0) return [46.5, 5.5];
  if (coords.length === 1) return coords[0];
  let total = 0;
  const segs = [];
  for (let i = 0; i < coords.length - 1; i++) {
    const d = distanceKm(coords[i], coords[i + 1]);
    segs.push(d);
    total += d;
  }
  let target = total / 2;
  for (let i = 0; i < segs.length; i++) {
    if (target <= segs[i]) {
      const ratio = segs[i] === 0 ? 0 : target / segs[i];
      return [
        coords[i][0] + (coords[i + 1][0] - coords[i][0]) * ratio,
        coords[i][1] + (coords[i + 1][1] - coords[i][1]) * ratio
      ];
    }
    target -= segs[i];
  }
  return coords[Math.floor(coords.length / 2)];
}

console.assert(POINTS.length === 37, "37 points attendus");
POINTS.forEach((p, idx) => {
  p.id = idx;
  p.km = distanceKm([p.lat, p.lng], MONT_BLANC);
  p.azimut = bearingDeg([p.lat, p.lng], MONT_BLANC);
});
POINTS.sort((a, b) => a.km - b.km);

// ============================================================================
// INITIALISATION CARTE & 4 FONDS SANS CLÉ API
// ============================================================================
const FRANCE = L.latLngBounds([41.2, -5.5], [51.3, 9.8]);
const map = L.map("map", { maxBounds: FRANCE.pad(0.1), minZoom: 5 }).fitBounds([[44.2, 2.5], [48.3, 7.6]]);

const BASE_LAYERS = {
  dark: L.tileLayer("https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png", {
    maxZoom: 19, subdomains: "abcd", attribution: "© OpenStreetMap, © CARTO"
  }),
  darkEsri: L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/tile/{z}/{y}/{x}", {
    maxZoom: 16, attribution: "© Esri, HERE, Garmin, © OpenStreetMap"
  }),
  topo: L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/{z}/{y}/{x}", {
    maxZoom: 18, attribution: "© Esri, HERE, Garmin, USGS, © OpenStreetMap"
  }),
  light: L.tileLayer("https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png", {
    maxZoom: 19, subdomains: "abcd", attribution: "© OpenStreetMap, © CARTO"
  })
};

let currentBaseKey = "dark";
BASE_LAYERS.dark.addTo(map);

// ============================================================================
// ANNEAUX DE DISTANCE GÉODÉSIQUES (50, 100, 200, 300 KM)
// ============================================================================
const ringsGroup = L.layerGroup().addTo(map);
const distanceRings = [50, 100, 200, 300].map(km => {
  const circle = L.circle(MONT_BLANC, {
    radius: km * 1000, color: "#38bdf8", weight: 1.1, opacity: 0.5,
    dashArray: "4 6", fill: false, interactive: false
  }).addTo(ringsGroup);

  L.marker([MONT_BLANC[0] + km / 111, MONT_BLANC[1]], {
    interactive: false,
    icon: L.divIcon({ className: "", html: `<span class="ring-label">${km} km</span>` })
  }).addTo(ringsGroup);

  return circle;
});

// Marqueur Mont Blanc
L.marker(MONT_BLANC, {
  title: "Mont Blanc",
  icon: L.divIcon({ className: "", html: '<div style="font-size:28px;transform:translate(-8px,-14px);filter:drop-shadow(0 2px 6px rgba(0,0,0,.75))">🏔️</div>' })
}).addTo(map).bindPopup("<b>Mont Blanc</b><br>4 806 m — Toit des Alpes");

// ============================================================================
// CALQUES D'INFRASTRUCTURES + RAILS + BADGES TEMPS DE PARCOURS SUR VOIRIES
// ============================================================================
const infraLayers = {
  rails: L.layerGroup().addTo(map),
  stations: L.layerGroup().addTo(map),
  highways: L.layerGroup().addTo(map),
  nationals: L.layerGroup().addTo(map),
  bikes: L.layerGroup().addTo(map),
  restAreas: L.layerGroup().addTo(map)
};

// Groupes de badges de temps de parcours associés à chaque calque de voirie
const roadTimeGroups = {
  rails: L.layerGroup().addTo(map),
  highways: L.layerGroup().addTo(map),
  nationals: L.layerGroup().addTo(map),
  bikes: L.layerGroup().addTo(map)
};
let showRoadTimes = true;

function createRoadPopup(icon, title, item, accentColor) {
  return `
    <b>${icon} ${title}</b><br>
    <span style="color:${accentColor};font-weight:700">⏱️ Temps de parcours : ${item.time}</span><br>
    📏 Distance : <b>${item.dist}</b> · Vitesse moy. : <b>${item.speed}</b><br>
    <span style="color:#93a4b3;font-size:.8rem">📍 Desservies : ${item.cities}</span>
  `;
}

function attachRoadBadge(group, coords, badgeText, cssClass, popupHtml) {
  const mid = getPolylineMidpoint(coords);
  const marker = L.marker(mid, {
    icon: L.divIcon({
      className: "",
      html: `<div class="road-time-badge ${cssClass}" title="Cliquer pour le détail de la voirie">${badgeText}</div>`,
      iconSize: [0, 0]
    })
  }).bindPopup(popupHtml);
  marker.addTo(group);
}

// 1. RAILS / VOIES FERRÉES (Double trait violet/magenta #c084fc + traverses pointillées #f5d0fe)
RAIL_LINES.forEach(rl => {
  const popup = createRoadPopup("🚆", rl.name, rl, "#c084fc");
  // Fond rail continu violet/magenta
  L.polyline(rl.coords, { color: "#c084fc", weight: 4.5, opacity: 0.85 })
    .bindPopup(popup)
    .addTo(infraLayers.rails);
  // Traverses ferroviaires pointillées claires #f5d0fe
  L.polyline(rl.coords, { color: "#f5d0fe", weight: 2.2, opacity: 0.95, dashArray: "3 7" })
    .bindPopup(popup)
    .addTo(infraLayers.rails);
  attachRoadBadge(roadTimeGroups.rails, rl.coords, `🚆 ${rl.badge}`, "rt-rail", popup);
});

// 2. AUTOROUTES (#f97316 orange)
HIGHWAYS.forEach(hw => {
  const popup = createRoadPopup("🛣️", hw.name, hw, "#f97316");
  L.polyline(hw.coords, { color: "#f97316", weight: 3.6, opacity: 0.82 })
    .bindPopup(popup)
    .addTo(infraLayers.highways);
  attachRoadBadge(roadTimeGroups.highways, hw.coords, `🛣️ ${hw.badge}`, "rt-hwy", popup);
});

// 3. ROUTES NATIONALES (#38bdf8 bleu clair)
NATIONAL_ROADS.forEach(nr => {
  const popup = createRoadPopup("🪧", nr.name, nr, "#38bdf8");
  L.polyline(nr.coords, { color: "#38bdf8", weight: 2.8, opacity: 0.86 })
    .bindPopup(popup)
    .addTo(infraLayers.nationals);
  attachRoadBadge(roadTimeGroups.nationals, nr.coords, `🪧 ${nr.badge}`, "rt-nat", popup);
});

// 4. VOIES VÉLOS / VÉLOROUTES (#22c55e vert émeraude pointillé)
BIKE_ROUTES.forEach(br => {
  const popup = createRoadPopup("🚴", br.name, br, "#22c55e");
  L.polyline(br.coords, { color: "#22c55e", weight: 2.8, opacity: 0.9, dashArray: "6 6" })
    .bindPopup(popup)
    .addTo(infraLayers.bikes);
  attachRoadBadge(roadTimeGroups.bikes, br.coords, `🚴 ${br.badge}`, "rt-bike", popup);
});

// 5. GARES PRINCIPALES (28)
STATIONS.forEach(st => {
  L.marker([st.lat, st.lng], {
    icon: L.divIcon({
      className: "",
      html: '<div class="infra-icon infra-station" title="Gare principale">🚉</div>',
      iconSize: [22, 22], iconAnchor: [11, 11]
    })
  }).bindPopup(`<b>🚉 ${st.name}</b><br><span style="color:#c084fc">${st.lines}</span>`)
    .addTo(infraLayers.stations);
});

// 6. AIRES DE REPOS & DE SERVICE (16)
REST_AREAS.forEach(ra => {
  L.marker([ra.lat, ra.lng], {
    icon: L.divIcon({
      className: "",
      html: '<div class="infra-icon infra-rest" title="Aire de repos / service">🅿️</div>',
      iconSize: [20, 20], iconAnchor: [10, 10]
    })
  }).bindPopup(`<b>🅿️ ${ra.name} (${ra.hwy})</b><br>${ra.services}`)
    .addTo(infraLayers.restAreas);
});

function syncRoadTimeBadges() {
  Object.keys(roadTimeGroups).forEach(key => {
    const layerActive = map.hasLayer(infraLayers[key]);
    const shouldShow = showRoadTimes && layerActive;
    if (shouldShow) {
      if (!map.hasLayer(roadTimeGroups[key])) roadTimeGroups[key].addTo(map);
    } else if (map.hasLayer(roadTimeGroups[key])) {
      roadTimeGroups[key].remove();
    }
  });
}

// ============================================================================
// GESTION DES POINTS DE VUE, CÔNES FOV ET FICHE MOBILITÉ
// ============================================================================
let sightLine = null;
let selectedPoint = null;
let currentFilter = "all";
let searchQuery = "";
let showFov = true;
let fovRadiusKm = DEFAULT_FOV_KM;
let fovAngleDeg = DEFAULT_FOV_DEG;

function switchTab(tabName) {
  const isList = tabName === "list";
  document.getElementById("tabBtnList").setAttribute("aria-selected", isList);
  document.getElementById("tabBtnMob").setAttribute("aria-selected", !isList);
  document.getElementById("panelList").classList.toggle("active", isList);
  document.getElementById("panelMob").classList.toggle("active", !isList);
}

document.getElementById("tabBtnList").onclick = () => switchTab("list");
document.getElementById("tabBtnMob").onclick = () => switchTab("mob");

function renderMobilityPanel(p) {
  const azLabel = `${Math.round(p.azimut)}° ${cardinalDir(p.azimut)}`;
  const m = p.mob;
  document.getElementById("mobilityDetail").innerHTML = `
    <div class="mob-header">
      <div class="mob-title">${p.name}</div>
      <div class="mob-badges">
        <span class="badge">📏 ${Math.round(p.km)} km du Mont Blanc</span>
        <span class="badge">⛰️ ${p.alt.toLocaleString("fr-FR")} m</span>
        <span class="badge">🧭 ${azLabel}</span>
        <span class="badge" style="color:${COLORS[p.vis]}">● ${LABELS[p.vis]}</span>
      </div>
      <p class="mob-note">${p.note}</p>
    </div>

    <div class="mob-cards">
      <div class="mob-card rail">
        <div class="mob-card-top">
          <span class="mob-card-label">1. Gare principale &amp; Rails</span>
          <span class="mob-time">${m.railTime}</span>
        </div>
        <div class="mob-card-main">${m.rail}</div>
      </div>

      <div class="mob-card hwy">
        <div class="mob-card-top">
          <span class="mob-card-label">2. Autoroute &amp; Aire de repos</span>
          <span class="mob-time">${m.hwyTime}</span>
        </div>
        <div class="mob-card-main">${m.hwy}</div>
      </div>

      <div class="mob-card nat">
        <div class="mob-card-top">
          <span class="mob-card-label">3. Route nationale</span>
          <span class="mob-time">${m.natTime}</span>
        </div>
        <div class="mob-card-main">${m.nat}</div>
      </div>

      <div class="mob-card bike">
        <div class="mob-card-top">
          <span class="mob-card-label">4. Voie vélo / Véloroute</span>
          <span class="mob-time">${m.bikeTime}</span>
        </div>
        <div class="mob-card-main">${m.bike}</div>
      </div>

      <div class="mob-card approach">
        <div class="mob-card-top">
          <span class="mob-card-label">5. Approche finale &amp; durée totale</span>
          <span class="mob-time">${m.totalTime}</span>
        </div>
        <div class="mob-card-main" style="font-weight:500">${m.approach}</div>
      </div>
    </div>
  `;
}

function getPopupHtml(p) {
  const azLabel = `${Math.round(p.azimut)}° ${cardinalDir(p.azimut)}`;
  const activeAngle = p.fov ?? fovAngleDeg;
  const m = p.mob;
  return `
    <b>${p.name}</b><br>
    ${p.alt.toLocaleString("fr-FR")} m · <b>${Math.round(p.km)} km</b> · Azimut <b>${azLabel}</b> (${activeAngle}°)<br>
    Visibilité : <b style="color:${COLORS[p.vis]}">${LABELS[p.vis]}</b><br>
    <i>${p.note}</i>
    <div class="popup-mob-grid">
      <div class="popup-mob-row">🚆 <span><b>Rails :</b> ${m.rail} <i>(${m.railTime})</i></span></div>
      <div class="popup-mob-row">🛣️ <span><b>Autoroute :</b> ${m.hwy} <i>(${m.hwyTime})</i></span></div>
      <div class="popup-mob-row">🪧 <span><b>Nationale :</b> ${m.nat} <i>(${m.natTime})</i></span></div>
      <div class="popup-mob-row">🚴 <span><b>Vélo :</b> ${m.bike} <i>(${m.bikeTime})</i></span></div>
      <div class="popup-mob-row">🥾 <span><b>Approche :</b> ${m.approach} <b>(${m.totalTime})</b></span></div>
    </div>
    <button class="popup-btn" onclick="window.openMobilityTab(${p.id})">🧭 Ouvrir la fiche mobilité complète</button>
  `;
}

window.openMobilityTab = function(pointId) {
  const target = POINTS.find(pt => pt.id === pointId);
  if (target) {
    selectPoint(target);
    switchTab("mob");
  }
};

const markers = POINTS.map(p => {
  const cone = L.polygon(buildFovPolygon(p, fovRadiusKm, fovAngleDeg), {
    color: COLORS[p.vis], weight: 1.4, opacity: 0.85,
    fillColor: COLORS[p.vis], fillOpacity: 0.24, interactive: false
  }).addTo(map);

  const m = L.circleMarker([p.lat, p.lng], {
    radius: 7.5, color: "#0b131b", weight: 2, fillColor: COLORS[p.vis], fillOpacity: 1
  }).addTo(map).bindPopup(() => getPopupHtml(p));

  m.on("click", () => selectPoint(p));
  return { p, m, cone };
});

function matchesFilterAndSearch(p) {
  const visOk = currentFilter === "all" || p.vis === currentFilter;
  if (!visOk) return false;
  if (!searchQuery) return true;
  const hay = `${p.name} ${p.note} ${p.mob.rail} ${p.mob.hwy} ${p.mob.nat} ${p.mob.bike}`.toLowerCase();
  return hay.includes(searchQuery);
}

function updateVisualStyles() {
  const isDark = currentBaseKey === "dark" || currentBaseKey === "darkEsri";
  document.getElementById("map").classList.toggle("theme-dark", isDark);

  distanceRings.forEach(ring => {
    ring.setStyle({
      color: isDark ? "#38bdf8" : "#1d5f99",
      opacity: isDark ? 0.5 : 0.42
    });
  });

  markers.forEach(({ p, m, cone }) => {
    const isMatched = matchesFilterAndSearch(p);
    m.setStyle({ color: isDark ? "#0b131b" : "#ffffff" });

    const visible = showFov && isMatched;
    if (visible) {
      cone.setLatLngs(buildFovPolygon(p, fovRadiusKm, fovAngleDeg));
      const isSelected = selectedPoint === p;
      cone.setStyle({
        weight: isSelected ? 2.5 : 1.4,
        opacity: isSelected ? 1 : (isDark ? 0.85 : 0.7),
        fillOpacity: isSelected ? 0.42 : (isDark ? 0.24 : 0.18)
      });
      if (!map.hasLayer(cone)) cone.addTo(map);
    } else if (map.hasLayer(cone)) {
      cone.remove();
    }
  });
}

function selectPoint(p) {
  selectedPoint = p;
  if (sightLine) sightLine.remove();
  sightLine = L.polyline([[p.lat, p.lng], MONT_BLANC], {
    color: COLORS[p.vis], weight: 3, dashArray: "8 6"
  }).addTo(map);

  renderMobilityPanel(p);
  document.querySelectorAll("#list li button").forEach(btn => {
    btn.classList.toggle("selected", Number(btn.dataset.pid) === p.id);
  });
  updateVisualStyles();
}

const listEl = document.getElementById("list");
function renderList() {
  listEl.innerHTML = "";
  markers.forEach(({ p, m }) => {
    const show = matchesFilterAndSearch(p);
    show ? m.addTo(map) : m.remove();
    if (!show) return;

    const azLabel = `${Math.round(p.azimut)}° ${cardinalDir(p.azimut)}`;
    const li = document.createElement("li");
    const btn = document.createElement("button");
    btn.dataset.pid = p.id;
    if (selectedPoint === p) btn.classList.add("selected");
    btn.innerHTML = `
      <i class="dot" style="background:${COLORS[p.vis]}"></i>
      <span>
        <span class="name">${p.name}</span><br>
        <span class="meta">${Math.round(p.km)} km · ${p.alt.toLocaleString("fr-FR")} m · ${azLabel}</span>
        <span class="mini-mob">🚆 ${p.mob.rail.split("—")[0].trim()} · 🛣️ ${p.mob.hwy.split("(")[0].trim()}</span>
      </span>
    `;
    btn.onclick = () => {
      map.flyTo([p.lat, p.lng], Math.max(map.getZoom(), 9));
      m.openPopup();
      selectPoint(p);
    };
    li.appendChild(btn);
    listEl.appendChild(li);
  });
  updateVisualStyles();
}

// ============================================================================
// ÉVÉNEMENTS INTERFACE (FONDS, FILTRES, RECHERCHE, CÔNES, CALQUES & TEMPS)
// ============================================================================
document.querySelectorAll(".basemaps button").forEach(b => b.onclick = () => {
  const nextKey = b.dataset.base;
  if (nextKey === currentBaseKey) return;
  document.querySelectorAll(".basemaps button").forEach(x => x.setAttribute("aria-pressed", x === b));
  map.removeLayer(BASE_LAYERS[currentBaseKey]);
  BASE_LAYERS[nextKey].addTo(map);
  currentBaseKey = nextKey;
  updateVisualStyles();
});

document.querySelectorAll(".filters button").forEach(b => b.onclick = () => {
  document.querySelectorAll(".filters button").forEach(x => x.setAttribute("aria-pressed", x === b));
  currentFilter = b.dataset.f;
  renderList();
});

const searchInput = document.getElementById("searchInput");
const searchClear = document.getElementById("searchClear");
searchInput.oninput = () => {
  searchQuery = searchInput.value.trim().toLowerCase();
  searchClear.style.display = searchQuery ? "block" : "none";
  renderList();
};
searchClear.onclick = () => {
  searchInput.value = "";
  searchQuery = "";
  searchClear.style.display = "none";
  renderList();
};

const fovToggle = document.getElementById("fovToggle");
const ringsToggle = document.getElementById("ringsToggle");
const fovRange = document.getElementById("fovRange");
const fovVal = document.getElementById("fovVal");
const fovAngleRange = document.getElementById("fovAngleRange");
const fovAngleVal = document.getElementById("fovAngleVal");
const fovSliders = document.getElementById("fovSliders");

fovRange.value = DEFAULT_FOV_KM;
fovVal.textContent = `${DEFAULT_FOV_KM} km`;
fovAngleRange.value = DEFAULT_FOV_DEG;
fovAngleVal.textContent = `${DEFAULT_FOV_DEG}°`;

fovToggle.onchange = () => {
  showFov = fovToggle.checked;
  fovSliders.style.opacity = showFov ? "1" : "0.45";
  fovRange.disabled = !showFov;
  fovAngleRange.disabled = !showFov;
  updateVisualStyles();
};

ringsToggle.onchange = () => {
  ringsToggle.checked ? ringsGroup.addTo(map) : ringsGroup.remove();
};

fovRange.oninput = () => {
  fovRadiusKm = Number(fovRange.value);
  fovVal.textContent = `${fovRadiusKm} km`;
  updateVisualStyles();
};

fovAngleRange.oninput = () => {
  fovAngleDeg = Number(fovAngleRange.value);
  fovAngleVal.textContent = `${fovAngleDeg}°`;
  updateVisualStyles();
};

// Bascule des calques d'infrastructure
document.querySelectorAll(".layer-chip[data-layer]").forEach(chip => chip.onclick = () => {
  const key = chip.dataset.layer;
  const active = chip.getAttribute("aria-pressed") === "true";
  const nextState = !active;
  chip.setAttribute("aria-pressed", nextState);
  if (nextState) {
    infraLayers[key].addTo(map);
  } else {
    infraLayers[key].remove();
  }
  syncRoadTimeBadges();
});

// Bouton toggle "⏱️ Temps voiries"
const toggleRoadTimesBtn = document.getElementById("toggleRoadTimes");
toggleRoadTimesBtn.onclick = () => {
  showRoadTimes = !showRoadTimes;
  toggleRoadTimesBtn.setAttribute("aria-pressed", showRoadTimes);
  syncRoadTimeBadges();
};

renderList();
</script>
</body>
</html>
