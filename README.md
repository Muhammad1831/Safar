<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="Safar — Destination and Nature Showcase" />
</picture>

## Overview

**Safar** (*"Journey"*) is an early **Flutter UI & layout practice project** built at the beginning of my Flutter learning path to explore `Stack` layering, curved hero photography, interactive destination thumbnail switching, metric cards (distance, temperature, rating, price), and expandable long-form descriptions.

---

## Visual Preview

Actual renders from the running Flutter app across three bundled destinations:

<p align="center">
  <img src="docs/showroom/destination-peru.png" width="30%" alt="Safar destination view for La Selva, Peru" />
  <img src="docs/showroom/destination-gilan.png" width="30%" alt="Safar destination view for Gilan, Iran" />
  <img src="docs/showroom/destination-reykjavik.png" width="30%" alt="Safar destination view for Reykjavik, Iceland" />
</p>

<p align="center">
  <sub>Left: La Selva, Peru · Center: Gilan, Iran · Right: Reykjavik, Iceland — interactive thumbnail rail updates hero photography and trip metrics in place</sub>
</p>

---

## What I Practiced

- **Layered Hero Composition:** Curved `BorderRadius` hero photography (`Stack` + `Positioned` glass-style navigation controls and vertical thumbnail selector).
- **Reactive Local State:** Instant destination switching across a typed `Information` model list (`lib/Model/Information.dart`) covering five destinations (*La Selva*, *Gilan*, *Reykjavik*, *Vienna*, *Shiraz*).
- **Typography & Overflow Control:** Long-form destination summaries with inline `ExpandableText` collapse/expand transitions.

---

## Run Locally

```bash
git clone https://github.com/Muhammad1831/Safar.git
cd Safar
flutter pub get
flutter run
```

---

## License & Contact

Released under the [MIT License](LICENSE).  
**Muhammad Saleh** — [Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
