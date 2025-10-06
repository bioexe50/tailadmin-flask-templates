# TailAdmin Components Reference

Lista completa dei componenti disponibili nel template TailAdmin v2.

## UI Components

### Alerts
**URL**: https://demo.tailadmin.com/alerts.html
**Descrizione**: Messaggi di allerta e notifiche per feedback utente
**Varianti**: Success, Error, Warning, Info
**Uso**: Feedback operazioni, messaggi di sistema

### Avatars
**URL**: https://demo.tailadmin.com/avatars.html
**Descrizione**: Avatar utenti e profili
**Varianti**: Circolari, quadrati, con badge, gruppi
**Uso**: Profili utente, liste utenti, commenti

### Badge
**URL**: https://demo.tailadmin.com/badge.html
**Descrizione**: Badge e tag per etichette
**Varianti**: Colori diversi, con/senza bordo, pill style
**Uso**: Status, categorie, contatori

### Breadcrumb
**URL**: https://demo.tailadmin.com/breadcrumb.html
**Descrizione**: Navigazione breadcrumb
**Varianti**: Con separatori diversi, con icone
**Uso**: Navigazione gerarchica, percorso utente

### Buttons
**URL**: https://demo.tailadmin.com/buttons.html
**Descrizione**: Pulsanti in vari stili
**Varianti**: Primary, Secondary, Outline, Ghost, Link
**Dimensioni**: Small, Medium, Large
**Uso**: Azioni, form submit, navigazione

### Buttons Group
**URL**: https://demo.tailadmin.com/buttons-group.html
**Descrizione**: Gruppi di pulsanti collegati
**Varianti**: Orizzontali, verticali, toolbar
**Uso**: Toggle options, toolbar, radio button alternative

### Cards
**URL**: https://demo.tailadmin.com/cards.html
**Descrizione**: Card containers per contenuti
**Varianti**: Con header, con footer, con immagini, elevated
**Uso**: Dashboard widgets, contenitori generici, preview

### Carousel
**URL**: https://demo.tailadmin.com/carousel.html
**Descrizione**: Caroselli per immagini e contenuti
**Varianti**: Con thumbnails, autoplay, dots navigation
**Uso**: Gallerie immagini, slideshow, onboarding

### Dropdowns
**URL**: https://demo.tailadmin.com/dropdowns.html
**Descrizione**: Menu dropdown
**Varianti**: Con icone, con divider, nested
**Uso**: Menu azioni, selezione opzioni, filtri

### Images
**URL**: https://demo.tailadmin.com/images.html
**Descrizione**: Componenti per gestione immagini
**Varianti**: Responsive, rounded, thumbnails, lightbox
**Uso**: Gallerie, preview, avatar grandi

### Links
**URL**: https://demo.tailadmin.com/links.html
**Descrizione**: Collegamenti e link stilizzati
**Varianti**: Default, con icone, con hover effect, external
**Uso**: Navigazione, riferimenti esterni, anchor

### List
**URL**: https://demo.tailadmin.com/list.html
**Descrizione**: Liste ordinate e non ordinate
**Varianti**: Con icone, nested, con avatar, con badge
**Uso**: Menu, elenchi, timeline, feed

### Modals
**URL**: https://demo.tailadmin.com/modals.html
**Descrizione**: Finestre modali overlay
**Varianti**: Sizes (sm, md, lg, xl), con footer, con form
**Uso**: Form, conferme, dettagli, wizard

### Notifications
**URL**: https://demo.tailadmin.com/notifications.html
**Descrizione**: Sistema notifiche toast
**Varianti**: Success, Error, Warning, Info, con azioni
**Posizioni**: Top-right, top-left, bottom-right, bottom-left
**Uso**: Feedback operazioni, messaggi real-time

### Pagination
**URL**: https://demo.tailadmin.com/pagination.html
**Descrizione**: Componenti paginazione
**Varianti**: Numerica, prev/next, con info, compatta
**Uso**: Tabelle, liste lunghe, risultati ricerca

