[index.html](https://github.com/user-attachments/files/36250582/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Сколько это стоит в часах работы</title>
<style>
:root{
  --bg:#eef1f5; --card:#fff; --ink:#14213d; --muted:#667085; --line:#dde3ec;
  --accent:#1f4ed8; --accent-ink:#fff; --soft:#e8eefc; --ok:#12805c; --ok-soft:#e1f5ec;
  --err:#c62828; --err-soft:#fdecec; --warn-soft:#fff4d6;
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#0e1420; --card:#161e2e; --ink:#e8edf6; --muted:#93a0b8; --line:#26324a;
  --accent:#6b8cff; --accent-ink:#0b1020; --soft:#1e2a47; --ok:#4cd6a0; --ok-soft:#14302a;
  --err:#ff7b7b; --err-soft:#3a1c20; --warn-soft:#3a3118; color-scheme:dark;}
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);
  font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased}
.wrap{max-width:1040px;margin:0 auto;padding:20px 16px 48px}
header{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;margin-bottom:20px}
h1{font-size:1.25rem;margin:0;letter-spacing:-.01em}
.saved{background:var(--ok-soft);color:var(--ok);padding:8px 14px;border-radius:999px;font-weight:600;font-size:.95rem}
.saved small{font-weight:400;opacity:.85;margin-right:6px}
.grid{display:grid;gap:16px;grid-template-columns:1fr 1fr}
.grid .full{grid-column:1/-1}
@media (max-width:760px){.grid{grid-template-columns:1fr}}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px}
h2{font-size:1rem;margin:0 0 14px;font-weight:650}
label{display:block;font-size:.85rem;color:var(--muted);margin:0 0 4px}
.field{margin-bottom:12px}
.row{display:flex;gap:10px}.row>*{flex:1;min-width:0}
input,select{width:100%;font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);
  border-radius:10px;padding:10px 12px;outline:none}
