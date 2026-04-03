# Raport de Laborator CMS: Plugin-ul "USM Notes"

## Instrucțiuni pentru rularea proiectului

1. **Cerințe prealabile:** Asigurați-vă că folosiți o platformă locală (LocalWP, XAMPP, etc.) care rulează o instanță de WordPress.

2. **Setări wp-config.php:** 
   Activați modul de depanare în fișierul `wp-config.php` al WordPress-ului prin adăugarea/modificarea liniei:
   `define('WP_DEBUG', true);`

![Screenshot: Setarea la WP_DEBUG](./photo/wp_debug.png)

3. **Preluarea codului:**
   - Plasați folderul pluginului (numit `usm-notes`) în structura fișierelor WordPress, mai exact la calea `wp-content/plugins/usm-notes`.
   - Asigurați-vă că fișierul principal de cod este denumit `usm-notes.php`.
   
![Screenshot: Structura pluginului ](./photo/structura_la_plugin.png)

4. **Adăugarea conținutului pluginului:**
   - Plasați conținutul fișierului `usm-notes.php` în fișierul `usm-notes.php` din folderul pluginului.
   
![Screenshot: Codul pluginului ](./photo/usm-notes.png)

5. **Activarea Pluginului:**
   - Navigați în panoul de administrare WordPress la **Module (Plugins) -> Module Instalate**.
   - Găsiți pluginul **USM Notes** și faceți clic pe butonul **Activează**.

![Screenshot: Panoul de module cu plugin-ul USM Notes activat](./photo/activare_pluggin.png)

## Descrierea lucrării de laborator

**A. Formularea sarcinii:**
Crearea unui plugin educațional numit "USM Notes", care adaugă pe site o secțiune "Notițe" având priorități dinamice și o dată de reamintire impusă. Implementarea implică crearea unui Custom Post Type, a unei Taxonomii și adăugarea de metaboxuri.

**B. Descrierea scopului și a etapelor principale:**
Scopul este asimilarea procesului practic de extindere a funcționalității WordPress: inițializarea unui plugin, stocarea și validarea corectă a formelor de input direct din Backend folosind unelte de securitate recunoscute ca „Nonces”, alături de procesarea eficientă a rezultatelor pe Frontend prin intermediul Shortcode-urilor.
Etape principale:
1. Declararea metadata-urilor pluginului.
2. Înregistrarea CPT-ului `usm_notes`.
3. Înregistrarea Taxonomiei ierarhice `usm_priority`.
4. Crearea și validarea meta box-ului (Data de reamintire).
5. Implementarea Shortcode-ului `[usm_notes]` prevăzut cu posibilitatea de filtrare.

## Documentație succintă pentru plugin

- **Custom Post Type & Taxonomie:** Se folosește hook-ul `init` pentru funcțiile de bază `register_post_type()` și `register_taxonomy()`. Pluginul introduce un post type public cu suport pentru titlu, editor, autor și thumbnail, afișând propriul icon (`dashicons-clipboard`).
- **Data de Reamintire (Metabox):** Hook-ul `add_meta_boxes` definește regiunea vizuală din Sidebar, în timp ce `save_post` execută logica de scriere în tabelul `wp_postmeta`. 
- **Validare și Securitate:** Câmpul primește protecție la atacurile CSRF via funcțiile `wp_nonce_field()` și `wp_verify_nonce()`. Dacă data trimisă se dovedește a fi o dată din tracut sau a rămas gol, un vizual prin transients afișează o eroare în top-ul interfeței adminului, evitând persistența incorectă asupra datelor noi.
- **Interogarea:** Logica pentru display prin bloc de text `[usm_notes]` combină utilitățile claselor native folosind `WP_Query` care ia argumentele (`priority`, `before_date`) prelucrate în arrays pentru `meta_query` și `tax_query`.

![Screenshot: Pagina de creare/editare a unei notițe (afișează Metabox-ul de Dată și Taxonomia de Prioritate)](./photo/pagina_de_editare.png)

