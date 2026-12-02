# Micélio — Documentation

This repository holds the public documentation for the game **Micélio**
(Android package `net.micelio.game`), a single-player strategy game.

The documents published here are served at stable addresses, so they can be
referenced from app stores (for example, Google Play) and from within the game
itself.

## About the game

- **Name:** Micélio
- **Package:** `net.micelio.game`
- **Genre:** strategy, single-player
- **Platform:** Android
- **Model:** free, ad-supported (Google AdMob: banner and optional rewarded video)
- **Data:** no accounts, no login, no server of its own; saves and settings stay on the device only
- **Documentation languages:** English and Portuguese (Brazil) and Spanish

## Documents

| Document | Language | Description |
|----------|----------|-------------|
| [PRIVACY.md](PRIVACY.md) | English | Privacy Policy — what the game collects (nothing of its own), AdMob usage, consent in the EEA/UK/Switzerland (UMP), children and permissions. |
| [PRIVACY.pt-BR.md](PRIVACY.pt-BR.md) | Português (Brasil) | Política de Privacidade — Portuguese translation of the document above. |
| [PRIVACY.es.md](PRIVACY.es.md) | Español | Política de Privacidad — Spanish translation of the document above. |
| [TERMS.md](TERMS.md) | English | Terms of Service — license, restrictions, advertising, saved games, warranty disclaimer, liability and governing law. |
| [TERMS.pt-BR.md](TERMS.pt-BR.md) | Português (Brasil) | Termos de Serviço — Portuguese translation of the document above. |
| [TERMS.es.md](TERMS.es.md) | Español | Términos de Servicio — Spanish translation of the document above. |

### Privacy policy summary

- The game does not collect, store or transmit any personal data.
- There is no analytics SDK and no crash reporting.
- Ads are served by Google AdMob, which may process device data (Advertising ID,
  IP address, device model, OS version); the developer only receives aggregate,
  anonymous earnings reports.
- Where required, consent is requested through Google's User Messaging Platform.
- Not directed at children under 13.
- Permissions: `INTERNET`, `ACCESS_NETWORK_STATE` and
  `com.google.android.gms.permission.AD_ID`.
- The game is fully playable offline.

## Conventions

- Each document has an English version (`NAME.md`), a Portuguese version
  (`NAME.pt-BR.md`) and a Spanish version (`NAME.es.md`); keep all of them in
  sync when editing.
- The "last updated" date sits at the top of each document and must be updated
  on every change.
- To do: replace `CONTACT_EMAIL_HERE` with the real contact e-mail in
  `PRIVACY.md` and `TERMS.md` (and the placeholders in the `pt-BR` and `es`
  versions).
- To do: replace `JURISDICTION_HERE` in `TERMS.md` with the governing
  jurisdiction (and `JURISDICAO_AQUI` / `JURISDICCION_AQUI` in the translations).