input:focus,select:focus,button:focus-visible{outline:2px solid var(--accent);outline-offset:1px}
input.invalid{border-color:var(--err);background:var(--err-soft)}
.error{color:var(--err);font-size:.85rem;min-height:1.2em;margin-top:4px}
.seg{display:flex;flex-wrap:wrap;gap:6px}
.seg button{flex:1 1 auto;border:1px solid var(--line);background:var(--bg);color:var(--ink);
  padding:8px 10px;border-radius:10px;font:inherit;font-size:.9rem;cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.rate{margin-top:6px;padding:12px 14px;border-radius:10px;background:var(--soft);display:flex;justify-content:space-between;align-items:baseline;gap:8px}
.rate strong{font-size:1.2rem;font-variant-numeric:tabular-nums}
.result-main{padding:6px 0 14px}
.big{font-size:clamp(2.2rem,7vw,3.4rem);font-weight:750;letter-spacing:-.03em;line-height:1.05;font-variant-numeric:tabular-nums}
.sub{color:var(--muted);font-size:.9rem;margin-top:4px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px;border-top:1px solid var(--line);padding-top:14px}
.stat{background:var(--warn-soft);border-radius:10px;padding:12px}
.stat b{display:block;font-size:1.1rem;font-variant-numeric:tabular-nums}
.stat span{font-size:.82rem;color:var(--muted)}
.hint{color:var(--muted);font-size:.95rem}
button.btn{font:inherit;font-weight:600;border:0;border-radius:10px;padding:10px 14px;cursor:pointer;
  background:var(--accent);color:var(--accent-ink)}
button.btn.ghost{background:var(--soft);color:var(--accent)}
button.btn.good{background:var(--ok);color:var(--accent-ink)}
button.btn:disabled{opacity:.4;cursor:not-allowed}
.actions{display:flex;flex-wrap:wrap;gap:8px}
ul{list-style:none;margin:14px 0 0;padding:0;display:grid;gap:10px}
li.item{border:1px solid var(--line);border-radius:12px;padding:14px;display:grid;gap:10px}
li.item .top{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
li.item .name{font-weight:650;overflow-wrap:anywhere}
li.item .meta{color:var(--muted);font-size:.85rem}
.timer{font-size:1.5rem;font-weight:700;font-variant-numeric:tabular-nums;letter-spacing:.02em}
.timer.done{color:var(--ok)}
.badge{font-size:.8rem;padding:3px 10px;border-radius:999px;background:var(--soft)}
.badge.saved-b{background:var(--ok-soft);color:var(--ok)}
li.item.closed{opacity:.75}
.tools{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
#lang{width:auto;padding:8px 10px}
footer{margin-top:20px;text-align:center}
footer button{background:none;border:1px dashed var(--line);color:var(--muted);border-radius:8px;padding:6px 12px;font:inherit;font-size:.8rem;cursor:pointer}
@media (prefers-reduced-motion:no-preference){button{transition:opacity .15s,background .15s}}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1><span data-i18n="h1">Реальная цена покупки</span></h1>
    <div class="tools"><select id="lang" data-testid="lang-select" aria-label="Language / Мова"><option value="ru">Русский</option><option value="uk">Українська</option></select><div class="saved" data-testid="saved-total-block"><small><span data-i18n="saved_all">Сэкономлено всего</span></small><span data-testid="saved-total">0 ₴</span></div></div>
  </header>

  <div class="grid">
    <section class="card" data-testid="hour-block">
      <h2><span data-i18n="h_hour">Мой час работы</span></h2>
      <div class="seg" style="margin-bottom:12px">
        <button type="button" data-testid="mode-income" data-mode="income" aria-pressed="true"><span data-i18n="mode_income">Доход и часы</span></button>
        <button type="button" data-testid="mode-direct" data-mode="direct" aria-pressed="false"><span data-i18n="mode_direct">Сразу цена часа</span></button>
      </div>
      <div class="row">
        <div class="field" style="flex:2">
          <label for="income" id="l-income"><span data-i18n="income_l">Доход в месяц</span></label>
          <input id="income" type="text" inputmode="decimal" placeholder="30000" data-testid="income-input" autocomplete="off">
        </div>
        <div class="field">
          <label for="currency"><span data-i18n="currency_l">Валюта</span></label>
          <select id="currency" data-testid="currency-select">
            <option value="₴">₴ грн</option><option value="$">$ USD</option><option value="€">€ EUR</option>
          </select>
        </div>
      </div>
      <div class="field" id="hours-field">
        <label for="hours"><span data-i18n="hours_l">Рабочих часов в неделю</span></label>
        <input id="hours" type="text" inputmode="decimal" placeholder="40" data-testid="hours-input" autocomplete="off">
      </div>
      <div class="field" id="rate-field" hidden>
        <label for="rate"><span data-i18n="rate_l">Стоимость 1 часа</span></label>
        <input id="rate" type="text" inputmode="decimal" placeholder="190" data-testid="rate-input" autocomplete="off">
      </div>
      <div class="error" id="hour-error" data-testid="hour-error"></div>
      <div class="rate"><span><span data-i18n="rate_now">Ваш час стоит</span></span><strong data-testid="hourly-rate">—</strong></div>
    </section>

    <section class="card" data-testid="purchase-block">
      <h2><span data-i18n="h_buy">Что хочу купить</span></h2>
      <div class="field">
        <label for="name"><span data-i18n="name_l">Название</span></label>
        <input id="name" type="text" maxlength="80" placeholder="Например, кофеварка" data-i18n-ph="ph_name" data-testid="item-name-input" autocomplete="off">
      </div>
      <div class="field">
        <label for="price"><span data-i18n="price_l">Цена</span></label>
        <input id="price" type="text" inputmode="decimal" placeholder="0" data-testid="item-price-input" autocomplete="off">
        <div class="error" id="price-error" data-testid="price-error" role="alert"></div>
      </div>
      <label><span data-i18n="type_l">Тип траты</span></label>
      <div class="seg" id="types" role="group" aria-label="Тип траты" data-i18n-aria="type_l">
        <button type="button" data-testid="type-once" data-type="once" aria-pressed="true"><span data-i18n="type_once">Разовая покупка</span></button>
        <button type="button" data-testid="type-day" data-type="day" aria-pressed="false"><span data-i18n="type_day">Каждый день</span></button>
        <button type="button" data-testid="type-week" data-type="week" aria-pressed="false"><span data-i18n="type_week">Раз в неделю</span></button>
        <button type="button" data-testid="type-month" data-type="month" aria-pressed="false"><span data-i18n="type_month">Раз в месяц</span></button>
      </div>
    </section>

    <section class="card full" data-testid="result-block" aria-live="polite">
      <h2><span data-i18n="h_result">Это стоит вам</span></h2>
      <div class="result-main">
        <div class="big" data-testid="result-time">—</div>
        <div class="sub" data-testid="result-note">Введите цену и стоимость часа.</div>
      </div>
      <div class="stats" id="regular" data-testid="result-regular" hidden>
        <div class="stat"><span><span data-i18n="y1">За 1 год</span></span><b data-testid="result-year-money">—</b><span data-testid="result-year-days">—</span></div>
        <div class="stat"><span><span data-i18n="y5">За 5 лет</span></span><b data-testid="result-5y-money">—</b><span data-testid="result-5y-days">—</span></div>
      </div>
    </section>

    <section class="card full" data-testid="pause-block">
      <h2><span data-i18n="h_pause">Правило паузы</span></h2>
      <p class="hint" style="margin:0 0 12px"><span data-i18n="pause_hint">Отложите покупку и вернитесь к ней, когда эмоции уйдут. Название и цена берутся из формы выше.</span></p>
      <div class="actions">
        <button class="btn" type="button" data-testid="pause-24-btn" data-h="24"><span data-i18n="p24">Отложить на 24 часа</span></button>
        <button class="btn ghost" type="button" data-testid="pause-72-btn" data-h="72"><span data-i18n="p72">Отложить на 72 часа</span></button>
      </div>
      <ul data-testid="wishlist"></ul>
      <p class="hint" data-testid="wishlist-empty" style="margin:14px 0 0"><span data-i18n="empty">Список пуст. Отложите первую покупку.</span></p>
    </section>
  </div>

  <footer><button type="button" data-testid="skip-24h-btn"><span data-i18n="skip">Тест: ускорить время на 24 ч</span></button></footer>
</div>

<script>
(() => {
  const $ = s => document.querySelector(s);
  const KEY = 'realcost.v1';
  const DEF = {lang:'ru', mode:'income', currency:'₴', income:'', hours:'', rate:'', items:[]};
  let S;
  try { S = Object.assign({}, DEF, JSON.parse(localStorage.getItem(KEY) || '{}')); } catch { S = {...DEF}; }
  if (!Array.isArray(S.items)) S.items = [];
  const save = () => { try { localStorage.setItem(KEY, JSON.stringify(S)); } catch {} };

  let type = 'once', priceTouched = false;
  // Понимает: 55000, 55 000, 55.000, 55,000, 1.234.567, 1 234,56, 1,234.56, 12.5, 12,5
  const num = v => {
    const s = String(v).replace(/[\s\u00A0\u202F']/g, '');
    if (!/^\d[\d.,]*$/.test(s)) return NaN;
    const last = Math.max(s.lastIndexOf('.'), s.lastIndexOf(','));
    if (last < 0) return +s;
    const ch = s[last], head = s.slice(0, last), tail = s.slice(last + 1);
    const headSeps = head.match(/[.,]/g) || [];
    const groupsOK = str => str.split(/[.,]/).every((p, i) => i === 0 ? p.length >= 1 && p.length <= 3 : p.length === 3);
    if (!headSeps.length) {
      if (tail === '') return NaN;
      if (tail.length === 3 && head.length <= 3 && head[0] !== '0') return +(head + tail); // 55.000 → 55000
      return +(head + '.' + tail);
    }
    if (headSeps.every(c => c === ch)) return groupsOK(s) ? +s.replace(/[.,]/g, '') : NaN; // 1.234.567
    if (new Set(headSeps).size !== 1 || !groupsOK(head) || tail === '') return NaN;          // 1,234.56
    return +(head.replace(/[.,]/g, '') + '.' + tail);
  };
  // Разделитель тысяч подстраивается под то, как вводит пользователь (55.000 → 55.000, 55 000 → 55 000)
  let sep = '\u00A0';
  const detectSep = raw => {
    const m = String(raw).trim().match(/^\d{1,3}([.,\s\u00A0'])\d{3}(?!\d)/);
    return m ? (/\s/.test(m[1]) ? '\u00A0' : m[1]) : null;
  };
  const fmt = n => {
    const [i, f] = (Math.round(n * 100) / 100).toString().split('.');
    const g = i.replace(/\B(?=(\d{3})+(?!\d))/g, sep);
    return f ? g + (sep === '.' || sep === '\u00A0' ? ',' : '.') + f : g;
  };
  const money = (n, c) => fmt(n) + '\u00A0' + c;
  const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  const I18N = {
    ru: {title:'Сколько это стоит в часах работы',h1:'Реальная цена покупки',saved_all:'Сэкономлено всего',h_hour:'Мой час работы',
      mode_income:'Доход и часы',mode_direct:'Сразу цена часа',income_l:'Доход в месяц',currency_l:'Валюта',hours_l:'Рабочих часов в неделю',
      rate_l:'Стоимость 1 часа',rate_now:'Ваш час стоит',h_buy:'Что хочу купить',name_l:'Название',ph_name:'Например, кофеварка',price_l:'Цена',
      type_l:'Тип траты',type_once:'Разовая покупка',type_day:'Каждый день',type_week:'Раз в неделю',type_month:'Раз в месяц',
      h_result:'Это стоит вам',y1:'За 1 год',y5:'За 5 лет',h_pause:'Правило паузы',
      pause_hint:'Отложите покупку и вернитесь к ней, когда эмоции уйдут. Название и цена берутся из формы выше.',
      p24:'Отложить на 24 часа',p72:'Отложить на 72 часа',empty:'Список пуст. Отложите первую покупку.',skip:'Тест: ускорить время на 24 ч',
      e_rate:'Введите число больше 0.',e_income:'Доход должен быть числом больше 0.',e_hours:'Часов в неделю: от 1 до 168.',
      e_price_empty:'Введите цену.',e_price_nan:'Цена должна быть числом.',e_price_gt0:'Цена должна быть больше 0.',
      n_enter:'Введите цену, чтобы увидеть результат.',n_fill:'Заполните блок «Мой час работы».',
      n_each:'рабочего времени уходит на каждую такую трату',n_once:'рабочего времени нужно, чтобы это оплатить',
      lt_min:'меньше минуты',h:'ч',min:'мин',days:'раб. дн. по 8 ч',saved_b:'Сэкономлено',bought_b:'Куплено',
      btn_saved:'Передумал — сэкономил!',btn_buy:'Купить',noname:'Без названия'},
    uk: {title:'Скільки це коштує в годинах роботи',h1:'Реальна ціна покупки',saved_all:'Заощаджено загалом',h_hour:'Моя робоча година',
      mode_income:'Дохід і години',mode_direct:'Одразу ціна години',income_l:'Дохід на місяць',currency_l:'Валюта',hours_l:'Робочих годин на тиждень',
      rate_l:'Вартість 1 години',rate_now:'Ваша година коштує',h_buy:'Що хочу купити',name_l:'Назва',ph_name:'Наприклад, кавоварка',price_l:'Ціна',
      type_l:'Тип витрати',type_once:'Разова покупка',type_day:'Щодня',type_week:'Раз на тиждень',type_month:'Раз на місяць',
      h_result:'Це коштує вам',y1:'За 1 рік',y5:'За 5 років',h_pause:'Правило паузи',
      pause_hint:'Відкладіть покупку й поверніться до неї, коли емоції вщухнуть. Назва й ціна беруться з форми вище.',
      p24:'Відкласти на 24 години',p72:'Відкласти на 72 години',empty:'Список порожній. Відкладіть першу покупку.',skip:'Тест: прискорити час на 24 год',
      e_rate:'Введіть число більше 0.',e_income:'Дохід має бути числом більше 0.',e_hours:'Годин на тиждень: від 1 до 168.',
      e_price_empty:'Введіть ціну.',e_price_nan:'Ціна має бути числом.',e_price_gt0:'Ціна має бути більшою за 0.',
      n_enter:'Введіть ціну, щоб побачити результат.',n_fill:'Заповніть блок «Моя робоча година».',
      n_each:'робочого часу йде на кожну таку витрату',n_once:'робочого часу потрібно, щоб це оплатити',
      lt_min:'менше хвилини',h:'год',min:'хв',days:'роб. дн. по 8 год',saved_b:'Заощаджено',bought_b:'Куплено',
      btn_saved:'Передумав — заощадив!',btn_buy:'Купити',noname:'Без назви'}
  };
  let lang = I18N[S.lang] ? S.lang : 'ru';
  const t = k => I18N[lang][k];
  function applyLang() {
    document.documentElement.lang = lang === 'uk' ? 'uk' : 'ru';
    document.title = t('title');
    document.querySelectorAll('[data-i18n]').forEach(e => e.textContent = t(e.dataset.i18n));
    document.querySelectorAll('[data-i18n-ph]').forEach(e => e.placeholder = t(e.dataset.i18nPh));
    document.querySelectorAll('[data-i18n-aria]').forEach(e => e.setAttribute('aria-label', t(e.dataset.i18nAria)));
    $('#lang').value = lang;
    renderHour(); renderResult(); renderList(); renderTotal();
  }
  const TYPES = {once:{label:'Разовая покупка', k:0}, day:{label:'Каждый день', k:365}, week:{label:'Раз в неделю', k:52}, month:{label:'Раз в месяц', k:12}};

  function hourly() {
    if (S.mode === 'direct') { const r = num(S.rate); return r > 0 ? r : 0; }
    const i = num(S.income), h = num(S.hours);
    return i > 0 && h > 0 ? (i * 12) / (h * 52) : 0;
  }
  const hm = hours => {
    const m = Math.round(hours * 60);
    if (m < 1) return t('lt_min');
    const h = Math.floor(m / 60), r = m % 60;
    return (h ? h + ' ' + t('h') + ' ' : '') + (r || !h ? r + ' ' + t('min') : '').trim();
  };
  const days = (hours) => { const d = hours / 8; return fmt(Math.round(d * 10) / 10) + ' ' + t('days'); };

  function renderHour() {
    document.querySelectorAll('[data-mode]').forEach(b => b.setAttribute('aria-pressed', b.dataset.mode === S.mode));
    const direct = S.mode === 'direct';
    $('#income').parentElement.hidden = direct; $('#hours-field').hidden = direct; $('#rate-field').hidden = !direct;
    const r = hourly();
    $('[data-testid=hourly-rate]').textContent = r ? money(r, S.currency) : '—';
    const raw = direct ? S.rate : (S.income || S.hours ? 'x' : '');
    let err = '';
    if (direct && S.rate !== '' && !(num(S.rate) > 0)) err = t('e_rate');
    if (!direct) {
      if (S.income !== '' && !(num(S.income) > 0)) err = t('e_income');
      else if (S.hours !== '' && !(num(S.hours) > 0 && num(S.hours) <= 168)) err = t('e_hours');
    }
    $('#hour-error').textContent = err;
    if (err) $('[data-testid=hourly-rate]').textContent = '—';
  }

  function priceError(force) {
    const v = $('#price').value.trim();
    if (v === '') return (force || priceTouched) ? t('e_price_empty') : '';
    const n = num(v);
    if (isNaN(n)) return t('e_price_nan');
    if (n <= 0) return t('e_price_gt0');
    return '';
  }

  function renderResult() {
    const err = priceError(false);
    $('#price-error').textContent = err;
    $('#price').classList.toggle('invalid', !!err);
    const price = num($('#price').value), r = hourly();
    const reg = type !== 'once';
    const el = k => $('[data-testid=' + k + ']');
    $('#regular').hidden = true;
    if (err || !(price > 0)) { el('result-time').textContent = '—'; el('result-note').textContent = t('n_enter'); return; }
    if (!r) { el('result-time').textContent = '—'; el('result-note').textContent = t('n_fill'); return; }
    const h = price / r;
    el('result-time').textContent = hm(h);
    el('result-note').textContent = reg ? t('n_each') : t('n_once');
    if (reg) {
      const y = price * TYPES[type].k, hy = y / r;
      $('#regular').hidden = false;
      el('result-year-money').textContent = money(y, S.currency);
      el('result-year-days').textContent = days(hy);
      el('result-5y-money').textContent = money(y * 5, S.currency);
      el('result-5y-days').textContent = days(hy * 5);
    }
  }

  function renderTotal() {
    const by = {};
    S.items.filter(i => i.status === 'saved').forEach(i => by[i.cur] = (by[i.cur] || 0) + i.price);
    const parts = Object.keys(by).map(c => money(by[c], c));
    $('[data-testid=saved-total]').textContent = parts.length ? parts.join(' · ') : money(0, S.currency);
  }

  const clock = ms => {
    const s = Math.max(0, Math.ceil(ms / 1000)), p = n => String(n).padStart(2, '0');
    return p(Math.floor(s / 3600)) + ':' + p(Math.floor(s % 3600 / 60)) + ':' + p(s % 60);
  };

  function renderList() {
    const ul = $('[data-testid=wishlist]');
    const items = [...S.items].sort((a, b) => (a.status === 'pending') === (b.status === 'pending') ? b.created - a.created : a.status === 'pending' ? -1 : 1);
    $('[data-testid=wishlist-empty]').hidden = items.length > 0;
    ul.innerHTML = items.map(i => {
      const open = i.status === 'pending';
      const tag = i.status === 'saved' ? `<span class="badge saved-b">${t('saved_b')}</span>` : i.status === 'bought' ? `<span class="badge">${t('bought_b')}</span>` : '';
      return `<li class="item ${open ? '' : 'closed'}" data-testid="wishlist-item" data-id="${i.id}" data-status="${i.status}">
        <div class="top"><div><div class="name" data-testid="item-title">${esc(i.name)}</div>
          <div class="meta">${esc(i.raw || fmt(i.price))}\u00A0${i.cur} · ${t('type_' + i.type)}</div></div>${tag}</div>
        ${open ? `<div class="timer" data-testid="item-timer" data-end="${i.end}"></div>
        <div class="actions">
          <button class="btn good" type="button" data-testid="item-saved-btn" data-act="saved" disabled>${t('btn_saved')}</button>
          <button class="btn ghost" type="button" data-testid="item-buy-btn" data-act="bought" disabled>${t('btn_buy')}</button>
        </div>` : ''}</li>`;
    }).join('');
    tick();
  }

  function tick() {
    const now = Date.now();
    document.querySelectorAll('li.item[data-status=pending]').forEach(li => {
      const t = li.querySelector('.timer'), left = +t.dataset.end - now, done = left <= 0;
      t.textContent = clock(left);
      t.classList.toggle('done', done);
      li.dataset.ready = done;
      li.querySelectorAll('button').forEach(b => b.disabled = !done);
    });
  }

  function pause(h) {
    priceTouched = true;
    const err = priceError(true);
    renderResult();
    if (err) { $('#price').focus(); return; }
    const price = num($('#price').value);
    const now = Date.now();
    S.items.push({id: now.toString(36) + Math.random().toString(36).slice(2, 6), name: $('#name').value.trim() || t('noname'),
      price, raw: $('#price').value.trim(), cur: S.currency, type, created: now, end: now + h * 3600000, status: 'pending'});
    save();
    $('#name').value = ''; $('#price').value = ''; priceTouched = false;
    renderResult(); renderList();
  }

  // события
  document.querySelectorAll('[data-mode]').forEach(b => b.onclick = () => { S.mode = b.dataset.mode; save(); renderHour(); renderResult(); });
  $('#currency').onchange = e => { S.currency = e.target.value; save(); renderHour(); renderResult(); renderTotal(); };
  [['income','income'],['hours','hours'],['rate','rate']].forEach(([id, k]) => $('#' + id).addEventListener('input', e => {
    S[k] = e.target.value; save(); renderHour(); renderResult();
  }));
  $('#price').addEventListener('input', () => { priceTouched = true; const d = detectSep($('#price').value); if (d) { sep = d; renderHour(); renderTotal(); } renderResult(); });
  $('#types').addEventListener('click', e => {
    const b = e.target.closest('button'); if (!b) return;
    type = b.dataset.type;
    document.querySelectorAll('#types button').forEach(x => x.setAttribute('aria-pressed', x === b));
    renderResult();
  });
  document.querySelectorAll('[data-h]').forEach(b => b.onclick = () => pause(+b.dataset.h));
  $('[data-testid=wishlist]').addEventListener('click', e => {
    const b = e.target.closest('button[data-act]'); if (!b || b.disabled) return;
    const it = S.items.find(i => i.id === b.closest('li').dataset.id);
    if (!it || it.end > Date.now()) return;
    it.status = b.dataset.act; save(); renderList(); renderTotal();
  });
  $('[data-testid=skip-24h-btn]').onclick = () => {
    S.items.forEach(i => { if (i.status === 'pending') i.end -= 24 * 3600000; });
    save(); tick();
  };

  // старт
  $('#income').value = S.income; $('#hours').value = S.hours; $('#rate').value = S.rate; $('#currency').value = S.currency;
  for (const i of [...S.items].sort((a, b) => a.created - b.created)) { const d = detectSep(i.raw || ''); if (d) sep = d; }
  $('#lang').onchange = e => { lang = e.target.value; S.lang = lang; save(); applyLang(); };
  applyLang();
  setInterval(tick, 1000);
})();
</script>
</body>
</html>
