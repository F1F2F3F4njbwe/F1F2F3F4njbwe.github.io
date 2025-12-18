# Keitaro Stats Bot Landing Page

Одностраничный лендинг для Telegram-бота Keitaro Stats Bot. Создан на Next.js 14 (App Router) с TailwindCSS в стиле Telegram (белый + голубой).

## 🚀 Быстрый старт

### Установка зависимостей

```bash
npm install
```

### Запуск в режиме разработки

```bash
npm run dev
```

Откройте [http://localhost:3000](http://localhost:3000) в браузере.

### Сборка для продакшена

```bash
npm run build
npm start
```

## 📦 Деплой на Vercel

### Вариант 1: Через GitHub

1. Загрузите код в GitHub репозиторий
2. Перейдите на [vercel.com](https://vercel.com)
3. Нажмите "New Project"
4. Импортируйте ваш репозиторий
5. Vercel автоматически определит Next.js и настроит проект
6. Нажмите "Deploy"

### Вариант 2: Через Vercel CLI

```bash
# Установите Vercel CLI (если еще не установлен)
npm i -g vercel

# Войдите в аккаунт
vercel login

# Задеплойте проект
vercel

# Для продакшена
vercel --prod
```

## 🎨 Особенности

- **Next.js 14** с App Router
- **TailwindCSS** для стилизации
- **Framer Motion** для легких анимаций
- **Lucide React** для иконок
- **i18n** поддержка (RU/EN) с сохранением в localStorage
- **SEO оптимизация** с мета-тегами
- **Адаптивный дизайн** для всех устройств
- **Telegram стиль**: белый фон + голубые акценты

## 📁 Структура проекта

```
├── app/
│   ├── layout.tsx          # Корневой layout с мета-тегами
│   ├── page.tsx            # Главная страница
│   └── globals.css         # Глобальные стили
├── components/
│   ├── Hero.tsx            # Первый экран
│   ├── SocialProof.tsx     # Социальное доказательство
│   ├── Features.tsx        # Функции продукта
│   ├── HowItWorks.tsx      # Как это работает
│   ├── Screens.tsx         # Демо экраны
│   ├── Pricing.tsx         # Ценообразование
│   ├── FAQ.tsx             # Часто задаваемые вопросы
│   ├── FinalCTA.tsx        # Финальный призыв к действию
│   ├── Footer.tsx          # Футер
│   └── LanguageSwitcher.tsx # Переключатель языка
└── lib/
    └── i18n.ts             # Переводы (RU/EN)
```

## 🎯 Основные секции

1. **Hero** — главный экран с CTA
2. **Social Proof** — бейджи и теги
3. **Features** — 6 карточек с функциями
4. **How it Works** — 3 шага подключения
5. **Screens** — примеры сообщений бота
6. **Pricing** — тарифы (Free/Pro)
7. **FAQ** — 5 вопросов с аккордеоном
8. **Final CTA** — финальный призыв
9. **Footer** — футер с ссылкой

## 🔗 Ссылки

Все CTA кнопки ведут на: `https://t.me/KeitaroStatsBot`

## 📸 OG Image

Для правильной работы Open Graph мета-тегов добавьте изображение `og-image.png` (1200x630px) в папку `public/`. Это изображение будет использоваться при шаринге в социальных сетях.

## 🛠 Технологии

- **Next.js 14.0.4**
- **React 18.2.0**
- **TypeScript 5.3.3**
- **TailwindCSS 3.3.6**
- **Framer Motion 10.16.16**
- **Lucide React 0.294.0**

## 📝 Лицензия

Проект создан для Keitaro Stats Bot.

