# Caffè? ☕

Piccola app per proporre incontri tra amici. Frontend statico su GitHub Pages e database Supabase.

## Pubblicazione

In GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Configurazione

`index.html` usa il Project URL e la Publishable key Supabase. Non inserire mai una Secret key o `service_role` nel frontend.

Prima di condividere il link, verificare tutte le policy RLS e i flussi di accesso nel progetto Supabase. Questa prima versione è un prototipo iniziale e va testata prima dell'uso reale.