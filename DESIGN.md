# DESIGN.md — Бизнес-калькулятор: Дизайн-система

## 1. Эстетическая концепция

**Editorial Financial Tool** — серьёзный инструмент в стиле финансовой прессы и документации SaaS-продуктов класса Stripe/Linear.

Принципы:
- Плотная типографика с чёткой иерархией. Не "красиво", а "читаемо".
- Числа — первые граждане. Метрики крупные, моноширинные, не украшенные.
- Белое пространство как структура, не как декор.
- Цвет — только для семантики (статусы, прогресс). Не для красоты.
- Никаких скруглений больше 6px. Никаких теней больше 1 уровня.

**Шрифты:** DM Serif Display (заголовки шагов, score, verdict) + DM Sans (всё остальное) + JetBrains Mono (числа-метрики, формулы).

Почему этот выбор:
- DM Serif Display даёт editorial авторитет без пафоса. Похоже на Bloomberg, Financial Times.
- DM Sans — нейтральный, читаемый, не "стартапный". Хорошо работает в мелком тексте.
- JetBrains Mono — лучший моноширинный для цифр. CAC, LTV, скоры выглядят как данные, не как текст.

---

## 2. Google Fonts Import

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&family=JetBrains+Mono:wght@400;500;600&display=swap');
```

---

## 3. CSS Переменные — полный набор

```css
:root {
  /* === ЦВЕТА === */

  /* Фон */
  --bg-page: #FAFAFA;
  --bg-surface: #FFFFFF;
  --bg-elevated: #F5F5F4;
  --bg-inset: #F0F0EF;

  /* Текст */
  --text-primary: #111110;
  --text-secondary: #6B6B6A;
  --text-muted: #A8A8A7;
  --text-placeholder: #C4C4C3;
  --text-inverse: #FFFFFF;

  /* Границы */
  --border-default: #E4E4E3;
  --border-strong: #CECECE;
  --border-focus: #111110;

  /* Акцент (только для интерактивных элементов) */
  --accent: #1A1A1A;
  --accent-hover: #333333;
  --accent-muted: #F0F0EF;

  /* === СТАТУС-ЦВЕТА (семантика, не декор) === */

  /* Хорошо — зелёный */
  --status-good-bg: #F0FDF4;
  --status-good-border: #BBF7D0;
  --status-good-text: #166534;
  --status-good-dot: #16A34A;

  /* Внимание — жёлтый */
  --status-warn-bg: #FEFCE8;
  --status-warn-border: #FEF08A;
  --status-warn-text: #854D0E;
  --status-warn-dot: #CA8A04;

  /* Стоп — красный */
  --status-bad-bg: #FFF1F2;
  --status-bad-border: #FECDD3;
  --status-bad-text: #9F1239;
  --status-bad-dot: #E11D48;

  /* Нейтральный */
  --status-neutral-bg: #F5F5F4;
  --status-neutral-border: #E4E4E3;
  --status-neutral-text: #6B6B6A;
  --status-neutral-dot: #A8A8A7;

  /* === ТИПОГРАФИКА === */
  --font-display: 'DM Serif Display', Georgia, serif;
  --font-body: 'DM Sans', system-ui, -apple-system, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', 'Courier New', monospace;

  /* Шкала размеров */
  --text-xs:   0.6875rem;  /* 11px */
  --text-sm:   0.8125rem;  /* 13px */
  --text-base: 0.9375rem;  /* 15px */
  --text-md:   1rem;       /* 16px */
  --text-lg:   1.125rem;   /* 18px */
  --text-xl:   1.3125rem;  /* 21px */
  --text-2xl:  1.625rem;   /* 26px */
  --text-3xl:  2rem;       /* 32px */
  --text-4xl:  2.625rem;   /* 42px */
  --text-5xl:  3.5rem;     /* 56px */

  /* Интерлиньяж */
  --leading-tight:  1.2;
  --leading-snug:   1.35;
  --leading-normal: 1.5;
  --leading-loose:  1.7;

  /* Трекинг */
  --tracking-tight:  -0.02em;
  --tracking-normal:  0em;
  --tracking-wide:    0.04em;
  --tracking-wider:   0.08em;
  --tracking-widest:  0.12em;

  /* === ОТСТУПЫ (4px-сетка) === */
  --space-0: 0;
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */
  --space-24: 6rem;     /* 96px */

  /* === LAYOUT === */
  --container-max: 780px;
  --container-wide: 960px;
  --sidebar-width: 260px;

  /* === РАДИУСЫ === */
  --radius-sm: 3px;
  --radius-md: 5px;
  --radius-lg: 8px;

  /* === ТЕНИ === */
  --shadow-xs: 0 1px 2px rgba(0, 0, 0, 0.06);
  --shadow-sm: 0 1px 4px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.04);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.08), 0 0 0 1px rgba(0, 0, 0, 0.04);

  /* === ПЕРЕХОДЫ === */
  --transition-fast: 120ms ease;
  --transition-base: 200ms ease;
  --transition-slow: 300ms ease;

  /* === Z-ИНДЕКСЫ === */
  --z-base: 0;
  --z-sticky: 10;
  --z-overlay: 100;
  --z-modal: 200;
}
```

---

## 4. Типографическая шкала

```css
/* === BASE RESET === */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
}

body {
  font-family: var(--font-body);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--text-primary);
  background-color: var(--bg-page);
}

/* === ТИПОГРАФИКА === */

/* Дисплейные заголовки (DM Serif) */
.t-display-lg {
  font-family: var(--font-display);
  font-size: var(--text-4xl);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
  color: var(--text-primary);
}

.t-display-md {
  font-family: var(--font-display);
  font-size: var(--text-3xl);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
  color: var(--text-primary);
}

.t-display-sm {
  font-family: var(--font-display);
  font-size: var(--text-2xl);
  line-height: var(--leading-snug);
  color: var(--text-primary);
}

/* Текстовые заголовки (DM Sans) */
.t-heading-lg {
  font-family: var(--font-body);
  font-size: var(--text-xl);
  font-weight: 600;
  line-height: var(--leading-snug);
  letter-spacing: var(--tracking-tight);
  color: var(--text-primary);
}

.t-heading-md {
  font-family: var(--font-body);
  font-size: var(--text-lg);
  font-weight: 600;
  line-height: var(--leading-snug);
  color: var(--text-primary);
}

