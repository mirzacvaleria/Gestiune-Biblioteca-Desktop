# Ghid: Git, GitHub și Figma

## A. Figma - pași pentru prototip
1. Creați un fișier nou în Figma, cadre (Frame) **Desktop 1280x800**.
2. Realizați 3 cadre:
   - **1 - Catalog** (sidebar, bară de căutare, chip-uri filtre, rafturi cu cărți)
   - **2 - Carte nouă** (cadru cu fundal întunecat semitransparent + modal cu formular)
   - **3 - Împrumut/Retur** (modal cu comutator Împrumut/Retur)
3. Culori: fundal `#F5EBE0`, accent `#8A5A2B`, text `#3B2A1A`, margini `#E4D5C3`.
4. Faceți componente (Components) pentru buton, câmp, copertă carte.
5. Modul **Prototype**: conectați butonul „+ Carte nouă” → cadrul 2 (*Open overlay*), „Împrumut” → cadrul 3, „Anulează/Salvează” → *Close overlay*/cadrul 1.
6. Share → *Anyone with the link can view* și copiați linkul în README.
7. Export: selectați cadrele → Export → PNG sau PDF (File → Export frames to PDF).

Pentru referință rapidă, deschideți `prototype/index.html` în browser.

## B. Git - comenzi

```bash
# 1. Repository local
cd Gestiune-Biblioteca-Desktop
git init -b main
git add README.md docs/arhitectura.md docs/ghid-git-figma.md
git commit -m "Initial commit: README si documentatie"

# 2. Repository pe GitHub: creați pe github.com un repo gol cu numele
#    Gestiune-Biblioteca-Desktop, apoi:
git remote add origin https://github.com/<utilizator>/Gestiune-Biblioteca-Desktop.git
git push -u origin main

# 3. Ramură separată pentru prototip și UML
git checkout -b feature/prototip-uml
git add prototype/ diagrams/
git commit -m "Adauga prototipul si diagramele UML"
git push -u origin feature/prototip-uml

# 4. Pe GitHub: "Compare & pull request" → Create pull request → Merge pull request

# 5. Actualizare locală
git checkout main
git pull origin main
git branch -d feature/prototip-uml
```

Dacă `git push` cere autentificare, folosiți un Personal Access Token ca parolă.
