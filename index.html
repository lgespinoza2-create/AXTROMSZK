<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Suzuki Store Cuenca — Consola Posventa & Kanban</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
  <style>
    :root {
      --szk-blue: #001f3f;
      --szk-blue-mid: #0a315e;
      --szk-red: #df0a2d;
      --szk-red-dark: #b80825;
      --bg-body: #f1f5f9;
      --bg-surface: #ffffff;
      --text-main: #0f172a;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --sla-green: #16a34a;
      --sla-green-bg: #dcfce7;
      --sla-amber: #d97706;
      --sla-amber-bg: #fef3c7;
      --sla-red: #dc2626;
      --sla-red-bg: #fee2e2;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
      --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, -apple-system, sans-serif; }
    body { margin: 0; padding: 0; background: var(--bg-body); color: var(--text-main); display: flex; height: 100vh; overflow: hidden; }

    /* ================= LOGIN ================= */
    #loginScreen {
      position: fixed; inset: 0; background: linear-gradient(135deg, #00152b 0%, #002855 100%);
      display: flex; align-items: center; justify-content: center; z-index: 9999;
    }
    .login-card {
      background: #fff; width: 420px; max-width: 92vw; padding: 36px 36px 28px;
      border-radius: 14px; box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
      text-align: center; border-top: 6px solid var(--szk-red);
    }
    .login-logo {
      width: 56px; height: 56px; margin: 0 auto 12px; background: var(--szk-blue);
      color: #fff; border-radius: 12px; display: flex; align-items: center; justify-content: center;
      font-size: 30px; font-weight: 900; font-style: italic; letter-spacing: -1px;
    }
    .login-title { margin: 0; color: var(--szk-blue); font-size: 24px; font-weight: 900; letter-spacing: 1px; }
    .login-subtitle { margin: 4px 0 22px; color: var(--text-muted); font-size: 13px; font-weight: 600; }
    .input-wrap { position: relative; margin-bottom: 14px; }
    .input-wrap i { position: absolute; left: 13px; top: 14px; color: #94a3b8; font-size: 14px; }
    .input-login {
      width: 100%; padding: 11px 12px 11px 38px; border: 1px solid #cbd5e1;
      border-radius: 8px; font-size: 14px; transition: border 0.2s;
    }
    .input-login:focus { outline: none; border-color: var(--szk-blue); box-shadow: 0 0 0 3px rgba(0, 31, 63, 0.1); }
    .btn-login-main {
      width: 100%; padding: 12px; background: var(--szk-blue); color: #fff; border: none;
      border-radius: 8px; font-weight: 700; font-size: 14px; cursor: pointer; transition: 0.2s;
    }
    .btn-login-main:hover { background: #001226; }
    .quick-users { margin-top: 18px; padding-top: 14px; border-top: 1px solid var(--border); }
    .quick-users-label { font-size: 11px; color: var(--text-muted); margin-bottom: 8px; font-weight: 600; text-transform: uppercase; }
    .quick-chips { display: flex; flex-wrap: wrap; gap: 6px; justify-content: center; }
    .chip-user {
      font-size: 11px; padding: 4px 9px; border-radius: 99px; border: 1px solid #cbd5e1;
      background: #f8fafc; color: var(--szk-blue); cursor: pointer; font-weight: 600; transition: 0.15s;
    }
    .chip-user:hover { background: var(--szk-blue); color: #fff; border-color: var(--szk-blue); }

    /* ================= SIDEBAR ================= */
    .sidebar {
      width: 84px; background: var(--szk-blue); display: flex; flex-direction: column;
      align-items: center; padding: 16px 0; z-index: 100; box-shadow: 2px 0 12px rgba(0, 0, 0, 0.12);
      flex-shrink: 0;
    }
    .logo-box {
      width: 48px; height: 48px; background: #fff; border-radius: 10px; margin-bottom: 22px;
      display: flex; align-items: center; justify-content: center; color: var(--szk-red);
      font-weight: 900; font-size: 26px; font-style: italic; box-shadow: 0 3px 8px rgba(0,0,0,0.2);
    }
    .nav-item {
      width: 100%; padding: 13px 4px; display: flex; flex-direction: column; align-items: center;
      color: #94a3b8; cursor: pointer; text-decoration: none; transition: 0.2s; border-left: 4px solid transparent;
    }
    .nav-item:hover { color: #fff; background: rgba(255, 255, 255, 0.08); }
    .nav-item.active { color: #fff; background: rgba(255, 255, 255, 0.12); border-left-color: var(--szk-red); }
    .nav-item i { font-size: 18px; margin-bottom: 5px; }
    .nav-item span { font-size: 10px; font-weight: 700; text-align: center; }

    /* ================= MAIN LAYOUT ================= */
    #main-wrapper { flex: 1; display: flex; flex-direction: column; height: 100vh; overflow: hidden; min-width: 0; }
    .header {
      min-height: 66px; background: #fff; display: flex; align-items: center; justify-content: space-between;
      padding: 10px 22px; border-bottom: 1px solid var(--border); gap: 12px; flex-wrap: wrap;
    }
    .header-left { display: flex; flex-direction: column; }
    .header-title { font-size: 18px; font-weight: 800; color: var(--szk-blue); margin: 0; display: flex; align-items: center; gap: 8px; }
    .header-sub { font-size: 11px; color: var(--text-muted); font-weight: 600; margin-top: 2px; }
    .header-actions { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }

    .search-box { position: relative; }
    .search-box i { position: absolute; left: 11px; top: 10px; color: #94a3b8; font-size: 13px; }
    .search-box input {
      padding: 8px 12px 8px 32px; border-radius: 8px; border: 1px solid #cbd5e1;
      width: 220px; font-size: 13px; background: #f8fafc;
    }
    .search-box input:focus { outline: none; border-color: var(--szk-blue); background: #fff; }

    .btn {
      padding: 8px 14px; border: none; border-radius: 7px; cursor: pointer; font-weight: 700;
      font-size: 12.5px; display: inline-flex; align-items: center; gap: 6px; transition: 0.15s;
    }
    .btn-primary { background: var(--szk-blue); color: #fff; }
    .btn-primary:hover { background: var(--szk-blue-mid); }
    .btn-red { background: var(--szk-red); color: #fff; box-shadow: 0 2px 6px rgba(223, 10, 45, 0.25); }
    .btn-red:hover { background: var(--szk-red-dark); }
    .btn-secondary { background: #e2e8f0; color: var(--szk-blue); }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-outline { background: #fff; color: var(--szk-blue); border: 1px solid #cbd5e1; }
    .btn-outline:hover { background: #f8fafc; border-color: var(--szk-blue); }
    .btn-sm { padding: 5px 10px; font-size: 11.5px; }
    .btn-danger-soft { background: #fee2e2; color: #b91c1c; }
    .btn-danger-soft:hover { background: #fecaca; }

    .user-pill {
      display: inline-flex; align-items: center; gap: 6px; padding: 6px 12px;
      background: #f1f5f9; border-radius: 99px; font-size: 12px; font-weight: 700; color: var(--szk-blue);
    }

    .content-area { flex: 1; padding: 18px 22px; overflow-y: auto; overflow-x: hidden; }
    .view { display: none; }
    .view.active { display: block; }

    /* ================= FILTER BAR (SLICERS) ================= */
    .filter-bar {
      background: #fff; border: 1px solid var(--border); border-radius: 10px;
      padding: 12px 16px; margin-bottom: 16px; display: flex; flex-wrap: wrap;
      align-items: center; gap: 14px; box-shadow: var(--shadow-sm);
    }
    .filter-group { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
    .filter-label { font-size: 11px; font-weight: 800; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; }
    .pill-btn {
      padding: 5px 12px; border-radius: 99px; border: 1px solid #cbd5e1; background: #fff;
      color: var(--text-main); font-size: 12px; font-weight: 700; cursor: pointer; transition: 0.15s;
    }
    .pill-btn:hover { border-color: var(--szk-blue); color: var(--szk-blue); }
    .pill-btn.active { background: var(--szk-blue); color: #fff; border-color: var(--szk-blue); }
    .pill-btn.sla-red.active { background: var(--sla-red); border-color: var(--sla-red); }
    .pill-btn.sla-amber.active { background: var(--sla-amber); border-color: var(--sla-amber); }
    .pill-btn.sla-green.active { background: var(--sla-green); border-color: var(--sla-green); }
    .filter-select {
      padding: 6px 10px; border-radius: 7px; border: 1px solid #cbd5e1; font-size: 12px;
      font-weight: 600; color: var(--text-main); background: #fff;
    }

    /* ================= KPI CARDS ================= */
    .kpi-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin-bottom: 16px; }
    .kpi-card {
      background: #fff; border-radius: 10px; padding: 16px 18px; border: 1px solid var(--border);
      border-top: 4px solid var(--szk-blue); box-shadow: var(--shadow-sm);
    }
    .kpi-card.kpi-caja { border-top-color: #0284c7; }
    .kpi-card.kpi-crit { border-top-color: var(--szk-red); }
    .kpi-card.kpi-dias { border-top-color: #d97706; }
    .kpi-title { font-size: 11px; font-weight: 800; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.4px; margin-bottom: 6px; }
    .kpi-value { font-size: 24px; font-weight: 900; color: var(--szk-blue); line-height: 1.15; }
    .kpi-card.kpi-crit .kpi-value { color: var(--sla-red); }
    .kpi-sub { font-size: 12px; color: var(--text-muted); margin-top: 5px; font-weight: 600; }

    /* ================= ANALYTICS GRID ================= */
    .analytics-grid { display: grid; grid-template-columns: 1.15fr 1fr; gap: 16px; margin-bottom: 16px; }
    .panel-card {
      background: #fff; border-radius: 10px; border: 1px solid var(--border);
      padding: 16px 18px; box-shadow: var(--shadow-sm);
    }
    .panel-header {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid var(--border);
    }
    .panel-title { font-size: 13.5px; font-weight: 800; color: var(--szk-blue); margin: 0; text-transform: uppercase; letter-spacing: 0.3px; }
    .chart-box { height: 210px; position: relative; margin-top: 12px; }

    /* ================= TABLES ================= */
    .table-wrap { overflow-x: auto; max-height: 540px; border: 1px solid var(--border); border-radius: 8px; }
    table.data-table { width: 100%; border-collapse: collapse; font-size: 12.5px; text-align: left; }
    table.data-table thead th {
      position: sticky; top: 0; z-index: 5; background: var(--szk-blue); color: #fff;
      padding: 10px 10px; font-size: 11px; font-weight: 700; text-transform: uppercase;
      letter-spacing: 0.3px; white-space: nowrap; cursor: pointer; user-select: none;
    }
    table.data-table thead th:hover { background: var(--szk-blue-mid); }
    table.data-table tbody td { padding: 8px 10px; border-bottom: 1px solid var(--border); vertical-align: middle; }
    table.data-table tbody tr:nth-child(even) { background: #f8fafc; }
    table.data-table tbody tr:hover { background: #eff6ff; }

    table.mini-table { width: 100%; border-collapse: collapse; font-size: 12px; }
    table.mini-table th { background: #f1f5f9; color: var(--szk-blue); padding: 7px 8px; font-size: 10.5px; font-weight: 800; text-transform: uppercase; border-bottom: 2px solid var(--border); text-align: left; }
    table.mini-table td { padding: 7px 8px; border-bottom: 1px solid var(--border); }
    table.mini-table .num { text-align: right; font-variant-numeric: tabular-nums; font-weight: 600; }

    /* Inline edit controls in Consola */
    .inline-select {
      padding: 4px 6px; border: 1px solid #cbd5e1; border-radius: 5px; font-size: 11.5px;
      font-weight: 700; background: #fff; color: var(--szk-blue); cursor: pointer;
    }
    .inline-obs {
      width: 100%; min-width: 240px; padding: 5px 8px; border: 1px solid #cbd5e1;
      border-radius: 5px; font-size: 12px; background: #fff; transition: background 0.3s, border-color 0.2s;
    }
    .inline-obs:focus { outline: none; border-color: var(--szk-blue); box-shadow: 0 0 0 2px rgba(0,31,63,0.1); }
    .saved-flash { background: #dcfce7 !important; border-color: #16a34a !important; }

    /* Badges */
    .badge { display: inline-block; padding: 3px 8px; border-radius: 99px; font-size: 10.5px; font-weight: 800; white-space: nowrap; }
    .badge-crit { background: var(--sla-red-bg); color: var(--sla-red); }
    .badge-alert { background: var(--sla-amber-bg); color: #b45309; }
    .badge-ok { background: var(--sla-green-bg); color: var(--sla-green); }
    .badge-blue { background: #dbeafe; color: #1e40af; }
    .badge-slate { background: #e2e8f0; color: #334155; }
    .badge-purple { background: #f3e8ff; color: #6b21a8; }

    .placa-badge {
      font-weight: 800; font-size: 12px; color: var(--szk-blue); border: 1.5px solid var(--szk-blue);
      padding: 1px 6px; border-radius: 4px; display: inline-block; background: #fff; letter-spacing: 0.4px;
    }
    .taller-badge {
      font-size: 10px; background: var(--szk-blue); color: #fff; padding: 2px 7px;
      border-radius: 4px; font-weight: 700; white-space: nowrap;
    }
    .taller-badge.pend { background: #94a3b8; }

    /* ================= KANBAN ================= */
    .kanban-toolbar {
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;
      gap: 12px; margin-bottom: 14px; background: #fff; padding: 10px 16px;
      border-radius: 10px; border: 1px solid var(--border); box-shadow: var(--shadow-sm);
    }
    .mode-switch { display: inline-flex; background: #e2e8f0; border-radius: 8px; padding: 3px; }
    .mode-btn {
      padding: 6px 14px; border: none; border-radius: 6px; font-size: 12px; font-weight: 700;
      cursor: pointer; background: transparent; color: #475569; transition: 0.15s;
    }
    .mode-btn.active { background: var(--szk-blue); color: #fff; box-shadow: var(--shadow-sm); }

    .board { display: flex; gap: 12px; align-items: flex-start; overflow-x: auto; padding-bottom: 24px; min-height: calc(100vh - 200px); }
    .column {
      background: #fff; border-radius: 10px; padding: 10px; min-width: 285px; width: 285px; flex-shrink: 0;
      box-shadow: var(--shadow-sm); border: 1px solid var(--border); border-top: 4px solid var(--szk-blue);
      display: flex; flex-direction: column;
    }
    .column-header {
      display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;
      padding-bottom: 8px; border-bottom: 1px solid var(--border); font-weight: 800;
      font-size: 12px; color: var(--szk-blue); gap: 6px;
    }
    .col-count { background: #e2e8f0; color: var(--szk-blue); padding: 2px 8px; border-radius: 99px; font-size: 11px; font-weight: 800; }
    .dropzone { min-height: 180px; background: #f8fafc; border-radius: 8px; padding: 8px; flex: 1; transition: 0.15s; }
    .dropzone.over { background: #dbeafe; outline: 2px dashed var(--szk-blue); }

    .k-card {
      background: #fff; border-radius: 8px; padding: 11px; margin-bottom: 9px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.08); cursor: grab;
      border: 1px solid var(--border); border-left: 4px solid var(--szk-blue); transition: transform 0.12s;
    }
    .k-card:hover { transform: translateY(-1px); box-shadow: var(--shadow-md); }
    .k-card.sla-crit { border-left-color: var(--sla-red); }
    .k-card.sla-alert { border-left-color: var(--sla-amber); }
    .k-card.sla-ok { border-left-color: var(--sla-green); }
    .k-card-top { display: flex; justify-content: space-between; align-items: center; gap: 6px; margin-bottom: 6px; }
    .k-card-meta { font-size: 11.5px; color: #334155; line-height: 1.4; }
    .k-card-obs {
      font-size: 11px; background: #f8fafc; padding: 6px 8px; border-radius: 5px;
      margin-top: 7px; border: 1px solid #e2e8f0; color: #475569;
      display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden;
    }

    /* FAB */
    .fab {
      position: fixed; bottom: 26px; right: 26px; width: 56px; height: 56px;
      background: var(--szk-red); color: #fff; border-radius: 50%; border: none;
      font-size: 22px; box-shadow: 0 6px 16px rgba(223, 10, 45, 0.4); cursor: pointer; z-index: 90;
    }
    .fab:hover { background: var(--szk-red-dark); transform: scale(1.05); }

    /* ================= MODALS ================= */
    .modal-overlay {
      display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.55);
      z-index: 2000; align-items: center; justify-content: center; backdrop-filter: blur(2px); padding: 16px;
    }
    .modal-content {
      background: #fff; padding: 24px 26px; border-radius: 12px; width: 780px; max-width: 96vw;
      max-height: 90vh; overflow-y: auto; box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
    }
    .drop-area {
      border: 2px dashed #94a3b8; border-radius: 10px; padding: 22px; text-align: center;
      background: #f8fafc; cursor: pointer; transition: 0.2s; margin: 12px 0;
    }
    .drop-area:hover, .drop-area.drag { border-color: var(--szk-blue); background: #eff6ff; }

    /* ================= FORMS & DETAIL ================= */
    .panel-narrow { background: #fff; border-radius: 12px; padding: 24px; box-shadow: var(--shadow-sm); border: 1px solid var(--border); max-width: 1050px; margin: 0 auto; }
    .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 16px; }
    .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px; }
    .form-group label { display: block; font-size: 11px; font-weight: 800; color: var(--text-muted); margin-bottom: 4px; text-transform: uppercase; }
    .form-group input, .form-group select, .form-group textarea {
      width: 100%; padding: 8px 10px; border: 1px solid #cbd5e1; border-radius: 6px; font-size: 13px;
    }
    .detail-header {
      background: #f8fafc; padding: 16px 20px; border-radius: 10px; margin-bottom: 18px;
      display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;
      border: 1px solid var(--border); border-left: 5px solid var(--szk-red);
    }
    .bitacora-list { max-height: 290px; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; margin-bottom: 12px; }
    .bitacora-item { background: #f8fafc; padding: 10px 12px; border-radius: 6px; border-left: 3px solid var(--szk-blue); font-size: 12.5px; }

    /* ================= TOAST ================= */
    #toastContainer { position: fixed; bottom: 22px; left: 104px; z-index: 9999; display: flex; flex-direction: column; gap: 8px; pointer-events: none; }
    .toast {
      background: var(--szk-blue); color: #fff; padding: 10px 16px; border-radius: 8px;
      font-size: 12.5px; font-weight: 600; box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      display: flex; align-items: center; gap: 8px; animation: fadeIn 0.2s ease;
    }
    .toast.success { background: #15803d; }
    .toast.error { background: #b91c1c; }
    .toast.warn { background: #b45309; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

    .code-block {
      background: #0f172a; color: #e2e8f0; padding: 14px; border-radius: 8px;
      font-family: Consolas, monospace; font-size: 11.5px; overflow-x: auto; max-height: 260px; white-space: pre;
    }

    @media (max-width: 1100px) {
      .kpi-grid { grid-template-columns: repeat(2, 1fr); }
      .analytics-grid { grid-template-columns: 1fr; }
      .grid-3 { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 720px) {
      .kpi-grid, .grid-3, .grid-2 { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<!-- ==================== PANTALLA LOGIN ==================== -->
<div id="loginScreen">
  <div class="login-card">
    <div class="login-logo">S</div>
    <h2 class="login-title">SUZUKI STORE CUENCA</h2>
    <p class="login-subtitle">Consola Ejecutiva Posventa & Kanban</p>
    <div class="input-wrap">
      <i class="fa-solid fa-user"></i>
      <input id="loginUsuario" type="text" class="input-login" placeholder="Usuario (ej: lguillermoep)" autocomplete="username">
    </div>
    <div class="input-wrap">
      <i class="fa-solid fa-lock"></i>
      <input id="loginPassword" type="password" class="input-login" placeholder="Contraseña" value="12345" autocomplete="current-password">
    </div>
    <button id="btnLogin" class="btn-login-main"><i class="fa-solid fa-right-to-bracket"></i> Ingresar al Sistema</button>
    <div class="quick-users">
      <div class="quick-users-label">Acceso rápido (clave: 12345)</div>
      <div class="quick-chips">
        <button type="button" class="chip-user" onclick="quickFill('lguillermoep')">LGE · Guillermo</button>
        <button type="button" class="chip-user" onclick="quickFill('jmontero')">IVE · Jorge</button>
        <button type="button" class="chip-user" onclick="quickFill('rloja')">RLO · Richard</button>
        <button type="button" class="chip-user" onclick="quickFill('lparedes')">LSP · Leonel</button>
        <button type="button" class="chip-user" onclick="quickFill('admin')">ADMIN · Todos</button>
      </div>
    </div>
  </div>
</div>

<!-- ==================== SIDEBAR ==================== -->
<aside class="sidebar">
  <div class="logo-box">S</div>
  <a class="nav-item active" data-view="dashboard" onclick="cambiarVista('dashboard', this)">
    <i class="fa-solid fa-chart-line"></i><span>Dashboard</span>
  </a>
  <a class="nav-item" data-view="kanban" onclick="cambiarVista('kanban', this)">
    <i class="fa-solid fa-table-columns"></i><span>Kanban</span>
  </a>
  <a class="nav-item" data-view="valores" onclick="cambiarVista('valores', this)">
    <i class="fa-solid fa-file-invoice-dollar"></i><span>Valores</span>
  </a>
  <a class="nav-item" data-view="archivo" onclick="cambiarVista('archivo', this)">
    <i class="fa-solid fa-box-archive"></i><span>Archivo</span>
  </a>
  <a class="nav-item" data-view="auditoria" onclick="cambiarVista('auditoria', this)">
    <i class="fa-solid fa-clock-rotate-left"></i><span>Auditoría</span>
  </a>
  <a class="nav-item" data-view="nube" onclick="cambiarVista('nube', this)">
    <i class="fa-solid fa-cloud"></i><span>Nube</span>
  </a>
  <a class="nav-item" style="margin-top:auto;" onclick="cerrarSesion()">
    <i class="fa-solid fa-power-off"></i><span>Salir</span>
  </a>
</aside>

<!-- ==================== MAIN WRAPPER ==================== -->
<div id="main-wrapper">
  <header class="header">
    <div class="header-left">
      <h1 class="header-title" id="mainTitle">Consola Ejecutiva Posventa</h1>
      <div class="header-sub" id="headerSub">Suzuki Store Cuenca · Actualizado hoy</div>
    </div>
    <div class="header-actions">
      <div class="search-box">
        <i class="fa-solid fa-magnifying-glass"></i>
        <input type="text" id="searchInput" placeholder="Buscar O/R, placa, cliente, obs...">
      </div>
      <button id="btnAbrirModalCSV" class="btn btn-primary"><i class="fa-solid fa-file-import"></i> Cargar Reporte (CSV / Excel)</button>
      <button id="btnExportarCSV" class="btn btn-outline" title="Exportar Maestro actual a CSV"><i class="fa-solid fa-file-export"></i> Exportar</button>
      <button id="btnGuardarNube" class="btn btn-red"><i class="fa-solid fa-cloud-arrow-up"></i> Guardar Nube</button>
      <div class="user-pill"><i class="fa-solid fa-circle-user"></i> <span id="nombreUsuarioUI">---</span></div>
    </div>
  </header>

  <main class="content-area">

    <!-- ==================== VISTA 1: DASHBOARD ==================== -->
    <section id="view-dashboard" class="view active">
      <!-- Slicers -->
      <div class="filter-bar">
        <div class="filter-group" id="advisorPills">
          <span class="filter-label">Asesor:</span>
          <!-- Render dinámico -->
        </div>
        <div class="filter-group">
          <span class="filter-label">Servicio:</span>
          <select id="filterServicio" class="filter-select" onchange="renderDashboard()">
            <option value="TODOS">Todos los servicios</option>
            <option value="COLISION">COLISION</option>
            <option value="GARANTIA">GARANTIA</option>
            <option value="MANTENIMIENTO">MANTENIMIENTO</option>
            <option value="FLOTA">FLOTA</option>
          </select>
        </div>
        <div class="filter-group">
          <span class="filter-label">SLA:</span>
          <button class="pill-btn active" data-sla="TODOS" onclick="setSlaFilter('TODOS', this)">Todos</button>
          <button class="pill-btn sla-red" data-sla="CRITICO" onclick="setSlaFilter('CRITICO', this)">Crítico</button>
          <button class="pill-btn sla-amber" data-sla="ALERTA" onclick="setSlaFilter('ALERTA', this)">Alerta</button>
          <button class="pill-btn sla-green" data-sla="EN TIEMPO" onclick="setSlaFilter('EN TIEMPO', this)">En Tiempo</button>
        </div>
        <div class="filter-group">
          <span class="filter-label">Cancha:</span>
          <select id="filterCancha" class="filter-select" onchange="renderDashboard()">
            <option value="TODAS">Todas las canchas</option>
            <option value="1. TALLER / PRODUCCIÓN">1. Taller / Producción</option>
            <option value="2. BODEGA / FÁBRICA (REPUESTOS)">2. Bodega / Fábrica (Repuestos)</option>
            <option value="3. TERCEROS (SEGUROS / CLIENTE)">3. Terceros (Seguros / Cliente)</option>
            <option value="4. ASESOR / CAJA (POR FACTURAR)">4. Asesor / Caja (Por Facturar)</option>
          </select>
        </div>
      </div>

      <!-- KPI Cards -->
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-title">Dinero Represado (WIP Total)</div>
          <div class="kpi-value" id="kpiWipUsd">$0.00</div>
          <div class="kpi-sub" id="kpiWipCount">0 OT Activas</div>
        </div>
        <div class="kpi-card kpi-caja">
          <div class="kpi-title">Listo para Facturar (Caja 70/80/83)</div>
          <div class="kpi-value" id="kpiCajaUsd">$0.00</div>
          <div class="kpi-sub" id="kpiCajaCount">0 OT en Caja</div>
        </div>
        <div class="kpi-card kpi-crit">
          <div class="kpi-title">Órdenes Críticas (Fuera de SLA)</div>
          <div class="kpi-value" id="kpiCritCount">0 Órdenes</div>
          <div class="kpi-sub" id="kpiCritPct">0% del total filtrado</div>
        </div>
        <div class="kpi-card kpi-dias">
          <div class="kpi-title">Antigüedad Promedio Taller</div>
          <div class="kpi-value" id="kpiAvgDias">0.0 Días</div>
          <div class="kpi-sub" id="kpiMaxDias">Máxima: 0 días</div>
        </div>
      </div>

      <!-- Analytics Row -->
      <div class="analytics-grid">
        <div class="panel-card">
          <div class="panel-header">
            <h3 class="panel-title"><i class="fa-solid fa-traffic-light"></i> Semáforo de Órdenes por Asesor</h3>
          </div>
          <table class="mini-table" id="tablaAsesores">
            <thead>
              <tr>
                <th>Asesor</th>
                <th class="num">Total OT</th>
                <th class="num" style="color:var(--sla-green);">En Tiempo</th>
                <th class="num" style="color:#b45309;">Alerta</th>
                <th class="num" style="color:var(--sla-red);">Críticas</th>
                <th class="num">USD Represado</th>
              </tr>
            </thead>
            <tbody></tbody>
          </table>
          <div class="chart-box"><canvas id="chartAsesores"></canvas></div>
        </div>

        <div class="panel-card">
          <div class="panel-header">
            <h3 class="panel-title"><i class="fa-solid fa-filter-circle-dollar"></i> Cancha de Responsabilidad (Cuello de Botella)</h3>
          </div>
          <table class="mini-table" id="tablaCanchas">
            <thead>
              <tr>
                <th>Cancha Responsable</th>
                <th class="num">Órdenes</th>
                <th class="num">% Carga</th>
                <th class="num">Dinero Retenido</th>
              </tr>
            </thead>
            <tbody></tbody>
          </table>
          <div class="chart-box"><canvas id="chartCanchas"></canvas></div>
        </div>
      </div>

      <!-- Consola Interactiva -->
      <div class="panel-card">
        <div class="panel-header">
          <h3 class="panel-title"><i class="fa-solid fa-pen-to-square"></i> Consola Interactiva de Órdenes — Edita Tipo de Servicio, Taller u Observación en línea</h3>
          <span id="consolaCounter" class="badge badge-blue">0 registros</span>
        </div>
        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th onclick="ordenarConsola('orden')">No. Orden <i class="fa-solid fa-sort"></i></th>
                <th onclick="ordenarConsola('placa')">Placa</th>
                <th onclick="ordenarConsola('modelo')">Modelo</th>
                <th onclick="ordenarConsola('asesor')">Asesor</th>
                <th onclick="ordenarConsola('estadoOR')">Estado OR</th>
                <th>Tipo Servicio</th>
                <th>Taller</th>
                <th onclick="ordenarConsola('antiguedad')">Días <i class="fa-solid fa-sort"></i></th>
                <th onclick="ordenarConsola('total')">Total ($) <i class="fa-solid fa-sort"></i></th>
                <th>Indicador SLA</th>
                <th>Cancha Responsable</th>
                <th>Observación Actual (Enter o salir para guardar)</th>
                <th>Ficha</th>
              </tr>
            </thead>
            <tbody id="consolaBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== VISTA 2: KANBAN ==================== -->
    <section id="view-kanban" class="view">
      <div class="kanban-toolbar">
        <div class="mode-switch">
          <button class="mode-btn active" id="btnModeMacro" onclick="setKanbanMode('macro')">
            <i class="fa-solid fa-warehouse"></i> Kanban Talleres & Repuestos (6 Etapas Macro)
          </button>
          <button class="mode-btn" id="btnModeColision" onclick="setKanbanMode('colision')">
            <i class="fa-solid fa-car-burst"></i> Flujo Colisiones (5 Etapas)
          </button>
        </div>
        <div class="filter-group">
          <span class="filter-label">Asesor:</span>
          <select id="kanbanAsesor" class="filter-select" onchange="renderKanban()"></select>
          <span class="filter-label">Servicio:</span>
          <select id="kanbanServicio" class="filter-select" onchange="renderKanban()">
            <option value="TODOS">Todos</option>
            <option value="COLISION">COLISION</option>
            <option value="GARANTIA">GARANTIA</option>
            <option value="MANTENIMIENTO">MANTENIMIENTO</option>
            <option value="FLOTA">FLOTA</option>
          </select>
        </div>
      </div>
      <div class="board" id="board"></div>
    </section>

    <!-- ==================== VISTA 3: VALORES ==================== -->
    <section id="view-valores" class="view">
      <div class="kpi-grid">
        <div class="kpi-card">
          <div class="kpi-title">Total Mano de Obra</div>
          <div class="kpi-value" id="valManoObra">$0.00</div>
          <div class="kpi-sub">Órdenes activas en Maestro</div>
        </div>
        <div class="kpi-card kpi-caja">
          <div class="kpi-title">Total Repuestos / Partes</div>
          <div class="kpi-value" id="valRepuestos">$0.00</div>
          <div class="kpi-sub">Incluye partes y accesorios</div>
        </div>
        <div class="kpi-card kpi-dias">
          <div class="kpi-title">Total Subcontratos (Talleres)</div>
          <div class="kpi-value" id="valSubcontratos">$0.00</div>
          <div class="kpi-sub">Trabajos tercerizados E&P</div>
        </div>
        <div class="kpi-card kpi-crit">
          <div class="kpi-title">Total Insumos & Accesorios</div>
          <div class="kpi-value" id="valInsumos">$0.00</div>
          <div class="kpi-sub">Materiales de taller</div>
        </div>
      </div>

      <div class="analytics-grid">
        <div class="panel-card">
          <div class="panel-header"><h3 class="panel-title">Desglose Financiero por Tipo de Servicio</h3></div>
          <table class="mini-table" id="tablaValServicio">
            <thead>
              <tr>
                <th>Tipo Servicio</th>
                <th class="num">OT</th>
                <th class="num">WIP En Proceso</th>
                <th class="num">Caja 70/80/83</th>
                <th class="num">Total WIP ($)</th>
              </tr>
            </thead>
            <tbody></tbody>
          </table>
        </div>
        <div class="panel-card">
          <div class="panel-header"><h3 class="panel-title">Desglose Financiero por Asesor</h3></div>
          <table class="mini-table" id="tablaValAsesor">
            <thead>
              <tr>
                <th>Asesor</th>
                <th class="num">OT</th>
                <th class="num">Mano Obra</th>
                <th class="num">Repuestos</th>
                <th class="num">Subcontratos</th>
                <th class="num">Total ($)</th>
              </tr>
            </thead>
            <tbody></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== VISTA 4: ARCHIVO ==================== -->
    <section id="view-archivo" class="view">
      <div class="panel-card">
        <div class="panel-header">
          <h3 class="panel-title"><i class="fa-solid fa-box-archive"></i> Archivo Histórico (Órdenes Cerradas / Retiradas)</h3>
          <span id="archivoCounter" class="badge badge-slate">0 archivadas</span>
        </div>
        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th>Fecha Archivo</th>
                <th>No. Orden</th>
                <th>Placa</th>
                <th>Modelo</th>
                <th>Asesor</th>
                <th>Cliente</th>
                <th>Total ($)</th>
                <th>Motivo / Última Obs.</th>
                <th>Acciones</th>
              </tr>
            </thead>
            <tbody id="tablaArchivoBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== VISTA 5: AUDITORÍA ==================== -->
    <section id="view-auditoria" class="view">
      <div class="panel-card">
        <div class="panel-header">
          <h3 class="panel-title"><i class="fa-solid fa-clock-rotate-left"></i> Auditoría y Trazabilidad de Cambios</h3>
          <button class="btn btn-outline btn-sm" onclick="exportarAuditoriaCSV()"><i class="fa-solid fa-download"></i> Exportar Auditoría CSV</button>
        </div>
        <div class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th>Fecha / Hora</th>
                <th>Usuario</th>
                <th>No. Orden</th>
                <th>Placa</th>
                <th>Asesor</th>
                <th>Acción</th>
                <th>Detalle / Observación</th>
              </tr>
            </thead>
            <tbody id="tablaAuditoriaBody"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ==================== VISTA 6: NUBE & RESPALDO ==================== -->
    <section id="view-nube" class="view">
      <div class="panel-narrow">
        <h2 style="margin-top:0; color:var(--szk-blue);"><i class="fa-solid fa-cloud"></i> Sincronización en la Nube (Google Sheets / Apps Script)</h2>
        <p style="font-size:13px; color:var(--text-muted); margin-top:4px;">
          Conecta esta consola directamente a tu Google Sheets usando tu Web App de Google Apps Script para compartir datos en tiempo real entre asesores.
        </p>

        <div class="form-group" style="margin:16px 0;">
          <label>URL de Google Apps Script (Web App /exec)</label>
          <input type="text" id="cloudUrlInput" placeholder="https://script.google.com/macros/s/.../exec">
        </div>

        <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:22px;">
          <button class="btn btn-primary" onclick="guardarConfigNube()"><i class="fa-solid fa-floppy-disk"></i> Guardar URL</button>
          <button class="btn btn-red" onclick="sincronizarSubirNube()"><i class="fa-solid fa-cloud-arrow-up"></i> Subir Datos a la Nube</button>
          <button class="btn btn-secondary" onclick="sincronizarBajarNube()"><i class="fa-solid fa-cloud-arrow-down"></i> Descargar desde la Nube</button>
        </div>

        <hr style="border:none; border-top:1px solid var(--border); margin:20px 0;">

        <h3 style="font-size:14px; color:var(--szk-blue); margin-bottom:10px;"><i class="fa-solid fa-database"></i> Respaldo Local (JSON) y Mantenimiento</h3>
        <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:22px;">
          <button class="btn btn-outline" onclick="exportarRespaldoJSON()"><i class="fa-solid fa-download"></i> Descargar Respaldo JSON</button>
          <button class="btn btn-outline" onclick="document.getElementById('jsonRestoreInput').click()"><i class="fa-solid fa-upload"></i> Restaurar Respaldo JSON</button>
          <input type="file" id="jsonRestoreInput" accept=".json" style="display:none;" onchange="importarRespaldoJSON(event)">
          <button class="btn btn-danger-soft" onclick="restaurarDatosIniciales()"><i class="fa-solid fa-rotate-left"></i> Restaurar Maestro Base (50 OT)</button>
        </div>

        <hr style="border:none; border-top:1px solid var(--border); margin:20px 0;">

        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
          <h3 style="font-size:14px; color:var(--szk-blue); margin:0;"><i class="fa-solid fa-code"></i> Código Google Apps Script (Code.gs) para tu Google Sheet</h3>
          <button class="btn btn-secondary btn-sm" onclick="copiarAppsScript()"><i class="fa-solid fa-copy"></i> Copiar Código</button>
        </div>
        <div class="code-block" id="appsScriptCode">function doGet() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const leer = (nombre) => {
    const sh = ss.getSheetByName(nombre);
    if (!sh) return [];
    const val = sh.getRange("A1").getValue();
    try { return val ? JSON.parse(val) : []; } catch (e) { return []; }
  };
  return ContentService.createTextOutput(JSON.stringify({
    ordenes: leer("DB_Ordenes"),
    archivo: leer("DB_Archivo"),
    auditoria: leer("DB_Auditoria")
  })).setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const guardar = (nombre, arr) => {
      let sh = ss.getSheetByName(nombre) || ss.insertSheet(nombre);
      sh.clearContents();
      sh.getRange("A1").setValue(JSON.stringify(arr || []));
    };
    guardar("DB_Ordenes", data.ordenes || data.vehiculos || []);
    guardar("DB_Archivo", data.archivo || []);
    guardar("DB_Auditoria", data.auditoria || []);
    return ContentService.createTextOutput(JSON.stringify({ status: "success" }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ status: "error", message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}</div>
      </div>
    </section>

    <!-- ==================== VISTA 7: FORMULARIO CREAR/EDITAR ==================== -->
    <section id="view-form" class="view">
      <div class="panel-narrow">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:18px;">
          <h2 style="color:var(--szk-blue); margin:0;" id="formTitle">Nueva Orden / Ingreso Manual</h2>
          <button class="btn btn-secondary" onclick="volverVistaAnterior()"><i class="fa-solid fa-arrow-left"></i> Volver</button>
        </div>
        <form id="vehicleForm">
          <h3 style="font-size:13px; color:var(--szk-red); border-bottom:1px solid var(--border); padding-bottom:6px; margin-bottom:12px;">Datos de la Orden y Vehículo</h3>
          <div class="grid-3">
            <div class="form-group"><label>No. Orden (O/R) *</label><input type="text" id="f_or" required placeholder="Ej: U11530" oninput="this.value=this.value.toUpperCase()"></div>
            <div class="form-group"><label>Placa *</label><input type="text" id="f_placa" required placeholder="Ej: ABP1234" oninput="this.value=this.value.toUpperCase()"></div>
            <div class="form-group"><label>Modelo *</label><input type="text" id="f_modelo" required placeholder="Ej: SWIFT GLX HYBRID" oninput="this.value=this.value.toUpperCase()"></div>
            <div class="form-group"><label>Asesor</label>
              <select id="f_asesor">
                <option value="LGE">LGE — Luis Guillermo Espinoza</option>
                <option value="IVE">IVE — Jorge Montero</option>
                <option value="RLO">RLO — Richard Loja</option>
                <option value="LSP">LSP — Leonel Paredes</option>
              </select>
            </div>
            <div class="form-group"><label>Tipo de Servicio</label>
              <select id="f_tipoServicio">
                <option value="COLISION">COLISION</option>
                <option value="GARANTIA">GARANTIA</option>
                <option value="MANTENIMIENTO">MANTENIMIENTO</option>
                <option value="FLOTA">FLOTA</option>
              </select>
            </div>
            <div class="form-group"><label>Estado OR</label>
              <select id="f_estadoOR">
                <option value="30 ASIGNADA AL TECNICO">30 ASIGNADA AL TECNICO</option>
                <option value="63 EN ESPERA DE LAVADA">63 EN ESPERA DE LAVADA</option>
                <option value="70 PRE-FACTURA ASESOR">70 PRE-FACTURA ASESOR</option>
                <option value="80 ORDEN CERRADA">80 ORDEN CERRADA</option>
                <option value="83 EN ESPERA DE FACTURACION CAJER">83 EN ESPERA DE FACTURACION CAJER</option>
              </select>
            </div>
          </div>

          <h3 style="font-size:13px; color:var(--szk-red); border-bottom:1px solid var(--border); padding-bottom:6px; margin-bottom:12px;">Propietario, Seguro y Taller</h3>
          <div class="grid-3">
            <div class="form-group"><label>Cliente Propietario *</label><input type="text" id="f_cliente" required oninput="this.value=this.value.toUpperCase()"></div>
            <div class="form-group"><label>Aseguradora / Facturado A</label>
              <input type="text" id="f_aseguradora" list="aseguradorasList" placeholder="Particular o Aseguradora" oninput="this.value=this.value.toUpperCase()">
              <datalist id="aseguradorasList">
                <option value="PARTICULAR"></option>
                <option value="CHUBB SEGUROS ECUADOR S.A."></option>
                <option value="ZURICH SEGUROS ECUADOR S.A."></option>
                <option value="VAZ SEGUROS S.A."></option>
                <option value="GENERALI ECUADOR CIA. DE SEGUROS S.A."></option>
                <option value="SEGUROS ALIANZA S.A"></option>
                <option value="EQUISUIZA SEGUROS S.A."></option>
                <option value="AIG METROPOLITANA"></option>
                <option value="MAPFRE ATLAS"></option>
                <option value="SWEADEN"></option>
                <option value="SZK DEL ECUADOR S.A."></option>
              </datalist>
            </div>
            <div class="form-group"><label>Taller Aliado</label>
              <select id="f_taller">
                <option value="Pendiente">Pendiente de Asignar</option>
                <option value="TEOJAMA">TEOJAMA</option>
                <option value="MAVESA">MAVESA</option>
                <option value="AUTOEVOLUTION">AUTOEVOLUTION</option>
                <option value="AUTODES">AUTODES</option>
                <option value="CROMAUTO">CROMAUTO</option>
              </select>
            </div>
            <div class="form-group"><label>Total Orden ($)</label><input type="number" step="0.01" id="f_total" value="0"></div>
            <div class="form-group"><label>Antigüedad (Días)</label><input type="number" id="f_antiguedad" value="0"></div>
            <div class="form-group"><label>Observación Inicial</label><input type="text" id="f_obs" placeholder="Novedad o estado actual..."></div>
          </div>

          <div style="text-align:right; margin-top:20px; display:flex; justify-content:flex-end; gap:10px;">
            <button type="button" class="btn btn-secondary" onclick="volverVistaAnterior()">Cancelar</button>
            <button type="submit" class="btn btn-primary"><i class="fa-solid fa-floppy-disk"></i> Guardar Orden</button>
          </div>
        </form>
      </div>
    </section>

    <!-- ==================== VISTA 8: DETALLE Y BITÁCORA ==================== -->
    <section id="view-detalle" class="view">
      <div class="panel-narrow">
        <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:14px; flex-wrap:wrap; gap:8px;">
          <button class="btn btn-secondary" onclick="volverVistaAnterior()"><i class="fa-solid fa-arrow-left"></i> Volver</button>
          <div style="display:flex; gap:8px;">
            <button class="btn btn-outline" onclick="editarDesdeDetalle()"><i class="fa-solid fa-pen"></i> Editar Ficha</button>
            <button class="btn btn-primary" onclick="archivarOrdenActual()"><i class="fa-solid fa-check-double"></i> Archivar / Entregar</button>
            <button class="btn btn-danger-soft" onclick="eliminarOrdenActual()"><i class="fa-solid fa-trash"></i></button>
          </div>
        </div>

        <div class="detail-header">
          <div>
            <div style="display:flex; align-items:center; gap:10px; margin-bottom:4px;">
              <span class="placa-badge" id="d_placa" style="font-size:18px;"></span>
              <strong style="font-size:17px; color:var(--szk-blue);" id="d_orden"></strong>
              <span id="d_slaBadge" class="badge"></span>
            </div>
            <div style="font-weight:700; font-size:14px; color:#334155;" id="d_modelo"></div>
          </div>
          <div style="text-align:right;">
            <div style="font-size:12px; font-weight:800; color:var(--szk-blue); margin-bottom:4px;" id="d_estadoOR"></div>
            <div style="font-size:18px; font-weight:900; color:var(--szk-red);" id="d_total"></div>
          </div>
        </div>

        <div class="grid-2">
          <div>
            <h3 style="font-size:13px; color:var(--szk-blue); margin-top:0;"><i class="fa-solid fa-circle-info"></i> Información Operativa y Financiera</h3>
            <table class="mini-table" style="margin-bottom:14px;">
              <tbody>
                <tr><td style="color:var(--text-muted); font-weight:700;">Cliente</td><td id="d_cliente"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Facturado A / Seguro</td><td id="d_seguro"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Asesor</td><td id="d_asesor"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Tipo de Servicio</td><td id="d_tipoServicio"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Taller Aliado</td><td id="d_taller"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Cancha Responsable</td><td id="d_cancha"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Mano de Obra / Repuestos</td><td id="d_desglose"></td></tr>
                <tr><td style="color:var(--text-muted); font-weight:700;">Recepción / Ofrecida</td><td id="d_fechas"></td></tr>
              </tbody>
            </table>
          </div>
          <div>
            <h3 style="font-size:13px; color:var(--szk-blue); margin-top:0;"><i class="fa-solid fa-comments"></i> Bitácora / Trazabilidad</h3>
            <div class="bitacora-list" id="d_bitacora"></div>
            <form id="formBitacora" style="display:flex; gap:8px;">
              <input type="text" id="i_comentario" placeholder="Escribir novedad o actualización..." style="flex:1; padding:9px; border:1px solid #cbd5e1; border-radius:6px; font-size:13px;" required>
              <button type="submit" class="btn btn-primary"><i class="fa-solid fa-paper-plane"></i> Agregar</button>
            </form>
          </div>
        </div>
      </div>
    </section>

  </main>
</div>

<!-- FAB Nuevo Ingreso -->
<button id="btnFabNuevo" class="fab" title="Nueva Orden Manual"><i class="fa-solid fa-plus"></i></button>

<!-- ==================== MODAL CARGA REPORTE DIARIO (CSV / XLSX) ==================== -->
<div id="modalCSV" class="modal-overlay">
  <div class="modal-content">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
      <h3 style="color:var(--szk-blue); margin:0;"><i class="fa-solid fa-file-excel"></i> Cargar Reporte Diario (CSV o Excel .xlsx)</h3>
      <button class="btn btn-secondary btn-sm" onclick="cerrarModalCSV()"><i class="fa-solid fa-xmark"></i></button>
    </div>
    <p style="font-size:12.5px; color:var(--text-muted); margin:0 0 10px;">
      Soporta directamente tu archivo plano de 62 columnas de Suzuki (<b>.xlsx, .xls o .csv</b>). Detecta encabezados automáticamente (incluyendo las 3 columnas de <code>OBSERVACIONES</code> AU/BB/BI) y muestra vista previa antes de importar.
    </p>

    <div class="drop-area" id="dropAreaCSV" onclick="document.getElementById('csvFileInput').click()">
      <i class="fa-solid fa-cloud-arrow-up" style="font-size:28px; color:var(--szk-blue); margin-bottom:8px;"></i>
      <div style="font-weight:700; font-size:13.5px; color:var(--szk-blue);" id="dropAreaLabel">Haz clic o arrastra aquí tu archivo .xlsx / .csv</div>
      <div style="font-size:11.5px; color:var(--text-muted); margin-top:4px;">Detección automática de separador (; , TAB), codificación (UTF-8 / Latin-1) y hoja CargaDiaria</div>
      <input type="file" id="csvFileInput" accept=".csv,.xlsx,.xls" style="display:none;">
    </div>

    <div style="display:flex; flex-direction:column; gap:6px; margin:10px 0; font-size:12.5px;">
      <label style="display:flex; align-items:center; gap:8px; cursor:pointer; font-weight:600;">
        <input type="checkbox" id="chkAutoRetirar" checked>
        Retirar y archivar automáticamente órdenes que ya no aparecen en el reporte diario (Cierre automático tipo Macro)
      </label>
      <label style="display:flex; align-items:center; gap:8px; cursor:pointer; font-weight:600; color:var(--text-muted);">
        <input type="checkbox" id="chkSobrescribirObs">
        Sobrescribir mis observaciones locales si el reporte trae una nueva observación del ERP
      </label>
    </div>

    <!-- Vista Previa de Columnas Detectadas -->
    <div id="previewBox" style="display:none; margin-top:12px;">
      <div id="previewStats" style="display:flex; gap:8px; flex-wrap:wrap; margin-bottom:8px;"></div>
      <div style="font-size:11.5px; font-weight:800; color:var(--szk-blue); margin-bottom:6px; text-transform:uppercase;">
        Vista previa de las primeras filas detectadas (verifica que todo esté en su columna):
      </div>
      <div class="table-wrap" style="max-height:220px;">
        <table class="mini-table" id="previewTable">
          <thead>
            <tr>
              <th>No. Orden</th>
              <th>Placa</th>
              <th>Asesor</th>
              <th>Estado OR</th>
              <th>Modelo</th>
              <th class="num">Total ($)</th>
              <th class="num">Días</th>
              <th>Última Obs. (BI→BB→AU)</th>
            </tr>
          </thead>
          <tbody></tbody>
        </table>
      </div>
    </div>

    <div style="display:flex; justify-content:flex-end; gap:10px; margin-top:16px;">
      <button class="btn btn-secondary" onclick="cerrarModalCSV()">Cancelar</button>
      <button class="btn btn-primary" id="btnConfirmarImport" disabled onclick="confirmarImportacion()"><i class="fa-solid fa-check"></i> Confirmar e Importar</button>
    </div>
  </div>
</div>

<!-- Toast Container -->
<div id="toastContainer"></div>

<script>
// ==================== CONFIGURACIÓN Y CREDENCIALES ====================
const DEFAULT_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzSbHyrGK9HLycVsQtsjDbvaaTo1Vn04hVwKT9CEr_YwyKn82WKgFk6ce7SPUNRqvC3/exec";
const CREDENCIALES = [
  { usuario: "lguillermoep", password: "12345", nombre: "Luis Guillermo Espinoza", codigo: "LGE", rol: "Asesor" },
  { usuario: "jmontero",     password: "12345", nombre: "Jorge Montero",           codigo: "IVE", rol: "Asesor" },
  { usuario: "rloja",        password: "12345", nombre: "Richard Loja",            codigo: "RLO", rol: "Asesor" },
  { usuario: "lparedes",     password: "12345", nombre: "Leonel Paredes",          codigo: "LSP", rol: "Asesor" },
  { usuario: "admin",        password: "12345", nombre: "Jefatura Posventa",       codigo: "TODOS", rol: "Admin" }
];

const KANBAN_MACRO_COLS = [
  { id: "pendiente_taller",  label: "1. Pendiente Asignar Taller" },
  { id: "taller_externo",    label: "2. En Taller Externo" },
  { id: "espera_aprobacion", label: "3. Espera Aprobación / Seguro" },
  { id: "espera_repuestos",  label: "4. Espera / Pedido Repuestos" },
  { id: "repuestos_bodega",  label: "5. Repuestos en Bodega" },
  { id: "retornado_agencia", label: "6. Retornado a Agencia" }
];

const KANBAN_COLISION_COLS = [
  { id: "asignacion", label: "Recepción / Asignación" },
  { id: "audatex",    label: "Proforma Audatex" },
  { id: "aprobacion", label: "Espera Aprobación" },
  { id: "reparacion", label: "En Reparación (Taller)" },
  { id: "terminado",  label: "Terminado / Entrega" }
];

const TALLERES_LISTA = ["Pendiente", "TEOJAMA", "MAVESA", "AUTOEVOLUTION", "AUTODES", "CROMAUTO"];

// Datos base exactos del Maestro Posventa (50 OT iniciales)
const SEED_ORDENES = [{"id": 1700000000001, "orden": "U09511", "placa": "ABP8430", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "80 ORDEN CERRADA", "cliente": "ABAD MARTINEZ VICTOR MIGUEL", "facturadoA": "GENERALI ECUADOR CIA. DE SEGUROS S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "GENERALI ECUADOR CIA. DE SEGUROS S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 1194.28, "manoObra": 0.0, "subcontratos": 277.8, "insumos": 0.0, "repuestos": 916.48, "accesorios": 0.0, "totalPartes": 916.48, "antiguedad": 108, "fechaRecepcion": "2026-08-08", "fechaOfrecida": "2026-11-08", "observaciones": "EN ESPERA DE LLEGADA G/CHOQUE DELANTERO LUNES 26 DE OCTUBRE", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "EN ESPERA DE LLEGADA G/CHOQUE DELANTERO LUNES 26 DE OCTUBRE"}]}, {"id": 1700000000002, "orden": "U10165", "placa": "ABP7425", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "80 ORDEN CERRADA", "cliente": "VASQUEZ DIAZ MARIA ISABEL", "facturadoA": "VAZ SEGUROS S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "VAZ SEGUROS S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 1839.74, "manoObra": 0.0, "subcontratos": 500.0, "insumos": 0.0, "repuestos": 1339.74, "accesorios": 0.0, "totalPartes": 1339.74, "antiguedad": 87, "fechaRecepcion": "2026-08-29", "fechaOfrecida": "2026-11-08", "observaciones": "EN ESPERA DE LLEGADA G/CHOQUE DELANTERO LUNES 26 DE OCTUBRE", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "EN ESPERA DE LLEGADA G/CHOQUE DELANTERO LUNES 26 DE OCTUBRE"}]}, {"id": 1700000000003, "orden": "U10395", "placa": "ABR1924", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "YANZAGUANO CAMPOVERDE LUCIO HERMINIO", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "TEOJAMA", "total": 5340.62, "manoObra": 1182.51, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 4158.11, "accesorios": 0.0, "totalPartes": 4158.11, "antiguedad": 71, "fechaRecepcion": "2026-09-14", "fechaOfrecida": "2026-10-23", "observaciones": "EJECUTANDOSE TRABAJOS EN TEOJAMA ASEGURADORA CHUBB TEOJAMA", "kanbanMacro": "taller_externo", "kanbanColision": "reparacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "EJECUTANDOSE TRABAJOS EN TEOJAMA ASEGURADORA CHUBB TEOJAMA"}]}, {"id": 1700000000004, "orden": "U10720", "placa": "ABM8896", "modelo": "GRAND VITARA GLX 1.5 ISG 4X2 TM HYBRID", "asesor": "LSP", "nombreAsesor": "LEONEL PAREDES", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "ASTUDILLO SARMIENTO YOJANA MERCEDES", "facturadoA": "ASTUDILLO SARMIENTO YOJANA MERCEDES", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 1441.97, "manoObra": 7.2, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 1434.77, "accesorios": 0.0, "totalPartes": 1434.77, "antiguedad": 50, "fechaRecepcion": "2026-10-05", "fechaOfrecida": "2026-11-13", "observaciones": "EN ESPERA DE LLEGADA DE REPUESTO BATERÍA PLOMO", "kanbanMacro": "repuestos_bodega", "kanbanColision": "aprobacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LSP", "texto": "EN ESPERA DE LLEGADA DE REPUESTO BATERÍA PLOMO"}]}, {"id": 1700000000005, "orden": "U10764", "placa": "ABR8299", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "80 ORDEN CERRADA", "cliente": "BARROS PILLCO JOHN STEVEN", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "TEOJAMA", "total": 2335.22, "manoObra": 0.0, "subcontratos": 575.46, "insumos": 0.0, "repuestos": 1759.76, "accesorios": 0.0, "totalPartes": 1759.76, "antiguedad": 49, "fechaRecepcion": "2026-10-06", "fechaOfrecida": "2026-11-22", "observaciones": "EJECUTÁNDOSE TRABAJO DE E&P TEOJAMA", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "EJECUTÁNDOSE TRABAJO DE E&P TEOJAMA"}]}, {"id": 1700000000006, "orden": "U10931", "placa": "ABP2685", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "CALLE CASTRO FREDDY ALEJANDRO", "facturadoA": "SEGUROS ALIANZA S.A", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "SEGUROS ALIANZA S.A", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 1444.81, "manoObra": 1096.9, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 347.91, "accesorios": 0.0, "totalPartes": 347.91, "antiguedad": 40, "fechaRecepcion": "2026-10-15", "fechaOfrecida": "2026-10-23", "observaciones": "EN ESPERA DE AUTORIZACIÓN ASEGURADORA ALIANZA PARA INICIAR LOS TRABAJOS.", "kanbanMacro": "espera_aprobacion", "kanbanColision": "aprobacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "EN ESPERA DE AUTORIZACIÓN ASEGURADORA ALIANZA PARA INICIAR LOS TRABAJOS."}]}, {"id": 1700000000007, "orden": "U11009", "placa": "ABN1530", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "SINCHI GUERRERO DANILO ADEMAR", "facturadoA": "ZURICH SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "ZURICH SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 2656.83, "manoObra": 651.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 2005.83, "accesorios": 0.0, "totalPartes": 2005.83, "antiguedad": 35, "fechaRecepcion": "2026-10-20", "fechaOfrecida": "2026-11-20", "observaciones": "EN ESPERA DE ENVÍO DE PROFORMA A ASEGURADORA FALTA No SINIESTRO.", "kanbanMacro": "espera_aprobacion", "kanbanColision": "audatex", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "EN ESPERA DE ENVÍO DE PROFORMA A ASEGURADORA FALTA No SINIESTRO."}]}, {"id": 1700000000008, "orden": "U11045", "placa": "ABR2835", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "CRESPO GAVILANEZ ALICIA CATALINA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 0.0, "manoObra": 0.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 34, "fechaRecepcion": "2026-10-21", "fechaOfrecida": "", "observaciones": "GARANTÍA DE COMPRESOR AC, REPUESTO SE ENCUENTRA EN BODEGA Y SE INDICA A C. AGUILAR QUE SOLICITE PARA REALIZAR REEMPLAZO.", "kanbanMacro": "repuestos_bodega", "kanbanColision": "aprobacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "GARANTÍA DE COMPRESOR AC, REPUESTO SE ENCUENTRA EN BODEGA Y SE INDICA A C. AGUILAR QUE SOLICITE PARA REALIZAR REEMPLAZO."}]}, {"id": 1700000000009, "orden": "U11089", "placa": "PDP1139", "modelo": "SX4 S-CROSS GL AC 1", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "BELTRAN SAGBAY NATASHA ABIGAIL", "facturadoA": "EQUISUIZA SEGUROS S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "EQUISUIZA SEGUROS S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 640.24, "manoObra": 640.24, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 32, "fechaRecepcion": "2026-10-23", "fechaOfrecida": "2026-11-23", "observaciones": "AUTORIZACION DE ASEGURADORA, SE AUTORIZARAN REPUESTOS EL DIA MIERCOLES 18", "kanbanMacro": "espera_repuestos", "kanbanColision": "aprobacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "AUTORIZACION DE ASEGURADORA, SE AUTORIZARAN REPUESTOS EL DIA MIERCOLES 18"}]}, {"id": 1700000000010, "orden": "U11133", "placa": "PFG7134", "modelo": "S-CROSS BOOSTERJET GLX AC 1.4 5P 4X2 TA", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "83 EN ESPERA DE FACTURACION CAJER", "cliente": "AREVALO FIGUEROA JAVIER ESTUARDO", "facturadoA": "VAZ SEGUROS S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "VAZ SEGUROS S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 2693.63, "manoObra": 0.0, "subcontratos": 530.0, "insumos": 0.0, "repuestos": 2163.63, "accesorios": 0.0, "totalPartes": 2163.63, "antiguedad": 28, "fechaRecepcion": "2026-10-27", "fechaOfrecida": "2026-11-13", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000011, "orden": "U11147", "placa": "ABP6518", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "83 EN ESPERA DE FACTURACION CAJER", "cliente": "PALACIO ZENTENO MIGUEL ANGEL", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 422.27, "manoObra": 0.0, "subcontratos": 108.14, "insumos": 0.0, "repuestos": 314.13, "accesorios": 0.0, "totalPartes": 314.13, "antiguedad": 25, "fechaRecepcion": "2026-10-30", "fechaOfrecida": "2026-11-28", "observaciones": "ORDEN EN ESTADO 83 SE FACTURARA EL SIGUIENTE MES", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "ORDEN EN ESTADO 83 SE FACTURARA EL SIGUIENTE MES"}]}, {"id": 1700000000012, "orden": "U11153", "placa": "ABR7251", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "80 ORDEN CERRADA", "cliente": "CORONEL ROMERO STALIN MAURICIO", "facturadoA": "ZURICH SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "ZURICH SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 1094.48, "manoObra": 0.0, "subcontratos": 241.12, "insumos": 0.0, "repuestos": 853.36, "accesorios": 0.0, "totalPartes": 853.36, "antiguedad": 26, "fechaRecepcion": "2026-10-29", "fechaOfrecida": "2026-11-12", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000013, "orden": "U11161", "placa": "ABM8599", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "70 PRE-FACTURA ASESOR", "cliente": "BECERRA CRUZ JENIFFER GABRIELA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 1331.02, "manoObra": 0.0, "subcontratos": 180.0, "insumos": 0.0, "repuestos": 1151.02, "accesorios": 0.0, "totalPartes": 1151.02, "antiguedad": 27, "fechaRecepcion": "2026-10-28", "fechaOfrecida": "2026-10-29", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000014, "orden": "U11202", "placa": "ABP3641", "modelo": "FRONX ISG GLX AC 1.5 5P TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "PATIÑO NARVAEZ ANDREA CATALINA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 30.0, "manoObra": 30.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 24, "fechaRecepcion": "2026-10-31", "fechaOfrecida": "2026-11-15", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000015, "orden": "U11207", "placa": "ABR7051", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "CAPELO SALAZAR FELIX", "facturadoA": "ZURICH SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "ZURICH SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 1014.09, "manoObra": 0.0, "subcontratos": 320.59, "insumos": 0.0, "repuestos": 693.5, "accesorios": 0.0, "totalPartes": 693.5, "antiguedad": 20, "fechaRecepcion": "2026-11-04", "fechaOfrecida": "2026-11-21", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000016, "orden": "U11268", "placa": "ABM3291", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "ANDRADE SIGUENZA LUPE ADRIANA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "ESPEC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 54.0, "manoObra": 54.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 19, "fechaRecepcion": "2026-11-05", "fechaOfrecida": "2026-11-08", "observaciones": "GARANTIA APROBADA SE ESPERA QUE REPUESTO LLEGUE, EN IMPORTACION", "kanbanMacro": "espera_repuestos", "kanbanColision": "aprobacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "GARANTIA APROBADA SE ESPERA QUE REPUESTO LLEGUE, EN IMPORTACION"}]}, {"id": 1700000000017, "orden": "U11310", "placa": "ABP2224", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "QUINTUÑA MACANCELA JUAN FRANCISCO", "facturadoA": "QUINTUÑA MACANCELA JUAN FRANCISCO", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 308.0, "manoObra": 308.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 15, "fechaRecepcion": "2026-11-09", "fechaOfrecida": "2026-11-09", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000018, "orden": "U11329", "placa": "ABR7415", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "ARIAS MORA MANUEL RUBEN", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 797.54, "manoObra": 0.0, "subcontratos": 797.54, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 14, "fechaRecepcion": "2026-11-10", "fechaOfrecida": "2026-11-30", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000019, "orden": "U11332", "placa": "ABK1920", "modelo": "VITARA GL PLUS AC 1.6 5P 4X2 TM", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "VENEGAS TOMALA CINDY PAOLA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "ESPEC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 684.97, "manoObra": 70.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 614.97, "accesorios": 0.0, "totalPartes": 614.97, "antiguedad": 14, "fechaRecepcion": "2026-11-10", "fechaOfrecida": "2026-11-10", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000020, "orden": "U11363", "placa": "ABR3513", "modelo": "S-CROSS GL PLUS AC 1", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "GARCIA MENDIA PAVEL MARCEL", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 585.8, "manoObra": 585.8, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 12, "fechaRecepcion": "2026-11-12", "fechaOfrecida": "2026-12-12", "observaciones": "COLISION PARTE POSTERIOR ES NECESARIO REALIZAR AUDATEX", "kanbanMacro": "pendiente_taller", "kanbanColision": "audatex", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "COLISION PARTE POSTERIOR ES NECESARIO REALIZAR AUDATEX"}]}, {"id": 1700000000021, "orden": "U11389", "placa": "ABR7662", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "SOLIZ PILCO FANI CONSTANSIA", "facturadoA": "ZURICH SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "ZURICH SEGUROS ECUADOR S.A.", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 303.72, "manoObra": 303.72, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 11, "fechaRecepcion": "2026-11-13", "fechaOfrecida": "2026-12-13", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000022, "orden": "U11284", "placa": "ABP3228", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "NARANJO  SARMIENTO ANGEL  LEONARDO", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 9.0, "manoObra": 9.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 8, "fechaRecepcion": "2026-11-16", "fechaOfrecida": "2026-11-16", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000023, "orden": "U11288", "placa": "ABM5028", "modelo": "GRAND VITARA GLX 1.5 ISG 4X4 TA HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "80 ORDEN CERRADA", "cliente": "VELEZ NUÑEZ RENE ALEJANDRO", "facturadoA": "VAZ SEGUROS S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "VAZ SEGUROS S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 432.67, "manoObra": 0.0, "subcontratos": 63.0, "insumos": 0.0, "repuestos": 369.67, "accesorios": 0.0, "totalPartes": 369.67, "antiguedad": 8, "fechaRecepcion": "2026-11-16", "fechaOfrecida": "2026-11-19", "observaciones": "VEH PRESENTA DAÑO EN SISTEMA DE FRENOS SE LE ENVIARÁ PROFORMA DE REPARACION A CLIENTE DIA MIERCOLES 18", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "VEH PRESENTA DAÑO EN SISTEMA DE FRENOS SE LE ENVIARÁ PROFORMA DE REPARACION A CLIENTE DIA MIERCOLES 18"}]}, {"id": 1700000000024, "orden": "U11317", "placa": "ABP8184", "modelo": "FRONX ISG GLX AC 1.5 5P TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "DURAN ALVARADO ELSA XIMENA", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 1058.86, "manoObra": 0.0, "subcontratos": 539.36, "insumos": 0.0, "repuestos": 519.5, "accesorios": 0.0, "totalPartes": 519.5, "antiguedad": 8, "fechaRecepcion": "2026-11-16", "fechaOfrecida": "2026-11-26", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000025, "orden": "U11426", "placa": "ABM5413", "modelo": "GRAND VITARA GLX 1.5 ISG 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "RODAS CABRERA OTTO OMAR", "facturadoA": "CHUBB SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "CHUBB SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 737.23, "manoObra": 31.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 706.23, "accesorios": 0.0, "totalPartes": 706.23, "antiguedad": 7, "fechaRecepcion": "2026-11-17", "fechaOfrecida": "2026-12-05", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000026, "orden": "U11428", "placa": "ABR7390", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "BENITEZ SANMARTIN SANTIAGO ESTEBAN", "facturadoA": "ZURICH SEGUROS ECUADOR S.A.", "tipoClienteFacturado": "COMPANIA SEGUROS", "tipoGarantia": "", "aseguradora": "ZURICH SEGUROS ECUADOR S.A.", "tipoServicio": "COLISION", "taller": "Pendiente", "total": 31.0, "manoObra": 31.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 7, "fechaRecepcion": "2026-11-17", "fechaOfrecida": "2026-12-02", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000027, "orden": "U11435", "placa": "ABR7295", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "GUEVARA LUPERCIO WILSON EDUARDO", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 28.8, "manoObra": 28.8, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 7, "fechaRecepcion": "2026-11-17", "fechaOfrecida": "2026-11-24", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000028, "orden": "U10523B", "placa": "PFB7551", "modelo": "FRONX ISG GLX AC 1.", "asesor": "LSP", "nombreAsesor": "LEONEL PAREDES", "estadoOR": "80 ORDEN CERRADA", "cliente": "SACOTO MACIAS ROSA ANGELICA", "facturadoA": "LABORATORIOS BAGO DEL ECUADOR S.A.", "tipoClienteFacturado": "EMPRESAS PRIVADAS", "tipoGarantia": "", "aseguradora": "LABORATORIOS BAGO DEL ECUADOR S.A.", "tipoServicio": "FLOTA", "taller": "Pendiente", "total": 52.39, "manoObra": 17.37, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 35.02, "accesorios": 0.0, "totalPartes": 35.02, "antiguedad": 59, "fechaRecepcion": "2026-09-26", "fechaOfrecida": "2026-09-26", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LSP", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000029, "orden": "U11325", "placa": "ABM8709", "modelo": "JIMNY GL AC 1.5 3P 4X4 TM", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "70 PRE-FACTURA ASESOR", "cliente": "NARVAEZ RIOFRIO MARIA CRISTINA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 1051.51, "manoObra": 142.92, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 908.59, "accesorios": 0.0, "totalPartes": 908.59, "antiguedad": 6, "fechaRecepcion": "2026-11-18", "fechaOfrecida": "2026-11-19", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000030, "orden": "U11328", "placa": "ABP8388", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "AREVALO PESANTEZ MARCOS RAFAEL", "facturadoA": "AREVALO PESANTEZ MARCOS RAFAEL", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 58.21, "manoObra": 19.3, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 38.91, "accesorios": 0.0, "totalPartes": 38.91, "antiguedad": 6, "fechaRecepcion": "2026-11-18", "fechaOfrecida": "2026-11-27", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000031, "orden": "U11372", "placa": "ABM4911", "modelo": "GRAND VITARA GLX 1.5 ISG 4X4 TA HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "80 ORDEN CERRADA", "cliente": "VELEZ PALACIOS HERNAN GUSTAVO", "facturadoA": "VELEZ PALACIOS HERNAN GUSTAVO", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 217.21, "manoObra": 119.27, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 97.94, "accesorios": 0.0, "totalPartes": 97.94, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000032, "orden": "U11416", "placa": "ABS1003", "modelo": "JIMNY JPMC GL AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "70 PRE-FACTURA ASESOR", "cliente": "VILLACIS ANDRADE GIOVANNY DANIEL", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 49.5, "manoObra": 49.5, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000033, "orden": "U11417", "placa": "PFJ5756", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "83 EN ESPERA DE FACTURACION CAJER", "cliente": "CONSORCIO DEL PICHINCHA S.A. CONDELPI", "facturadoA": "CONSORCIO DEL PICHINCHA S.A. CONDELPI", "tipoClienteFacturado": "EMPRESAS PRIVADAS", "tipoGarantia": "", "aseguradora": "CONSORCIO DEL PICHINCHA S.A. CONDELPI", "tipoServicio": "FLOTA", "taller": "Pendiente", "total": 108.37, "manoObra": 68.65, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 39.72, "accesorios": 0.0, "totalPartes": 39.72, "antiguedad": 5, "fechaRecepcion": "2026-11-19", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000034, "orden": "U11421", "placa": "ABN5380", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "80 ORDEN CERRADA", "cliente": "QUESADA GUTIERREZ CESAR ARIEL", "facturadoA": "QUESADA GUTIERREZ CESAR ARIEL", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 395.83, "manoObra": 139.35, "subcontratos": 56.0, "insumos": 0.0, "repuestos": 200.48, "accesorios": 0.0, "totalPartes": 200.48, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-24", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000035, "orden": "U11447", "placa": "ABP8616", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "80 ORDEN CERRADA", "cliente": "PIEDRA ANDRADE MATIAS JOAQUIN", "facturadoA": "PIEDRA MARQUEZ JENDRY PATRICIO", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 57.54, "manoObra": 19.3, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 38.24, "accesorios": 0.0, "totalPartes": 38.24, "antiguedad": 4, "fechaRecepcion": "2026-11-20", "fechaOfrecida": "2026-11-20", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000036, "orden": "U11452", "placa": "ABM4646", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "80 ORDEN CERRADA", "cliente": "VASQUEZ ALARCON EVELYN FERNANDA", "facturadoA": "VASQUEZ ALARCON EVELYN FERNANDA", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 59.04, "manoObra": 19.3, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 39.74, "accesorios": 0.0, "totalPartes": 39.74, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000037, "orden": "U11456", "placa": "ABR7321", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "63 EN ESPERA DE LAVADA", "cliente": "ROMERO PALACIOS MATEO JOSE", "facturadoA": "ROMERO PALACIOS MATEO JOSE", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 58.21, "manoObra": 19.3, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 38.91, "accesorios": 0.0, "totalPartes": 38.91, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-24", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000038, "orden": "U11464", "placa": "ABR7663", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "ALVARADO RUILOVA IRENI MIRELLI", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 54.72, "manoObra": 54.72, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 6, "fechaRecepcion": "2026-11-18", "fechaOfrecida": "2026-11-25", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000039, "orden": "U11468", "placa": "ABG5705", "modelo": "S-CROSS GL  AC 1.6 L", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "80 ORDEN CERRADA", "cliente": "COBOS ROMERO JOSE GABRIEL", "facturadoA": "COBOS ROMERO JOSE GABRIEL", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 230.12, "manoObra": 0.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 230.12, "accesorios": 0.0, "totalPartes": 230.12, "antiguedad": 5, "fechaRecepcion": "2026-11-19", "fechaOfrecida": "2026-11-19", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000040, "orden": "U11475", "placa": "ABR3819", "modelo": "SWIFT JP GLX DSBS AC", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "80 ORDEN CERRADA", "cliente": "SERRANO RODRIGUEZ MARIA AUGUSTA", "facturadoA": "SERRANO RODRIGUEZ MARIA AUGUSTA", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 60.41, "manoObra": 19.3, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 41.11, "accesorios": 0.0, "totalPartes": 41.11, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "retornado_agencia", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000041, "orden": "U11476", "placa": "ABM5072", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "ENCALADA MORALES WILLAN BLADIMIR", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "ESPEC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 50.4, "manoObra": 50.4, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 5, "fechaRecepcion": "2026-11-19", "fechaOfrecida": "2026-11-19", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000042, "orden": "U11488", "placa": "ABN7070", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "BRITO CAMPOVERDE RAUL ISRAEL", "facturadoA": "BRITO CAMPOVERDE RAUL ISRAEL", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 764.0, "manoObra": 764.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 4, "fechaRecepcion": "2026-11-20", "fechaOfrecida": "2026-12-20", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000043, "orden": "U11490", "placa": "PFB7551", "modelo": "FRONX ISG GLX AC 1.", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "70 PRE-FACTURA ASESOR", "cliente": "SACOTO MACIAS ROSA ANGELICA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 4.0, "manoObra": 4.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 4, "fechaRecepcion": "2026-11-20", "fechaOfrecida": "2026-11-20", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000044, "orden": "U11492", "placa": "ABM6280", "modelo": "SWIFT ISG GLS AC 1.2 5P 4X2 TM HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "MOLINA PATIÑO BELEN ANAIS", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "ESPEC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 54.72, "manoObra": 54.72, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 4, "fechaRecepcion": "2026-11-20", "fechaOfrecida": "2026-11-25", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000045, "orden": "U11495", "placa": "ABP7224", "modelo": "SWIFT GLX DSBS AC 1.2 5P 4X2 TM HYBRID", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "70 PRE-FACTURA ASESOR", "cliente": "AFICLAT CONSULTORES S.A.S.", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 11.33, "manoObra": 11.33, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 4, "fechaRecepcion": "2026-11-20", "fechaOfrecida": "2026-11-20", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "terminado", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000046, "orden": "U11503", "placa": "ABS1329", "modelo": "DZIRE GL AC 1.2 4P 4", "asesor": "IVE", "nombreAsesor": "JORGE MONTERO", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "PADILLA CACERES JENNY ELIZABETH", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "SWC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 80.0, "manoObra": 80.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 3, "fechaRecepcion": "2026-11-21", "fechaOfrecida": "2026-11-25", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "IVE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000047, "orden": "U11506", "placa": "PCX8393", "modelo": "GRAND VITARA SZ 2.0", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "ROMERO MURUZUMBAY JEAN PAUL", "facturadoA": "ROMERO MURUZUMBAY JEAN PAUL", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 0.0, "manoObra": 0.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-27", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000048, "orden": "U11514", "placa": "ABR7211", "modelo": "FRONX ISG GLX AC 1.5", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "MENDEZ HUERTA LUIS FERNANDO", "facturadoA": "MENDEZ HUERTA LUIS FERNANDO", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 650.28, "manoObra": 650.28, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-12-23", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000049, "orden": "U11517", "placa": "PFG9361", "modelo": "GRAND VITARA GLX 1.5 ISG 4X4 TA HYBRID", "asesor": "LGE", "nombreAsesor": "LUIS GUILLERMO ESPINOZA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "BARRETO JERVES FABIOLA ADRIANA", "facturadoA": "BARRETO JERVES FABIOLA ADRIANA", "tipoClienteFacturado": "EXTERNOS", "tipoGarantia": "", "aseguradora": "Particular", "tipoServicio": "MANTENIMIENTO", "taller": "Pendiente", "total": 36.0, "manoObra": 36.0, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-24", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "LGE", "texto": "Orden cargada desde Maestro Posventa"}]}, {"id": 1700000000050, "orden": "U11524", "placa": "ABM5790", "modelo": "VITARA GLX AC 1.6 5P 4X4 TM", "asesor": "RLO", "nombreAsesor": "RICHARD LOJA", "estadoOR": "30 ASIGNADA AL TECNICO", "cliente": "JIMBO TAMAY MONICA TERESA", "facturadoA": "SZK DEL ECUADOR S.A.", "tipoClienteFacturado": "SUB-CONCESIONARIO", "tipoGarantia": "ESPEC", "aseguradora": "SZK GARANTÍA", "tipoServicio": "GARANTIA", "taller": "Pendiente", "total": 54.72, "manoObra": 54.72, "subcontratos": 0.0, "insumos": 0.0, "repuestos": 0.0, "accesorios": 0.0, "totalPartes": 0.0, "antiguedad": 1, "fechaRecepcion": "2026-11-23", "fechaOfrecida": "2026-11-23", "observaciones": "", "kanbanMacro": "pendiente_taller", "kanbanColision": "asignacion", "stageManual": false, "bitacora": [{"fecha": "24/11/2026 11:09", "usuario": "RLO", "texto": "Orden cargada desde Maestro Posventa"}]}];

// ==================== ESTADO GLOBAL ====================
let usuarioActual = null;
let dbOrdenes = [];
let dbArchivo = [];
let dbAuditoria = [];
let cloudUrl = localStorage.getItem("szk_cloud_url") || DEFAULT_SCRIPT_URL;

let filtroAsesor = "TODOS";
let filtroSLA = "TODOS";
let sortField = "antiguedad";
let sortDir = "desc";
let kanbanMode = "macro";
let vistaActiva = "dashboard";
let vistaAnterior = "dashboard";
let currentId = null;
let draggedId = null;

let chartAsesoresInst = null;
let chartCanchasInst = null;
let parsedImportData = null;

// ==================== UTILIDADES DE NEGOCIO (LÓGICA 100% MACRO) ====================
function showToast(msg, type = "info") {
  const c = document.getElementById("toastContainer");
  const el = document.createElement("div");
  el.className = "toast " + type;
  const icon = type === "success" ? "fa-circle-check" : (type === "error" ? "fa-circle-exclamation" : (type === "warn" ? "fa-triangle-exclamation" : "fa-circle-info"));
  el.innerHTML = `<i class="fa-solid ${icon}"></i><span>${msg}</span>`;
  c.appendChild(el);
  setTimeout(() => { el.style.opacity = "0"; setTimeout(() => el.remove(), 250); }, 3400);
}

function fmtUSD(n) {
  const val = Number(n) || 0;
  return "$" + val.toLocaleString("en-US", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
}

function escHtml(s) {
  return String(s ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
}

function traducirEstadoOR(cod) {
  const raw = String(cod ?? "").trim().toUpperCase();
  if (!raw) return "30 ASIGNADA AL TECNICO";
  if (raw.length > 3 && /^\d{2}\s/.test(raw)) return raw;
  const num = raw.replace(/^0+/, "");
  const mapa = {
    "10": "10 CITA / RECEPCION",
    "20": "20 ABIERTA / EN RECEPCION",
    "30": "30 ASIGNADA AL TECNICO",
    "40": "40 EN PROCESO / REPARACION",
    "50": "50 CONTROL DE CALIDAD",
    "60": "60 TERMINADA TECNICO",
    "63": "63 EN ESPERA DE LAVADA",
    "70": "70 PRE-FACTURA ASESOR",
    "80": "80 ORDEN CERRADA",
    "83": "83 EN ESPERA DE FACTURACION CAJER"
  };
  return mapa[num] || raw;
}

function clasificarTipoServicio(tipoGarantia, tipoClienteFact, facturadoA) {
  const tg = String(tipoGarantia || "").trim().toUpperCase();
  const tc = String(tipoClienteFact || "").trim().toUpperCase();
  const fa = String(facturadoA || "").trim().toUpperCase();
  if (tg !== "" || tc.includes("SUB-CONCESIONARIO") || fa.includes("SZK")) return "GARANTIA";
  if (tc.includes("SEGURO")) return "COLISION";
  if (tc.includes("EMPRESA")) return "FLOTA";
  return "MANTENIMIENTO";
}

function calcularSLA(tipoServicio, antiguedad) {
  const d = Number(antiguedad) || 0;
  const t = String(tipoServicio || "MANTENIMIENTO").toUpperCase();
  if (t === "MANTENIMIENTO") return d === 0 ? "EN TIEMPO" : (d <= 3 ? "ALERTA" : "CRITICO");
  if (t === "FLOTA") return d <= 3 ? "EN TIEMPO" : (d <= 7 ? "ALERTA" : "CRITICO");
  if (t === "GARANTIA") return d <= 10 ? "EN TIEMPO" : (d <= 15 ? "ALERTA" : "CRITICO");
  return d <= 15 ? "EN TIEMPO" : (d <= 25 ? "ALERTA" : "CRITICO"); // COLISION
}

function calcularCancha(estadoOR, tipoServicio, obs) {
  const e = String(estadoOR || "").trim().toUpperCase();
  if (e.startsWith("70") || e.startsWith("80") || e.startsWith("83")) {
    return "4. ASESOR / CAJA (POR FACTURAR)";
  }
  const o = String(obs || "").toUpperCase();
  const t = String(tipoServicio || "").toUpperCase();
  if (t === "GARANTIA" || /(REPUESTO|BODEGA|IMPORTACI|BATER[IÍ]A|\bPX\b|LLEGADA)/.test(o)) {
    return "2. BODEGA / FÁBRICA (REPUESTOS)";
  }
  if (t === "COLISION" || /(ASEGURADORA|SEGURO|PROFORMA|AUTORIZACI|SINIESTRO|DEDUCIBLE|CLIENTE|CHUBB|ZURICH|ALIANZA|VAZ|GENERALI|EQUISUIZA)/.test(o)) {
    return "3. TERCEROS (SEGUROS / CLIENTE)";
  }
  return "1. TALLER / PRODUCCIÓN";
}

function detectarTaller(texto) {
  const t = String(texto || "").toUpperCase();
  for (const name of ["TEOJAMA", "MAVESA", "AUTOEVOLUTION", "AUTODES", "CROMAUTO"]) {
    if (t.includes(name)) return name;
  }
  return "Pendiente";
}

function inferirKanbanMacro(o) {
  const e = String(o.estadoOR || "").toUpperCase();
  const txt = String(o.observaciones || "").toUpperCase();
  if (e.startsWith("80") || txt.includes("RETORNADO")) return "retornado_agencia";
  if (txt.includes("BODEGA") || (txt.includes("LLEGADA") && txt.includes("REPUESTO") && !txt.includes("IMPORTAC"))) return "repuestos_bodega";
  if (/(IMPORTACI|PEDIDO|AUTORIZARAN REPUESTOS|ESPERA DE REPUESTO|G\/CHOQUE)/.test(txt)) return "espera_repuestos";
  if (/(AUTORIZACI|PROFORMA|SINIESTRO|ASEGURADORA)/.test(txt)) {
    if (o.taller && o.taller !== "Pendiente" && /(EJECUTAND|TRABAJOS EN)/.test(txt)) return "taller_externo";
    return "espera_aprobacion";
  }
  if ((o.taller && o.taller !== "Pendiente") || /(EJECUTAND|TRABAJOS EN)/.test(txt)) return "taller_externo";
  return "pendiente_taller";
}

function inferirKanbanColision(o) {
  const e = String(o.estadoOR || "").toUpperCase();
  const txt = String(o.observaciones || "").toUpperCase();
  if (e.startsWith("70") || e.startsWith("80") || e.startsWith("83")) return "terminado";
  if ((o.taller && o.taller !== "Pendiente") || txt.includes("EJECUTAND")) return "reparacion";
  if (/(AUTORIZ|ESPERA DE APROB|IMPORTACI|REPUESTO)/.test(txt)) return "aprobacion";
  if (/(AUDATEX|PROFORMA|SINIESTRO)/.test(txt)) return "audatex";
  return "asignacion";
}

function enriquecerOrden(o) {
  o.estadoOR = traducirEstadoOR(o.estadoOR);
  o.tipoServicio = (o.tipoServicio || "MANTENIMIENTO").toUpperCase();
  o.antiguedad = Number(o.antiguedad) || 0;
  o.total = Number(o.total) || 0;
  o.sla = calcularSLA(o.tipoServicio, o.antiguedad);
  o.cancha = calcularCancha(o.estadoOR, o.tipoServicio, o.observaciones);
  if (!o.taller || o.taller === "Pendiente") {
    const det = detectarTaller(o.observaciones);
    if (det !== "Pendiente") o.taller = det;
  }
  if (!o.stageManual) {
    o.kanbanMacro = inferirKanbanMacro(o);
    o.kanbanColision = inferirKanbanColision(o);
  }
  if (!Array.isArray(o.bitacora)) o.bitacora = [];
  return o;
}

function persistirLocal() {
  localStorage.setItem("szk_v2_ordenes", JSON.stringify(dbOrdenes));
  localStorage.setItem("szk_v2_archivo", JSON.stringify(dbArchivo));
  localStorage.setItem("szk_v2_auditoria", JSON.stringify(dbAuditoria));
  actualizarSubHeader();
}

function cargarLocal() {
  const rawOrd = localStorage.getItem("szk_v2_ordenes");
  const rawArc = localStorage.getItem("szk_v2_archivo");
  const rawAud = localStorage.getItem("szk_v2_auditoria");
  if (rawOrd) {
    try { dbOrdenes = JSON.parse(rawOrd); } catch { dbOrdenes = []; }
  }
  if (!dbOrdenes || dbOrdenes.length === 0) {
    dbOrdenes = JSON.parse(JSON.stringify(SEED_ORDENES));
  }
  dbOrdenes.forEach(enriquecerOrden);
  dbArchivo = rawArc ? (JSON.parse(rawArc) || []) : [];
  dbAuditoria = rawAud ? (JSON.parse(rawAud) || []) : [];
}

function registrarAuditoria(orden, placa, asesor, accion, detalle) {
  dbAuditoria.unshift({
    fecha: new Date().toLocaleString("es-EC"),
    usuario: usuarioActual ? usuarioActual.nombre : "Sistema",
    orden: orden || "S/N",
    placa: placa || "S/P",
    asesor: asesor || "-",
    accion: accion || "Actualización",
    detalle: detalle || ""
  });
  if (dbAuditoria.length > 2000) dbAuditoria.length = 2000;
}

function actualizarSubHeader() {
  const now = new Date().toLocaleString("es-EC", { dateStyle: "short", timeStyle: "short" });
  document.getElementById("headerSub").textContent = `Suzuki Store Cuenca · ${dbOrdenes.length} OT activas · Vista: ${filtroAsesor} · ${now}`;
}

// ==================== LOGIN ====================
function quickFill(u) {
  document.getElementById("loginUsuario").value = u;
  document.getElementById("loginPassword").value = "12345";
  document.getElementById("btnLogin").click();
}

document.getElementById("loginPassword").addEventListener("keydown", e => { if (e.key === "Enter") document.getElementById("btnLogin").click(); });
document.getElementById("loginUsuario").addEventListener("keydown", e => { if (e.key === "Enter") document.getElementById("btnLogin").click(); });

document.getElementById("btnLogin").addEventListener("click", () => {
  const u = document.getElementById("loginUsuario").value.trim().toLowerCase();
  const p = document.getElementById("loginPassword").value.trim();
  const user = CREDENCIALES.find(c => c.usuario === u && c.password === p);
  if (!user) {
    showToast("Usuario o contraseña incorrectos.", "error");
    return;
  }
  usuarioActual = user;
  cargarLocal();
  filtroAsesor = user.codigo === "TODOS" ? "TODOS" : user.codigo;
  document.getElementById("nombreUsuarioUI").textContent = `${user.nombre} (${user.codigo})`;
  document.getElementById("cloudUrlInput").value = cloudUrl;
  document.getElementById("loginScreen").style.display = "none";
  poblarSelectsAsesor();
  renderTodo();
  showToast(`Bienvenido, ${user.nombre}`, "success");
});

function cerrarSesion() {
  if (confirm("¿Deseas cerrar sesión?")) window.location.reload();
}

// ==================== NAVEGACIÓN ====================
function cambiarVista(vistaId, navEl) {
  if (vistaActiva !== "form" && vistaActiva !== "detalle") vistaAnterior = vistaActiva;
  vistaActiva = vistaId;
  document.querySelectorAll(".view").forEach(v => v.classList.remove("active"));
  document.getElementById("view-" + vistaId).classList.add("active");
  if (navEl) {
    document.querySelectorAll(".nav-item").forEach(n => n.classList.remove("active"));
    navEl.classList.add("active");
  }
  const titulos = {
    dashboard: "Consola Ejecutiva Posventa",
    kanban: "Tablero Kanban Logístico & Colisiones",
    valores: "Desglose Financiero WIP",
    archivo: "Archivo Histórico de Órdenes",
    auditoria: "Auditoría y Trazabilidad",
    nube: "Sincronización en la Nube",
    form: "Registro / Edición de Orden",
    detalle: "Ficha de Orden y Bitácora"
  };
  document.getElementById("mainTitle").textContent = titulos[vistaId] || "Suzuki Store Cuenca";
  document.getElementById("btnFabNuevo").style.display = (vistaId === "dashboard" || vistaId === "kanban") ? "flex" : "none";

  if (vistaId === "dashboard") renderDashboard();
  if (vistaId === "kanban") renderKanban();
  if (vistaId === "valores") renderValores();
  if (vistaId === "archivo") renderArchivo();
  if (vistaId === "auditoria") renderAuditoria();
}

function volverVistaAnterior() {
  const target = vistaAnterior || "dashboard";
  const nav = document.querySelector(`.nav-item[data-view="${target}"]`);
  cambiarVista(target, nav);
}

function renderTodo() {
  poblarSelectsAsesor();
  actualizarSubHeader();
  if (vistaActiva === "dashboard") renderDashboard();
  if (vistaActiva === "kanban") renderKanban();
  if (vistaActiva === "valores") renderValores();
  if (vistaActiva === "archivo") renderArchivo();
  if (vistaActiva === "auditoria") renderAuditoria();
}

document.getElementById("searchInput").addEventListener("input", () => {
  if (vistaActiva === "dashboard") renderDashboard();
  else if (vistaActiva === "kanban") renderKanban();
  else if (vistaActiva === "archivo") renderArchivo();
  else if (vistaActiva === "auditoria") renderAuditoria();
});

// ==================== DASHBOARD & CONSOLA ====================
function obtenerAsesoresUnicos() {
  const set = new Set(["LGE", "IVE", "RLO", "LSP"]);
  dbOrdenes.forEach(o => { if (o.asesor) set.add(o.asesor.toUpperCase()); });
  return Array.from(set).sort();
}

function poblarSelectsAsesor() {
  const asesores = obtenerAsesoresUnicos();
  const pillsWrap = document.getElementById("advisorPills");
  pillsWrap.innerHTML = `<span class="filter-label">Asesor:</span>
    <button class="pill-btn ${filtroAsesor === "TODOS" ? "active" : ""}" onclick="setAsesorFilter('TODOS')">TODOS</button>` +
    asesores.map(a => `<button class="pill-btn ${filtroAsesor === a ? "active" : ""}" onclick="setAsesorFilter('${a}')">${a}</button>`).join("");

  const selK = document.getElementById("kanbanAsesor");
  const prev = selK.value || "TODOS";
  selK.innerHTML = `<option value="TODOS">Todos los asesores</option>` + asesores.map(a => `<option value="${a}">${a}</option>`).join("");
  selK.value = prev;
}

function setAsesorFilter(a) {
  filtroAsesor = a;
  poblarSelectsAsesor();
  renderDashboard();
}

function setSlaFilter(sla, btn) {
  filtroSLA = sla;
  document.querySelectorAll("[data-sla]").forEach(b => b.classList.remove("active"));
  btn.classList.add("active");
  renderDashboard();
}

function ordenarConsola(field) {
  if (sortField === field) sortDir = (sortDir === "desc" ? "asc" : "desc");
  else { sortField = field; sortDir = (field === "antiguedad" || field === "total") ? "desc" : "asc"; }
  renderDashboard();
}

function getOrdenesFiltradasDashboard() {
  const q = document.getElementById("searchInput").value.trim().toLowerCase();
  const srv = document.getElementById("filterServicio").value;
  const can = document.getElementById("filterCancha").value;

  return dbOrdenes.filter(o => {
    if (filtroAsesor !== "TODOS" && o.asesor !== filtroAsesor) return false;
    if (srv !== "TODOS" && o.tipoServicio !== srv) return false;
    if (filtroSLA !== "TODOS" && o.sla !== filtroSLA) return false;
    if (can !== "TODAS" && o.cancha !== can) return false;
    if (q) {
      const hay = `${o.orden} ${o.placa} ${o.cliente} ${o.modelo} ${o.asesor} ${o.aseguradora} ${o.observaciones} ${o.taller}`.toLowerCase();
      if (!hay.includes(q)) return false;
    }
    return true;
  });
}

function renderDashboard() {
  actualizarSubHeader();
  const list = getOrdenesFiltradasDashboard();

  // KPIs
  const wipTotal = list.reduce((s, o) => s + (o.total || 0), 0);
  const cajaList = list.filter(o => /^(70|80|83)/.test(o.estadoOR));
  const cajaTotal = cajaList.reduce((s, o) => s + (o.total || 0), 0);
  const critList = list.filter(o => o.sla === "CRITICO");
  const avgDias = list.length ? (list.reduce((s, o) => s + (o.antiguedad || 0), 0) / list.length) : 0;
  const maxDias = list.length ? Math.max(...list.map(o => o.antiguedad || 0)) : 0;

  document.getElementById("kpiWipUsd").textContent = fmtUSD(wipTotal);
  document.getElementById("kpiWipCount").textContent = `${list.length} OT Activas`;
  document.getElementById("kpiCajaUsd").textContent = fmtUSD(cajaTotal);
  document.getElementById("kpiCajaCount").textContent = `${cajaList.length} OT listas para facturar`;
  document.getElementById("kpiCritCount").textContent = `${critList.length} Órdenes en Rojo`;
  document.getElementById("kpiCritPct").textContent = list.length ? `${((critList.length / list.length) * 100).toFixed(1)}% fuera de SLA` : "0% fuera de SLA";
  document.getElementById("kpiAvgDias").textContent = `${avgDias.toFixed(1)} Días`;
  document.getElementById("kpiMaxDias").textContent = `Máxima antigüedad: ${maxDias}d`;

  // Tabla + Chart Semáforo por Asesor
  const byAsesor = {};
  list.forEach(o => {
    const a = o.asesor || "S/A";
    if (!byAsesor[a]) byAsesor[a] = { total: 0, ok: 0, alert: 0, crit: 0, usd: 0 };
    byAsesor[a].total++;
    if (o.sla === "EN TIEMPO") byAsesor[a].ok++;
    else if (o.sla === "ALERTA") byAsesor[a].alert++;
    else byAsesor[a].crit++;
    byAsesor[a].usd += (o.total || 0);
  });
  const asesorKeys = Object.keys(byAsesor).sort();
  const tbA = document.querySelector("#tablaAsesores tbody");
  tbA.innerHTML = asesorKeys.length ? asesorKeys.map(a => {
    const r = byAsesor[a];
    return `<tr>
      <td><strong>${a}</strong></td>
      <td class="num">${r.total}</td>
      <td class="num" style="color:var(--sla-green);">${r.ok}</td>
      <td class="num" style="color:#b45309;">${r.alert}</td>
      <td class="num" style="color:var(--sla-red);">${r.crit}</td>
      <td class="num">${fmtUSD(r.usd)}</td>
    </tr>`;
  }).join("") : `<tr><td colspan="6" style="text-align:center; color:var(--text-muted);">Sin órdenes para los filtros actuales</td></tr>`;

  if (chartAsesoresInst) chartAsesoresInst.destroy();
  chartAsesoresInst = new Chart(document.getElementById("chartAsesores"), {
    type: "bar",
    data: {
      labels: asesorKeys,
      datasets: [
        { label: "En Tiempo", data: asesorKeys.map(a => byAsesor[a].ok), backgroundColor: "#16a34a" },
        { label: "Alerta", data: asesorKeys.map(a => byAsesor[a].alert), backgroundColor: "#f59e0b" },
        { label: "Críticas", data: asesorKeys.map(a => byAsesor[a].crit), backgroundColor: "#dc2626" }
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { position: "bottom", labels: { boxWidth: 12, font: { size: 11 } } } },
      scales: { x: { stacked: true }, y: { stacked: true, beginAtZero: true, ticks: { precision: 0 } } }
    }
  });

  // Tabla + Chart Canchas
  const canchasOrden = [
    "1. TALLER / PRODUCCIÓN",
    "2. BODEGA / FÁBRICA (REPUESTOS)",
    "3. TERCEROS (SEGUROS / CLIENTE)",
    "4. ASESOR / CAJA (POR FACTURAR)"
  ];
  const byCancha = {};
  canchasOrden.forEach(c => byCancha[c] = { count: 0, usd: 0 });
  list.forEach(o => {
    if (!byCancha[o.cancha]) byCancha[o.cancha] = { count: 0, usd: 0 };
    byCancha[o.cancha].count++;
    byCancha[o.cancha].usd += (o.total || 0);
  });

  const tbC = document.querySelector("#tablaCanchas tbody");
  tbC.innerHTML = canchasOrden.map(c => {
    const r = byCancha[c];
    const pct = list.length ? ((r.count / list.length) * 100).toFixed(1) : "0.0";
    return `<tr>
      <td><strong>${c}</strong></td>
      <td class="num">${r.count}</td>
      <td class="num">${pct}%</td>
      <td class="num">${fmtUSD(r.usd)}</td>
    </tr>`;
  }).join("");

  if (chartCanchasInst) chartCanchasInst.destroy();
  chartCanchasInst = new Chart(document.getElementById("chartCanchas"), {
    type: "doughnut",
    data: {
      labels: ["1. Taller", "2. Repuestos", "3. Terceros", "4. Caja"],
      datasets: [{
        data: canchasOrden.map(c => Math.round(byCancha[c].usd * 100) / 100),
        backgroundColor: ["#001f3f", "#f59e0b", "#7c3aed", "#0284c7"],
        borderWidth: 2, borderColor: "#ffffff"
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false, cutout: "58%",
      plugins: {
        legend: { position: "right", labels: { boxWidth: 12, font: { size: 11 } } },
        tooltip: { callbacks: { label: ctx => ` ${ctx.label}: ${fmtUSD(ctx.raw)}` } }
      }
    }
  });

  // Consola Interactiva
  const sorted = [...list].sort((a, b) => {
    let va = a[sortField] ?? "", vb = b[sortField] ?? "";
    if (typeof va === "number" && typeof vb === "number") return sortDir === "desc" ? vb - va : va - vb;
    return sortDir === "desc" ? String(vb).localeCompare(String(va)) : String(va).localeCompare(String(vb));
  });

  document.getElementById("consolaCounter").textContent = `${sorted.length} órdenes`;
  const tbody = document.getElementById("consolaBody");
  if (!sorted.length) {
    tbody.innerHTML = `<tr><td colspan="13" style="text-align:center; padding:24px; color:var(--text-muted);">No hay órdenes que coincidan con los filtros seleccionados.</td></tr>`;
    return;
  }

  tbody.innerHTML = sorted.map(o => {
    const slaCls = o.sla === "CRITICO" ? "badge-crit" : (o.sla === "ALERTA" ? "badge-alert" : "badge-ok");
    const canchaShort = o.cancha.split("(")[0].trim();
    const canchaCls = o.cancha.startsWith("4.") ? "badge-blue" : (o.cancha.startsWith("2.") ? "badge-alert" : (o.cancha.startsWith("3.") ? "badge-purple" : "badge-slate"));
    return `<tr>
      <td><strong style="color:var(--szk-blue); cursor:pointer; text-decoration:underline;" onclick="abrirDetalle(${o.id})">${escHtml(o.orden)}</strong></td>
      <td><span class="placa-badge">${escHtml(o.placa)}</span></td>
      <td style="max-width:190px; font-size:11.5px;">${escHtml(o.modelo)}</td>
      <td><strong>${escHtml(o.asesor)}</strong></td>
      <td style="font-size:11.5px; white-space:nowrap;">${escHtml(o.estadoOR)}</td>
      <td>
        <select class="inline-select" onchange="editarTipoServicioInline(${o.id}, this)">
          ${["COLISION", "GARANTIA", "MANTENIMIENTO", "FLOTA"].map(s => `<option value="${s}" ${o.tipoServicio === s ? "selected" : ""}>${s}</option>`).join("")}
        </select>
      </td>
      <td>
        <select class="inline-select" onchange="editarTallerInline(${o.id}, this)">
          ${TALLERES_LISTA.map(t => `<option value="${t}" ${o.taller === t ? "selected" : ""}>${t}</option>`).join("")}
        </select>
      </td>
      <td style="text-align:right; font-weight:800;">${o.antiguedad}</td>
      <td style="text-align:right; font-weight:700; white-space:nowrap;">${fmtUSD(o.total)}</td>
      <td><span class="badge ${slaCls}">${o.sla} (${o.antiguedad}d)</span></td>
      <td><span class="badge ${canchaCls}" title="${escHtml(o.cancha)}">${escHtml(canchaShort)}</span></td>
      <td>
        <input type="text" class="inline-obs" value="${escHtml(o.observaciones)}"
          placeholder="Escribe observación..."
          onkeydown="if(event.key==='Enter'){this.blur();}"
          onblur="editarObsInline(${o.id}, this)">
      </td>
      <td style="text-align:center;">
        <button class="btn btn-outline btn-sm" onclick="abrirDetalle(${o.id})" title="Ver Ficha y Bitácora"><i class="fa-solid fa-eye"></i></button>
      </td>
    </tr>`;
  }).join("");
}

function editarTipoServicioInline(id, sel) {
  const o = dbOrdenes.find(x => x.id === id);
  if (!o) return;
  const anterior = o.tipoServicio;
  if (anterior === sel.value) return;
  o.tipoServicio = sel.value;
  enriquecerOrden(o);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Cambio Tipo Servicio", `${anterior} → ${o.tipoServicio}`);
  persistirLocal();
  renderDashboard();
  showToast(`O/R ${o.orden}: Tipo actualizado a ${o.tipoServicio}`, "success");
}

function editarTallerInline(id, sel) {
  const o = dbOrdenes.find(x => x.id === id);
  if (!o) return;
  const anterior = o.taller;
  if (anterior === sel.value) return;
  o.taller = sel.value;
  enriquecerOrden(o);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Asignación Taller", `${anterior} → ${o.taller}`);
  persistirLocal();
  showToast(`O/R ${o.orden}: Taller asignado (${o.taller})`, "success");
}

function editarObsInline(id, inp) {
  const o = dbOrdenes.find(x => x.id === id);
  if (!o) return;
  const nuevo = inp.value.trim();
  if (nuevo === (o.observaciones || "").trim()) return;
  o.observaciones = nuevo;
  o.bitacora.push({
    fecha: new Date().toLocaleString("es-EC"),
    usuario: usuarioActual ? usuarioActual.nombre : "Usuario",
    texto: nuevo
  });
  enriquecerOrden(o);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Nueva Observación", nuevo);
  persistirLocal();
  inp.classList.add("saved-flash");
  setTimeout(() => renderDashboard(), 420);
  showToast(`Observación guardada en O/R ${o.orden} y registrada en Auditoría`, "success");
}

// ==================== KANBAN DUAL ====================
function setKanbanMode(mode) {
  kanbanMode = mode;
  document.getElementById("btnModeMacro").classList.toggle("active", mode === "macro");
  document.getElementById("btnModeColision").classList.toggle("active", mode === "colision");
  renderKanban();
}

function renderKanban() {
  const board = document.getElementById("board");
  board.innerHTML = "";
  const cols = kanbanMode === "macro" ? KANBAN_MACRO_COLS : KANBAN_COLISION_COLS;
  const field = kanbanMode === "macro" ? "kanbanMacro" : "kanbanColision";
  const q = document.getElementById("searchInput").value.trim().toLowerCase();
  const fAse = document.getElementById("kanbanAsesor").value;
  const fSrv = document.getElementById("kanbanServicio").value;

  const visibles = dbOrdenes.filter(o => {
    if (fAse !== "TODOS" && o.asesor !== fAse) return false;
    if (fSrv !== "TODOS" && o.tipoServicio !== fSrv) return false;
    if (q) {
      const hay = `${o.orden} ${o.placa} ${o.cliente} ${o.modelo} ${o.observaciones} ${o.taller}`.toLowerCase();
      if (!hay.includes(q)) return false;
    }
    return true;
  });

  cols.forEach(col => {
    const colItems = visibles.filter(o => o[field] === col.id).sort((a, b) => b.antiguedad - a.antiguedad);
    const colDiv = document.createElement("div");
    colDiv.className = "column";
    colDiv.innerHTML = `<div class="column-header"><span>${col.label}</span><span class="col-count">${colItems.length}</span></div>`;

    const dz = document.createElement("div");
    dz.className = "dropzone";
    dz.dataset.stage = col.id;
    dz.addEventListener("dragover", e => { e.preventDefault(); dz.classList.add("over"); });
    dz.addEventListener("dragleave", () => dz.classList.remove("over"));
    dz.addEventListener("drop", e => {
      e.preventDefault();
      dz.classList.remove("over");
      const o = dbOrdenes.find(x => x.id === draggedId);
      if (o && o[field] !== col.id) {
        const desde = o[field];
        o[field] = col.id;
        o.stageManual = true;
        registrarAuditoria(o.orden, o.placa, o.asesor, "Movimiento Kanban", `${desde} → ${col.label}`);
        persistirLocal();
        renderKanban();
        showToast(`O/R ${o.orden} movida a "${col.label}"`, "success");
      }
    });

    colItems.forEach(t => {
      const slaCls = t.sla === "CRITICO" ? "sla-crit" : (t.sla === "ALERTA" ? "sla-alert" : "sla-ok");
      const slaBadge = t.sla === "CRITICO" ? "badge-crit" : (t.sla === "ALERTA" ? "badge-alert" : "badge-ok");
      const card = document.createElement("div");
      card.className = `k-card ${slaCls}`;
      card.draggable = true;
      card.addEventListener("dragstart", () => draggedId = t.id);
      card.addEventListener("dblclick", () => abrirDetalle(t.id));

      const obsText = t.observaciones || (t.bitacora.length ? t.bitacora[t.bitacora.length - 1].texto : "Sin observaciones");
      card.innerHTML = `
        <div class="k-card-top">
          <span class="placa-badge">${escHtml(t.placa)}</span>
          <span class="taller-badge ${t.taller === "Pendiente" ? "pend" : ""}">${escHtml(t.taller)}</span>
        </div>
        <div class="k-card-meta">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:3px;">
            <span><strong>${escHtml(t.orden)}</strong> · <span style="color:var(--szk-blue); font-weight:700;">${escHtml(t.asesor)}</span> · ${escHtml(t.tipoServicio)}</span>
            <span class="badge ${slaBadge}">${t.antiguedad}d</span>
          </div>
          <div style="font-weight:600; color:#1e293b; font-size:11px;">${escHtml(t.modelo)}</div>
          <div style="font-size:11px; color:var(--text-muted); margin-top:2px;">
            <strong style="color:var(--szk-blue);">${escHtml(t.aseguradora)}</strong> | ${escHtml(t.cliente)}
          </div>
          <div style="font-size:11px; margin-top:3px; display:flex; justify-content:space-between; font-weight:700;">
            <span>${escHtml(t.estadoOR.split(" ")[0])}</span>
            <span>${fmtUSD(t.total)}</span>
          </div>
        </div>
        <div class="k-card-obs"><i class="fa-solid fa-comment-dots"></i> ${escHtml(obsText)}</div>
      `;
      dz.appendChild(card);
    });

    colDiv.appendChild(dz);
    board.appendChild(colDiv);
  });
}

// ==================== VALORES (FINANCIERO WIP) ====================
function renderValores() {
  const sum = (fn) => dbOrdenes.reduce((s, o) => s + (Number(fn(o)) || 0), 0);
  document.getElementById("valManoObra").textContent = fmtUSD(sum(o => o.manoObra));
  document.getElementById("valRepuestos").textContent = fmtUSD(sum(o => o.totalPartes || o.repuestos));
  document.getElementById("valSubcontratos").textContent = fmtUSD(sum(o => o.subcontratos));
  document.getElementById("valInsumos").textContent = fmtUSD(sum(o => (o.insumos || 0) + (o.accesorios || 0)));

  const servicios = ["COLISION", "GARANTIA", "MANTENIMIENTO", "FLOTA"];
  document.querySelector("#tablaValServicio tbody").innerHTML = servicios.map(srv => {
    const items = dbOrdenes.filter(o => o.tipoServicio === srv);
    const caja = items.filter(o => /^(70|80|83)/.test(o.estadoOR)).reduce((s, o) => s + o.total, 0);
    const tot = items.reduce((s, o) => s + o.total, 0);
    return `<tr>
      <td><strong>${srv}</strong></td>
      <td class="num">${items.length}</td>
      <td class="num">${fmtUSD(tot - caja)}</td>
      <td class="num">${fmtUSD(caja)}</td>
      <td class="num"><strong>${fmtUSD(tot)}</strong></td>
    </tr>`;
  }).join("");

  const asesores = obtenerAsesoresUnicos();
  document.querySelector("#tablaValAsesor tbody").innerHTML = asesores.map(a => {
    const items = dbOrdenes.filter(o => o.asesor === a);
    return `<tr>
      <td><strong>${a}</strong></td>
      <td class="num">${items.length}</td>
      <td class="num">${fmtUSD(items.reduce((s, o) => s + (o.manoObra || 0), 0))}</td>
      <td class="num">${fmtUSD(items.reduce((s, o) => s + (o.totalPartes || o.repuestos || 0), 0))}</td>
      <td class="num">${fmtUSD(items.reduce((s, o) => s + (o.subcontratos || 0), 0))}</td>
      <td class="num"><strong>${fmtUSD(items.reduce((s, o) => s + (o.total || 0), 0))}</strong></td>
    </tr>`;
  }).join("");
}

// ==================== ARCHIVO & AUDITORÍA ====================
function renderArchivo() {
  const q = document.getElementById("searchInput").value.trim().toLowerCase();
  const list = dbArchivo.filter(o => !q || `${o.orden} ${o.placa} ${o.cliente} ${o.modelo} ${o.asesor}`.toLowerCase().includes(q));
  document.getElementById("archivoCounter").textContent = `${list.length} archivadas`;
  const tb = document.getElementById("tablaArchivoBody");
  if (!list.length) {
    tb.innerHTML = `<tr><td colspan="9" style="text-align:center; padding:24px; color:var(--text-muted);">No hay órdenes archivadas todavía.</td></tr>`;
    return;
  }
  tb.innerHTML = list.map(o => `<tr>
    <td style="white-space:nowrap;">${escHtml(o.fechaArchivo || "-")}</td>
    <td><strong>${escHtml(o.orden)}</strong></td>
    <td><span class="placa-badge">${escHtml(o.placa)}</span></td>
    <td>${escHtml(o.modelo)}</td>
    <td>${escHtml(o.asesor)}</td>
    <td>${escHtml(o.cliente)}</td>
    <td style="text-align:right; font-weight:700;">${fmtUSD(o.total)}</td>
    <td style="max-width:260px; font-size:11.5px;">${escHtml(o.motivoArchivo || o.observaciones || "-")}</td>
    <td><button class="btn btn-outline btn-sm" onclick="restaurarDeArchivo(${o.id})"><i class="fa-solid fa-rotate-left"></i> Restaurar</button></td>
  </tr>`).join("");
}

function restaurarDeArchivo(id) {
  const idx = dbArchivo.findIndex(x => x.id === id);
  if (idx === -1) return;
  const o = dbArchivo.splice(idx, 1)[0];
  delete o.fechaArchivo;
  dbOrdenes.unshift(enriquecerOrden(o));
  registrarAuditoria(o.orden, o.placa, o.asesor, "Restaurada de Archivo", "Devuelta al Maestro activo");
  persistirLocal();
  renderArchivo();
  showToast(`O/R ${o.orden} restaurada al Maestro activo`, "success");
}

function renderAuditoria() {
  const q = document.getElementById("searchInput").value.trim().toLowerCase();
  const list = dbAuditoria.filter(a => !q || `${a.orden} ${a.placa} ${a.usuario} ${a.accion} ${a.detalle}`.toLowerCase().includes(q)).slice(0, 250);
  const tb = document.getElementById("tablaAuditoriaBody");
  if (!list.length) {
    tb.innerHTML = `<tr><td colspan="7" style="text-align:center; padding:24px; color:var(--text-muted);">No hay movimientos registrados aún.</td></tr>`;
    return;
  }
  tb.innerHTML = list.map(a => `<tr>
    <td style="white-space:nowrap; font-size:11.5px;">${escHtml(a.fecha)}</td>
    <td><em>${escHtml(a.usuario)}</em></td>
    <td><strong>${escHtml(a.orden)}</strong></td>
    <td><span class="placa-badge">${escHtml(a.placa)}</span></td>
    <td>${escHtml(a.asesor)}</td>
    <td><span class="badge badge-slate">${escHtml(a.accion)}</span></td>
    <td style="font-size:12px;">${escHtml(a.detalle)}</td>
  </tr>`).join("");
}

// ==================== DETALLE, FORMULARIO Y BITÁCORA ====================
document.getElementById("btnFabNuevo").addEventListener("click", () => {
  currentId = null;
  document.getElementById("formTitle").textContent = "Nueva Orden / Ingreso Manual";
  document.getElementById("vehicleForm").reset();
  if (usuarioActual && usuarioActual.codigo !== "TODOS") {
    document.getElementById("f_asesor").value = usuarioActual.codigo;
  }
  cambiarVista("form");
});

document.getElementById("vehicleForm").addEventListener("submit", e => {
  e.preventDefault();
  const payload = {
    orden: document.getElementById("f_or").value.trim().toUpperCase(),
    placa: document.getElementById("f_placa").value.trim().toUpperCase(),
    modelo: document.getElementById("f_modelo").value.trim().toUpperCase(),
    asesor: document.getElementById("f_asesor").value,
    tipoServicio: document.getElementById("f_tipoServicio").value,
    estadoOR: document.getElementById("f_estadoOR").value,
    cliente: document.getElementById("f_cliente").value.trim().toUpperCase(),
    aseguradora: document.getElementById("f_aseguradora").value.trim().toUpperCase() || "PARTICULAR",
    facturadoA: document.getElementById("f_aseguradora").value.trim().toUpperCase() || document.getElementById("f_cliente").value.trim().toUpperCase(),
    taller: document.getElementById("f_taller").value,
    total: parseFloat(document.getElementById("f_total").value) || 0,
    antiguedad: parseInt(document.getElementById("f_antiguedad").value, 10) || 0,
    observaciones: document.getElementById("f_obs").value.trim()
  };

  if (currentId) {
    const o = dbOrdenes.find(x => x.id === currentId);
    if (o) {
      Object.assign(o, payload);
      enriquecerOrden(o);
      registrarAuditoria(o.orden, o.placa, o.asesor, "Edición de Ficha", `Taller: ${o.taller} | Servicio: ${o.tipoServicio}`);
      showToast(`O/R ${o.orden} actualizada`, "success");
    }
  } else {
    const nueva = enriquecerOrden({
      id: Date.now(),
      manoObra: 0, subcontratos: 0, insumos: 0, repuestos: 0, accesorios: 0, totalPartes: 0,
      fechaRecepcion: new Date().toISOString().slice(0, 10), fechaOfrecida: "",
      stageManual: false,
      bitacora: [{ fecha: new Date().toLocaleString("es-EC"), usuario: usuarioActual ? usuarioActual.nombre : "Sistema", texto: payload.observaciones || "Ingreso manual al sistema" }],
      ...payload
    });
    dbOrdenes.unshift(nueva);
    registrarAuditoria(nueva.orden, nueva.placa, nueva.asesor, "Ingreso Manual", `Modelo: ${nueva.modelo}`);
    showToast(`O/R ${nueva.orden} creada`, "success");
  }
  persistirLocal();
  volverVistaAnterior();
});

function abrirDetalle(id) {
  currentId = id;
  const o = dbOrdenes.find(x => x.id === id);
  if (!o) return;
  document.getElementById("d_placa").textContent = o.placa;
  document.getElementById("d_orden").textContent = "O/R " + o.orden;
  document.getElementById("d_modelo").textContent = o.modelo;
  document.getElementById("d_estadoOR").textContent = o.estadoOR;
  document.getElementById("d_total").textContent = fmtUSD(o.total);
  const slaB = document.getElementById("d_slaBadge");
  slaB.className = "badge " + (o.sla === "CRITICO" ? "badge-crit" : (o.sla === "ALERTA" ? "badge-alert" : "badge-ok"));
  slaB.textContent = `${o.sla} (${o.antiguedad}d)`;

  document.getElementById("d_cliente").textContent = o.cliente;
  document.getElementById("d_seguro").textContent = o.facturadoA || o.aseguradora;
  document.getElementById("d_asesor").textContent = `${o.asesor}${o.nombreAsesor ? " — " + o.nombreAsesor : ""}`;
  document.getElementById("d_tipoServicio").textContent = o.tipoServicio;
  document.getElementById("d_taller").textContent = o.taller;
  document.getElementById("d_cancha").textContent = o.cancha;
  document.getElementById("d_desglose").textContent = `MO: ${fmtUSD(o.manoObra)} · Rep: ${fmtUSD(o.totalPartes || o.repuestos)} · Subc: ${fmtUSD(o.subcontratos)}`;
  document.getElementById("d_fechas").textContent = `Recepción: ${o.fechaRecepcion || "-"} · Ofrecida: ${o.fechaOfrecida || "-"}`;

  renderBitacoraDetalle(o);
  cambiarVista("detalle");
}

function renderBitacoraDetalle(o) {
  const list = document.getElementById("d_bitacora");
  if (!o.bitacora || !o.bitacora.length) {
    list.innerHTML = `<div style="color:var(--text-muted); font-size:12px;">Sin registros en bitácora.</div>`;
    return;
  }
  list.innerHTML = [...o.bitacora].reverse().map(b => `
    <div class="bitacora-item">
      <div style="font-size:10.5px; color:var(--text-muted); margin-bottom:3px;">
        <strong>${escHtml(b.usuario || "Sistema")}</strong> · ${escHtml(b.fecha || "")}
      </div>
      <div>${escHtml(b.texto)}</div>
    </div>
  `).join("");
}

document.getElementById("formBitacora").addEventListener("submit", e => {
  e.preventDefault();
  const inp = document.getElementById("i_comentario");
  const txt = inp.value.trim();
  if (!txt) return;
  const o = dbOrdenes.find(x => x.id === currentId);
  if (!o) return;
  o.observaciones = txt;
  o.bitacora.push({ fecha: new Date().toLocaleString("es-EC"), usuario: usuarioActual ? usuarioActual.nombre : "Usuario", texto: txt });
  enriquecerOrden(o);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Bitácora", txt);
  persistirLocal();
  inp.value = "";
  renderBitacoraDetalle(o);
  document.getElementById("d_cancha").textContent = o.cancha;
  document.getElementById("d_taller").textContent = o.taller;
  showToast("Comentario añadido a bitácora y consola", "success");
});

function editarDesdeDetalle() {
  const o = dbOrdenes.find(x => x.id === currentId);
  if (!o) return;
  document.getElementById("formTitle").textContent = `Editar Orden ${o.orden}`;
  document.getElementById("f_or").value = o.orden;
  document.getElementById("f_placa").value = o.placa;
  document.getElementById("f_modelo").value = o.modelo;
  document.getElementById("f_asesor").value = o.asesor;
  document.getElementById("f_tipoServicio").value = o.tipoServicio;
  document.getElementById("f_estadoOR").value = o.estadoOR;
  document.getElementById("f_cliente").value = o.cliente;
  document.getElementById("f_aseguradora").value = o.aseguradora;
  document.getElementById("f_taller").value = o.taller;
  document.getElementById("f_total").value = o.total;
  document.getElementById("f_antiguedad").value = o.antiguedad;
  document.getElementById("f_obs").value = o.observaciones || "";
  cambiarVista("form");
}

function archivarOrdenActual() {
  const idx = dbOrdenes.findIndex(x => x.id === currentId);
  if (idx === -1) return;
  const o = dbOrdenes[idx];
  if (!confirm(`¿Archivar y marcar como entregada la O/R ${o.orden} (${o.placa})?`)) return;
  dbOrdenes.splice(idx, 1);
  o.fechaArchivo = new Date().toLocaleString("es-EC");
  o.motivoArchivo = "Entregado / Archivado manualmente";
  dbArchivo.unshift(o);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Archivada", "Entregado / Archivado manualmente");
  persistirLocal();
  showToast(`O/R ${o.orden} enviada al Archivo`, "success");
  volverVistaAnterior();
}

function eliminarOrdenActual() {
  const o = dbOrdenes.find(x => x.id === currentId);
  if (!o || !confirm(`¿Eliminar permanentemente la O/R ${o.orden}?`)) return;
  dbOrdenes = dbOrdenes.filter(x => x.id !== currentId);
  registrarAuditoria(o.orden, o.placa, o.asesor, "Eliminada", "Eliminación manual");
  persistirLocal();
  showToast(`O/R ${o.orden} eliminada`, "warn");
  volverVistaAnterior();
}

// ==================== MOTOR BLINDADO DE CARGA DIARIA (CSV + XLSX 62 COLUMNAS) ====================
document.getElementById("btnAbrirModalCSV").addEventListener("click", () => {
  parsedImportData = null;
  document.getElementById("csvFileInput").value = "";
  document.getElementById("previewBox").style.display = "none";
  document.getElementById("btnConfirmarImport").disabled = true;
  document.getElementById("dropAreaLabel").textContent = "Haz clic o arrastra aquí tu archivo .xlsx / .csv";
  document.getElementById("modalCSV").style.display = "flex";
});

function cerrarModalCSV() {
  document.getElementById("modalCSV").style.display = "none";
}

const dropArea = document.getElementById("dropAreaCSV");
dropArea.addEventListener("dragover", e => { e.preventDefault(); dropArea.classList.add("drag"); });
dropArea.addEventListener("dragleave", () => dropArea.classList.remove("drag"));
dropArea.addEventListener("drop", e => {
  e.preventDefault();
  dropArea.classList.remove("drag");
  if (e.dataTransfer.files.length) procesarArchivoSeleccionado(e.dataTransfer.files[0]);
});
document.getElementById("csvFileInput").addEventListener("change", e => {
  if (e.target.files.length) procesarArchivoSeleccionado(e.target.files[0]);
});

function normHeader(txt) {
  return String(txt || "")
    .replace(/^\uFEFF/, "")
    .normalize("NFD").replace(/[\u0300-\u036f]/g, "")
    .toUpperCase().replace(/\s+/g, " ").trim();
}

function cleanMojibake(s) {
  return String(s ?? "")
    .replace(/PATIÃ¿O/g, "PATIÑO")
    .replace(/Ã‘/g, "Ñ").replace(/Ã±/g, "ñ")
    .replace(/Ã/g, "Á").replace(/Ã‰/g, "É").replace(/Ã/g, "Í").replace(/Ã“/g, "Ó").replace(/Ãš/g, "Ú")
    .replace(/Ã¡/g, "á").replace(/Ã©/g, "é").replace(/Ã­/g, "í").replace(/Ã³/g, "ó").replace(/Ãº/g, "ú")
    .replace(/Ãœ/g, "Ü").replace(/Ã¼/g, "ü")
    .trim();
}

function parseNum(val) {
  if (typeof val === "number") return isNaN(val) ? 0 : val;
  if (val === null || val === undefined) return 0;
  let s = String(val).replace(/[^0-9,.-]/g, "").trim();
  if (!s) return 0;
  // Detect LatAm vs US decimals cleanly
  const lastComma = s.lastIndexOf(",");
  const lastDot = s.lastIndexOf(".");
  if (lastComma > lastDot) {
    // e.g. "1.194,28" or "1194,28"
    s = s.replace(/\./g, "").replace(",", ".");
  } else if (lastDot > lastComma && lastComma !== -1) {
    // e.g. "1,194.28"
    s = s.replace(/,/g, "");
  }
  const n = parseFloat(s);
  return isNaN(n) ? 0 : n;
}

// RFC-4180 full CSV parser (handles quoted commas, semicolons, tabs, AND multiline quoted cells)
function parseCSVToMatrix(text) {
  // Detect delimiter using first non-empty line
  const firstLine = (text.split(/\r?\n/).find(l => l.trim() !== "") || "");
  const cTab = (firstLine.match(/\t/g) || []).length;
  const cSemi = (firstLine.match(/;/g) || []).length;
  const cComma = (firstLine.match(/,/g) || []).length;
  const delim = (cTab > cSemi && cTab > cComma) ? "\t" : (cSemi >= cComma ? ";" : ",");

  const rows = [];
  let row = [];
  let cell = "";
  let inQuotes = false;

  for (let i = 0; i < text.length; i++) {
    const ch = text[i];
    const next = text[i + 1];
    if (inQuotes) {
      if (ch === '"' && next === '"') { cell += '"'; i++; }
      else if (ch === '"') inQuotes = false;
      else cell += ch;
    } else {
      if (ch === '"') inQuotes = true;
      else if (ch === delim) { row.push(cell.trim()); cell = ""; }
      else if (ch === "\r" && next === "\n") { row.push(cell.trim()); rows.push(row); row = []; cell = ""; i++; }
      else if (ch === "\n" || ch === "\r") { row.push(cell.trim()); rows.push(row); row = []; cell = ""; }
      else cell += ch;
    }
  }
  if (cell.length > 0 || row.length > 0) {
    row.push(cell.trim());
    rows.push(row);
  }
  return { rows: rows.filter(r => r.some(c => c !== "")), delim };
}

function procesarArchivoSeleccionado(file) {
  document.getElementById("dropAreaLabel").textContent = `Archivo seleccionado: ${file.name}`;
  const ext = file.name.split(".").pop().toLowerCase();
  const reader = new FileReader();

  reader.onload = function(e) {
    try {
      let matrix = [];
      let origenInfo = "";

      if (ext === "xlsx" || ext === "xls") {
        const wb = XLSX.read(new Uint8Array(e.target.result), { type: "array", cellDates: false });
        const sheetName = wb.SheetNames.find(n => n.toLowerCase().includes("cargadiaria")) || wb.SheetNames[0];
        const ws = wb.Sheets[sheetName];
        matrix = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: "" });
        origenInfo = `Excel · Hoja "${sheetName}"`;
      } else {
        const buf = new Uint8Array(e.target.result);
        let text = new TextDecoder("utf-8").decode(buf);
        // Si detecta caracteres inválidos UTF-8, decodifica como Windows-1252 / ISO-8859-1 (típico Excel español)
        if (text.includes("\uFFFD")) {
          text = new TextDecoder("windows-1252").decode(buf);
        }
        const res = parseCSVToMatrix(text);
        matrix = res.rows;
        origenInfo = `CSV · Separador "${res.delim === "\t" ? "TAB" : res.delim}"`;
      }

      if (matrix.length < 2) {
        showToast("El archivo no contiene filas de datos.", "error");
        return;
      }

      // Buscar automáticamente la fila de encabezados en las primeras 10 filas
      let headerIdx = 0;
      for (let r = 0; r < Math.min(10, matrix.length); r++) {
        const nh = matrix[r].map(normHeader);
        if (nh.includes("NO. ORDEN") || nh.includes("NO ORDEN") || (nh.includes("PLACA") && nh.includes("ESTADO OR"))) {
          headerIdx = r;
          break;
        }
      }

      const headers = matrix[headerIdx].map(normHeader);

      // Buscador exacto primero (evita que "TOTAL" caiga en "TOTAL MANOBRA" o "MODELO" caiga en código D)
      const findExact = (names, fallback) => {
        for (const n of names) {
          const i = headers.indexOf(n);
          if (i !== -1) return i;
        }
        return fallback;
      };
      const findRegex = (rx, fallback) => {
        const i = headers.findIndex(h => rx.test(h));
        return i !== -1 ? i : fallback;
      };

      const isPlanoSuzuki = headers.includes("NO. ORDEN") || headers.includes("NO ORDEN") || headers.includes("ASESOR ID") || headers.length >= 30;

      const colMap = isPlanoSuzuki ? {
        placa:       findExact(["PLACA"], 2),
        modelo:      findExact(["DESCRIPCION MODELO", "MODELO"], 4),
        asesor:      findExact(["ASESOR ID", "ASESOR"], 5),
        nombreAse:   findExact(["NOMBRE ASESOR"], 6),
        orden:       findExact(["NO. ORDEN", "NO ORDEN", "NRO ORDEN", "O/R"], 7),
        estadoOR:    findExact(["ESTADO OR"], 8),
        tipoGar:     findExact(["TIPO GARANTIA"], 9),
        cliente:     findExact(["CLIENTE PROPIETARIO", "CLIENTE"], 13),
        facturadoA:  findExact(["FACTURADO A"], 14),
        tipoCliFac:  findExact(["TIPO CLIENTE FACTURADO"], 15),
        fechaRecep:  findExact(["FECHA RECEPCION OR"], 23),
        fechaOfrec:  findExact(["FECHA OFRECIDA"], 24),
        manoObra:    findExact(["TOTAL MANOBRA", "TOTAL MANO DE OBRA"], 28),
        subcontratos:findExact(["TOTAL SUBCONTRATOS"], 29),
        insumos:     findExact(["VALOR INSUMOS"], 30),
        repuestos:   findExact(["VALOR REPUESTOS"], 31),
        accesorios:  findExact(["VALOR ACCESORIOS"], 32),
        totalPartes: findExact(["TOTAL PARTES"], 33),
        total:       findExact(["TOTAL"], 34),
        antiguedad:  findRegex(/^ANTIG.*DAD$/, 35),
        obsIdxs:     []
      } : {
        // Respaldo CSV clásico AXTROM (17 columnas)
        orden: 4, cliente: 6, modelo: 12, placa: 14, obsIdxs: [16],
        asesor: -1, nombreAse: -1, estadoOR: -1, tipoGar: -1, facturadoA: -1,
        tipoCliFac: -1, fechaRecep: -1, fechaOfrec: -1, manoObra: -1, subcontratos: -1,
        insumos: -1, repuestos: -1, accesorios: -1, totalPartes: -1, total: -1, antiguedad: -1
      };

      if (isPlanoSuzuki) {
        headers.forEach((h, idx) => { if (h === "OBSERVACIONES") colMap.obsIdxs.push(idx); });
        if (colMap.obsIdxs.length === 0) colMap.obsIdxs = [46, 53, 60];
      }

      const getVal = (row, idx) => (idx >= 0 && idx < row.length) ? cleanMojibake(row[idx]) : "";
      const parsedRows = [];
      const seenOrders = new Set();

      for (let r = headerIdx + 1; r < matrix.length; r++) {
        const row = matrix[r];
        if (!row || row.length < 5) continue;

        const orden = getVal(row, colMap.orden).toUpperCase();
        const placa = getVal(row, colMap.placa).toUpperCase();
        if (!orden && !placa) continue;
        const key = orden || placa;
        if (seenOrders.has(key)) continue;
        seenOrders.add(key);

        // Tomar la última observación no vacía de derecha a izquierda (BI -> BB -> AU)
        let ultimaObs = "";
        for (let k = colMap.obsIdxs.length - 1; k >= 0; k--) {
          const txt = getVal(row, colMap.obsIdxs[k]);
          if (txt !== "") { ultimaObs = txt; break; }
        }

        const modelo = getVal(row, colMap.modelo).toUpperCase() || "SIN MODELO";
        const asesor = getVal(row, colMap.asesor).toUpperCase() || (usuarioActual ? usuarioActual.codigo : "S/A");
        const nombreAsesor = getVal(row, colMap.nombreAse).toUpperCase();
        const estadoOR = traducirEstadoOR(getVal(row, colMap.estadoOR) || "30");
        const tipoGarantia = getVal(row, colMap.tipoGar).toUpperCase();
        const cliente = getVal(row, colMap.cliente).toUpperCase() || "SIN CLIENTE";
        const facturadoA = getVal(row, colMap.facturadoA).toUpperCase() || cliente;
        const tipoClienteFacturado = getVal(row, colMap.tipoCliFac).toUpperCase();
        const tipoServicio = clasificarTipoServicio(tipoGarantia, tipoClienteFacturado, facturadoA);
        const aseguradora = tipoClienteFacturado.includes("SEGURO") ? facturadoA : (tipoServicio === "GARANTIA" ? "SZK GARANTÍA" : (tipoServicio === "FLOTA" ? facturadoA : "PARTICULAR"));

        const total = Math.round(parseNum(getVal(row, colMap.total)) * 100) / 100;
        const antiguedad = Math.round(parseNum(getVal(row, colMap.antiguedad)));

        parsedRows.push({
          orden: orden || "S/N",
          placa: placa || "S/P",
          modelo,
          asesor,
          nombreAsesor,
          estadoOR,
          cliente,
          facturadoA,
          tipoClienteFacturado,
          tipoGarantia,
          aseguradora,
          tipoServicio,
          taller: detectarTaller(ultimaObs),
          total,
          manoObra: Math.round(parseNum(getVal(row, colMap.manoObra)) * 100) / 100,
          subcontratos: Math.round(parseNum(getVal(row, colMap.subcontratos)) * 100) / 100,
          insumos: Math.round(parseNum(getVal(row, colMap.insumos)) * 100) / 100,
          repuestos: Math.round(parseNum(getVal(row, colMap.repuestos)) * 100) / 100,
          accesorios: Math.round(parseNum(getVal(row, colMap.accesorios)) * 100) / 100,
          totalPartes: Math.round(parseNum(getVal(row, colMap.totalPartes)) * 100) / 100,
          antiguedad,
          fechaRecepcion: getVal(row, colMap.fechaRecep).slice(0, 10),
          fechaOfrecida: getVal(row, colMap.fechaOfrec).slice(0, 10),
          observaciones: ultimaObs
        });
      }

      if (!parsedRows.length) {
        showToast("No se encontraron órdenes válidas en el archivo.", "error");
        return;
      }

      // Calcular conteos de vista previa
      const existingSet = new Set(dbOrdenes.map(o => o.orden.toUpperCase()));
      const incomingSet = new Set(parsedRows.map(r => r.orden.toUpperCase()));
      const nNuevas = parsedRows.filter(r => !existingSet.has(r.orden.toUpperCase())).length;
      const nAct = parsedRows.filter(r => existingSet.has(r.orden.toUpperCase())).length;
      const nRet = dbOrdenes.filter(o => o.orden && o.orden !== "S/N" && !incomingSet.has(o.orden.toUpperCase())).length;

      parsedImportData = { rows: parsedRows, incomingSet };

      document.getElementById("previewStats").innerHTML = `
        <span class="badge badge-slate">${origenInfo} · ${parsedRows.length} filas leídas</span>
        <span class="badge badge-ok">+${nNuevas} Nuevas</span>
        <span class="badge badge-blue">~${nAct} Actualizadas</span>
        <span class="badge badge-alert">-${nRet} Para Retirar/Archivar</span>
      `;
      document.querySelector("#previewTable tbody").innerHTML = parsedRows.slice(0, 6).map(r => `
        <tr>
          <td><strong>${escHtml(r.orden)}</strong></td>
          <td><span class="placa-badge">${escHtml(r.placa)}</span></td>
          <td>${escHtml(r.asesor)}</td>
          <td style="font-size:11px;">${escHtml(r.estadoOR)}</td>
          <td style="font-size:11px;">${escHtml(r.modelo)}</td>
          <td class="num">${fmtUSD(r.total)}</td>
          <td class="num">${r.antiguedad}d</td>
          <td style="font-size:11px; max-width:200px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;" title="${escHtml(r.observaciones)}">${escHtml(r.observaciones || "-")}</td>
        </tr>
      `).join("");

      document.getElementById("previewBox").style.display = "block";
      document.getElementById("btnConfirmarImport").disabled = false;
      showToast(`Archivo leído correctamente (${parsedRows.length} órdenes). Revisa la vista previa y confirma.`, "info");
    } catch (err) {
      console.error(err);
      showToast("Error al leer el archivo: " + err.message, "error");
    }
  };

  reader.readAsArrayBuffer(file);
}

function confirmarImportacion() {
  if (!parsedImportData) return;
  const { rows, incomingSet } = parsedImportData;
  const autoRetirar = document.getElementById("chkAutoRetirar").checked;
  const sobrescribirObs = document.getElementById("chkSobrescribirObs").checked;

  let agregadas = 0, actualizadas = 0, retiradas = 0;

  rows.forEach((r, idx) => {
    const ex = dbOrdenes.find(o => o.orden.toUpperCase() === r.orden.toUpperCase());
    if (ex) {
      // Actualiza campos ERP sin borrar observaciones manuales, tipoServicio editado ni columna manual Kanban
      ex.placa = r.placa !== "S/P" ? r.placa : ex.placa;
      ex.modelo = r.modelo;
      ex.asesor = r.asesor;
      if (r.nombreAsesor) ex.nombreAsesor = r.nombreAsesor;
      ex.estadoOR = r.estadoOR;
      ex.cliente = r.cliente;
      ex.facturadoA = r.facturadoA;
      ex.tipoClienteFacturado = r.tipoClienteFacturado;
      ex.tipoGarantia = r.tipoGarantia;
      ex.aseguradora = r.aseguradora;
      ex.total = r.total;
      ex.manoObra = r.manoObra;
      ex.subcontratos = r.subcontratos;
      ex.insumos = r.insumos;
      ex.repuestos = r.repuestos;
      ex.accesorios = r.accesorios;
      ex.totalPartes = r.totalPartes;
      ex.antiguedad = r.antiguedad;
      if (r.fechaRecepcion) ex.fechaRecepcion = r.fechaRecepcion;
      if (r.fechaOfrecida) ex.fechaOfrecida = r.fechaOfrecida;

      if (r.observaciones && (sobrescribirObs || !ex.observaciones)) {
        if (ex.observaciones !== r.observaciones) {
          ex.observaciones = r.observaciones;
          ex.bitacora.push({ fecha: new Date().toLocaleString("es-EC"), usuario: "Reporte Diario", texto: r.observaciones });
        }
      }
      if (ex.taller === "Pendiente" && r.taller !== "Pendiente") ex.taller = r.taller;
      enriquecerOrden(ex);
      actualizadas++;
    } else {
      const nueva = enriquecerOrden({
        id: Date.now() + idx + Math.floor(Math.random() * 1000),
        stageManual: false,
        bitacora: [{ fecha: new Date().toLocaleString("es-EC"), usuario: "Reporte Diario", texto: r.observaciones || "Ingreso desde carga diaria" }],
        ...r
      });
      dbOrdenes.push(nueva);
      registrarAuditoria(nueva.orden, nueva.placa, nueva.asesor, "Carga Diaria (Nueva)", `Estado: ${nueva.estadoOR} | Total: ${fmtUSD(nueva.total)}`);
      agregadas++;
    }
  });

  if (autoRetirar) {
    const activas = [];
    dbOrdenes.forEach(o => {
      if (o.orden && o.orden !== "S/N" && !incomingSet.has(o.orden.toUpperCase())) {
        o.fechaArchivo = new Date().toLocaleString("es-EC");
        o.motivoArchivo = "ORDEN CERRADA Y RETIRADA AUTOMÁTICAMENTE DEL SISTEMA";
        dbArchivo.unshift(o);
        registrarAuditoria(o.orden, o.placa, o.asesor, "Retiro Automático", "ORDEN CERRADA Y RETIRADA AUTOMÁTICAMENTE DEL SISTEMA");
        retiradas++;
      } else {
        activas.push(o);
      }
    });
    dbOrdenes = activas;
  }

  persistirLocal();
  cerrarModalCSV();
  renderTodo();
  showToast(`Reporte importado: +${agregadas} nuevas, ${actualizadas} actualizadas, ${retiradas} archivadas.`, "success");
}

// ==================== EXPORTACIÓN CSV ====================
function descargarCSV(filename, headers, rows) {
  const esc = v => `"${String(v ?? "").replace(/"/g, '""')}"`;
  const csv = "\uFEFF" + [headers.map(esc).join(";"), ...rows.map(r => r.map(esc).join(";"))].join("\r\n");
  const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
}

document.getElementById("btnExportarCSV").addEventListener("click", () => {
  const headers = ["No. ORDEN", "PLACA", "DESCRIPCION MODELO", "ASESOR", "ESTADO OR", "CLIENTE", "FACTURADO A", "TIPO SERVICIO", "TALLER", "TOTAL", "ANTIGÜEDAD", "INDICADOR SLA", "CANCHA RESPONSABLE", "OBSERVACIONES"];
  const rows = dbOrdenes.map(o => [o.orden, o.placa, o.modelo, o.asesor, o.estadoOR, o.cliente, o.facturadoA, o.tipoServicio, o.taller, o.total, o.antiguedad, `${o.sla} (${o.antiguedad}d)`, o.cancha, o.observaciones]);
  descargarCSV(`Maestro_Suzuki_Cuenca_${new Date().toISOString().slice(0,10)}.csv`, headers, rows);
  showToast("Maestro exportado en formato CSV", "success");
});

function exportarAuditoriaCSV() {
  const headers = ["Fecha y Hora", "Usuario", "No. Orden", "Placa", "Asesor", "Acción", "Detalle"];
  const rows = dbAuditoria.map(a => [a.fecha, a.usuario, a.orden, a.placa, a.asesor, a.accion, a.detalle]);
  descargarCSV(`Auditoria_Suzuki_Cuenca_${new Date().toISOString().slice(0,10)}.csv`, headers, rows);
  showToast("Auditoría exportada en formato CSV", "success");
}

// ==================== NUBE (GOOGLE APPS SCRIPT) & BACKUP JSON ====================
function guardarConfigNube() {
  cloudUrl = document.getElementById("cloudUrlInput").value.trim();
  localStorage.setItem("szk_cloud_url", cloudUrl);
  showToast("URL de Google Apps Script guardada", "success");
}

async function sincronizarSubirNube() {
  const btn = document.getElementById("btnGuardarNube");
  const prevHtml = btn.innerHTML;
  btn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Guardando...`;
  btn.disabled = true;
  persistirLocal();

  try {
    const res = await fetch(cloudUrl, {
      method: "POST",
      redirect: "follow",
      headers: { "Content-Type": "text/plain;charset=utf-8" },
      body: JSON.stringify({ ordenes: dbOrdenes, vehiculos: dbOrdenes, archivo: dbArchivo, auditoria: dbAuditoria })
    });
    const txt = await res.text();
    const parsed = JSON.parse(txt);
    if (parsed.status === "success") {
      showToast("¡Sincronización exitosa con Google Sheets!", "success");
    } else {
      throw new Error(parsed.message || "Respuesta inesperada");
    }
  } catch (err) {
    console.error(err);
    showToast("Guardado localmente. No se pudo confirmar escritura en la nube (verifica permisos del Web App).", "warn");
  } finally {
    btn.innerHTML = prevHtml;
    btn.disabled = false;
  }
}

async function sincronizarBajarNube() {
  showToast("Descargando datos desde Google Sheets...", "info");
  try {
    const res = await fetch(cloudUrl, { redirect: "follow" });
    const data = await res.json();
    const list = data.ordenes || data.vehiculos;
    if (Array.isArray(list) && list.length > 0) {
      dbOrdenes = list.map(enriquecerOrden);
      if (Array.isArray(data.archivo)) dbArchivo = data.archivo;
      if (Array.isArray(data.auditoria)) dbAuditoria = data.auditoria;
      persistirLocal();
      renderTodo();
      showToast(`Descarga exitosa: ${dbOrdenes.length} órdenes cargadas desde la nube.`, "success");
    } else {
      showToast("La hoja en la nube está vacía todavía.", "warn");
    }
  } catch (err) {
    console.error(err);
    showToast("No se pudo conectar con Google Sheets. Verifica la URL del Web App.", "error");
  }
}

document.getElementById("btnGuardarNube").addEventListener("click", sincronizarSubirNube);

function exportarRespaldoJSON() {
  const blob = new Blob([JSON.stringify({ ordenes: dbOrdenes, archivo: dbArchivo, auditoria: dbAuditoria }, null, 2)], { type: "application/json" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = `Respaldo_Suzuki_Posventa_${new Date().toISOString().slice(0,10)}.json`;
  a.click();
  showToast("Respaldo JSON descargado", "success");
}

function importarRespaldoJSON(e) {
  const file = e.target.files[0];
  if (!file) return;
  const r = new FileReader();
  r.onload = ev => {
    try {
      const data = JSON.parse(ev.target.result);
      if (Array.isArray(data.ordenes)) {
        dbOrdenes = data.ordenes.map(enriquecerOrden);
        dbArchivo = Array.isArray(data.archivo) ? data.archivo : [];
        dbAuditoria = Array.isArray(data.auditoria) ? data.auditoria : [];
        persistirLocal();
        renderTodo();
        showToast("Respaldo JSON restaurado correctamente", "success");
      }
    } catch { showToast("Archivo JSON inválido", "error"); }
  };
  r.readAsText(file);
}

function restaurarDatosIniciales() {
  if (!confirm("¿Restaurar las 50 órdenes base del Maestro Posventa? Esto reemplazará los cambios locales actuales.")) return;
  dbOrdenes = JSON.parse(JSON.stringify(SEED_ORDENES)).map(enriquecerOrden);
  persistirLocal();
  renderTodo();
  showToast("Maestro base restaurado (50 OT)", "success");
}

function copiarAppsScript() {
  const code = document.getElementById("appsScriptCode").textContent;
  navigator.clipboard.writeText(code).then(() => showToast("Código Code.gs copiado al portapapeles", "success"));
}
</script>
</body>
</html>