.t-heading-sm {
  font-family: var(--font-body);
  font-size: var(--text-md);
  font-weight: 600;
  line-height: var(--leading-snug);
  color: var(--text-primary);
}

/* Тело текста */
.t-body-lg {
  font-size: var(--text-md);
  line-height: var(--leading-loose);
  color: var(--text-primary);
}

.t-body {
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--text-primary);
}

.t-body-sm {
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
  color: var(--text-secondary);
}

/* Подписи */
.t-caption {
  font-size: var(--text-xs);
  line-height: var(--leading-normal);
  letter-spacing: var(--tracking-wide);
  color: var(--text-muted);
}

.t-label {
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
}

/* Моно (числа, формулы) */
.t-mono {
  font-family: var(--font-mono);
  font-size: var(--text-base);
  color: var(--text-primary);
}

.t-mono-lg {
  font-family: var(--font-mono);
  font-size: var(--text-xl);
  font-weight: 500;
  color: var(--text-primary);
}
```

---

## 5. Layout & Base Structure

```css
/* === LAYOUT === */
.page-wrapper {
  min-height: 100vh;
  background-color: var(--bg-page);
  padding-bottom: var(--space-24);
}

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-6);
}

.container--wide {
  max-width: var(--container-wide);
  margin: 0 auto;
  padding: 0 var(--space-6);
}

/* Divider */
.divider {
  border: none;
  border-top: 1px solid var(--border-default);
  margin: var(--space-8) 0;
}

.divider--sm {
  margin: var(--space-4) 0;
}
```

---

## 6. Компоненты

### 6.1 Progress Bar (8 шагов)

```css
/* === PROGRESS BAR === */
.progress-nav {
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
  background-color: var(--bg-surface);
  border-bottom: 1px solid var(--border-default);
  padding: var(--space-4) 0;
}

.progress-nav__inner {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-6);
}

.progress-nav__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--space-3);
}

.progress-nav__title {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
}

.progress-nav__counter {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  color: var(--text-muted);
  letter-spacing: var(--tracking-wide);
}

.progress-track {
  display: flex;
  gap: var(--space-1);
  align-items: center;
}

.progress-track__step {
  flex: 1;
  height: 3px;
  border-radius: 2px;
  background-color: var(--border-default);
  transition: background-color var(--transition-base);
  cursor: default;
}

.progress-track__step--done {
  background-color: var(--text-primary);
}

.progress-track__step--active {
  background-color: var(--text-primary);
  opacity: 0.5;
}

/* Точечный вариант (альтернативный) */
.progress-dots {
  display: flex;
  gap: var(--space-2);
  align-items: center;
}

.progress-dots__dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: var(--border-strong);
  transition: all var(--transition-base);
}

.progress-dots__dot--done {
  background-color: var(--text-primary);
}

.progress-dots__dot--active {
  width: 20px;
  border-radius: 3px;
  background-color: var(--text-primary);
}
```

**HTML-пример:**
```html
<nav class="progress-nav" role="navigation" aria-label="Прогресс">
  <div class="progress-nav__inner">
    <div class="progress-nav__meta">
      <span class="progress-nav__title">Бизнес-калькулятор</span>
      <span class="progress-nav__counter">Шаг 3 из 8</span>
    </div>
    <div class="progress-track" role="progressbar" aria-valuenow="3" aria-valuemin="1" aria-valuemax="8">
      <div class="progress-track__step progress-track__step--done"></div>
      <div class="progress-track__step progress-track__step--done"></div>
      <div class="progress-track__step progress-track__step--active"></div>
      <div class="progress-track__step"></div>
      <div class="progress-track__step"></div>
      <div class="progress-track__step"></div>
      <div class="progress-track__step"></div>
      <div class="progress-track__step"></div>
    </div>
  </div>
</nav>
```

---

### 6.2 Step Header

```css
/* === STEP HEADER === */
.step-header {
  padding: var(--space-12) 0 var(--space-8);
  border-bottom: 1px solid var(--border-default);
  margin-bottom: var(--space-8);
}

.step-header__eyebrow {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
}

.step-header__number {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  font-weight: 500;
  color: var(--text-muted);
  letter-spacing: var(--tracking-wider);
  text-transform: uppercase;
}

.step-header__badge {
  display: inline-flex;
  align-items: center;
  padding: var(--space-1) var(--space-2);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
  color: var(--text-secondary);
  background: var(--bg-elevated);
}

.step-header__title {
  font-family: var(--font-display);
  font-size: var(--text-3xl);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
  color: var(--text-primary);
  margin-bottom: var(--space-3);
}

.step-header__description {
  font-size: var(--text-base);
  line-height: var(--leading-loose);
  color: var(--text-secondary);
  max-width: 560px;
}
```

**HTML-пример:**
```html
<header class="step-header">
  <div class="step-header__eyebrow">
    <span class="step-header__number">Шаг 03 / 08</span>
    <span class="step-header__badge">Юнит-экономика</span>
  </div>
  <h1 class="step-header__title">Расчёт CAC и LTV</h1>
  <p class="step-header__description">
    Введите данные о привлечении клиентов и их жизненной ценности.
    Калькулятор автоматически вычислит соотношение LTV/CAC.
  </p>
</header>
```

---

### 6.3 Input Fields

```css
/* === INPUT FIELDS === */
.field {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.field + .field {
  margin-top: var(--space-6);
}

.field__label {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-primary);
  letter-spacing: var(--tracking-normal);
}

.field__label-optional {
  margin-left: var(--space-1);
  font-size: var(--text-xs);
  font-weight: 400;
  color: var(--text-muted);
}

/* Обёртка с суффиксом/префиксом */
.field__input-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.field__prefix,
.field__suffix {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  color: var(--text-muted);
  pointer-events: none;
  user-select: none;
}

.field__prefix { left: var(--space-4); }
.field__suffix { right: var(--space-4); }

/* Базовый инпут */
.input {
  width: 100%;
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-body);
  font-size: var(--text-base);
  color: var(--text-primary);
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-md);
  outline: none;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
  -webkit-appearance: none;
  appearance: none;
}

.input::placeholder {
  color: var(--text-placeholder);
}

.input:hover {
  border-color: var(--border-strong);
}

.input:focus {
  border-color: var(--border-focus);
  box-shadow: 0 0 0 3px rgba(17, 17, 16, 0.08);
}

