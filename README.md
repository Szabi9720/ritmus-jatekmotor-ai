
# Ritmusalapú játékmotor (AI-vezérelt zene- és ritmusfelismeréssel)

Cél: A játék eseményei (támadás/védekezés, ellenfél minták, VFX) a zene üteméhez igazodnak.
A motor felismeri a számot/albumot, becsli a BPM-et és a beatek időpontjait, majd egy "beat grid" alapján
ütemezi az eseményeket.

## Telepítés
- Python 3.10 (librosa/scipy ajánlott) a `engine/audio` részekhez.
- Unity 2021+ a `scheduler` és `gameplay` komponensekhez.
- Windows 10/11, 44.1 kHz audio.

## Futtatás
- Offline: `engine/audio/bpm_detector.py` -> JSON beat grid, majd Unity-ben betöltés.
- Real-time: Unity BeatClock + audio input (WASAPI/ASIO), kisebb bufferek.

## Mappa-struktúra
Lásd a repo gyökerében lévő szerkezetet (`engine/`, `docs/`, `demo/`).

## Demo
- `demo/demo_ritmus_engine.mp4`
- `docs/kepek/beat_overlay.png`, `combat_timing_ui.png`

## Ismert korlátok
- Latency finomhangolás szükséges bizonyos hangkártyáknál.
- Poliritmikus/irreguláris zenéknél stabilitás javítandó.

## Továbblépés
- Képfeldolgozás a borítókhoz, külső zeneazonosító API integráció.
- Editor a ritmusminták vizuális szerkesztéséhez.
``
