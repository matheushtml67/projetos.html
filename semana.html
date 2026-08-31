<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Organizador Semanal</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bitter:wght@400;500;600;700&family=Nunito+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --paper: #FFFFFF;
    --paper-2: #F2F2F2;
    --ink: #22252B;
    --ink-soft: #5B5F58;
    --pine: #2E5F8A;
    --pine-soft: #D6E4F0;
    --line: #C7C2B2;
    --clay: #B5533C;
    --radius: 3px;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Nunito Sans', sans-serif;
    font-size:18px;
    -webkit-font-smoothing:antialiased;
  }
  .wrap{ max-width:1180px; margin:0 auto; padding:48px 32px 120px; }

  header{
    display:flex; justify-content:space-between; align-items:flex-end;
    border-bottom:1px solid var(--line); padding-bottom:18px; margin-bottom:24px;
    flex-wrap:wrap; gap:16px;
  }
  h1{ font-family:'Bitter', serif; font-weight:600; font-size:44px; margin:0; letter-spacing:-0.01em; }

  .week-nav{ display:flex; align-items:center; gap:16px; }
  .nav-btn{
    background:none; border:1px solid var(--line); border-radius:var(--radius);
    width:40px; height:40px; cursor:pointer; color:var(--ink); font-size:20px;
    display:flex; align-items:center; justify-content:center;
  }
  .nav-btn:hover{ border-color:var(--pine); color:var(--pine); }
  .week-range{ font-size:18px; color:var(--ink-soft); min-width:210px; text-align:center; }

  .view-toggle{ display:flex; border:1px solid var(--line); border-radius:var(--radius); overflow:hidden; }
  .view-toggle button{
    background:var(--paper); border:none; padding:12px 22px; font-size:16px;
    font-family:'Nunito Sans', sans-serif; cursor:pointer; color:var(--ink-soft);
  }
  .view-toggle button.active{ background:var(--ink); color:var(--paper); }

  .sunday-banner{
    background:var(--pine-soft); border-radius:var(--radius); padding:16px 20px;
    font-size:16px; color:var(--pine); margin-bottom:28px; display:none;
  }
  .sunday-banner.show{ display:block; }

  /* WEEK GRID VIEW */
  .grid{
    display:flex; flex-direction:column; gap:14px;
  }
  .col{
    border:1px solid var(--line); border-radius:var(--radius); background:#FCFBF7;
    min-height:auto; display:flex; flex-direction:row; align-items:stretch;
  }
  .col.is-today{ border-color:var(--pine); }
  .col-head{
    padding:14px 18px; border-bottom:none; border-right:1px solid var(--line);
    flex:0 0 140px; display:flex; flex-direction:column; justify-content:center;
  }
  .col-day{ font-size:14px; color:var(--ink-soft); }
  .col-date{ font-family:'Bitter', serif; font-weight:600; font-size:24px; margin-top:2px; }
  .col.is-today .col-date{ color:var(--pine); }
  .col-tasks{ flex:1; padding:12px 14px; display:flex; flex-direction:row; flex-wrap:wrap; gap:8px 20px; align-items:center; }

  /* DAY LIST VIEW */
  .day-tabs{ display:flex; gap:8px; margin-bottom:24px; flex-wrap:wrap; }
  .day-tab{
    background:none; border:1px solid var(--line); border-radius:var(--radius);
    padding:12px 18px; font-size:16px; cursor:pointer; color:var(--ink-soft);
    font-family:'Nunito Sans', sans-serif;
  }
  .day-tab.active{ background:var(--ink); color:var(--paper); border-color:var(--ink); }
  .day-tab.is-today{ border-color:var(--pine); }
  .day-list{ display:flex; flex-direction:column; gap:2px; }

  .task{
    display:flex; align-items:flex-start; gap:14px; padding:12px 4px;
    border-bottom:1px solid var(--line);
  }
  .grid .task{ border-bottom:none; padding:0; }
  .check{
    flex:0 0 auto; width:22px; height:22px; margin-top:2px;
    border:1px solid var(--ink-soft); border-radius:3px; background:transparent;
    cursor:pointer; display:flex; align-items:center; justify-content:center;
    color:var(--paper); font-size:14px; line-height:1;
  }
  .task.done .check{ background:var(--pine); border-color:var(--pine); }
  .task-body{ flex:1; min-width:0; }
  .task-time{ font-size:14px; color:var(--ink-soft); font-variant-numeric:tabular-nums; }
  .task-title{ font-size:18px; word-break:break-word; }
  .task.done .task-title{ color:var(--ink-soft); text-decoration:line-through; text-decoration-color:var(--line); }
  .del-btn{
    background:none; border:none; color:var(--ink-soft); cursor:pointer;
    font-size:14px; opacity:0; flex:0 0 auto;
  }
  .task:hover .del-btn{ opacity:1; }
  .del-btn:hover{ color:var(--clay); }

  .empty-col{ font-size:14px; color:var(--ink-soft); padding-top:4px; }

  form.add-form, .add-form{
    margin-top:40px; padding-top:28px; border-top:1px solid var(--line);
    display:flex; gap:14px; align-items:center; flex-wrap:wrap;
  }
  select, input[type=time], input[type=text]{
    font-family:'Nunito Sans', sans-serif; border:1px solid var(--line); background:#fff;
    border-radius:var(--radius); padding:13px 14px; font-size:17px; color:var(--ink);
  }
  select{ flex:0 0 auto; }
  input[type=time]{ width:130px; flex:0 0 auto; }
  input[type=text]{ flex:1; min-width:220px; }
  input:focus, select:focus{ outline:2px solid var(--pine); outline-offset:1px; }
  button.add-btn{
    background:var(--ink); color:var(--paper); border:none; border-radius:var(--radius);
    padding:14px 24px; font-size:17px; font-family:'Nunito Sans', sans-serif; font-weight:500;
    cursor:pointer; flex:0 0 auto;
  }
  button.add-btn:hover{ background:var(--pine); }

  footer{ margin-top:44px; font-size:15px; color:var(--ink-soft); }

  @media (max-width: 760px){
    .col{ flex-direction:column; }
    .col-head{ flex:0 0 auto; border-right:none; border-bottom:1px solid var(--line); }
  }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>Organizador Semanal</h1>
    <div class="week-nav">
      <button class="nav-btn" id="prevWeek">‹</button>
      <div class="week-range" id="weekRange"></div>
      <button class="nav-btn" id="nextWeek">›</button>
    </div>
    <div class="view-toggle">
      <button id="btnWeekView" class="active">Semana</button>
      <button id="btnDayView">Dia</button>
    </div>
  </header>

  <div class="sunday-banner" id="sundayBanner">
    Hoje é domingo — bom momento para organizar as tarefas da semana toda.
  </div>

  <div id="weekView" class="grid"></div>

  <div id="dayView" style="display:none;">
    <div class="day-tabs" id="dayTabs"></div>
    <div class="day-list" id="dayList"></div>
  </div>

  <div class="add-form" id="addForm">
    <span id="dayViewTarget" style="display:none; font-size:13px; color:var(--ink-soft); white-space:nowrap;"></span>
    <select id="inputDay"></select>
    <input type="time" id="inputTime" />
    <input type="text" id="inputTitle" placeholder="descreva a tarefa" maxlength="80" />
    <button class="add-btn" type="button" id="addBtn">Adicionar</button>
  </div>

  <footer>Organizador Semanal, Desenvolvido por Matheus Souza</footer>