/* Числовой инпут — моноширинный */
.input--number {
  font-family: var(--font-mono);
  font-size: var(--text-md);
  font-weight: 500;
  letter-spacing: -0.01em;
}

/* С префиксом (₽, $) */
.input--with-prefix {
  padding-left: calc(var(--space-4) + 16px + var(--space-2));
}

/* С суффиксом (%, лет, мес) */
.input--with-suffix {
  padding-right: calc(var(--space-4) + 28px + var(--space-2));
}

/* Состояния валидации */
.field--error .input {
  border-color: var(--status-bad-dot);
  background-color: var(--status-bad-bg);
}

.field--error .input:focus {
  box-shadow: 0 0 0 3px rgba(225, 29, 72, 0.1);
}

.field--success .input {
  border-color: var(--status-good-dot);
}

/* Текстовая область */
.textarea {
  resize: vertical;
  min-height: 100px;
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-body);
  font-size: var(--text-base);
  color: var(--text-primary);
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-md);
  outline: none;
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
  width: 100%;
  line-height: var(--leading-normal);
}

.textarea:focus {
  border-color: var(--border-focus);
  box-shadow: 0 0 0 3px rgba(17, 17, 16, 0.08);
}

/* Сообщение об ошибке */
.field__error {
  font-size: var(--text-xs);
  color: var(--status-bad-dot);
  display: flex;
  align-items: center;
  gap: var(--space-1);
}

/* Подсказка (help hint — компонент 10) */
.field__hint {
  font-size: var(--text-xs);
  line-height: var(--leading-normal);
  color: var(--text-muted);
  border-left: 2px solid var(--border-default);
  padding-left: var(--space-3);
  margin-top: var(--space-1);
}

.field__hint strong {
  color: var(--text-secondary);
  font-weight: 500;
}

/* Инпут-группа (несколько полей в ряд) */
.field-row {
  display: grid;
  gap: var(--space-4);
}

.field-row--2 { grid-template-columns: 1fr 1fr; }
.field-row--3 { grid-template-columns: 1fr 1fr 1fr; }
.field-row--auto { grid-template-columns: 2fr 1fr; }
```

**HTML-примеры:**
```html
<!-- Числовое поле с суффиксом -->
<div class="field">
  <label class="field__label" for="cac">
    Стоимость привлечения клиента (CAC)
  </label>
  <div class="field__input-wrap">
    <input
      class="input input--number input--with-suffix"
      type="number"
      id="cac"
      name="cac"
      placeholder="0"
      min="0"
    />
    <span class="field__suffix">₽</span>
  </div>
  <p class="field__hint">
    <strong>Формула:</strong> бюджет на маркетинг / число новых клиентов за период
  </p>
</div>

<!-- Текстовое поле -->
<div class="field">
  <label class="field__label" for="product-name">
    Название продукта
    <span class="field__label-optional">(необязательно)</span>
  </label>
  <input
    class="input"
    type="text"
    id="product-name"
    name="product-name"
    placeholder="Например: SaaS-платформа для HR"
  />
</div>

<!-- Поле с ошибкой -->
<div class="field field--error">
  <label class="field__label" for="ltv">LTV</label>
  <div class="field__input-wrap">
    <input class="input input--number input--with-suffix" type="number" id="ltv" value="-100" />
    <span class="field__suffix">₽</span>
  </div>
  <p class="field__error">Значение не может быть отрицательным</p>
</div>

<!-- Два поля в ряд -->
<div class="field-row field-row--2">
  <div class="field">
    <label class="field__label" for="price">Цена продукта</label>
    <div class="field__input-wrap">
      <input class="input input--number input--with-suffix" type="number" id="price" placeholder="0" />
      <span class="field__suffix">₽</span>
    </div>
  </div>
  <div class="field">
    <label class="field__label" for="margin">Маржинальность</label>
    <div class="field__input-wrap">
      <input class="input input--number input--with-suffix" type="number" id="margin" placeholder="0" />
      <span class="field__suffix">%</span>
    </div>
  </div>
</div>
```

---

### 6.4 Cards / Секции

```css
/* === CARDS === */

/* Базовая карточка */
.card {
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
}

.card + .card {
  margin-top: var(--space-4);
}

/* С заголовком */
.card__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-4);
  margin-bottom: var(--space-6);
  padding-bottom: var(--space-5);
  border-bottom: 1px solid var(--border-default);
}

.card__title {
  font-size: var(--text-md);
  font-weight: 600;
  color: var(--text-primary);
  line-height: var(--leading-snug);
}

.card__subtitle {
  font-size: var(--text-sm);
  color: var(--text-secondary);
  margin-top: var(--space-1);
}

.card__body {
  /* Контент карточки */
}

.card__footer {
  margin-top: var(--space-6);
  padding-top: var(--space-5);
  border-top: 1px solid var(--border-default);
}

/* Варианты карточек */
.card--flat {
  background-color: var(--bg-elevated);
  border-color: transparent;
}

.card--inset {
  background-color: var(--bg-inset);
  border: none;
  padding: var(--space-5);
}

/* Секция (более свободная) */
.section {
  margin-bottom: var(--space-10);
}

.section__label {
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: var(--space-4);
}

.section__title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: var(--space-5);
}

/* Карточки-группа */
.card-grid {
  display: grid;
  gap: var(--space-3);
}

.card-grid--2 { grid-template-columns: 1fr 1fr; }
.card-grid--3 { grid-template-columns: 1fr 1fr 1fr; }
```

**HTML-пример:**
```html
<div class="card">
  <div class="card__header">
    <div>
      <h2 class="card__title">Структура затрат</h2>
      <p class="card__subtitle">Прямые переменные издержки на единицу продукции</p>
    </div>
  </div>
  <div class="card__body">
    <!-- поля внутри -->
  </div>
