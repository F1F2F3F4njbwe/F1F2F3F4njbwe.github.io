# Keitaro Stats Bot — Logo & Brand Guide

## 🎨 Новый бренд

Полностью переработанный логотип с нуля в стиле современного B2B SaaS.

## 📦 Файлы логотипа

### Icon-only (для Telegram аватара, favicon)
- `logo-icon.svg` — основной вариант (синий фон)
- `logo-icon-light.svg` — для светлых фонов
- `favicon.svg` — оптимизирован для 32×32px

### Full logo (icon + текст)
- `logo-full.svg` — для светлых фонов (темный текст)
- `logo-full-light.svg` — для темных фонов (белый текст)

## 🎯 Концепция

**Иконка:**
- Скругленный квадрат (Telegram-inspired)
- Восходящая аналитическая линия (жирная, уверенная)
- Сигнальный пульс (real-time индикатор)
- Золотая точка алерта (выделяется)

**Типографика:**
- Шрифт: Inter (bold/semi-bold)
- KEITARO: 800 weight, -0.5px letter-spacing
- STATS BOT: 600 weight, 0.3px letter-spacing
- Чувствуется как SaaS, не как банк

## 🎨 Цвета

- **Primary:** Telegram Blue `#3390EC`
- **Background:** White
- **Alert:** Gold `#FFD700`
- **Text (dark):** `#1a1a1a`
- **Text (light):** `#666666`

## 📐 Использование

### В компонентах

```tsx
// Full logo для header/footer
<Logo type="full" variant="default" width={200} height={48} />

// Icon-only для аватара
<Logo type="icon" variant="default" width={64} height={64} />
```

### Варианты

- `variant="default"` — для светлых фонов (темный текст)
- `variant="light"` — для темных фонов (белый текст)
- `type="full"` — полный логотип (icon + текст)
- `type="icon"` — только иконка

## ✅ Validation Checklist

- ✅ Распознаваемый на маленьком размере (32×32px)
- ✅ Хорошо выглядит в Telegram
- ✅ Хорошо выглядит в header сайта
- ✅ Премиум вид, не шаблонный
- ✅ Чистый, современный, агрессивно-минималистичный
- ✅ Telegram white + blue палитра
- ✅ Нет общих корпоративных иконок
- ✅ Нет случайных графиков
- ✅ Нет тонких шрифтов
- ✅ Нет перегруженных градиентов

## 📱 Telegram Avatar

Используйте `logo-icon.svg` для аватара бота в Telegram (512×512px рекомендуется, но SVG масштабируется идеально).