</div>

<script>
const DAY_NAMES = ['Domingo','Segunda','Terça','Quarta','Quinta','Sexta','Sábado'];
const DAY_SHORT = ['Dom','Seg','Ter','Qua','Qui','Sex','Sáb'];

function toISO(d){ return d.toISOString().slice(0,10); }

function getSunday(d){
  const copy = new Date(d);
  copy.setHours(0,0,0,0);
  copy.setDate(copy.getDate() - copy.getDay());
  return copy;
}

function addDays(d, n){
  const copy = new Date(d);
  copy.setDate(copy.getDate() + n);
  return copy;
}

function formatRange(sunday){
  const sat = addDays(sunday, 6);
  const opts = { day:'numeric', month:'short' };
  const a = sunday.toLocaleDateString('pt-BR', opts);
  const b = sat.toLocaleDateString('pt-BR', opts);
  return `${a} – ${b}`;
}

let currentSunday = getSunday(new Date());
let view = 'week'; // 'week' | 'day'
let selectedDay = new Date().getDay();
let tasks = []; // tasks for currentSunday's week: {id, day, time, title, done}

function weekKey(sunday){ return 'week:' + toISO(sunday); }

let storageAvailable = typeof window.storage !== 'undefined';
let memoryStore = {}; // fallback when persistent storage isn't available