</div>
```

---

### 6.5 Metric Display

```css
/* === METRIC DISPLAY === */
.metric {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

/* Лейбл над числом */
.metric__label {
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
}

/* Основное число */
.metric__value {
  font-family: var(--font-mono);
  font-size: var(--text-4xl);
  font-weight: 600;
  line-height: 1;
  letter-spacing: -0.02em;
  color: var(--text-primary);
  display: flex;
  align-items: baseline;
  gap: var(--space-2);
}

.metric__unit {
  font-size: var(--text-xl);
  font-weight: 400;
  color: var(--text-secondary);
}

/* Статус-индикатор под числом */
.metric__status {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  margin-top: var(--space-2);
  padding: var(--space-1) var(--space-3);
  border-radius: var(--radius-sm);
  font-size: var(--text-xs);
  font-weight: 500;
  width: fit-content;
}

.metric__status::before {
  content: '';
  display: block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  flex-shrink: 0;
}

.metric__status--good {
  background-color: var(--status-good-bg);
  color: var(--status-good-text);
  border: 1px solid var(--status-good-border);
}
.metric__status--good::before { background-color: var(--status-good-dot); }

.metric__status--warn {
  background-color: var(--status-warn-bg);
  color: var(--status-warn-text);
  border: 1px solid var(--status-warn-border);
}
.metric__status--warn::before { background-color: var(--status-warn-dot); }

.metric__status--bad {
  background-color: var(--status-bad-bg);
  color: var(--status-bad-text);
  border: 1px solid var(--status-bad-border);
}
.metric__status--bad::before { background-color: var(--status-bad-dot); }

.metric__status--neutral {
  background-color: var(--status-neutral-bg);
  color: var(--status-neutral-text);
  border: 1px solid var(--status-neutral-border);
}
.metric__status--neutral::before { background-color: var(--status-neutral-dot); }

/* Мелкая подпись под статусом */
.metric__note {
  font-size: var(--text-xs);
  color: var(--text-muted);
  margin-top: var(--space-1);
}

/* Компактный вариант (для карточки с несколькими метриками) */
.metric--sm .metric__value {
  font-size: var(--text-2xl);
}

/* Сетка метрик */
.metrics-grid {
  display: grid;
  gap: var(--space-1);
}

.metrics-grid--2 { grid-template-columns: 1fr 1fr; }
.metrics-grid--3 { grid-template-columns: 1fr 1fr 1fr; }
.metrics-grid--4 { grid-template-columns: repeat(4, 1fr); }

.metrics-grid .metric {
  padding: var(--space-5) var(--space-5);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-md);
  background: var(--bg-surface);
}
```

**HTML-пример:**
```html
<!-- Крупная метрика -->
<div class="metric">
  <span class="metric__label">LTV / CAC Ratio</span>
  <div class="metric__value">
    3.2<span class="metric__unit">x</span>
  </div>
  <span class="metric__status metric__status--good">Приемлемо</span>
  <span class="metric__note">Норма: от 3x для B2B SaaS</span>
</div>

<!-- Сетка метрик -->
<div class="metrics-grid metrics-grid--3">
  <div class="metric">
    <span class="metric__label">CAC</span>
    <div class="metric__value">4 200<span class="metric__unit">₽</span></div>
    <span class="metric__status metric__status--neutral">Рассчитано</span>
  </div>
  <div class="metric">
    <span class="metric__label">LTV</span>
    <div class="metric__value">13 500<span class="metric__unit">₽</span></div>
    <span class="metric__status metric__status--good">Хорошо</span>
  </div>
  <div class="metric">
    <span class="metric__label">Payback Period</span>
    <div class="metric__value">4.2<span class="metric__unit">мес</span></div>
    <span class="metric__status metric__status--good">Норма</span>
  </div>
</div>
```

---

### 6.6 Table (сравнение конкурентов)

```css
/* === TABLE === */
.table-wrap {
  overflow-x: auto;
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
}

table.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-sm);
}

.data-table thead {
  background-color: var(--bg-elevated);
  border-bottom: 1px solid var(--border-default);
}

.data-table th {
  padding: var(--space-3) var(--space-4);
  text-align: left;
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
  white-space: nowrap;
}

.data-table th:first-child { padding-left: var(--space-5); }
.data-table td:first-child { padding-left: var(--space-5); }
.data-table th:last-child { padding-right: var(--space-5); text-align: right; }
.data-table td:last-child { padding-right: var(--space-5); text-align: right; }

.data-table tbody tr {
  border-bottom: 1px solid var(--border-default);
  transition: background-color var(--transition-fast);
}

.data-table tbody tr:last-child {
  border-bottom: none;
}

.data-table tbody tr:hover {
  background-color: var(--bg-elevated);
}

.data-table td {
  padding: var(--space-4) var(--space-4);
  color: var(--text-primary);
  vertical-align: middle;
}

/* Ячейка-имя (первый столбец) */
.data-table td.table-name {
  font-weight: 500;
  color: var(--text-primary);
}

/* Ячейка с числом */
.data-table td.table-num {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-primary);
}

/* Ваш продукт — выделенный ряд */
.data-table tbody tr.table-row--highlight {
  background-color: var(--accent-muted);
}

.data-table tbody tr.table-row--highlight td {
  font-weight: 500;
}

/* Inline input внутри таблицы */
.data-table td .table-input {
  width: 100%;
  padding: var(--space-1) var(--space-2);
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-primary);
  background: transparent;
  border: 1px solid transparent;
  border-radius: var(--radius-sm);
  outline: none;
  transition: border-color var(--transition-fast), background-color var(--transition-fast);
}

.data-table td .table-input:hover {
  border-color: var(--border-default);
  background-color: var(--bg-surface);
}

.data-table td .table-input:focus {
  border-color: var(--border-focus);
  background-color: var(--bg-surface);
}

/* Добавить строку */
.table-add-row {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-5);
  font-size: var(--text-sm);
  color: var(--text-secondary);
  cursor: pointer;
  border-top: 1px solid var(--border-default);
  background: none;
  border-left: none;
  border-right: none;
  border-bottom: none;
  width: 100%;
  text-align: left;
  transition: background-color var(--transition-fast), color var(--transition-fast);
}

