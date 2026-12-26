<p align="center">
  <img src="logo.png" alt="Capture Pro CriCri Edition" width="160">
</p>

<h1 align="center">Capture Pro CriCri Edition</h1>

<p align="center">
  <b>Numérisez tout. Ne perdez rien.</b> · <i>Scan everything. Lose nothing.</i> · <i>Escanee todo. No pierda nada.</i>
</p>

<p align="center">
  <a href="https://github.com/christianclavet/CaptureProCriCri-Releases/releases/latest"><b>⬇ Télécharger / Download / Descargar</b></a>
  &nbsp;·&nbsp;
  <a href="https://clavet.org/capture-pro-cricri/">Vitrine interactive / Interactive showcase / Escaparate interactivo</a>
</p>

[Français](#français) · [English](#english) · [Español](#español)

---

## Français

**Capture Pro CriCri Edition** est un logiciel de numérisation professionnelle par lots pour Windows, inspiré de Kodak Capture Pro. On numérise avec un numériseur TWAIN, on organise les pages en lots, on sépare les documents automatiquement, on corrige les images, puis on produit des PDF ou des TIFF avec texte cherchable (OCR) et un fichier d'index.

Son principe : **l'image numérisée n'est jamais modifiée**. Chaque retouche est un modificateur qu'on peut cacher, régler ou retirer, et chaque page supprimée attend dans la corbeille du lot.

Ce dépôt contient seulement les versions publiées (installateurs). Le code source n'est pas public.

### Installation

1. Téléchargez l'installateur `CaptureProCriCri-Setup-….exe` depuis la [dernière version](https://github.com/christianclavet/CaptureProCriCri-Releases/releases/latest), dans la section « Assets ».
2. Lancez-le (les droits d'administrateur sont demandés).
3. Le .NET 10 Desktop Runtime (x64 et x86) est installé automatiquement s'il manque.
4. Installez séparément le pilote TWAIN de votre numériseur, fourni par son fabricant.

Windows peut afficher « Windows a protégé votre ordinateur » (SmartScreen), car l'installateur n'est pas encore signé : cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

**Configuration :** Windows 10 ou 11, 64 bits. Une mise à jour s'installe par-dessus la version précédente ; la désinstallation ne touche jamais à vos projets, profils, lots ni préférences.

### Fonctionnalités

- **Édition non destructive** : une pile de modificateurs, vus comme des calques (rotation, redressement, recadrage, masques, niveaux et courbes, gris, bitonal…).
- **Grands plans** : assemblage de photos au pixel près, et éclairage uniformisé photo par photo.
- **Corbeille du lot** : chaque page retirée garde sa raison et sa place d'origine, et se restaure d'un clic.
- **Séparation automatique** par codes-barres (12 formats), par OCR ou par feuilles séparatrices.
- **Sorties** PDF cherchables, TIFF (dont CCITT G4), JPG, PNG, avec manifeste .csv.
- **Contrôle qualité** : pages vierges, versos manquants, pages doubles, ordre recto-verso.
- **Utilisateurs et rôles**, et interface en 8 langues.

### Licence

Gratuit : vous pouvez utiliser, copier et redistribuer le logiciel sans frais, y compris en entreprise et pour des services facturés à vos clients. Il est interdit de le vendre ou de le commercialiser. Voir [LICENCE.md](LICENCE.md) et [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contact

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montréal (Québec), Canada

---

## English

**Capture Pro CriCri Edition** is professional batch scanning software for Windows, inspired by Kodak Capture Pro. Scan with a TWAIN scanner, organize pages into lots, separate documents automatically, correct the images, then produce PDF or TIFF files with searchable text (OCR) and an index file.

Its principle: **the scanned image is never modified**. Every edit is a modifier you can hide, adjust or remove, and every deleted page waits in the lot trash.

This repository only contains published releases (installers). The source code is not public.

### Installation

1. Download the `CaptureProCriCri-Setup-….exe` installer from the [latest release](https://github.com/christianclavet/CaptureProCriCri-Releases/releases/latest), under "Assets".
2. Run it (administrator rights are requested).
3. The .NET 10 Desktop Runtime (x64 and x86) is installed automatically if it is missing.
4. Install your scanner's TWAIN driver separately, as provided by its manufacturer.

Windows may show "Windows protected your PC" (SmartScreen) because the installer is not signed yet: click "More info", then "Run anyway".

**Requirements:** Windows 10 or 11, 64-bit. An update installs over the previous version; uninstalling never touches your projects, profiles, lots or preferences.

### Features

- **Non-destructive editing**: a stack of modifiers, handled like layers (rotation, deskew, crop, masks, levels and curves, grayscale, bitonal…).
- **Large plans**: pixel-accurate stitching of photos, with lighting evened out photo by photo.
- **Lot trash**: every removed page keeps its reason and original place, and is restored in one click.
- **Automatic separation** by barcodes (12 formats), OCR or separator sheets.
- **Output**: searchable PDF, TIFF (including CCITT G4), JPG, PNG, with a .csv manifest.
- **Quality control**: blank pages, missing backs, double feeds, front-back order.
- **Users and roles**, and an interface in 8 languages.

### License

Free: you may use, copy and redistribute the software at no cost, including in a business and for services billed to your clients. Selling or commercializing it is prohibited. See [LICENSE.en.md](LICENSE.en.md) (English translation; the original French [LICENCE.md](LICENCE.md) prevails) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contact

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montréal (Québec), Canada

---

## Español

**Capture Pro CriCri Edition** es un software profesional de escaneo por lotes para Windows, inspirado en Kodak Capture Pro. Se escanea con un escáner TWAIN, se organizan las páginas en lotes, se separan los documentos automáticamente, se corrigen las imágenes y luego se generan PDF o TIFF con texto buscable (OCR) y un archivo de índice.

Su principio: **la imagen escaneada nunca se modifica**. Cada retoque es un modificador que se oculta, se ajusta o se retira, y cada página eliminada espera en la papelera del lote.

Este repositorio solo contiene las versiones publicadas (instaladores). El código fuente no es público.

### Instalación

1. Descargue el instalador `CaptureProCriCri-Setup-….exe` desde la [última versión](https://github.com/christianclavet/CaptureProCriCri-Releases/releases/latest), en la sección «Assets».
2. Ejecútelo (se solicitan derechos de administrador).
3. El .NET 10 Desktop Runtime (x64 y x86) se instala automáticamente si falta.
4. Instale por separado el controlador TWAIN de su escáner, proporcionado por el fabricante.

Windows puede mostrar «Windows protegió su PC» (SmartScreen), porque el instalador todavía no está firmado: haga clic en «Más información» y luego en «Ejecutar de todas formas».

**Requisitos:** Windows 10 u 11, 64 bits. Una actualización se instala sobre la versión anterior; la desinstalación nunca toca sus proyectos, perfiles, lotes ni preferencias.

### Funciones

- **Edición no destructiva**: una pila de modificadores, tratados como capas (rotación, enderezado, recorte, máscaras, niveles y curvas, grises, bitonal…).
- **Planos grandes**: ensamblaje de fotos al píxel e iluminación uniformada foto por foto.
- **Papelera del lote**: cada página retirada guarda su motivo y su lugar de origen, y se restaura con un clic.
- **Separación automática** por códigos de barras (12 formatos), OCR u hojas separadoras.
- **Salidas**: PDF buscables, TIFF (incluido CCITT G4), JPG, PNG, con manifiesto .csv.
- **Control de calidad**: páginas en blanco, reversos que faltan, alimentaciones dobles, orden anverso-reverso.
- **Usuarios y roles**, e interfaz en 8 idiomas.

### Licencia

Gratuito: puede usar, copiar y redistribuir el software sin costo, incluso en una empresa y para servicios facturados a sus clientes. Está prohibido venderlo o comercializarlo. Vea [LICENCE.md](LICENCE.md) (prevalece la versión francesa; traducción al inglés: [LICENSE.en.md](LICENSE.en.md)) y [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

### Contacto

Christian Clavet · [christian@clavet.org](mailto:christian@clavet.org) · LaSalle, Montreal (Quebec), Canadá

---

© 2026 Christian Clavet. Tous droits réservés · All rights reserved · Todos los derechos reservados.
