# Melo in Fisica

Simulazione fisica interattiva di un melo articolato in HTML5 Canvas, completamente autocontenuta e priva di dipendenze esterne.

## Caratteristiche

- **Dinamica multi-corpo articolata**: gerarchia di radici, tronco, branche primarie, rami secondari e rametti governati da gravità, massa, inerzia (teorema di Steiner), elasticità non lineare, smorzamento e accoppiamento inerziale bidirezionale (d’Alembert e azione-reazione).
- **Interazione diretta**: afferra e scuoti il tronco, qualsiasi ramo o singola mela con mouse o touch (`Scuoti` o barra `Spazio`).
- **Oggetti lanciabili (fionda con arco balistico previsto)**: **Sasso** (1.4 kg), **Masso** (9.0 kg, capace di incrinare e spezzare i rami), **Palla elastica** (0.8 kg) e **Bastone** rotante (2.2 kg).
- **Animali accoppiati alla fisica**: **Uccello** (0.18 kg), **Scoiattolo** (0.9 kg) e **Gatto** (4.2 kg) atterrano, camminano e saltano sui rami modificando in tempo reale il carico statico e il momento d’inerzia.
- **Mele e foglie realistiche**: mele pendolari con fatica progressiva del picciolo (le più mature si staccano prima), urti a cascata e rotolamento con lividi sul prato; foglie che cadono con portanza e resistenza anisotropa.
- **Vento, audio e telemetria**: raffiche direzionali interattive, audio procedurale Web Audio, overlay dei vettori fisici/stress (`V`), slow-motion (`0.3×`, `0.6×`, `1.0×`), tema chiaro/scuro automatico o manuale e grafico live di energia elastica/stress.

## Uso

Apri direttamente `index.html` in qualsiasi browser moderno (funziona anche offline, senza build né server).

### Scorciatoie da tastiera

| Tasto | Azione |
| :--- | :--- |
| `Spazio` | Scossa impulsiva al tronco |
| `V` | Mostra / nascondi vettori fisici e stress |
| `P` | Pausa / riprendi |
| `R` | Rigenera l'albero |
| `T` | Cambia tema chiaro / scuro |

## Pubblicazione su GitHub Pages

1. Carica `index.html`, `README.md` e `LICENSE` nella radice del repository (oppure allega l'archivio `.zip` in una **GitHub Release**).
2. In **Settings → Pages**, imposta **Source: Deploy from a branch** e seleziona `main` / `/ (root)`.

## Licenza

Distribuito sotto licenza MIT. Vedi [LICENSE](LICENSE).