.table-add-row:hover {
  background-color: var(--bg-elevated);
  color: var(--text-primary);
}
```

**HTML-пример:**
```html
<div class="table-wrap">
  <table class="data-table">
    <thead>
      <tr>
        <th>Конкурент</th>
        <th>Сегмент</th>
        <th>Цена, ₽/мес</th>
        <th>Ключевое отличие</th>
        <th>Доля рынка</th>
      </tr>
    </thead>
    <tbody>
      <tr class="table-row--highlight">
        <td class="table-name">Ваш продукт</td>
        <td><input class="table-input" type="text" placeholder="Введите сегмент" /></td>
        <td class="table-num"><input class="table-input" type="number" placeholder="0" /></td>
        <td><input class="table-input" type="text" placeholder="Ваше УТП" /></td>
        <td class="table-num">—</td>
      </tr>
      <tr>
        <td class="table-name">Конкурент A</td>
        <td><input class="table-input" type="text" placeholder="Сегмент" /></td>
        <td class="table-num"><input class="table-input" type="number" placeholder="0" /></td>
        <td><input class="table-input" type="text" placeholder="Отличие" /></td>
        <td class="table-num"><input class="table-input" type="text" placeholder="%" /></td>
      </tr>
      <tr>
        <td class="table-name">Конкурент B</td>
        <td><input class="table-input" type="text" placeholder="Сегмент" /></td>
        <td class="table-num"><input class="table-input" type="number" placeholder="0" /></td>
        <td><input class="table-input" type="text" placeholder="Отличие" /></td>
        <td class="table-num"><input class="table-input" type="text" placeholder="%" /></td>
      </tr>
    </tbody>
  </table>
  <button class="table-add-row" type="button">+ Добавить конкурента</button>
</div>
```

---

### 6.7 Buttons

```css
/* === BUTTONS === */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  padding: var(--space-3) var(--space-5);
  font-family: var(--font-body);
  font-size: var(--text-sm);
  font-weight: 500;
  line-height: 1;
  letter-spacing: 0.01em;
  border-radius: var(--radius-md);
  border: 1px solid transparent;
  cursor: pointer;
  text-decoration: none;
  transition: background-color var(--transition-fast), color var(--transition-fast),
              border-color var(--transition-fast), box-shadow var(--transition-fast);
  white-space: nowrap;
  -webkit-appearance: none;
  appearance: none;
}

.btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  pointer-events: none;
}

/* Primary */
.btn--primary {
  background-color: var(--text-primary);
  color: var(--text-inverse);
  border-color: var(--text-primary);
}

.btn--primary:hover {
  background-color: var(--accent-hover);
  border-color: var(--accent-hover);
}

.btn--primary:active {
  background-color: #000;
}

/* Secondary */
.btn--secondary {
  background-color: var(--bg-surface);
  color: var(--text-primary);
  border-color: var(--border-default);
}

.btn--secondary:hover {
  background-color: var(--bg-elevated);
  border-color: var(--border-strong);
}

/* Ghost (назад) */
.btn--ghost {
  background-color: transparent;
  color: var(--text-secondary);
  border-color: transparent;
  padding-left: var(--space-2);
}

.btn--ghost:hover {
  background-color: var(--bg-elevated);
  color: var(--text-primary);
}

/* Размеры */
.btn--sm {
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-xs);
}

.btn--lg {
  padding: var(--space-4) var(--space-8);
  font-size: var(--text-md);
}

/* Группа кнопок (навигация шагов) */
.btn-group {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  margin-top: var(--space-10);
  padding-top: var(--space-8);
  border-top: 1px solid var(--border-default);
}

.btn-group--right {
  justify-content: flex-end;
}

.btn-group--between {
  justify-content: space-between;
}

/* Стрелка в кнопке */
.btn-arrow {
  display: inline-block;
  transition: transform var(--transition-fast);
}

.btn:hover .btn-arrow--right {
  transform: translateX(3px);
}

.btn:hover .btn-arrow--left {
  transform: translateX(-3px);
}
```

**HTML-пример:**
```html
<div class="btn-group btn-group--between">
  <button class="btn btn--ghost" type="button">
    <span class="btn-arrow btn-arrow--left">&#8592;</span>
    Назад
  </button>
  <div style="display: flex; gap: 12px;">
    <button class="btn btn--secondary" type="button">Сохранить</button>
    <button class="btn btn--primary" type="button">
      Продолжить
      <span class="btn-arrow btn-arrow--right">&#8594;</span>
    </button>
  </div>
</div>
```

---

### 6.8 Score Sliders (1–10)

```css
/* === SCORE SLIDERS === */
.score-field {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

.score-field + .score-field {
  margin-top: var(--space-6);
  padding-top: var(--space-6);
  border-top: 1px solid var(--border-default);
}

.score-field__header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-4);
}

.score-field__label {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-primary);
}

.score-field__description {
  font-size: var(--text-xs);
  color: var(--text-muted);
  margin-top: var(--space-1);
}

.score-field__value {
  font-family: var(--font-mono);
  font-size: var(--text-2xl);
  font-weight: 600;
  color: var(--text-primary);
  line-height: 1;
  min-width: 2ch;
  text-align: right;
  flex-shrink: 0;
}

/* Ползунок */
.score-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 4px;
  background: var(--border-default);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

.score-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--text-primary);
  border: 2px solid var(--bg-surface);
  box-shadow: 0 0 0 2px var(--text-primary);
  cursor: pointer;
  transition: box-shadow var(--transition-fast), transform var(--transition-fast);
}

.score-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
}

.score-slider::-webkit-slider-thumb:active {
  transform: scale(1.05);
}

.score-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--text-primary);
  border: 2px solid var(--bg-surface);
  box-shadow: 0 0 0 2px var(--text-primary);
  cursor: pointer;
}

/* Подписи шкалы */
.score-scale {
  display: flex;
  justify-content: space-between;
  margin-top: var(--space-1);
}

.score-scale__label {
  font-size: var(--text-xs);
  color: var(--text-muted);
}
```

**HTML-пример:**
```html
<div class="score-field">
  <div class="score-field__header">
    <div>
      <div class="score-field__label">Уникальность продукта</div>
      <div class="score-field__description">Насколько сложно скопировать ваше решение конкурентам</div>
    </div>
    <div class="score-field__value" id="unique-val">7</div>
  </div>
  <input
    class="score-slider"
    type="range"
    min="1"
    max="10"
    value="7"
    oninput="document.getElementById('unique-val').textContent = this.value"
  />
  <div class="score-scale">
    <span class="score-scale__label">1 — Легко скопировать</span>
    <span class="score-scale__label">10 — Патент / монополия</span>
  </div>
</div>
```

---

### 6.9 Verdict Card (финальный результат)

```css
/* === VERDICT CARD === */
.verdict {
  border-radius: var(--radius-lg);
  overflow: hidden;
  margin: var(--space-8) 0;
}

.verdict__score-band {
  padding: var(--space-10) var(--space-8);
  display: flex;
  align-items: center;
  gap: var(--space-8);
}

.verdict--strong .verdict__score-band {
  background-color: var(--status-good-bg);
  border: 1px solid var(--status-good-border);
  border-bottom: none;
}

