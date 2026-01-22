# SoloProger - Enterprise Web Development Platform

[![Next.js](https://img.shields.io/badge/Next.js-15.0.0-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3.0-38B2AC)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue)](https://docker.com/)
[![GitLab CI](https://img.shields.io/badge/GitLab_CI-CD-orange)](https://gitlab.com/)
[![Live](https://img.shields.io/badge/Live-soloproger.ru-green)](https://soloproger.ru/)

🚀 **ПРОДАКШЕН ГОТОВ!** Сайт развернут и работает на [soloproger.ru](https://soloproger.ru)

Профессиональная платформа для создания сайтов и SEO продвижения. Enterprise-level архитектура с современными технологиями, CI/CD автоматизацией и Docker контейнеризацией.

## � Скриншоты

### 🏠 Главная страница сайта
![Главная страница](titul1.png)
*Современный landing page с адаптивным дизайном и SEO оптимизацией*

### ⚙️ Админ-панель управления контентом
![Админ-панель](titul2.png)
*Интуитивная CMS система для управления сайтом без кода*

## �🚀 Ключевые возможности

### Производительность & SEO
- ⚡ **Core Web Vitals** оптимизация
- 🔍 **SEO-first** подход с 80+ ключевыми словами
- 📱 **PWA** с offline функциональностью
- 🗺️ **Динамический sitemap** с автоматическими обновлениями

### Разработка & Качество
- 🧪 **Unit & Integration тестирование** (Jest + RTL)
- 📚 **Storybook** для компонентов
- 🎯 **TypeScript** strict mode
- 🔒 **Enterprise безопасность** (CSP, rate limiting)

### Аналитика & Оптимизация
- 📊 **Advanced tracking** (Google Analytics 4 + Yandex Metrika)
- 🎛️ **A/B тестирование** инфраструктура
- 📈 **Conversion analytics** с user journey mapping
- 🔄 **Feature flags** для постепенного rollout

## 🛠️ Технологии

- **Frontend:** Next.js 15, React 18, TypeScript
- **Styling:** Tailwind CSS, Framer Motion
- **Testing:** Jest, React Testing Library, Playwright
- **SEO:** Schema.org, Open Graph, Twitter Cards
- **PWA:** Service Worker, Web App Manifest
- **Analytics:** Google Analytics 4, Yandex Metrika

## 🚀 Быстрый старт

```bash
# Установка зависимостей
npm install

# Запуск в режиме разработки
npm run dev

# Сборка для продакшена
npm run build

# Запуск продакшен версии
npm start
```

## 🧪 Тестирование

```bash
# Запуск всех тестов
npm test

# Тесты с покрытием
npm run test:coverage

# E2E тестирование
npx playwright test
```

## 📚 Storybook

```bash
# Запуск Storybook
npm run storybook

# Сборка Storybook
npm run build-storybook
```

## 🔍 SEO & Индексирование

### Автоматическое обновление sitemap

```bash
# Ежедневное обновление sitemap и уведомление поисковиков
npm run update-sitemap
```

### Настройка cron job (Linux/Mac)

```bash
# Добавьте в crontab для ежедневного выполнения в 3:00
0 3 * * * cd /path/to/project && npm run update-sitemap
```

### Настройка Windows Task Scheduler

```powershell
# Создайте задачу с командой:
npm run update-sitemap
# Запуск ежедневно в 3:00
```

## 📊 Аналитика

### Ключевые метрики отслеживания:
- Page views и user sessions
- Conversion rates по формам
- Time on page и scroll depth
- A/B тест эксперименты
- Error tracking и performance

### Доступ к аналитике:
- Google Analytics 4: `GA_MEASUREMENT_ID`
- Yandex Metrika: `YANDEX_METRIKA_ID`

## 🔒 Безопасность

### Защита от:
- XSS атак (Content Security Policy)
- SQL injection (input sanitization)
- Rate limiting (100 req/min для API)
- Clickjacking (X-Frame-Options)
- MIME sniffing (X-Content-Type-Options)

### Мониторинг безопасности:
- Suspicious request detection
- Error boundary для React
- Security headers validation

## 🎨 Дизайн система

### Компоненты:
- Атомарная архитектура
- Consistent spacing (Tailwind scale)
- Responsive breakpoints
- Dark/Light mode support

### Цветовая палитра:
- Primary: `accent` (blue-600)
- Secondary: `secondary` (gray-600)
- Success: `green-500`
- Error: `red-500`

## 📱 PWA возможности

- Offline-first подход
- Background sync для форм
- Push notifications
- App shortcuts
- Install prompts

```

### Feature Flags

Управление фичами через `lib/featureFlags.ts`:
- `new-blog-section` - Включение блога
- `advanced-search` - Расширенный поиск
- `error-boundary` - Error handling
- `pwa-features` - PWA функциональность

## 🚀 Деплой

### ✅ ПРОДАКШЕН РАЗВЕРТЫВАНИЕ (ГОТОВО)

Сайт уже развернут и работает на **Yandex Cloud** с полным CI/CD!

**🌐 Доступ:**
- **Домен:** [soloproger.ru](https://soloproger.ru)
- **Статус:** ✅ Работает

### 🔄 Автоматический CI/CD

Проект использует **GitLab CI/CD** для автоматического развертывания:

```bash
# При пуше в main ветку:
git add .
git commit -m "New feature"
git push origin main

# Автоматически происходит:
# 1. Тестирование кода
# 2. Сборка Next.js приложения
# 3. Docker сборка
# 4. Деплой на сервер через SSH
# 5. Перезапуск контейнеров
```

### 🐳 Docker развертывание

```bash
# Локальная разработка
docker-compose up -d

# Продакшен сборка
docker-compose -f docker-compose.yml up -d
```

### ☁️ Yandex Cloud инфраструктура

- **ВМ:** Ubuntu 22.04 LTS
- **Docker:** Container runtime
- **Nginx:** Reverse proxy на порту 80
- **SSL:** Let's Encrypt сертификаты
- **Firewall:** UFW с ограниченными портами

### 📊 Мониторинг

- **Docker logs:** `docker-compose logs -f`
- **Nginx logs:** `sudo tail -f /var/log/nginx/access.log`
- **System monitoring:** `htop` и `df -h`

## 📈 Производительность

### Core Web Vitals цели:
- **LCP** < 2.5s
- **FID** < 100ms
- **CLS** < 0.1

### Оптимизации:
- Next.js Image optimization
- Code splitting
- Lazy loading
- Service Worker caching
- CDN для статических файлов

## 🤝 Вклад в проект

1. Fork проект
2. Создайте feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit изменения (`git commit -m 'Add some AmazingFeature'`)
4. Push в branch (`git push origin feature/AmazingFeature`)
5. Откройте Pull Request


## 📞 Контакты

**SoloProger** - Профессиональная веб-разработка и SEO

- Сайт: [soloproger.ru](https://soloproger.ru)

---

