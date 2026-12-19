# CFA4-FORK: a CFA4 szabályai ebben a külső fork-tárolóban

Ez a tároló az **mltframework/mlt** ágának forkja (alapértelmezett ág: `master`). Terv: `TAROLO-EGYSEGESITES-001` a CFA4-Plans tárolóban (C profil, jóváhagyva: István, 2026-12-19). A fájl a CFA4 szabályait rögzíti; a tároló saját fájljait (köztük az upstream `AGENTS.md`/`CLAUDE.md`, ha van) **nem írja felül**.

## Szerep
Az MLT multimédia-keretrendszer (C, a Qt-függő modulok C++). A CFA4 az editor `docs/kdenlive-parity.md`-hez és az R8 integrációs vizsgálathoz használja referenciaként/komponensforrásként; a szerepet jóváhagyott terv határozza meg.

## Szabályok
1. **Az upstream fájlokhoz nem nyúlunk a CFA4-szabályok miatt.** A CFA4 AGENTS.md-magját nem másoljuk ide (R0.7 eltérés, jóváhagyott terv: C profil).
2. **Beolvasztás:** csak a tároló beolvasztási gazdája olvaszt, a tulajdonos jóváhagyásával (R1.7): `cmsg_01Ak1oBrwhYbUNiWiRFJPMDpXQpFuqHuXuS95TgoXAPjer (mlt gazda)`. Fejlesztő a `master` ágba nem olvaszt, mainnel és ütközéssel nem foglalkozik (R1.8).
3. **PR:** egy PR = egy téma; kész PR „Ready for review”; a leírásban `Munkamenet: …`, a commit végén `Claude-Session:` (R1.9); „Gazda: …” kezdetű Issue a beolvasztandó PR-ral (R1.12).
4. **Licenc:** A kód fő licence **LGPL-2.1** (`COPYING`; a `src/framework/mlt_factory.c` fejléce "GNU Lesser General Public License", a verzió fájlonként ellenőrizendő); egyes modulok külön licencet hordoznak (pl. `src/modules/openfx/openfx/LICENSE.md`, `src/modules/plus/ebur128/COPYING`, `src/modules/rtaudio/LICENSE`). Kódot **innen az editorba** csak R3.1 szerint lehet átvenni (fájlfejléc marad, sor az átvett-kód nyilvántartásba ugyanabban a commitban), GPL-2.0-only, AGPL, licenc nélküli vagy zárt kód soha (R3.2). Átvétel előtt a fájl licencfejlécét ellenőrizd.
5. **Nyelv:** A tároló C/C++ (R5.4 hatálya alatt): a CFA4 saját kódja Rust az alap. Átvett kódot alapból Rustra portolunk, eredeti nyelven csak szerkesztőfolyamaton kívül, Rust-interfész mögött maradhat; az okot tervbe vagy ADR-be kell írni (R5.4).
6. **Platform:** új macOS/Windows/egyéb platformú munkafolyamat vagy csomagolás nem kerül be (R5.1); a meglévő upstream munkafolyamatok változatlanok maradnak, amíg külön terv nem dönt róluk.
7. **Márkanév:** az upstream neve **itt** természetes; az R3.5 (tiltott márkanevek) az editorra és az AI_modulesre vonatkozik, nem erre a forkra. A fork neve, jelei és szövegei **nem** kerülhetnek vissza az editorba.
8. **Tervek:** terv, jelentés, felmérés nem ebben a tárolóban, hanem a CFA4-Plans-ben készül, jóváhagyásra md fájlban, PR nélkül (R1.14, R1.14a).
9. **Upstream-szinkron:** a `master` követi az upstreamet; CFA4-változtatás külön ágon és PR-ban, az upstream-szinkron nem keveredik vele.

## Ellenőrizendő (NEM ELLENŐRZÖTT a fájl írásakor)
- Az LGPL-2.1 „or later” záradéka fájlonként: GPL-3-kompatibilitás (R3.3) csak „or later” esetén biztos; az átvétel előtt vizsgálandó.
- A `master` ág védelme (ruleset): a REST-lekérdezés 404-et adott; István állítja be, ha kell.