## Exemple de utilizare a pluginului

**Generarea paginii "All Notes":**

1. Afișarea sumară fără niciun filtru:
   ```text
   [usm_notes]
   ```
   *Se va tipări în pagină o listă care va conține titlul, detaliile categoriei, o notificare a datei de reamintire și conținutul descrierii.*
   
   ![Screenshot: Rezultatul vizual din Frontend pentru shortcode simplu](./photo/rezultat_front.png)

2. Filtrarea strictă pentru prioritățile „High”:
   ```text
   [usm_notes priority="high"]
   ```

3. Filtrarea referitoare la o dată limită înainte de Ziua de 30 Aprilie:
   ```text
   [usm_notes before_date="2025-04-5"]
   ```

   ![Screenshot: Rezultatul vizual din Frontend pentru afișarea cu filtre de prioritate/dată setate](./photo/filtrare.png)

## Răspunsuri la întrebările de control

**1. Care este diferența esențială dintre o taxonomie personalizată și un metacâmp? Oferă un exemplu când este mai potrivit să folosești taxonomie și când metadate.**
Diferența esențială constă în funcția structurii: *taxonomiile* clasează și grupează conceptual diferite elemente cu particularități similare, optimizând arhivarea. *Metacâmpurile (metadatele)* indică pur și simplu de o valoare singulară alăturată unică unei înregistrări individuale.
*Exemplu:* La o notiță, "Familia" (Personal, Muncă, Urgent) se definește ca **taxonomie** pentru că leagă notițe comune, în timp ce "Ora exactă a planificării" devine un **metadată** atribuită unicat fiecărui post în parte.

**2. De ce este necesar nonce la salvarea metacâmpurilor și ce se întâmplă dacă nu este verificat?**
Nonce-ul acționează ca un cod de autorizare unic (valabil temporar) aplicat doar utilizatorului care lucrează cu interfața la acel moment. Previne atacurile Cross-Site Request Forgery (CSRF). Dacă nu e verificat, atacatorii pot manipula datele pe server modificând în fundal setările doar pe seama unui vizitator logat greșit.

**3. Care sunt cei mai importanți parametri ai register_post_type() și register_taxonomy() pentru frontend și UX (numește cel puțin trei și explică de ce)?**
* 1. `public` `(true|false)`: Decide perspectivele de redare: un post type public are voie să fie cerut, indexat sau arătat printre căutările site-ului, oferindu-i utilizatorului de Front-End contact direct ci ele.
* 2. `labels` `(array)`: Contribuie masiv la UX în backend. Numește secțiunile natural „Adaugă notița” și limitează confuziile.
* 3. `has_archive` `(pentru CPT) / hierarchical (pentru taxonomie)`: Creează posibilitatea de a deține o pagină la care poate accesa url-ul format care arată direct toate grupele, conferind utilizatorului logică în navigarea site-ului prin URL. 

## Lista surselor utilizate

- [Documentația WordPress Developer ( register_post_type)](https://developer.wordpress.org/reference/functions/register_post_type/)
- [Documentația WordPress Developer ( register_taxonomy)](https://developer.wordpress.org/reference/functions/register_taxonomy/)
- [Ghidul despre WP_Query (Custom Queries)](https://developer.wordpress.org/reference/classes/wp_query/)
- Prelegerile / Indicațiile suport primite în fișa lucrării de laborator.

## Alte aspecte importante, dacă este cazul

- Pluginul include și personalizarea listei din panoul de administrare pentru CPT-ul Notițe, prin atașarea și injectarea valorii datei de reamintire direct într-o coloană nativă, lucru ce simplifică munca unui manager de site.
- În lipsa existenței unor articole ce prezintă parametrii căutați de atributele Shortcode-ului, există implementarea validării cu afișarea unui mesaj tipărit în pagină: „Nu există notițe cu parametrii specificați”.