.verdict--moderate .verdict__score-band {
  background-color: var(--status-warn-bg);
  border: 1px solid var(--status-warn-border);
  border-bottom: none;
}

.verdict--weak .verdict__score-band {
  background-color: var(--status-bad-bg);
  border: 1px solid var(--status-bad-border);
  border-bottom: none;
}

.verdict__score-num {
  font-family: var(--font-display);
  font-size: var(--text-5xl);
  line-height: 1;
  letter-spacing: -0.03em;
  flex-shrink: 0;
}

.verdict--strong .verdict__score-num { color: var(--status-good-text); }
.verdict--moderate .verdict__score-num { color: var(--status-warn-text); }
.verdict--weak .verdict__score-num { color: var(--status-bad-text); }

.verdict__score-info {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.verdict__score-max {
  font-size: var(--text-sm);
  color: var(--text-muted);
}

.verdict__title {
  font-family: var(--font-display);
  font-size: var(--text-2xl);
  line-height: var(--leading-snug);
}

.verdict--strong .verdict__title { color: var(--status-good-text); }
.verdict--moderate .verdict__title { color: var(--status-warn-text); }
.verdict--weak .verdict__title { color: var(--status-bad-text); }

.verdict__body {
  padding: var(--space-6) var(--space-8);
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-top: none;
  border-radius: 0 0 var(--radius-lg) var(--radius-lg);
}

.verdict__summary {
  font-size: var(--text-base);
  line-height: var(--leading-loose);
  color: var(--text-primary);
  margin-bottom: var(--space-6);
}

/* Разбивка по блокам */
.verdict__breakdown {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-3);
  margin-top: var(--space-6);
}

.verdict-item {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-4);
  background-color: var(--bg-elevated);
  border-radius: var(--radius-md);
}

.verdict-item__label {
  font-size: var(--text-xs);
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
}

.verdict-item__value {
  font-family: var(--font-mono);
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--text-primary);
}

.verdict-item__sub {
  font-size: var(--text-xs);
  color: var(--text-secondary);
}
```

**HTML-пример:**
```html
<div class="verdict verdict--moderate">
  <div class="verdict__score-band">
    <div>
      <div class="verdict__score-num">62</div>
      <div class="verdict__score-max">из 100 баллов</div>
    </div>
    <div class="verdict__score-info">
      <div class="verdict__title">Требует доработки</div>
    </div>
  </div>
  <div class="verdict__body">
    <p class="verdict__summary">
      Модель жизнеспособна, но имеет критические уязвимости в юнит-экономике.
      Соотношение LTV/CAC = 2.1x (норма от 3x). Необходимо либо снизить стоимость привлечения,
      либо увеличить средний чек или retention.
    </p>
    <div class="verdict__breakdown">
      <div class="verdict-item">
        <span class="verdict-item__label">LTV / CAC</span>
        <span class="verdict-item__value">2.1x</span>
        <span class="verdict-item__sub">Ниже нормы (3x)</span>
      </div>
      <div class="verdict-item">
        <span class="verdict-item__label">Payback Period</span>
        <span class="verdict-item__value">7.2 мес</span>
        <span class="verdict-item__sub">Допустимо для B2B</span>
      </div>
      <div class="verdict-item">
        <span class="verdict-item__label">Маржинальность</span>
        <span class="verdict-item__value">38%</span>
        <span class="verdict-item__sub">Норма от 40%</span>
      </div>
      <div class="verdict-item">
        <span class="verdict-item__label">SOM / месяц</span>
        <span class="verdict-item__value">420K ₽</span>
        <span class="verdict-item__sub">При захвате 1% рынка</span>
      </div>
    </div>
  </div>
</div>
```

---

### 6.10 Help Hint (встроен в field__hint выше)

```css
/* === HELP HINT (расширенный вариант) === */

/* Разворачиваемая подсказка */
.hint-toggle {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: var(--text-xs);
  color: var(--text-muted);
  cursor: pointer;
  background: none;
  border: none;
  padding: 0;
  margin-top: var(--space-2);
  transition: color var(--transition-fast);
}

.hint-toggle:hover {
  color: var(--text-secondary);
}

.hint-toggle__icon {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  border: 1px solid currentColor;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 9px;
  font-weight: 600;
  flex-shrink: 0;
}

/* Блок подсказки */
.hint-box {
  margin-top: var(--space-3);
  padding: var(--space-4);
  background-color: var(--bg-elevated);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-default);
  font-size: var(--text-xs);
  line-height: var(--leading-loose);
  color: var(--text-secondary);
}

.hint-box__title {
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: var(--space-2);
  font-size: var(--text-sm);
}

/* Пример-inline подсказка под полем */
.hint-inline {
  font-size: var(--text-xs);
  color: var(--text-muted);
  line-height: var(--leading-normal);
  margin-top: var(--space-2);
}

.hint-example {
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  color: var(--text-secondary);
  background-color: var(--bg-elevated);
  padding: var(--space-1) var(--space-2);
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-default);
  display: inline;
}
```

**HTML-пример:**
```html
<!-- Простая подсказка -->
<p class="hint-inline">
  Например: реклама ВКонтакте (45 000 ₽) / привлечено клиентов (12) =
  <code class="hint-example">3 750 ₽</code>
</p>

<!-- Разворачиваемая подсказка -->
<button class="hint-toggle" type="button" aria-expanded="false" onclick="this.nextElementSibling.hidden = !this.nextElementSibling.hidden">
  <span class="hint-toggle__icon">?</span>
  Как считать CAC?
</button>
<div class="hint-box" hidden>
  <div class="hint-box__title">Customer Acquisition Cost (CAC)</div>
  Разделите все маркетинговые и продажные расходы за период на количество новых клиентов, 
  привлечённых за тот же период. Учитывайте зарплаты команды продаж, рекламный бюджет, 
  инструменты автоматизации.
</div>
```

---

### 6.11 Lean Canvas Grid

```css
/* === LEAN CANVAS === */
.lean-canvas {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-template-rows: auto auto;
  gap: 0;
  border: 1px solid var(--border-default);
  border-radius: var(--radius-lg);
  overflow: hidden;
  font-size: var(--text-sm);
}

