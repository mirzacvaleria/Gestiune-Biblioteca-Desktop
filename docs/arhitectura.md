# Documentație tehnică - Arhitectura aplicației

## 1. Descriere generală
Aplicația „Gestionarea unei biblioteci” ține evidența fondului de carte, a cititorilor și a împrumuturilor.

## 2. Arhitectura modulară (3 straturi)

### 2.1 Stratul de prezentare (GUI)
- **CatalogView** - afișarea cărților pe rafturi, căutare, filtrare.
- **AddBookDialog** - formular pentru înregistrarea unei cărți noi.
- **LoanDialog** - formular pentru împrumut și retur.

GUI nu conține reguli de business; apelează doar serviciile.

### 2.2 Stratul logicii aplicației
- **BookService** - adăugare, modificare, ștergere, căutare cărți; validarea câmpurilor (titlu, autor, ISBN).
- **LoanService** - verifică disponibilitatea, înregistrează împrumutul și returul, calculează termenul.
- **ReaderService** - evidența cititorilor.

### 2.3 Stratul de date
- **BookRepository**, **LoanRepository** - operații CRUD.
- **SQLite** - baza de date locală.

## 3. Fluxul unui împrumut
1. Bibliotecarul deschide LoanDialog și alege cartea și cititorul.
2. LoanDialog apelează `LoanService.registerLoan()`.
3. LoanService verifică disponibilitatea prin BookRepository.
4. LoanRepository salvează împrumutul; cartea devine „Împrumutată”.
5. GUI actualizează catalogul.

## 4. Scenarii principale (Use Case)
Vezi `diagrams/use-case.svg`.
