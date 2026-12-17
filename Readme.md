# App1: Ext JS 5 MVVM Starter

A learning project from 2016 that explores Sencha Ext JS 5's MVVM architecture (models, stores, view models and view controllers) with a login flow and a data grid.

![JavaScript](https://img.shields.io/badge/JavaScript-ES5-F7DF1E?logo=javascript&logoColor=black)
![Ext JS](https://img.shields.io/badge/Sencha%20Ext%20JS-5.0-86BC40?logo=sencha&logoColor=white)

## Overview

App1 was generated with Sencha Cmd (6.1) for Ext JS 5.0.1 and then extended by hand to learn how Ext JS separates data, view logic and presentation. As the commit message says, it is an exploration: the model, store, view model, view controller and views exist, and binding them together was still in progress.

## Features

- **Login window** (`view/login`): an `Ext.window.Window` with a validated form. On login, a flag is stored in `localStorage` so the main view loads straight away next time
- **Main viewport** (`view/main`): border layout with a collapsible west panel, a tab panel and an inline-data grid, wired to `MainController` / `MainModel`
- **Data layer**: `itemModel` (id, name, class, address, phone, marks) and `itemStore`, which loads student records over an AJAX proxy from a local PHP (CodeIgniter) JSON endpoint
- **Item selector** (`view/itemSel`): an experiment with the `Ext.ux.form.ItemSelector` dual-list component
- Neptune theme, with Sass sources under `sass/`

## Tech Stack

| Area | Technology |
|---|---|
| UI framework | Sencha Ext JS 5.0.1 (Neptune theme) |
| Architecture | MVVM: Model, Store, ViewModel, ViewController |
| Tooling | Sencha Cmd 6.1, Sass / Compass |
| Data source | JSON over AJAX (local CodeIgniter service) |

## Project Structure

```
app.js                     application entry (Ext.application)
app/
├── Application.js         launch logic: login window vs. main view
├── model/itemModel.js     student record model
├── store/itemStore.js     AJAX-backed store
└── view/
    ├── login/             Login window + LoginController
    ├── main/              Main viewport + MainController + MainModel
    └── itemSel/           ItemSelector experiment
sass/                      theme variables and styles
.sencha/                   Sencha Cmd build scripts (generated)
```

## Getting Started

You need the Ext JS 5 SDK and Sencha Cmd. The framework itself is not in this repository.

```bash
# from a Sencha workspace that contains the Ext JS 5 SDK
sencha app watch      # dev server with live rebuild (default http://localhost:1841)
sencha app build      # production build into build/
```

The grid store expects a JSON service at `http://localhost/CI4/index.php/Student/service_students` that returns `{ "students": [...] }`. Change the URL in `app/store/itemStore.js` to point at your own service.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