/* Расположение 9 ячеек по шаблону Lean Canvas */
.lean-canvas__cell {
  border-right: 1px solid var(--border-default);
  border-bottom: 1px solid var(--border-default);
  padding: var(--space-4);
  background-color: var(--bg-surface);
  min-height: 140px;
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  transition: background-color var(--transition-fast);
}

.lean-canvas__cell:last-child,
.lean-canvas__cell:nth-child(5),
.lean-canvas__cell:nth-child(10) {
  border-right: none;
}

.lean-canvas__cell:nth-child(n+6) {
  border-bottom: none;
}

.lean-canvas__cell:hover {
  background-color: var(--bg-elevated);
}

/* Ячейки которые занимают 2 строки */
.lean-canvas__cell--tall {
  grid-row: span 2;
  min-height: 280px;
}

/* Ячейки которые занимают 2 столбца */
.lean-canvas__cell--wide {
  grid-column: span 2;
}

/* Полная ширина (Revenue Streams / Cost Structure) */
.lean-canvas__bottom {
  display: grid;
  grid-template-columns: 1fr 1fr;
  border-top: 1px solid var(--border-default);
}

.lean-canvas__bottom-cell {
  padding: var(--space-4);
  background-color: var(--bg-surface);
  min-height: 100px;
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.lean-canvas__bottom-cell:first-child {
  border-right: 1px solid var(--border-default);
}

/* Заголовок ячейки */
.canvas-cell__label {
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
  flex-shrink: 0;
}

/* Поле ввода внутри ячейки */
.canvas-cell__input {
  flex: 1;
  width: 100%;
  border: none;
  background: transparent;
  font-family: var(--font-body);
  font-size: var(--text-sm);
  color: var(--text-primary);
  resize: none;
  outline: none;
  line-height: var(--leading-normal);
  padding: 0;
  min-height: 60px;
}

.canvas-cell__input::placeholder {
  color: var(--text-placeholder);
}

/* Нумерованный список внутри ячейки */
.canvas-cell__list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.canvas-cell__item {
  display: flex;
  gap: var(--space-2);
  font-size: var(--text-sm);
  color: var(--text-secondary);
}

.canvas-cell__item::before {
  content: attr(data-num);
  font-family: var(--font-mono);
  font-size: var(--text-xs);
  color: var(--text-muted);
  flex-shrink: 0;
  margin-top: 2px;
}
```

**HTML-пример:**
```html
<div class="lean-canvas">
  <!-- Строка 1 -->
  <div class="lean-canvas__cell lean-canvas__cell--tall">
    <span class="canvas-cell__label">Проблема</span>
    <textarea class="canvas-cell__input" placeholder="Топ-3 проблемы клиента..."></textarea>
  </div>

  <div class="lean-canvas__cell">
    <span class="canvas-cell__label">Решение</span>
    <textarea class="canvas-cell__input" placeholder="Ключевые функции..."></textarea>
  </div>

  <div class="lean-canvas__cell lean-canvas__cell--tall">
    <span class="canvas-cell__label">Уникальная ценность</span>
    <textarea class="canvas-cell__input" placeholder="Одна фраза, почему клиент выберет вас..."></textarea>
  </div>

  <div class="lean-canvas__cell">
    <span class="canvas-cell__label">Нечестное преимущество</span>
    <textarea class="canvas-cell__input" placeholder="Что нельзя скопировать или купить..."></textarea>
  </div>

  <div class="lean-canvas__cell lean-canvas__cell--tall">
    <span class="canvas-cell__label">Сегменты клиентов</span>
    <textarea class="canvas-cell__input" placeholder="Целевые клиенты и первые пользователи..."></textarea>
  </div>

  <!-- Строка 2 (ячейки без --tall) -->
  <div class="lean-canvas__cell">
    <span class="canvas-cell__label">Ключевые метрики</span>
    <textarea class="canvas-cell__input" placeholder="Что измеряем..."></textarea>
  </div>

  <div class="lean-canvas__cell">
    <span class="canvas-cell__label">Каналы</span>
    <textarea class="canvas-cell__input" placeholder="Как достигаем клиента..."></textarea>
  </div>

  <!-- Нижняя строка -->
</div>
<div class="lean-canvas__bottom">
  <div class="lean-canvas__bottom-cell">
    <span class="canvas-cell__label">Структура затрат</span>
    <textarea class="canvas-cell__input" placeholder="Основные издержки..."></textarea>
  </div>
  <div class="lean-canvas__bottom-cell">
    <span class="canvas-cell__label">Потоки доходов</span>
    <textarea class="canvas-cell__input" placeholder="Как монетизируем..."></textarea>
  </div>
</div>
```

---

### 6.12 Formula Display

```css
/* === FORMULA DISPLAY === */
.formula-block {
  background-color: var(--bg-elevated);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-md);
  padding: var(--space-4) var(--space-5);
  margin: var(--space-4) 0;
}

.formula-block__label {
  font-size: var(--text-xs);
  font-weight: 500;
  letter-spacing: var(--tracking-widest);
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: var(--space-3);
}

.formula {
  font-family: var(--font-mono);
  font-size: var(--text-md);
  font-weight: 500;
  color: var(--text-primary);
  line-height: 1.6;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-wrap: wrap;
}

.formula__term {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-1);
}

.formula__var {
  font-family: var(--font-mono);
  font-size: var(--text-md);
  font-weight: 600;
  color: var(--text-primary);
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);
  padding: var(--space-1) var(--space-3);
}

.formula__var--computed {
  color: var(--status-good-text);
  border-color: var(--status-good-border);
  background-color: var(--status-good-bg);
}

.formula__var-label {
  font-family: var(--font-body);
  font-size: 10px;
  color: var(--text-muted);
  letter-spacing: 0.02em;
  font-weight: 400;
}

.formula__op {
  font-size: var(--text-lg);
  color: var(--text-muted);
  font-weight: 300;
  flex-shrink: 0;
}

.formula__equals {
  font-size: var(--text-lg);
  color: var(--text-muted);
  flex-shrink: 0;
}

/* Дробь */
.formula__fraction {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
}

.formula__numerator,
.formula__denominator {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-primary);
  padding: 0 var(--space-2);
}

.formula__fraction-line {
  width: 100%;
  height: 1px;
  background-color: var(--text-primary);
  margin: 2px 0;
}

/* Результат формулы (подсчитанное значение) */
.formula-result {
  display: flex;
  align-items: baseline;
  gap: var(--space-3);
  margin-top: var(--space-3);
  padding-top: var(--space-3);
  border-top: 1px solid var(--border-default);
}

