# Υπολογιστής Βαθμολογίας — Β΄ Λυκείου

**PWA (Progressive Web App)** για υπολογισμό βαθμού τετραμήνου Βιολογίας Β΄ Λυκείου.

## Αρχεία
| Αρχείο | Ρόλος |
|---|---|
| `index.html` | Κύρια εφαρμογή |
| `manifest.json` | PWA metadata (όνομα, icon, χρώματα) |
| `sw.js` | Service Worker — offline λειτουργία |
| `icon.svg` | App icon |

## Deploy στο GitHub Pages
1. Αντίγραψε τα αρχεία στο `karyophyllis-edu.github.io/gradecalc/`
2. Settings → Pages → main branch → Save
3. URL: `https://karyophyllis-edu.github.io/gradecalc/`

## Εγκατάσταση ως App
- **Android/Chrome**: Εμφανίζεται αυτόματα banner "Προσθήκη στην αρχική"
- **iOS/Safari**: Share → Προσθήκη στην Αρχική Οθόνη

## Τύπος
`Βαθμός = (ΜΟ Τεστ × 0.4) + (Ωριαίο × 0.4) + (ΜΟ Teams × 0.2)`