async function loadWeek(){
  const key = weekKey(currentSunday);
  if (storageAvailable){
    try{
      const r = await window.storage.get(key, false);
      tasks = r ? JSON.parse(r.value) : [];
    }catch(e){
      tasks = memoryStore[key] ? JSON.parse(memoryStore[key]) : [];
    }
  } else {
    tasks = memoryStore[key] ? JSON.parse(memoryStore[key]) : [];
  }
  render();
}

async function saveWeek(){
  const key = weekKey(currentSunday);
  const payload = JSON.stringify(tasks);
  memoryStore[key] = payload;
  if (storageAvailable){
    try{
      await window.storage.set(key, payload, false);
    }catch(e){
      storageAvailable = false;
    }
  }
}

function isTodayInWeek(dayIndex){
  const today = new Date();
  const target = addDays(currentSunday, dayIndex);
  return toISO(today) === toISO(target);
}

function populateDaySelect(){
  const sel = document.getElementById('inputDay');
  const previousValue = sel.value;
  const hadSelection = sel.dataset.userPicked === 'true';
  sel.innerHTML = '';
  DAY_NAMES.forEach((name, i) => {
    const opt = document.createElement('option');
    opt.value = i;
    const d = addDays(currentSunday, i);
    opt.textContent = `${name} (${d.getDate()}/${d.getMonth()+1})`;
    sel.appendChild(opt);
  });
  if (hadSelection && previousValue !== ''){
    sel.value = previousValue;
  } else {
    const defaultIdx = view === 'day'
      ? selectedDay
      : (toISO(getSunday(new Date())) === toISO(currentSunday) ? new Date().getDay() : 0);
    sel.value = defaultIdx;
  }
}

async function toggleDone(id){
  const t = tasks.find(t => t.id === id);
  if (t) t.done = !t.done;
  render();
  saveWeek();
}

async function deleteTask(id){
  tasks = tasks.filter(t => t.id !== id);
  render();
  saveWeek();
}

function makeId(){
  try{
    if (window.crypto && typeof window.crypto.randomUUID === 'function'){
      return window.crypto.randomUUID();
    }
  }catch(e){ /* crypto.randomUUID indisponível neste contexto (ex: file://) */ }
  return 'id-' + Date.now() + '-' + Math.random().toString(16).slice(2);
}

async function addTask(day, time, title){
  tasks.push({ id: makeId(), day: Number(day), time: time || '', title, done:false });
  tasks.sort((a,b) => a.day - b.day || (a.time || '99:99').localeCompare(b.time || '99:99'));
  render();
  saveWeek();
}

function taskRowHTML(t){
  return `
    <div class="task ${t.done ? 'done' : ''}" data-id="${t.id}">
      <button class="check" data-check="${t.id}">${t.done ? '✓' : ''}</button>
      <div class="task-body">
        ${t.time ? `<div class="task-time">${t.time}</div>` : ''}
        <div class="task-title"></div>
      </div>
      <button class="del-btn" data-del="${t.id}">excluir</button>
    </div>
  `;
}

function bindTaskEvents(container){
  container.querySelectorAll('[data-check]').forEach(btn => {
    btn.addEventListener('click', () => toggleDone(btn.dataset.check));
  });
  container.querySelectorAll('[data-del]').forEach(btn => {
    btn.addEventListener('click', () => deleteTask(btn.dataset.del));
  });
  container.querySelectorAll('.task-title').forEach(el => {
    const id = el.closest('.task').dataset.id;
    const t = tasks.find(t => t.id === id);
    if (t) el.textContent = t.title;
  });
}

