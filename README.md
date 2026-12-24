<p align="center">
  <a href="https://collective.die-zukunft.ch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
      <img alt="collective: Governance, Protokolle, Finanzen und Richtlinien von Die Zukunft, offen dokumentiert" src=".github/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

Hier liegen die Dokumente hinter [collective.die-zukunft.ch](https://collective.die-zukunft.ch), dem Transparenzportal von [Die Zukunft](https://die-zukunft.ch): Governance, Protokolle, Finanzen und Richtlinien. Viele davon sind Entwürfe und auf der Website als solche markiert.

## Eine Änderung vorschlagen

- **Entscheid, Richtlinie oder Protokoll:** [Issue eröffnen](https://github.com/zukunft-ch/collective.die-zukunft.ch/issues/new/choose) und die passende Vorlage wählen.
- **Text ändern:** die Markdown-Datei unter `content/` bearbeiten und einen Pull Request öffnen.

Ersetzte Fassungen bleiben sichtbar und werden als ersetzt markiert. Personendaten gehören nicht in dieses Repository.

## Lokal bauen

Die Website läuft mit [Zola](https://www.getzola.org) 0.22.1 und dem Theme [ensemble](https://github.com/zukunft-ch/ensemble). [mise](https://mise.jdx.dev) installiert die richtige Version.

```sh
git submodule update --init
mise install
mise run dev      # Vorschau
mise run build    # Ausgabe in public/
mise run check    # Seiten und Links prüfen
mise run hash     # SHA-256 der PDFs in static/pdfs/
```
