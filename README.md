# Gestiune-Biblioteca-Desktop

Aplicație desktop pentru **gestionarea unei biblioteci**: evidența fondului de carte și a împrumuturilor. Acest repository conține proiectarea interfeței grafice (prototip), diagrama UML și documentația arhitecturii.

## Structura repository-ului

```
Gestiune-Biblioteca-Desktop/
├── docs/          # documentație tehnică (arhitectură, ghid Git)
├── diagrams/      # diagrama UML Use Case, schema arhitecturii
├── prototype/     # prototip interactiv (HTML) + exporturi Figma (PDF/PNG)
└── README.md
```

## Prototipul interfeței

Prototip Figma: **[ADAUGĂ LINKUL FIGMA AICI]**

Ecrane (legate interactiv în modul *Prototype*):

1. **Catalogul principal** - rafturi cu cărți, căutare și filtrare după gen.
2. **Fereastra modală „Carte nouă”** - titlu, autor, ISBN, an, gen, exemplare.
3. **Fereastra „Împrumut / Retur”** - selectare carte, cititor, data și termenul.

O variantă funcțională în browser: `prototype/index.html`.

Dizainul este inspirat din aplicația *Readowl* (fundal crem, accente maronii, cărți pe rafturi).

## Diagrama UML - cazuri de utilizare

![Use Case](diagrams/use-case.svg)

**Actori:** Bibliotecar, Administrator.
**Cazuri principale:** Autentificare, Vizualizare catalog, Căutare/filtrare, Înregistrare carte nouă, Înregistrare împrumut, Înregistrare retur, Verificare disponibilitate, Gestionare cititori.

## Arhitectura modulară

![Arhitectura](diagrams/architecture.svg)

| Strat | Module | Rol |
|-------|--------|-----|
| Prezentare (GUI) | CatalogView, AddBookDialog, LoanDialog | Afișează datele și preia acțiunile utilizatorului |
| Logica aplicației | BookService, LoanService, ReaderService | Reguli de business, validări, termene de retur |
| Date | BookRepository, LoanRepository, SQLite | Salvarea și citirea datelor |

Separarea straturilor permite modificarea interfeței fără a atinge logica sau baza de date.

## Autor

Proiect realizat pentru disciplina de proiectare a interfețelor grafice, CEITI.
