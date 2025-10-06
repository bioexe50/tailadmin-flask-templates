# TailAdmin v2 Templates

Templates e componenti basati su [TailAdmin](https://tailadmin.com/) per applicazioni Flask/Jinja2.

## Struttura

```
.
├── templates/
│   ├── admin_base.html   # Layout base con header, sidebar e footer
│   └── dashboard.html    # Dashboard con KPI cards e grafici
├── static/
│   ├── css/
│   │   ├── tailadmin.css        # CSS compilato TailAdmin
│   │   └── tailadmin-custom.css # Personalizzazioni custom
│   └── js/
│       ├── alpine.min.js   # Alpine.js per interattività
│       └── tailadmin.js    # Script TailAdmin
└── components/           # Riferimenti componenti disponibili
```

## Caratteristiche Header

Il layout header è strutturato a **due colonne**:

### Colonna Sinistra
- **Hamburger button** - Toggle sidebar (responsive)
- **Search bar** - Ricerca globale con shortcut ⌘K
  - Larghezza fissa: `w-full xl:w-[430px]`
  - Altezza: `h-11`
  - Icona search: `20x20` posizionata `left-4`

### Colonna Destra
- **Notification bell** - Campanello notifiche con badge
  - Dimensione: `h-10 w-10`
  - Icona: `18x18`
- **Dark mode toggle** - Switcher tema chiaro/scuro
  - Dimensione: `h-10 w-10`
  - Icona: `18x18`
- **User dropdown** - Menu profilo utente
  - Avatar circolare con gradiente
  - Nome e email
  - Menu dropdown con opzioni

## Dashboard KPI Cards

Cards compatte per metriche:
- Padding: `px-5 py-4`
- Layout: Title top, Large number, Percentage right
- Footer: "Vs last month" label
- 4 cards responsive: `grid-cols-1 md:grid-cols-2 xl:grid-cols-4`

## Componenti TailAdmin Disponibili

Basati sul menu del sito demo, sono disponibili i seguenti componenti:

### UI Components
- [Alerts](https://demo.tailadmin.com/alerts.html) - Messaggi di allerta e notifiche
- [Avatars](https://demo.tailadmin.com/avatars.html) - Avatar utenti e profili
- [Badge](https://demo.tailadmin.com/badge.html) - Badge e tag
- [Breadcrumb](https://demo.tailadmin.com/breadcrumb.html) - Navigazione breadcrumb
- [Buttons](https://demo.tailadmin.com/buttons.html) - Pulsanti in vari stili
- [Buttons Group](https://demo.tailadmin.com/buttons-group.html) - Gruppi di pulsanti
- [Cards](https://demo.tailadmin.com/cards.html) - Card containers
- [Carousel](https://demo.tailadmin.com/carousel.html) - Caroselli immagini
- [Dropdowns](https://demo.tailadmin.com/dropdowns.html) - Menu dropdown
- [Images](https://demo.tailadmin.com/images.html) - Gestione immagini
- [Links](https://demo.tailadmin.com/links.html) - Collegamenti e link
- [List](https://demo.tailadmin.com/list.html) - Liste ordinate/non ordinate
- [Modals](https://demo.tailadmin.com/modals.html) - Finestre modali
- [Notifications](https://demo.tailadmin.com/notifications.html) - Sistema notifiche
- [Pagination](https://demo.tailadmin.com/pagination.html) - Paginazione
- [Popovers](https://demo.tailadmin.com/popovers.html) - Popup informativi
- [Progress Bars](https://demo.tailadmin.com/progress-bar.html) - Barre progresso
- [Ribbons](https://demo.tailadmin.com/ribbons.html) - Nastri decorativi
- [Spinners](https://demo.tailadmin.com/spinners.html) - Loader e spinner
- [Tabs](https://demo.tailadmin.com/tabs.html) - Navigazione a tab
- [Tooltips](https://demo.tailadmin.com/tooltips.html) - Tooltip informativi
- [Videos](https://demo.tailadmin.com/videos.html) - Embed video

## Tecnologie

- **Tailwind CSS** - Framework CSS utility-first
- **Alpine.js** - Framework JavaScript leggero per interattività
- **Jinja2** - Template engine (compatibile Flask)
- **ApexCharts** - Libreria grafici (opzionale per dashboard)

## Utilizzo con Flask

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/admin')
def admin_dashboard():
    return render_template('dashboard.html')

if __name__ == '__main__':
    app.run(debug=True)
```

## Template Blocks

Il file `admin_base.html` definisce i seguenti block Jinja2:

- `{% block title %}` - Titolo pagina
- `{% block content %}` - Contenuto principale
- `{% block extra_css %}` - CSS aggiuntivi
- `{% block extra_js %}` - JavaScript aggiuntivi

## Personalizzazione

### Colori Brand

Modifica le classi `brand-*` in `tailadmin-custom.css`:

```css
.bg-brand-500 { background-color: #your-color; }
.text-brand-500 { color: #your-color; }
.border-brand-500 { border-color: #your-color; }
```

### Dark Mode

Il template supporta automaticamente dark mode tramite la classe `dark:` di Tailwind.
Toggle gestito da Alpine.js con persistenza localStorage.

## Riferimenti

- [TailAdmin Demo](https://demo.tailadmin.com/)
- [Documentazione Tailwind CSS](https://tailwindcss.com/docs)
- [Documentazione Alpine.js](https://alpinejs.dev/)
- [Flask Templates](https://flask.palletsprojects.com/en/latest/templating/)

## License

Questi template sono basati su TailAdmin. Verifica la licenza originale per l'utilizzo commerciale.

---

**Creato**: Ottobre 2025
**Versione TailAdmin**: v2.x
