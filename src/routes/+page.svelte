<script>
  import { onMount, afterUpdate } from 'svelte';
  import { writable, derived } from 'svelte/store';

  // ── Store ──────────────────────────────────────────────────────────────────
  const STATES = ['NEW', 'INIT', 'ORBIT', 'RUN', 'ERROR'];

  const satellites = writable([
    { id:1, type:'Sputnik',           name:'One',      state:'NEW', lives:5, lastMsg:'Awaiting initialization' },
    { id:2, type:'Sputnik',           name:'Two',      state:'NEW', lives:5, lastMsg:'Awaiting initialization' },
    { id:3, type:'Sputnik',           name:'Three',    state:'NEW', lives:5, lastMsg:'Awaiting initialization' },
    { id:4, type:'RandomTransmitter', name:'Sender',   state:'NEW', lives:5, lastMsg:'Awaiting initialization' },
    { id:5, type:'EudaqNativeWriter', name:'Receiver', state:'NEW', lives:5, lastMsg:'Awaiting initialization' },
  ]);

  const cState     = writable('NEW');
  const configFile = writable('');
  const runIdent   = writable('run');
  const runSeq     = writable(0);
  const currentRun = writable('');
  const runDuration= writable('00:00:00');
  const logEntries = writable([]);
  const toasts     = writable([]);
  const telemetry  = writable({ rate:0, evts:0, totalEvts:0, totalMB:0, cpu:0, mem:0, net:0 });
  const drHistory  = writable(new Array(50).fill(0));
  const evHistory  = writable(new Array(50).fill(0));

  const stateCounts = derived(satellites, $s => {
    const c = { NEW:0, INIT:0, ORBIT:0, RUN:0, ERROR:0 };
    $s.forEach(sat => { if (c[sat.state] !== undefined) c[sat.state]++; });
    return c;
  });

  // ── Dark mode ──────────────────────────────────────────────────────────────
  let dark = false;

  function toggleDark() {
    dark = !dark;
    if (typeof localStorage !== 'undefined') {
      localStorage.setItem('mc-dark', dark ? '1' : '');
    }
  }

  // ── Reactive button states ─────────────────────────────────────────────────
  $: btnInit     = $cState !== 'NEW' && $cState !== 'INIT';
  $: btnLaunch   = $cState !== 'INIT';
  $: btnLand     = $cState !== 'ORBIT';
  $: btnStart    = $cState !== 'ORBIT';
  $: btnStop     = $cState !== 'RUN';
  $: btnShutdown = $cState === 'NEW';

  // ── Internals ──────────────────────────────────────────────────────────────
  let timerInt  = null;
  let telemInt  = null;
  let firstInit = true;
  let runStart  = null;
  let logFilter = 'ALL';
  let drCanvas, evCanvas;

  $: filteredLog = logFilter === 'ALL'
    ? [...$logEntries].reverse()
    : [...$logEntries].filter(e => e.level === logFilter).reverse();

  // ── State colour map ───────────────────────────────────────────────────────
  const stateColor = { NEW:'#94A3B8', INIT:'#2563EB', ORBIT:'#059669', RUN:'#D97706', ERROR:'#DC2626' };
  const stateBgLt  = { NEW:'#F1F5F9', INIT:'#EFF6FF', ORBIT:'#ECFDF5', RUN:'#FFFBEB', ERROR:'#FEF2F2' };
  const stateBgDk  = { NEW:'#1E293B', INIT:'#1E3A5F', ORBIT:'#064E3B', RUN:'#431407', ERROR:'#450A0A' };

  $: pillBg  = dark ? stateBgDk[$cState] : stateBgLt[$cState];
  $: pillClr = stateColor[$cState];

  // ── Utilities ──────────────────────────────────────────────────────────────
  function ts() { return new Date().toTimeString().slice(0,8); }

  function log(level, source, msg) {
    logEntries.update(l => [...l, { id: Date.now()+Math.random(), time:ts(), level, source, msg }]);
  }

  function toast(msg, type='info') {
    const id = Date.now();
    toasts.update(t => [...t, { id, msg, type }]);
    setTimeout(() => toasts.update(t => t.filter(x => x.id !== id)), 3500);
  }

  // ── Config ─────────────────────────────────────────────────────────────────
  function selectConfig() {
    const names = ['experiment_2026_02.toml','test_run.toml','calibration.toml'];
    const name = names[Math.floor(Math.random()*names.length)];
    configFile.set(name);
    log('INFO','MissionCtrl',`Configuration loaded: ${name}`);
    toast(`Config: ${name}`,'success');
  }

  function deduceConfig() {
    if ($cState === 'NEW') { toast('Cannot deduce: not initialized','error'); return; }
    setTimeout(() => {
      configFile.set('deduced_config.toml');
      log('INFO','MissionCtrl','Configuration deduced from constellation');
      toast('Config deduced','success');
    }, 500);
  }

  // ── Transitions ────────────────────────────────────────────────────────────
  function doTransition(target) {
    if (!$configFile && target === 'INIT') {
      toast('Select a configuration file first','error');
      log('ERROR','MissionCtrl','Initialization failed: no config file');
      return;
    }

    const labels = { INIT:'Initializing', ORBIT:'Launching', RUN:'Starting run' };
    log('INFO','MissionCtrl',`${labels[target] || target} all satellites…`);

    $satellites.forEach((sat, i) => {
      setTimeout(() => {
        satellites.update(sats => sats.map(s => {
          if (s.id !== sat.id) return s;
          if (target === 'INIT' && s.id === 5 && firstInit) {
            log('ERROR',`${s.type}.${s.name}`,'Critical failure: _data.receive_from is not valid');
            toast(`${s.name} → ERROR`,'error');
            return { ...s, state:'ERROR', lastMsg:'Invalid _data.receive_from parameter' };
          }
          const msgs = { INIT:'Initialized', ORBIT:'Ready', RUN:'Recording' };
          log('INFO',`${s.type}.${s.name}`,`→ ${target}`);
          return { ...s, state:target, lastMsg: msgs[target] || target };
        }));
      }, 220 * (i+1));
    });

    setTimeout(() => {
      if (target === 'INIT') firstInit = false;
      const hasErr = $satellites.some(s => s.state === 'ERROR');
      cState.set(hasErr ? 'INIT' : target);
      if (target === 'RUN') {
        const id = `${$runIdent}_${$runSeq}`;
        currentRun.set(id);
        log('INFO','MissionCtrl',`Run started: ${id}`);
        startTimer(); startTelem();
      }
    }, 220 * ($satellites.length + 1));
  }

  function doStop() {
    stopTimer(); stopTelem();
    runSeq.update(n => n+1);
    log('INFO','MissionCtrl',`Run stopped. Sequence → ${$runSeq+1}`);
    satellites.update(s => s.map(sat => sat.state === 'RUN' ? { ...sat, state:'ORBIT', lastMsg:'Ready' } : sat));
    cState.set('ORBIT');
    currentRun.set('');
  }

  function doShutdown() {
    stopTimer(); stopTelem();
    satellites.update(s => s.map(sat => ({ ...sat, state:'NEW', lastMsg:'Shutdown' })));
    cState.set('NEW'); currentRun.set('');
    log('WARN','MissionCtrl','All satellites shut down');
    toast('Constellation shut down');
  }

  // ── Timer ──────────────────────────────────────────────────────────────────
  function startTimer() {
    runStart = Date.now();
    timerInt = setInterval(() => {
      const s  = Math.floor((Date.now() - runStart) / 1000);
      const h  = String(Math.floor(s/3600)).padStart(2,'0');
      const m  = String(Math.floor((s%3600)/60)).padStart(2,'0');
      const sc = String(s%60).padStart(2,'0');
      runDuration.set(`${h}:${m}:${sc}`);
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerInt); timerInt = null;
    runStart = null; runDuration.set('00:00:00');
  }

  // ── Telemetry ──────────────────────────────────────────────────────────────
  function startTelem() {
    telemInt = setInterval(() => {
      if ($cState !== 'RUN') return;
      const rate = 8 + Math.random()*35;
      const evts = 400 + Math.floor(Math.random()*1200);
      telemetry.update(t => ({
        rate, evts,
        totalEvts: t.totalEvts + evts,
        totalMB:   t.totalMB + rate*0.1,
        cpu: 15 + Math.random()*65,
        mem: 480 + Math.random()*220,
        net: rate*0.85,
      }));
      drHistory.update(h => [...h.slice(1), rate]);
      evHistory.update(h => [...h.slice(1), evts]);
      drawCharts();

      if (Math.random() < 0.25) {
        const sat = $satellites[Math.floor(Math.random()*$satellites.length)];
        const msgs = ['Heartbeat OK','Data block sent','Trigger received','Buffer 72% full'];
        log('INFO',`${sat.type}.${sat.name}`,msgs[Math.floor(Math.random()*msgs.length)]);
      }
    }, 1000);
  }

  function stopTelem() {
    clearInterval(telemInt); telemInt = null;
    drHistory.set(new Array(50).fill(0));
    evHistory.set(new Array(50).fill(0));
    telemetry.set({ rate:0, evts:0, totalEvts:0, totalMB:0, cpu:0, mem:0, net:0 });
    drawCharts();
  }

  // ── Charts ─────────────────────────────────────────────────────────────────
  function drawChart(canvas, data, color) {
    if (!canvas) return;
    const W = canvas.width  = canvas.offsetWidth;
    const H = canvas.height = 72;
    const ctx = canvas.getContext('2d');
    ctx.clearRect(0,0,W,H);
    const max  = Math.max(...data, 1);
    const step = W / (data.length - 1);

    ctx.strokeStyle = dark ? 'rgba(255,255,255,0.05)' : 'rgba(0,0,0,0.06)';
    ctx.lineWidth = 1;
    [0.25,0.5,0.75].forEach(r => {
      ctx.beginPath(); ctx.moveTo(0, H - r*H*0.9); ctx.lineTo(W, H - r*H*0.9); ctx.stroke();
    });

    const grad = ctx.createLinearGradient(0,0,0,H);
    grad.addColorStop(0, color+'28'); grad.addColorStop(1, color+'00');
    ctx.beginPath();
    data.forEach((v,i) => {
      const x = i*step, y = H - (v/max)*H*0.88 - 2;
      i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y);
    });
    ctx.lineTo((data.length-1)*step, H); ctx.lineTo(0,H); ctx.closePath();
    ctx.fillStyle = grad; ctx.fill();

    ctx.beginPath();
    data.forEach((v,i) => {
      const x = i*step, y = H - (v/max)*H*0.88 - 2;
      i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y);
    });
    ctx.strokeStyle = color; ctx.lineWidth = 1.5; ctx.lineJoin='round'; ctx.stroke();
  }

  function drawCharts() {
    drawChart(drCanvas, $drHistory, '#2563EB');
    drawChart(evCanvas, $evHistory, '#059669');
  }

  onMount(() => {
    if (typeof localStorage !== 'undefined' && localStorage.getItem('mc-dark')) {
      dark = true;
    }
    log('INFO','MissionCtrl','MissionControl v0.7 started');
    log('INFO','MissionCtrl','Group "edda" — 5 satellites discovered');
    log('WARN','MissionCtrl','Configuration file not set');
    drawCharts();
    window.addEventListener('resize', drawCharts);
    return () => window.removeEventListener('resize', drawCharts);
  });

  afterUpdate(drawCharts);

  $: t = $telemetry;
  const fmt = (v, d=1) => v > 0 ? v.toFixed(d) : '—';
