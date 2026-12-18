# DocuLife editor — source code

Zdrojový kód editoru dokumentů služby DocuLife (Docurion s.r.o.). Editor je sestavený z otevřeného
zdrojového kódu Collabora Online pod licencí Mozilla Public License 2.0 (MPL-2.0).

Každé vydání (release) obsahuje:
- archiv přesného zdrojového commitu, ze kterého je editor sestavený (`doculife-editor-source-<tag>.tar.xz`),
- u vydání s českým rozhraním archiv překladů LibreOffice (`doculife-editor-translations-<tag>.tar.xz`),
- úpravy Docurion s.r.o. ve formě patchů (MPL-2.0),
- `MANIFEST.txt` (obsah commitu), `MANIFEST-translations.txt` (obsah překladů) a `SHA256SUMS` (kontrolní součty).

Zdroj se složí takto (každý archiv má jeden kořenový adresář s verzí, proto `--strip-components=1`):
1. archiv zdroje rozbalte do prázdného adresáře: `tar -xJf doculife-editor-source-<tag>.tar.xz -C <kořen>
   --strip-components=1`;
2. archiv překladů rozbalte do `engine/translations` téhož kořene: `mkdir -p <kořen>/engine/translations &&
   tar -xJf doculife-editor-translations-<tag>.tar.xz -C <kořen>/engine/translations --strip-components=1`;
3. patche, jejichž název začíná číslicí, použijte v kořeni v pořadí podle názvu: `git -C <kořen> apply
   <absolutní cesta k patchi>`;
4. patche, jejichž název začíná `t`, použijte stejně uvnitř `engine/translations`: `git -C
   <kořen>/engine/translations apply <absolutní cesta k patchi>`.

The source code of the document editor of the DocuLife service (Docurion s.r.o.), built from the open
source code of Collabora Online under the Mozilla Public License 2.0. Every release holds the archive of the
exact upstream commit, for a release with the Czech interface the archive of the LibreOffice translations, our
modifications as patches (MPL-2.0), the file lists and the checksums of the release. To assemble the source:
extract the source archive into an empty root and the translations archive into `<root>/engine/translations`,
both with `tar -xJf … --strip-components=1` (each archive has one versioned top directory); apply the patches
whose name starts with a digit in the root, in name order, and those whose name starts with `t` inside
`engine/translations`, each with `git -C <directory> apply <absolute path to the patch>`.

Názvy „DocuLife“ a „Docurion“ a naše loga nejsou součástí licence MPL-2.0 a tímto vydáním se k jejich
užívání neuděluje žádné právo. Pokud z tohoto kódu sestavíte vlastní verzi, pojmenujte ji jinak.

The names "DocuLife" and "Docurion" and our logos are not covered by the MPL-2.0 licence, and this release
grants no right to use them. If you build your own version from this code, give it a different name.

Kontakt / contact: https://docurion.cz