### Popovers
**URL**: https://demo.tailadmin.com/popovers.html
**Descrizione**: Popup informativi su hover/click
**Varianti**: Top, bottom, left, right positioning
**Uso**: Info aggiuntive, help text, quick preview

### Progress Bars
**URL**: https://demo.tailadmin.com/progress-bar.html
**Descrizione**: Barre di progresso
**Varianti**: Colori, con label, striped, animated
**Uso**: Upload, loading, completamento task

### Ribbons
**URL**: https://demo.tailadmin.com/ribbons.html
**Descrizione**: Nastri decorativi angolari
**Varianti**: Top-left, top-right, colori diversi
**Uso**: Badge "New", "Sale", etichette speciali

### Spinners
**URL**: https://demo.tailadmin.com/spinners.html
**Descrizione**: Loader e indicatori caricamento
**Varianti**: Circle, dots, bars, sizes
**Uso**: Loading stati, async operations

### Tabs
**URL**: https://demo.tailadmin.com/tabs.html
**Descrizione**: Navigazione a tab
**Varianti**: Default, pills, vertical, con icone
**Uso**: Organizzazione contenuti, form multi-step

### Tooltips
**URL**: https://demo.tailadmin.com/tooltips.html
**Descrizione**: Tooltip informativi su hover
**Varianti**: Top, bottom, left, right positioning
**Uso**: Info rapide, abbreviazioni, icone explain

### Videos
**URL**: https://demo.tailadmin.com/videos.html
**Descrizione**: Embed video responsive
**Varianti**: YouTube, Vimeo, HTML5, aspect ratios
**Uso**: Tutorial, demo, contenuti video

## Note Implementazione

### Dipendenze JavaScript
Molti componenti richiedono **Alpine.js** per l'interattività:
- Dropdowns
- Modals
- Tabs
- Carousel
- Popovers
- Tooltips

### Componenti Statici
Questi componenti funzionano solo con Tailwind CSS:
- Alerts
- Avatars
- Badge
- Breadcrumb
- Buttons
- Cards
- Images
- Links
- Progress Bars
- Ribbons
- Spinners

### Librerie Esterne Opzionali
- **ApexCharts**: Per grafici avanzati
- **Swiper.js**: Per carousel più complessi (alternativa ad Alpine)
- **Tippy.js**: Per tooltip/popover avanzati (alternativa ad Alpine)

## Template Structure per Componente

Ogni componente può essere estratto dal demo e adattato seguendo questo pattern:

```html
<!-- Component: [Nome Componente] -->
<div class="[tailwind-classes]">
    <!-- Component content -->
</div>
<!-- End: [Nome Componente] -->
```

## Estrazione Componenti dal Demo

Per estrarre un componente dal demo TailAdmin:

1. Visita l'URL del componente (es. https://demo.tailadmin.com/alerts.html)
2. Ispeziona l'elemento con DevTools
3. Copia l'HTML del componente
4. Verifica le dipendenze JavaScript (Alpine.js x-data, x-show, etc.)
5. Adatta i link e le classi custom al tuo progetto

## Best Practices

### Naming Convention
- Usa classi semantiche quando possibile
- Mantieni consistenza con i nomi TailAdmin originali
- Documenta eventuali modifiche custom

### Responsiveness
- Tutti i componenti sono mobile-first
- Usa breakpoint Tailwind: `sm:` `md:` `lg:` `xl:` `2xl:`
- Testa su diversi viewport

### Accessibilità
- Mantieni gli attributi ARIA dai componenti originali
- Assicura contrast ratio adeguato
- Supporta navigazione keyboard

### Performance
- Lazy load immagini quando possibile
- Minimizza uso Alpine.js per componenti statici
- Usa CSS puro quando sufficiente

---

**Ultimo aggiornamento**: Ottobre 2025
