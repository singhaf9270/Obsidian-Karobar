<div align="center">

# Karobar — کاروبار

**A Things-inspired task and project manager built natively for Obsidian.**  
**مدیریت وظایف و پروژه‌ها با الهام از Things، مستقیماً در محیط Obsidian.**

[![Version](https://img.shields.io/badge/version-1.0.0-6366f1)](https://github.com/singhaf9270/Obsidian-Karobar)
[![Obsidian](https://img.shields.io/badge/Obsidian-plugin-7c3aed)](https://obsidian.md/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## Overview

Karobar is a bilingual (Persian and English) task, project, and area manager for Obsidian. It combines a Things-inspired workflow with Markdown-based local storage, a Jalali/Gregorian calendar, recurring tasks, and a customizable dashboard.

Karobar keeps your planning inside your vault. Tasks, projects, and areas are stored as Markdown files rather than in a remote service or a separate database.

## ویژگی‌ها

- **مدیریت وظایف:** ایجاد، ویرایش، تکمیل، حذف و بایگانی وظایف
- **فهرست‌های کاری:** Inbox، Today، Upcoming، Anytime، Someday و Logbook
- **پروژه‌ها و حوزه‌ها:** دسته‌بندی وظایف در پروژه‌ها و حوزه‌های کاری
- **تقویم شمسی و میلادی:** انتخاب نوع تقویم و قالب تاریخ
- **وظایف تکرارشونده:** تکرار روزانه، هفتگی، ماهانه، سالانه، روزهای مشخص هفته، بازه‌ای و پس از تکمیل
- **اولویت‌بندی:** تعیین اولویت کم، متوسط و زیاد
- **چک‌لیست:** افزودن زیرکار به وظایف
- **جست‌وجوی سریع:** پیدا کردن و رفتن به وظیفه، پروژه، حوزه یا برچسب
- **نمایش پیشرفت:** آمار تکمیل وظایف، روند روزانه و پیشرفت پروژه‌ها
- **شخصی‌سازی:** رنگ‌بندی بخش‌های نوار کناری و امکان نمایش یا پنهان‌کردن بخش‌ها
- **رابط دوزبانه:** پشتیبانی از فارسی راست‌به‌چپ و انگلیسی چپ‌به‌راست
- **طراحی واکنش‌گرا:** پشتیبانی از محیط دسکتاپ و موبایل
- **ذخیره‌سازی محلی:** نگهداری اطلاعات در فایل‌های Markdown داخل Vault
- **تایپ صوتی با Avak:** با نصب افزونه آواک، کنار فیلدهای متنی کاروبار دکمه میکروفون ظاهر می‌شود و می‌توانید عنوان وظایف، توضیحات، برچسب‌ها و اطلاعات پروژه‌ها را با صدا وارد کنید.

## Features

### Task management
- Create, edit, complete, archive, and delete tasks.
- Set start dates, scheduled dates, deadlines, priorities, notes, tags, and estimated duration.
- Add checklists and subtasks.
- Assign tasks to projects and areas.
- Use inline task cards or the task editor modal.

### Workflow and organization
- **Inbox** for capturing new tasks.
- **Today** for tasks scheduled for today.
- **Upcoming** for future tasks.
- **Anytime** for tasks without a fixed schedule.
- **Someday** for tasks you may want to do later.
- **Logbook** for completed work.
- Organize work with projects, areas, headings, and tags.

### Recurring tasks
Karobar supports daily, weekly, monthly, and yearly recurrence, selected weekdays, custom day intervals, and recurrence after completion.

### Calendar and language
- Choose between Jalali and Gregorian calendars.
- Use the Persian or English interface.
- The interface direction changes automatically with the selected language.

### Projects and progress
- Track project status: Not Started, In Progress, On Hold, Completed, or Archived.
- View project progress and circular progress indicators.
- Filter projects by status and areas.
- Review task statistics, completion rates, workload estimates, and daily trends.

### Customization
- Choose where the navigation sidebar appears.
- Customize sidebar section colors.
- Show or hide individual sections, projects, and areas.
- Enable or disable animations and inline task expansion.
- Choose default task priority and configure the folders used by Karobar.

## Installation

### Community Plugins
1. Open **Settings → Community plugins** in Obsidian.
2. Select **Browse** and search for **Karobar**.
3. Install the plugin and enable it.

### Manual installation
1. Download the latest release files from the [GitHub Releases](https://github.com/singhaf9270/Obsidian-Karobar/releases) page.
2. Create a folder named `karobar` inside your vault's `.obsidian/plugins/` directory.
3. Copy `main.js`, `manifest.json`, and `styles.css` into that folder.
4. Reload Obsidian and enable **Karobar** from Community plugins.

## Voice typing with Avak

Karobar can integrate with [Avak](https://github.com/singhaf9270/Obsidian--Avak) for offline voice typing. When both plugins are installed and enabled, microphone buttons appear automatically beside supported text fields in Karobar, including task titles, notes, tags, project and area details, quick entry, and search.

No code changes or manual setup are required in Karobar. You can enable or disable this integration in **Settings → Karobar → Avak voice typing**. Avak must expose public API version 3 or later. Voice typing is optional; Karobar works normally when Avak is not installed.

## تایپ صوتی با آواک

کاروبار از افزونه [Avak](https://github.com/singhaf9270/Obsidian--Avak) برای تایپ صوتی آفلاین پشتیبانی می‌کند. با نصب و فعال‌بودن هر دو افزونه، دکمه میکروفون به‌صورت خودکار کنار فیلدهای متنی پشتیبانی‌شده در کاروبار نمایش داده می‌شود؛ از جمله عنوان وظایف، توضیحات، برچسب‌ها، اطلاعات پروژه و حوزه، ثبت سریع و جست‌وجو.

برای استفاده از این قابلیت به تغییر کد یا تنظیمات دستی نیاز ندارید. می‌توانید آن را از مسیر **تنظیمات ← کاروبار ← تایپ صوتی با آواک** فعال یا غیرفعال کنید. آواک باید API عمومی نسخه ۳ یا بالاتر را ارائه کند. نصب آواک اختیاری است و کاروبار بدون آن نیز مانند قبل کار می‌کند.

## Getting started

1. Enable Karobar from Obsidian's Community plugins settings.
2. Open the Karobar dashboard from the plugin view.
3. Create a task in Inbox or use Quick Entry.
4. Add dates, priorities, notes, tags, checklists, projects, or areas as needed.
5. Adjust the calendar, language, sidebar, and storage folders in **Settings → Karobar**.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Quick Entry | `Ctrl/Cmd + Shift + T` |
| Quick Find | `Ctrl/Cmd + Shift + K` |

Shortcuts can be customized from **Settings → Hotkeys** in Obsidian.

## Storage

Karobar stores its information as Markdown files in your vault. By default, it uses a `Karobar` folder with separate subfolders for tasks, projects, and areas. You can change these folder names in the plugin settings.

Because the data is stored locally in your vault, it remains part of your Obsidian files and can be accessed with other Markdown-compatible tools.

## Privacy

- Karobar is designed for local, vault-based task management.
- Your task and project content is stored in your vault as Markdown.
- The plugin does not require an account or a Karobar cloud service.

## Compatibility

- Requires Obsidian **1.5.0** or later.
- Supports desktop and mobile Obsidian.

## Support and community

If you find Karobar useful, you can support its continued development and follow more Obsidian tutorials through these channels:

- [Telegram — @obsidiantut](https://t.me/obsidiantut)
- [Bale — @obsidiantut](https://ble.ir/obsidiantut)
- [YouTube — @obsidiantut](https://youtube.com/@obsidiantut)

### Support the developer

If you would like to support the development of Karobar and other free Obsidian tools, you can contribute through [Reymit](https://ble.ir/obsidiandonate/).

**Developer:** [Saeed Ghobadi](https://github.com/saeedghobadi)

---

## مجوز

این پروژه تحت مجوز MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.

<p align="center">

ساخته‌شده با ❤️ برای جامعهٔ Obsidian فارسی

**آموزش کاربردی ابسیدین — @obsidiantut**

</p>
