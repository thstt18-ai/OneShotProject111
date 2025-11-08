# TaskPay Browser Automation - Compressed

## Overview

This project, "TaskPay Browser Automation," is a robust, real-time system designed for automating task execution on TaskPay.ru. It leverages browser-based automation to perform tasks, aiming for passive income generation. The system incorporates advanced anti-detection techniques, human behavior emulation, and a sophisticated Telegram bot for control and live monitoring. Key capabilities include real task execution, worker management via Telegram, live WebSocket logs, and flexible operation with or without pre-configured accounts. The overarching vision is to provide an autonomous earning solution with a focus on stealth, efficiency, and scalability.

## Recent Changes (November 07, 2025)

**✅ Emergency Production Fix v7.0 - Phase 0-3 (Completed):**

**Phase 0 - Critical Fixes:**
- ✅ Redis Fallback работает корректно (Error 111 ожидаемая - Redis опционален)
- ✅ verify_master_key в web_dashboard.py корректно обрабатывает типы
- ✅ Callback timeout обработка: проверка timestamp < 55 секунд ПЕРЕД answer()

**Phase 1 - TaskPay Integration:**
- ✅ TaskPayRealClient уже интегрирован в orchestrator (строки 162-189)
- ✅ Добавлен метод `get_real_balance()` в orchestrator для получения реального баланса
- ✅ Auto-login при production режиме (TASKPAY_DEMO_MODE=false)

**Phase 2 - Callback Registry:**
- ✅ CallbackRegistry существует в двух местах: keyboards.py (основной) и callback_registry.py (альтернативный)
- ✅ Все callback handlers используют существующий registry
- ✅ 21+ обработчиков кнопок зарегистрированы

**Phase 3 - System Testing:**
- ✅ Workflow перезапущен и работает стабильно
- ✅ Telegram Bot (@zvezdytop_bot) активен и отвечает
- ✅ Web Dashboard доступен: https://workspace.gcgdiqiwrx.repl.co
- ✅ MASTER_KEY: J1mbHCIqYOVZm1AxHtHG8gCy0c-8WmOI0iON3C2nWoQ=
- ✅ WorkerManager инициализирован с 1 аккаунтом
- ✅ Демо-данные генерируются корректно (баланс, earnings, tasks)

**✅ Worker Management System:**
- Created `core/worker_manager.py` - централизованная система управления браузерными воркерами
- Реализован реальный запуск/остановка воркеров с интеграцией stealth_browser.py
- Добавлена обработка состояний воркеров (starting, running, stopping, error)
- Исправлена критическая ошибка с флагом `_running` при запуске отдельных воркеров

**✅ Redis Configuration for Replit:**
- Изменен URL Redis на `redis://0.0.0.0:6379` для корректной работы в Replit
- Добавлены методы в `RedisQueue`: `log()`, `llen()`, `exists()`, `increment_metric()`
- Реализован fallback-механизм при недоступности Redis (КРИТИЧЕСКИ ВАЖНО для Replit)

**✅ Telegram Bot Improvements:**
- Добавлена обработка callback timeout ("query is too old") в `callback_handlers.py`
- Интегрирован WorkerManager с bot_main.py для управления воркерами через кнопки
- Улучшен feedback при запуске/остановке воркеров

**✅ Web Dashboard API:**
- Добавлены endpoints: `/api/workers/control`, `/api/workers/status`, `/api/logs/stream`
- Интегрирован WorkerManager для реального управления воркерами через веб-панель
- Исправлен TypeError с проверкой типа MASTER_KEY
- Убрано логирование полного ключа (только первые 10 символов)

**✅ Main Integration:**
- Обновлен `main_real.py` для создания и передачи WorkerManager в bot и dashboard
- Обеспечена единая точка управления воркерами во всей системе

## User Preferences

- **Communication Style:** I prefer clear and concise explanations. Avoid overly technical jargon where simpler terms suffice.
- **Workflow:** I prefer an iterative development approach.
- **Interaction:** Ask before making major architectural changes or significant code refactors.
- **Monitoring:** I value real-time feedback and monitoring capabilities.
- **Reliability:** The system should prioritize stability and error handling to ensure continuous operation.
- **Security:** Security is paramount, especially concerning API keys and financial transactions.
- **No changes to `main_v6.py`, `main.py`, `demo.py`**: These files are considered entry points and should not be modified.
- **Do not make changes to the folder `telegram/web_panel`**: This folder contains the web dashboard UI, which is managed separately.

