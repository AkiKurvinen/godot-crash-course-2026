# Godot Crash Course 2026
repo: godot-crash-course-2026

## Tutustu pelimoottoreihin
Lataa ja tutustu [Godot Engine -pelimoottoriin](https://godotengine.org/download/)

## Projektin kasaus Godotissa
- Luo uusi projekti Godotissa
- Tutustu "car", eli "auto" tyyppisen pelihahmon ohjaukseen
   - [godot-player-controllers](https://tredu.github.io/godot-player-controllers-2026/)
   - Node Tree kertoo objektirakenteen Godotissa
   - Klikkaa "Test now" ja paina pelissä numeroa 4 testataksesi ohjausta käytännössä
   - Auton ja kameran ohjauskoodi: `car_controller.gd`
   - Selaimen ohjaus (varo pudotessasi): `browser_input_fixes.gd`
- Lisää tarvittaessa 3D-malli hahmolle tai ajoneuvolle
- Voit käyttää myös muita lähteitä asseteille. Projektissa on esimerkkimallit:
   - [models/character.glb](models/character.glb)
   - [models/car.glb](models/car.glb)

## Julkaisu GitHub Pagesissa
1. Tarkista, että main scene on määritetty: Project > Project Settings > Application > Run > Main Scene
2. Tallenna muutokset "Close"
3. Valitse Project > Export...
4. Jos web export templatea ei ole vielä asennettu: Presets-kohdassa Add... > Web
5. Valitse Export project...
6. Nimeä tiedosto: index.html
7. Valitse Save
8. Tee uusi julkinen GitHub repo
9. Ota GitHub Pages käyttöön
10. Lisää GitHub Pages -linkki repon etusivulle
11. Lataa exportatun pelin tiedostot repoon
12. Odota, että deploy action valmistuu
13. Testaa peliä selaimessa