.formula-result__label {
  font-size: var(--text-xs);
  color: var(--text-muted);
  letter-spacing: var(--tracking-wide);
  text-transform: uppercase;
  font-weight: 500;
}

.formula-result__value {
  font-family: var(--font-mono);
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--text-primary);
}
```

**HTML-пример:**
```html
<!-- LTV = ARPU x Lifetime -->
<div class="formula-block">
  <div class="formula-block__label">Формула LTV</div>
  <div class="formula">
    <div class="formula__term">
      <span class="formula__var formula__var--computed">LTV</span>
      <span class="formula__var-label">результат</span>
    </div>
    <span class="formula__equals">=</span>
    <div class="formula__term">
      <span class="formula__var">ARPU</span>
      <span class="formula__var-label">ср. выручка/клиент</span>
    </div>
    <span class="formula__op">&times;</span>
    <div class="formula__term">
      <span class="formula__var">Lifetime</span>
      <span class="formula__var-label">срок жизни (мес)</span>
    </div>
  </div>
  <div class="formula-result">
    <span class="formula-result__label">При ваших данных</span>
    <span class="formula-result__value">13 500 ₽</span>
  </div>
</div>

<!-- CAC = Spend / Customers (дробь) -->
<div class="formula-block">
  <div class="formula-block__label">Формула CAC</div>
  <div class="formula">
    <div class="formula__term">
      <span class="formula__var formula__var--computed">CAC</span>
      <span class="formula__var-label">результат</span>
    </div>
    <span class="formula__equals">=</span>
    <div class="formula__fraction">
      <span class="formula__numerator">Маркетинговые расходы</span>
      <div class="formula__fraction-line"></div>
      <span class="formula__denominator">Число новых клиентов</span>
    </div>
  </div>
  <div class="formula-result">
    <span class="formula-result__label">При ваших данных</span>
    <span class="formula-result__value">4 200 ₽</span>
  </div>
</div>
```

---

## 7. JavaScript (Theme / Utils)

> Тёмная тема не требуется. Минимальный JS для интерактивности.

```javascript
// Слайдеры — обновление значения
document.querySelectorAll('.score-slider').forEach(slider => {
  const valueEl = document.getElementById(slider.id + '-val');
  if (valueEl) {
    slider.addEventListener('input', () => {
      valueEl.textContent = slider.value;
    });
  }
});

// Разворачиваемые подсказки
document.querySelectorAll('.hint-toggle').forEach(btn => {
  btn.addEventListener('click', () => {
    const box = btn.nextElementSibling;
    const isHidden = box.hidden;
    box.hidden = !isHidden;
    btn.setAttribute('aria-expanded', String(isHidden));
  });
});

// Добавление строки в таблицу
function addTableRow(tableBody, template) {
  const row = template.content.cloneNode(true);
  tableBody.appendChild(row);
}
```

---

## 8. Полный HTML-шаблон (skeleton)

```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Бизнес-калькулятор — Воркшоп</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

  <style>
    /* --- Вставить всё содержимое разделов 3–6 сюда --- */
  </style>
</head>
<body>

  <!-- Прогресс-навигация -->
  <nav class="progress-nav" role="navigation" aria-label="Прогресс">
    <div class="progress-nav__inner">
      <div class="progress-nav__meta">
        <span class="progress-nav__title">Бизнес-калькулятор</span>
        <span class="progress-nav__counter" id="step-counter">Шаг 1 из 8</span>
      </div>
      <div class="progress-track" id="progress-track" role="progressbar" aria-valuenow="1" aria-valuemin="1" aria-valuemax="8">
        <!-- 8 сегментов генерируются JS -->
      </div>
    </div>
  </nav>

  <!-- Основной контент -->
  <main class="page-wrapper">
    <div class="container">

      <!-- Шаг (пример шага 1) -->
      <div class="step" id="step-1" data-step="1">
        <header class="step-header">
          <div class="step-header__eyebrow">
            <span class="step-header__number">Шаг 01 / 08</span>
            <span class="step-header__badge">Идея и рынок</span>
          </div>
          <h1 class="step-header__title">Что вы строите и для кого</h1>
          <p class="step-header__description">
            Опишите продукт и целевой рынок. Эти данные лягут в основу
            всех последующих расчётов.
          </p>
        </header>

        <!-- Содержимое шага -->
        <div class="section">
          <!-- поля, карточки, метрики -->
        </div>

        <!-- Навигация -->
        <div class="btn-group btn-group--between">
          <button class="btn btn--ghost" type="button" id="btn-back" disabled>
            <span class="btn-arrow btn-arrow--left">&#8592;</span>
            Назад
          </button>
          <button class="btn btn--primary" type="button" id="btn-next">
            Продолжить
            <span class="btn-arrow btn-arrow--right">&#8594;</span>
          </button>
        </div>
      </div>

    </div>
  </main>

  <script>
    // Инициализация прогресс-трека
    const track = document.getElementById('progress-track');
    for (let i = 1; i <= 8; i++) {
      const seg = document.createElement('div');
      seg.className = 'progress-track__step' + (i === 1 ? ' progress-track__step--active' : '');
      seg.dataset.step = i;
      track.appendChild(seg);
    }

    // Вставить JS из раздела 7 здесь
  </script>
</body>
</html>
```

---

## 9. Быстрая справка по классам

| Компонент | Базовый класс | Модификаторы |
|-----------|--------------|--------------|
| Прогресс | `.progress-track__step` | `--done`, `--active` |
| Заголовок шага | `.step-header` | — |
| Поле ввода | `.input` | `--number`, `--with-prefix`, `--with-suffix` |
| Поле-обёртка | `.field` | `--error`, `--success` |
| Карточка | `.card` | `--flat`, `--inset` |
| Метрика | `.metric` | `--sm` |
| Статус | `.metric__status` | `--good`, `--warn`, `--bad`, `--neutral` |
| Кнопка | `.btn` | `--primary`, `--secondary`, `--ghost`, `--sm`, `--lg` |
| Вердикт | `.verdict` | `--strong`, `--moderate`, `--weak` |
| Формула | `.formula-block` | — |
| Lean Canvas | `.lean-canvas` | — |

---

*DESIGN.md — Бизнес-калькулятор. Версия 1.0. Все CSS готовы к копированию в index.html.*