## System Architecture

The system is built around a browser-based automation core, designed to emulate human interaction and bypass anti-bot mechanisms.

**UI/UX Decisions:**
- **Telegram Web App Dashboard:** Provides an integrated, real-time web panel within Telegram for monitoring and control. This includes live metrics and interactive elements.
- **Button-based Telegram UI:** The primary control interface is a user-friendly, button-driven Telegram bot, eliminating the need for command-line inputs.
- **Color Schemes/Templates:** The web dashboard utilizes `Chart.js` for data visualization, implying a clean, functional aesthetic for metrics.

**Technical Implementations:**
- **Browser Automation Layer:** Utilizes Stealth Playwright with anti-bot protection (`stealth_browser.py`), session management (`auth_manager.py`), and human behavior emulation (`human_emulator.py`).
- **Platform Integration:** Dedicated modules for parsing and executing tasks on TaskPay (`taskpay_scraper.py`, `taskpay_executor.py`).
- **Worker System:** Autonomous browser workers (`browser_worker.py`) and a 7-day account warmup agent (`warmup_agent.py`).
- **Telegram Integration:** A comprehensive Telegram bot (`bot_main.py`) with Web App support (`web_dashboard.py`), inline button handlers (`inline_handler.py`), and a FastAPI backend for the dashboard.
- **Monitoring & Safety:** Includes a ban detection system (`ban_guardian.py`), automatic screenshot logging (`screenshot_logger.py`), and an emergency stop mechanism (`emergency_stop.py`).
- **Configuration:** Settings are managed through external configuration files (e.g., `warmup_schedule.json`, `human_profiles.json`).
- **Distributed Task Processing:** Leverages Redis for a distributed task queue with workers.
- **Checkpoint & Recovery:** An SQLite-based system ensures automatic recovery from failures.
- **Asynchronous Architecture:** Extensive use of `asyncio` for non-blocking operations and improved performance.

**Feature Specifications:**
- **Real Task Execution:** Browser directly interacts with the platform to perform tasks.
- **Worker Control:** Start/Stop functionality for workers directly from the Telegram bot.
- **Live Monitoring:** Real-time log updates and metrics via WebSocket.
- **Stealth Mode:** Advanced anti-bot measures including anti-fingerprinting.
- **Smart Warmup:** Gradual increase of account activity to prevent bans.
- **Security Hardening:** Encrypted secrets, rate limiting, audit logging, and 2FA support.
- **AI-Powered Modules (from v6.0 and below, preserved as part of the architecture decision):** Content generation (Gemini API), uniqueness checking, ML-optimization for strategy, income prediction, and multi-account rotation.

**System Design Choices:**
- **100% Browser-Based:** No direct API calls, solely relying on browser interaction.
- **Modular Architecture:** Clear separation of concerns into distinct modules for automation, platform integration, Telegram, monitoring, and configuration.
- **Containerization:** Designed to be Docker-ready for easy deployment.
- **Production-Ready Features:** Emphasis on security, stability, monitoring (Prometheus), and deployment scripts for a production environment.
- **Graceful Degradation:** System can operate in various modes (e.g., demo mode without API keys, configuration mode without accounts) to ensure resilience.

## External Dependencies

- **Python 3.11+**
- **Playwright:** For browser automation and anti-detection capabilities.
- **Telegram Bot API (aiogram):** For bot functionality and Web App integration.
- **FastAPI:** For the backend of the Telegram Web App dashboard.
- **Redis:** For the distributed task queue.
- **Google Generative AI (Gemini API):** For AI-powered content generation.
- **SQLite:** For checkpoint and recovery mechanisms.
- **Requests:** HTTP client.
- **PyYAML:** For configuration file parsing.
- **Pandas, NumPy, Scikit-learn:** For ML analytics (if ML modules are active).
- **Chart.js:** For data visualization in the web dashboard.
- **Prometheus:** For metrics collection and monitoring.
- **`tronpy`, `tonpy` (optional):** For real cryptocurrency operations.