function renderWeekView(){
  const grid = document.getElementById('weekView');
  grid.innerHTML = '';
  for (let i = 0; i < 7; i++){
    const d = addDays(currentSunday, i);
    const dayTasks = tasks.filter(t => t.day === i);
    const col = document.createElement('div');
    col.className = 'col' + (isTodayInWeek(i) ? ' is-today' : '');
    col.innerHTML = `
      <div class="col-head">
        <div class="col-day">${DAY_SHORT[i]}</div>
        <div class="col-date">${d.getDate()}</div>
      </div>
      <div class="col-tasks">
        ${dayTasks.length ? dayTasks.map(taskRowHTML).join('') : '<div class="empty-col">Sem tarefas</div>'}
      </div>
    `;
    grid.appendChild(col);
  }
  bindTaskEvents(grid);
}

function renderDayView(){
  const tabs = document.getElementById('dayTabs');
  tabs.innerHTML = '';
  DAY_NAMES.forEach((name, i) => {
    const btn = document.createElement('button');
    btn.className = 'day-tab' + (i === selectedDay ? ' active' : '') + (isTodayInWeek(i) ? ' is-today' : '');
    btn.textContent = DAY_SHORT[i];
    btn.addEventListener('click', () => { selectedDay = i; render(); });
    tabs.appendChild(btn);
  });

  const list = document.getElementById('dayList');
  const dayTasks = tasks.filter(t => t.day === selectedDay);
  list.innerHTML = dayTasks.length
    ? dayTasks.map(taskRowHTML).join('')
    : '<div class="empty-col">Nenhuma tarefa para este dia ainda.</div>';
  bindTaskEvents(list);
}

function render(){
  document.getElementById('weekRange').textContent = formatRange(currentSunday);
  const isSundayToday = toISO(new Date()) === toISO(currentSunday);
  document.getElementById('sundayBanner').classList.toggle('show', isSundayToday && new Date().getDay() === 0);

  populateDaySelect();

  const daySelect = document.getElementById('inputDay');
  const dayViewTarget = document.getElementById('dayViewTarget');

  if (view === 'week'){
    document.getElementById('weekView').style.display = 'grid';
    document.getElementById('dayView').style.display = 'none';
    document.getElementById('btnWeekView').classList.add('active');
    document.getElementById('btnDayView').classList.remove('active');
    daySelect.style.display = '';
    dayViewTarget.style.display = 'none';
    renderWeekView();
  } else {
    document.getElementById('weekView').style.display = 'none';
    document.getElementById('dayView').style.display = 'block';
    document.getElementById('btnWeekView').classList.remove('active');
    document.getElementById('btnDayView').classList.add('active');
    daySelect.style.display = '';
    dayViewTarget.style.display = 'none';
    renderDayView();
  }
}

document.getElementById('prevWeek').addEventListener('click', () => {
  currentSunday = addDays(currentSunday, -7);
  loadWeek();
});
document.getElementById('nextWeek').addEventListener('click', () => {
  currentSunday = addDays(currentSunday, 7);
  loadWeek();
});
document.getElementById('btnWeekView').addEventListener('click', () => { view = 'week'; render(); });
document.getElementById('btnDayView').addEventListener('click', () => { view = 'day'; render(); });

async function handleAddTask(){
  try{
    const day = document.getElementById('inputDay').value;
    const time = document.getElementById('inputTime').value;
    const titleInput = document.getElementById('inputTitle');
    const title = titleInput.value.trim();
    if (!title) {
      titleInput.focus();
      return;
    }
    await addTask(day, time, title);
    titleInput.value = '';
    document.getElementById('inputTime').value = '';
    titleInput.focus();
  }catch(err){
    alert('Erro ao adicionar tarefa: ' + err.message);
  }
}

document.getElementById('inputDay').addEventListener('change', (e) => {
  e.target.dataset.userPicked = 'true';
});

document.getElementById('addBtn').addEventListener('click', handleAddTask);
document.getElementById('inputTitle').addEventListener('keydown', (e) => {
  if (e.key === 'Enter'){
    e.preventDefault();
    handleAddTask();
  }
});

loadWeek();
</script>
</body>
</html>