</script>

<svelte:head>
  <title>Constellation · MissionControl</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
</svelte:head>

<!-- Toasts -->
<div class="toasts">
  {#each $toasts as t (t.id)}
    <div class="toast toast--{t.type}">{t.msg}</div>
  {/each}
</div>

<div class="shell" class:dark>

  <!-- ── Topbar ── -->
  <header class="topbar">
    <div class="topbar__left">

      <div class="wordmark">
        <div class="wordmark__icon">
          <svg width="14" height="14" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="8" cy="8" r="2.5" fill="white"/>
            <circle cx="8" cy="8" r="5.5" stroke="white" stroke-width="1" stroke-dasharray="2 2" fill="none" opacity="0.7"/>
            <circle cx="8"  cy="2.5" r="1" fill="white" opacity="0.9"/>
            <circle cx="13" cy="11"  r="1" fill="white" opacity="0.9"/>
            <circle cx="3"  cy="11"  r="1" fill="white" opacity="0.9"/>
          </svg>
        </div>
        <span class="wordmark__primary">Constellation</span>
        <span class="wordmark__sep">/</span>
        <span class="wordmark__secondary">MissionControl</span>
      </div>

      <div class="header-divider"></div>

      <div class="pill" style="background:{pillBg};color:{pillClr}">
        {$cState}
      </div>
    </div>

    <div class="topbar__right">
      <span class="meta-item"><span class="meta-label">Group</span> edda</span>
      <span class="meta-item"><span class="meta-label">Satellites</span> {$satellites.length}</span>
      {#if $currentRun}
        <span class="meta-item"><span class="meta-label">Run</span> {$currentRun}</span>
      {/if}
      <span class="meta-item mono">{$runDuration}</span>
      <span class="meta-item meta-version">v0.7</span>

      <button class="dark-toggle" on:click={toggleDark} title="Toggle dark mode" aria-label="Toggle dark mode">
        {#if dark}
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="5"/>
            <line x1="12" y1="1"  x2="12" y2="3"/>  <line x1="12" y1="21" x2="12" y2="23"/>
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/>  <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
            <line x1="1" y1="12" x2="3" y2="12"/>  <line x1="21" y1="12" x2="23" y2="12"/>
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/>  <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
          </svg>
        {:else}
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
          </svg>
        {/if}
      </button>
    </div>
  </header>

  <!-- ── Layout ── -->
  <div class="layout">

    <!-- Sidebar -->
    <aside class="sidebar">

      <section class="card">
        <h2 class="card__title">Configuration</h2>
        <div class="field">
          <label class="field__label">File</label>
          <input class="input" class:input--unset={!$configFile} readonly value={$configFile || 'Not set'} />
        </div>
        <div class="btn-row">
          <button class="btn btn--outline" on:click={selectConfig}>Select</button>
          <button class="btn btn--ghost"   on:click={deduceConfig}>Deduce</button>
        </div>
      </section>

      <section class="card">
        <h2 class="card__title">Run Parameters</h2>
        <div class="field">
          <label class="field__label">Identifier</label>
          <div class="run-id-row">
            <input class="input" bind:value={$runIdent} />
            <div class="seq-badge">_{$runSeq}</div>
          </div>
        </div>
        <div class="field" style="margin-top:10px">
          <label class="field__label">Log Level</label>
          <select class="input">
            <option>INFO</option><option>DEBUG</option>
            <option>WARNING</option><option>ERROR</option>
          </select>
        </div>
      </section>

      <section class="card">
        <h2 class="card__title">Satellite States</h2>
        <div class="states">
          {#each STATES as s}
            <div class="state-row" class:state-row--active={$cState === s}>
              <div class="state-dot" style="background:{stateColor[s]}"></div>
              <span class="state-name">{s}</span>
              <span class="state-count">{$stateCounts[s] ?? 0}</span>
            </div>
          {/each}
        </div>
      </section>

      <section class="card">
        <h2 class="card__title">Controls</h2>
        <div class="controls-grid">
          <button class="btn btn--primary span-2" disabled={btnInit}
            on:click={() => doTransition('INIT')}>Initialize</button>

          <button class="btn btn--outline" disabled={btnLaunch}
            on:click={() => doTransition('ORBIT')}>Launch</button>

          <button class="btn btn--outline" disabled={btnLand}
            on:click={() => doTransition('INIT')}>Land</button>

          <button class="btn btn--outline btn--run" disabled={btnStart}
            on:click={() => doTransition('RUN')}>Start Run</button>

          <button class="btn btn--outline" disabled={btnStop}
            on:click={doStop}>Stop</button>

          <button class="btn btn--danger span-2" disabled={btnShutdown}
            on:click={doShutdown}>Shutdown</button>
        </div>
      </section>

    </aside>

    <!-- Main -->
    <main class="main">

      <section class="card">
        <h2 class="card__title">Satellite Connections</h2>
        <table class="table">
          <thead>
            <tr>
              <th>Name</th><th>Type</th><th>State</th><th>Last Message</th><th>Lives</th>
            </tr>
          </thead>
          <tbody>
            {#each $satellites as sat (sat.id)}
              <tr>
                <td class="td--name">{sat.name}</td>
                <td class="td--type">{sat.type}</td>
                <td>
                  <span class="badge"
                    style="background:{dark ? stateBgDk[sat.state] : stateBgLt[sat.state]};color:{stateColor[sat.state]}">
                    {sat.state}
                  </span>
                </td>
                <td class="td--msg"
                  class:td--error={sat.state === 'ERROR'}
                  class:td--ok={sat.state === 'RUN' || sat.state === 'ORBIT'}>
                  {sat.lastMsg}
                </td>
                <td class="td--lives">{sat.lives}</td>
              </tr>
            {/each}
          </tbody>
        </table>
      </section>

      <div class="charts-row">
        <section class="card">
          <div class="chart-header">
            <h2 class="card__title">Data Rate</h2>
            <span class="chart-val" style="color:{t.rate > 0 ? '#2563EB' : 'var(--c-faint)'}">
              {t.rate > 0 ? t.rate.toFixed(1)+' MB/s' : '—'}
            </span>
          </div>
          <canvas bind:this={drCanvas} class="chart-canvas"></canvas>
        </section>

        <section class="card">
          <div class="chart-header">
            <h2 class="card__title">Events / s</h2>
            <span class="chart-val" style="color:{t.evts > 0 ? '#059669' : 'var(--c-faint)'}">
              {t.evts > 0 ? t.evts+' Hz' : '—'}
            </span>
          </div>
          <canvas bind:this={evCanvas} class="chart-canvas"></canvas>
        </section>
      </div>

      <section class="card">
        <h2 class="card__title">Telemetry</h2>
        <div class="telem-grid">
          {#each [
            { label:'Total Events',   val: t.totalEvts > 0 ? (t.totalEvts/1000).toFixed(1)+'k' : '—',              unit:'events' },
            { label:'Data Written',   val: t.totalMB   > 0 ? fmt(t.totalMB)                    : '—',              unit:'MB' },
            { label:'Avg Event Size', val: t.rate > 0 && t.evts > 0 ? fmt((t.rate*1024)/t.evts) : '—',            unit:'kB' },
            { label:'CPU',            val: t.cpu > 0 ? fmt(t.cpu, 0) : '—', unit:'%', warn: t.cpu > 75 },
            { label:'Memory',         val: t.mem > 0 ? fmt(t.mem, 0) : '—',                                        unit:'MB' },
            { label:'Network Rx',     val: t.net > 0 ? fmt(t.net)    : '—',                                        unit:'MB/s' },
          ] as m}
            <div class="telem-cell">
              <div class="telem-label">{m.label}</div>
              <div class="telem-value" class:telem-value--warn={m.warn}>{m.val}</div>
              <div class="telem-unit">{m.unit}</div>
            </div>
          {/each}
        </div>
      </section>

      <section class="card">
        <div class="log-header">
          <h2 class="card__title">System Log</h2>
          <div class="log-controls">
            <select class="input input--sm" bind:value={logFilter}>
              <option>ALL</option><option>INFO</option><option>WARN</option><option>ERROR</option>
            </select>
            <button class="btn btn--ghost btn--sm" on:click={() => logEntries.set([])}>Clear</button>
          </div>
        </div>
        <div class="log-body">
          {#each filteredLog as entry (entry.id)}
            <div class="log-row log-row--{entry.level.toLowerCase()}">
              <span class="log-time">{entry.time}</span>
              <span class="log-level">{entry.level}</span>
              <span class="log-source">{entry.source}</span>
              <span class="log-msg">{entry.msg}</span>
            </div>
          {/each}
        </div>
      </section>

    </main>
  </div>
</div>

<style>
  /* ── Reset ───────────────────────────────────────────────────────────────── */
  :global(*) { margin:0; padding:0; box-sizing:border-box; }
  :global(body) { font-family:'IBM Plex Sans',sans-serif; font-size:13px; -webkit-font-smoothing:antialiased; }
  :global(::-webkit-scrollbar) { width:4px; height:4px; }
  :global(::-webkit-scrollbar-track) { background:transparent; }
  :global(::-webkit-scrollbar-thumb) { background:#CBD5E1; border-radius:2px; }

  /* ── CSS variables — light ───────────────────────────────────────────────── */
  .shell {
    --bg:           #F8F9FB;
    --surface:      #ffffff;
    --border:       #E2E8F0;
    --border-sub:   #F1F5F9;
    --c-base:       #1E293B;
    --c-muted:      #64748B;
    --c-faint:      #94A3B8;
    --c-dim:        #CBD5E1;
    --c-subtle:     #F1F5F9;
    --c-hover:      #FAFBFC;
    --log-bg:       #FAFBFC;
    --log-err-bg:   #FFF8F8;
    --log-warn-bg:  #FFFDF5;
    --input-bg:     #F8F9FB;
    --seq-bg:       #F1F5F9;

    background: var(--bg);
    color: var(--c-base);
    display: flex; flex-direction: column; min-height: 100vh;
    transition: background 0.2s, color 0.2s;
  }

  /* ── CSS variables — dark ────────────────────────────────────────────────── */
  .shell.dark {
    --bg:           #0F1117;
    --surface:      #161B27;
    --border:       #1E2A3B;
    --border-sub:   #1A2235;
    --c-base:       #CBD5E1;
    --c-muted:      #4A6280;
    --c-faint:      #2A3A50;
    --c-dim:        #1E2A3B;
    --c-subtle:     #1A2235;
    --c-hover:      #1A2030;
    --log-bg:       #0F1117;
    --log-err-bg:   #1A0808;
    --log-warn-bg:  #141008;
    --input-bg:     #0F1117;
    --seq-bg:       #0F1117;
  }

  .shell.dark :global(::-webkit-scrollbar-thumb) { background:#1E2A3B; }

  /* ── Topbar ──────────────────────────────────────────────────────────────── */
  .topbar {
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 24px; height: 52px;
    background: var(--surface); border-bottom: 1px solid var(--border);
    flex-shrink: 0; gap: 16px;
    transition: background 0.2s, border-color 0.2s;
  }

  .topbar__left  { display:flex; align-items:center; gap:12px; }
  .topbar__right { display:flex; align-items:center; gap:20px; }

  /* ── Wordmark ────────────────────────────────────────────────────────────── */
  .wordmark { display:flex; align-items:center; }

  .wordmark__icon {
    width:28px; height:28px; border-radius:6px;
    background:#2563EB;
    display:flex; align-items:center; justify-content:center;
    margin-right:10px; flex-shrink:0;
  }

  .wordmark__primary {
    font-weight:600; font-size:14px; color:var(--c-base);
    letter-spacing:-0.01em; transition:color 0.2s;
  }

  .wordmark__sep { color:var(--c-dim); font-weight:300; margin:0 5px; transition:color 0.2s; }

  .wordmark__secondary { font-weight:400; font-size:14px; color:var(--c-muted); transition:color 0.2s; }

  .header-divider { width:1px; height:20px; background:var(--border); transition:background 0.2s; }

  .pill {
    font-size:10px; font-weight:500; letter-spacing:0.07em;
    padding:3px 10px; border-radius:20px; text-transform:uppercase;
    transition:background 0.3s, color 0.3s;
  }

  /* ── Meta ────────────────────────────────────────────────────────────────── */
  .meta-item { font-size:12px; color:var(--c-muted); display:flex; gap:6px; align-items:center; transition:color 0.2s; }
  .meta-label { font-weight:500; color:var(--c-faint); font-size:10px; text-transform:uppercase; letter-spacing:0.06em; transition:color 0.2s; }
  .meta-version { color:var(--c-dim); font-size:11px; }
  .mono { font-family:'IBM Plex Mono',monospace; font-size:12px; }

  /* ── Dark toggle ─────────────────────────────────────────────────────────── */
  .dark-toggle {
    display:flex; align-items:center; justify-content:center;
    width:32px; height:32px; border-radius:6px;
    border:1px solid var(--border); background:transparent;
    cursor:pointer; color:var(--c-muted);
    transition:all 0.15s; flex-shrink:0;
  }

  .dark-toggle:hover { background:var(--c-subtle); color:var(--c-base); border-color:var(--c-faint); }

  /* ── Layout ──────────────────────────────────────────────────────────────── */
  .layout { display:grid; grid-template-columns:256px 1fr; flex:1; min-height:0; }

  /* ── Sidebar ─────────────────────────────────────────────────────────────── */
  .sidebar {
    background:var(--surface); border-right:1px solid var(--border);
    padding:16px; display:flex; flex-direction:column; gap:12px;
    overflow-y:auto; transition:background 0.2s, border-color 0.2s;
  }

  /* ── Main ────────────────────────────────────────────────────────────────── */
  .main { padding:20px; display:flex; flex-direction:column; gap:16px; overflow-y:auto; }

  /* ── Card ────────────────────────────────────────────────────────────────── */
  .card {
    background:var(--surface); border:1px solid var(--border);
    border-radius:6px; padding:16px;
    transition:background 0.2s, border-color 0.2s;
  }

  .card__title {
    font-size:10px; font-weight:600; text-transform:uppercase;
    letter-spacing:0.08em; color:var(--c-faint); margin-bottom:12px;
    transition:color 0.2s;
  }

  /* ── Form ────────────────────────────────────────────────────────────────── */
  .field { margin-bottom:10px; }

  .field__label { display:block; font-size:11px; color:var(--c-muted); font-weight:500; margin-bottom:4px; transition:color 0.2s; }

  .input {
    width:100%; background:var(--input-bg); border:1px solid var(--border);
    border-radius:4px; color:var(--c-base);
    font-family:'IBM Plex Sans',sans-serif; font-size:12px;
    padding:6px 9px; outline:none;
    transition:border-color 0.15s, background 0.2s, color 0.2s;
    appearance:none;
  }

  .input:focus { border-color:#2563EB; }
  .input--unset { color:var(--c-faint); font-style:italic; }
  .input--sm { width:auto; font-size:11px; padding:4px 7px; }

  select.input {
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='%2394A3B8'/%3E%3C/svg%3E");
    background-repeat:no-repeat; background-position:right 8px center;
    padding-right:24px; cursor:pointer;
  }

  .run-id-row { display:flex; }
  .run-id-row .input { border-radius:4px 0 0 4px; flex:1; }

  .seq-badge {
    background:var(--seq-bg); border:1px solid var(--border); border-left:0;
    border-radius:0 4px 4px 0;
    font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--c-muted);
    padding:6px 9px; white-space:nowrap; display:flex; align-items:center;
    transition:background 0.2s, border-color 0.2s, color 0.2s;
  }

  /* ── Buttons ─────────────────────────────────────────────────────────────── */
  .btn-row { display:flex; gap:6px; margin-top:10px; }

  .btn {
    font-family:'IBM Plex Sans',sans-serif; font-size:12px; font-weight:500;
    padding:7px 14px; border-radius:4px; border:none;
    cursor:pointer; transition:all 0.15s; white-space:nowrap;
  }

  .btn:disabled { opacity:0.35; cursor:not-allowed; }

  .btn--primary { background:#2563EB; color:#fff; }
  .btn--primary:hover:not(:disabled) { background:#1D4ED8; }

  .btn--outline { background:var(--surface); color:var(--c-base); border:1px solid var(--border); }
  .btn--outline:hover:not(:disabled) { background:var(--c-subtle); border-color:var(--c-faint); }

  .btn--ghost { background:transparent; color:var(--c-muted); border:1px solid transparent; }
  .btn--ghost:hover:not(:disabled) { background:var(--c-subtle); color:var(--c-base); }

  .btn--run { color:#D97706; border:1px solid #FCD34D; }
  .shell.dark .btn--run { border-color:#78350F; }
  .btn--run:hover:not(:disabled) { background:#FFFBEB; }
  .shell.dark .btn--run:hover:not(:disabled) { background:#1C1409; }

  .btn--danger { color:#DC2626; border:1px solid #FECACA; }
  .shell.dark .btn--danger { border-color:#450A0A; }
  .btn--danger:hover:not(:disabled) { background:#FEF2F2; border-color:#FCA5A5; }
  .shell.dark .btn--danger:hover:not(:disabled) { background:#1A0808; border-color:#7F1D1D; }

  .btn--sm { font-size:11px; padding:4px 10px; }

  .controls-grid { display:grid; grid-template-columns:1fr 1fr; gap:6px; }
  .span-2 { grid-column:span 2; }

  /* ── State rows ──────────────────────────────────────────────────────────── */
  .states { display:flex; flex-direction:column; gap:1px; }

  .state-row { display:flex; align-items:center; gap:9px; padding:7px 8px; border-radius:4px; transition:background 0.15s; }
  .state-row--active { background:var(--c-subtle); }

  .state-dot { width:7px; height:7px; border-radius:50%; flex-shrink:0; opacity:0.7; }
  .state-row--active .state-dot { opacity:1; }

  .state-name { flex:1; font-size:12px; color:var(--c-muted); transition:color 0.2s; }
  .state-row--active .state-name { font-weight:500; color:var(--c-base); }

  .state-count { font-size:11px; color:var(--c-faint); font-family:'IBM Plex Mono',monospace; min-width:14px; text-align:right; transition:color 0.2s; }
  .state-row--active .state-count { color:var(--c-muted); }

  /* ── Table ───────────────────────────────────────────────────────────────── */
  .table { width:100%; border-collapse:collapse; }

  .table th {
    text-align:left; font-size:10px; font-weight:600; text-transform:uppercase;
    letter-spacing:0.06em; color:var(--c-faint);
    padding:0 12px 8px 12px; border-bottom:1px solid var(--border-sub);
    transition:color 0.2s, border-color 0.2s;
  }

  .table td {
    padding:10px 12px; border-bottom:1px solid var(--border-sub);
    font-size:12px; vertical-align:middle; transition:border-color 0.2s;
  }

  .table tr:last-child td { border-bottom:none; }
  .table tr:hover td { background:var(--c-hover); }

  .td--name  { font-weight:500; color:var(--c-base); }
  .td--type  { color:var(--c-faint); font-size:11px; }
  .td--msg   { color:var(--c-muted); }
  .td--error { color:#DC2626; }
  .td--ok    { color:#059669; }
  .td--lives { font-family:'IBM Plex Mono',monospace; color:var(--c-muted); }

  .badge { display:inline-block; font-size:10px; font-weight:500; letter-spacing:0.06em; padding:2px 7px; border-radius:3px; text-transform:uppercase; }

  /* ── Charts ──────────────────────────────────────────────────────────────── */
  .charts-row { display:grid; grid-template-columns:1fr 1fr; gap:16px; }

  .chart-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:10px; }
  .chart-header .card__title { margin-bottom:0; }

  .chart-val { font-family:'IBM Plex Mono',monospace; font-size:12px; font-weight:500; transition:color 0.3s; }
  .chart-canvas { display:block; width:100%; }

  /* ── Telemetry ───────────────────────────────────────────────────────────── */
  .telem-grid {
    display:grid; grid-template-columns:repeat(6,1fr);
    gap:1px; background:var(--border-sub); border:1px solid var(--border-sub);
    border-radius:4px; overflow:hidden;
    transition:background 0.2s, border-color 0.2s;
  }

  .telem-cell { background:var(--surface); padding:12px 10px; text-align:center; transition:background 0.2s; }

  .telem-label { font-size:9px; font-weight:600; text-transform:uppercase; letter-spacing:0.07em; color:var(--c-faint); margin-bottom:5px; transition:color 0.2s; }

  .telem-value { font-family:'IBM Plex Mono',monospace; font-size:18px; font-weight:500; color:var(--c-base); margin-bottom:2px; transition:color 0.3s; }
  .telem-value--warn { color:#D97706; }

  .telem-unit { font-size:9px; color:var(--c-dim); text-transform:uppercase; letter-spacing:0.05em; transition:color 0.2s; }

  /* ── Log ─────────────────────────────────────────────────────────────────── */
  .log-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:10px; }
  .log-header .card__title { margin-bottom:0; }
  .log-controls { display:flex; gap:6px; align-items:center; }

  .log-body {
    height:180px; overflow-y:auto;
    border:1px solid var(--border-sub); border-radius:4px;
    background:var(--log-bg); transition:background 0.2s, border-color 0.2s;
  }

  .log-row {
    display:flex; gap:12px; align-items:baseline;
    padding:5px 10px; border-bottom:1px solid var(--border-sub);
    font-family:'IBM Plex Mono',monospace; font-size:11px;
    animation:fadein 0.2s ease; transition:background 0.2s, border-color 0.2s;
  }

  @keyframes fadein { from { opacity:0; } to { opacity:1; } }

  .log-row:last-child { border-bottom:none; }
  .log-row:hover { background:var(--c-subtle); }
  .log-row--error { background:var(--log-err-bg); }
  .log-row--warn  { background:var(--log-warn-bg); }

  .log-time   { color:var(--c-dim);   flex-shrink:0; width:60px; transition:color 0.2s; }
  .log-level  { flex-shrink:0; width:38px; font-size:10px; font-weight:500; text-transform:uppercase; }
  .log-source { color:var(--c-muted); flex-shrink:0; width:120px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; transition:color 0.2s; }
  .log-msg    { color:var(--c-base);  flex:1; transition:color 0.2s; }

  .log-row--info  .log-level { color:#2563EB; }
  .log-row--warn  .log-level { color:#D97706; }
  .log-row--error .log-level { color:#DC2626; }
  .log-row--error .log-msg   { color:#DC2626; }
  .shell.dark .log-row--error .log-msg { color:#F87171; }
  .log-row--debug .log-level { color:var(--c-faint); }

  /* ── Toasts ──────────────────────────────────────────────────────────────── */
  .toasts { position:fixed; top:16px; right:16px; display:flex; flex-direction:column; gap:8px; z-index:999; pointer-events:none; }

  .toast {
    padding:9px 14px; background:var(--surface); border:1px solid var(--border);
    border-left:3px solid #2563EB; border-radius:4px;
    font-size:12px; color:var(--c-base);
    box-shadow:0 4px 16px rgba(0,0,0,0.1); animation:toastin 0.25s ease; max-width:280px;
  }

  .toast--success { border-left-color:#059669; }
  .toast--error   { border-left-color:#DC2626; }

  @keyframes toastin { from { opacity:0; transform:translateY(-6px); } to { opacity:1; transform:translateY(0); } }

  /* ── Responsive ──────────────────────────────────────────────────────────── */
  @media (max-width:900px) {
    .layout { grid-template-columns:1fr; }
    .sidebar { border-right:none; border-bottom:1px solid var(--border); }
    .charts-row { grid-template-columns:1fr; }
    .telem-grid { grid-template-columns:repeat(3,1fr); }
  }
</style>
