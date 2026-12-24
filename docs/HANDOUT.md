# Into the Dead – PS-Vita-Port: Übergabe für einen neuen Chat

Diese Datei ist für einen **neuen Claude-Chat** geschrieben. Wer sie liest, soll ohne weitere
Erklärung am Port weiterarbeiten können. Stand: Build `7b6bd5d` (Branch
`claude/new-session-ng36ru`).

---

## 1. Arbeitsregeln mit dem Nutzer

- Der Nutzer schreibt und liest **Deutsch**, oft schnell getippt mit Tippfehlern. Er testet auf
  einer echten PS Vita und schickt den Inhalt von `ux0:data/intothedead/` als Upload: `log.txt`,
  manchmal Core-Dumps (`*.psp2dmp`), `glitch_*.txt`, Screenshots `shot*_screen.tga` und
  `shot*_target.tga`, außerdem `prefs.txt`.
- **Jede neue VPK schickst du ihm als Datei im Chat** (SendUserFile). Keine Pull Requests.
- **Commits und Pushes nur auf den Branch `claude/new-session-ng36ru`.** Commit-Nachrichten
  enden mit
  ```
  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: <Link der aktuellen Sitzung>
  ```
  Keine Modell-IDs in Commits oder Code.
- Das Repo ist **öffentlich**: keine APK, keine Spieldateien und keine Spielgrafiken committen.
  Offizielle LiveArea-Bilder entstehen nur lokal (siehe Abschnitt 9).
- **Erste Logzeile prüfen:** `Into the Dead loader starting (build <sha>)`. Der Nutzer hat oft
  versehentlich die alte VPK getestet oder ein altes Log noch einmal hochgeladen. Kurz `cmp` gegen
  frühere Uploads laufen lassen.
- Der Nutzer will, dass das Spiel **wie das Original aussieht und spielt**. Optimieren ja,
  Effekte entfernen nein.
- Er hat **CapUnlocker** installiert, damit hat das Spiel den 4. CPU-Kern. „Hohe Details“ im
  Spiel soll aus bleiben, weil der Speicher sonst nicht reicht (Absturz belegt).

---

## 2. Das Spiel und der Ansatz

- APK: `com.sidheinteractive.sif.DR` 2.7.1 (PikPok), **Unity 2020.3.42f1, IL2CPP**, armeabi-v7a
  (32 Bit; die Vita kann kein 64 Bit). Daten in der APK (`assets/bin/Data/data.unity3d`, 94 MB,
  LZ4HC-Chunks), keine OBB.
- **Loader-Port:** Die originalen Android-ARM-Bibliotheken `libunity.so` und `libil2cpp.so`
  laufen unverändert. Der Loader (`eboot.bin`) bildet Android, bionic-libc, Java/JNI, EGL/GLES,
  Audio und Eingabe auf der Vita nach.
- Basis: Ninja-Arashi-Port (`RONIN0095/ninja-arashi-ps-vita`, Unity 6, gleicher Loader), der
  seinerseits auf dem Ninjago-Port und dem soloader-boilerplate aufbaut. Bibliotheken: so_util,
  FalsoJNI, vitaGL (Submodul mit Patches), kubridge.

### Voraussetzungen auf der Vita

- `kubridge.skprx` **≥ 0.3** (wird für den Abort-Handler gebraucht) und `libshacccg.suprx`
- `ux0:data/intothedead/base.apk` (eigene APK, umbenannt)
- optional CapUnlocker (4. Kern, wird erkannt), VitaGrafix stört nicht

### Daten auf der Vita (`ux0:data/intothedead/`)

| Datei/Ordner | Inhalt |
|---|---|
| `base.apk` | APK des Nutzers |
| `lib/` | Beim ersten Start aus der APK geholte `libunity.so`/`libil2cpp.so` |
| `assets/...` | Bei Bedarf aus der APK entpackte Dateien (CRC-geprüft) |
| `crc_ok.txt` | Liste der schon geprüften entpackten Dateien |
| `log.txt` | Log des Loaders (wichtigste Quelle) |
| `prefs.txt` | PlayerPrefs (SharedPreferences), Zeilen `typ schlüssel wert` |
| `texcache/pack.bin` + `pack.idx` | Textur-Cache (umgewandelte Texturen) |
| `shader_cache_version.txt` | Version des Shader-Übersetzers (bei Änderung Cache neu) |
| `ux0:data/shader_cache/ITDD00001.pack` | vitaGL-Shader-Cache als eine Pack-Datei |
| `tilt_off.txt` | Neigungssteuerung aus (SELECT im Run schaltet um) |
| `depth_store.txt` | schaltet das Laden/Speichern des Tiefenpuffers wieder ein (Notfall) |
| `cpu_present4` | wird geschrieben, wenn der 4. Kern frei ist |
| `glitch_<frame>.txt`, `shot<frame>_*.tga` | Diagnose L+R+↓ |

---

## 3. Bauen

- **Nur über GitHub Actions** (`.github/workflows/build.yml`): Host-Checks
  (`tools/check_imports.py`, `tools/shader_test.c`), dann VitaSDK-softfp + vdpm + neue
  psp2-Header, `cmake` → `build/intothedead.vpk`. Das Ergebnis landet zusätzlich auf dem Branch
  **`builds`** (Commit „Build of <sha>“, Datei `intothedead.vpk`). Ein Build dauert ~2–3 Minuten.
- So holst du die VPK:
  ```sh
  git fetch -q origin builds && git log -1 --format=%s FETCH_HEAD   # muss den neuen SHA nennen
  git show FETCH_HEAD:intothedead.vpk > <scratchpad>/intothedead.vpk
  ```
  Status und Fehlerlog per REST: `gh api repos/RONIN0095/Into-The-Dead-PS-Vita/actions/runs?per_page=1`
  bzw. `.../actions/jobs/<id>/logs` (GraphQL geht hier nicht).
- Warteschleifen über mehrere Minuten wurden öfter von der App abgebrochen: lieber im
  Hintergrund laufen lassen (`run_in_background`) und nur einzeln nachsehen.
- Lokal gibt es kein komplettes VitaSDK. Falls `/opt/vitasdk` existiert, geht
  `arm-vita-eabi-gcc -fsyntax-only` auf einzelne Dateien. Typische CI-Fehler: falsche
  psp2-Header-Namen (`psp2/io/fcntl.h`, nicht `psp2/kernel/iofilemgr.h`), fehlende Konstanten
  (`SCE_KERNEL_CPU_MASK_USER_3` selbst definieren), Funktionen ohne Stub (`sceKernelGetProcessorId`).
- `CMakeLists.txt`: Titel-ID `ITDD00001`, `ATTRIBUTE2=12` (erweiterter Speicher), vitaGL-Flags
  `SOFTFP_ABI=1 NO_SPLASHSCREEN=1 HAVE_SHADER_CACHE=1 NO_DEBUG=1 SAFE_UNIFORMS=1 STORE_DEPTH_STENCIL=1`,
  `--wrap` auf `sceGxmShaderPatcherCreate*`, `sceGxmBeginScene/EndScene/Draw/Reserve*DefaultUniformBuffer`
  (für den Profiler). Die Patches `extras/patches/vitagl-*.patch` werden alphabetisch angewendet.

---

## 4. Dateien im Repo (was wo steht)

| Datei | Zeilen | Inhalt |
|---|---|---|
| `source/main.c` | 374 | Start, Ordner, Heap (`_newlib_heap_size_user` = **52 MB**), Hauptschleife, Watchdog, `[HITCH]`/`[RUN]`-Statistik, START+SELECT (1 s) = sauber beenden, L+R+SELECT (3 s) = Core-Dump |
| `source/utils/init.c` | 80 | Takt 444/222/222/166, kubridge-Check, Module laden |
| `source/utils/glutil.c` | 45 | vitaGL-Init (960×544, kein MSAA, Circular-Pool 16 MB), Tiefenpuffer-Schalter |
| `source/na_modules.c` | 525 | Laden von libil2cpp (**0x98100000**) und libunity (**0x9A400000**), `dlopen`/`dlsym`/`dladdr`, `dl_unwind_find_exidx`, `dl_iterate_phdr` |
| `source/na_dynlib.c` | 1636 | Unity-spezifische Imports: stdio, `sysconf`, Properties, Futex (Scheiben 4→128 ms), **Signale/GC**, SIGSEGV über kubridge, Locale, `getenv` |
| `source/dynlib.c` | 954 | allgemeine Importtabelle (soloader-boilerplate) |
| `source/reimpl/mem.c` | 1009 | `mmap`/`munmap`/`mprotect`: Reservierungen (kubridge), Pool 240 MB, Arena, `na_mmap_teardown` |
| `source/reimpl/pthr.c` | 643 | pthreads (bionic-Strukturen, Stacks 256 KB–1 MB, Thread-Trampolin, CPU-Maske) |
| `source/reimpl/errno.c` | 207 | **errno pro Thread** (siehe Abschnitt 8.1) |
| `source/reimpl/io.c` | 277 | fopen/open-Umleitungen (`/proc`, `/sys`, APK → `na_apkcache`) |
| `source/na_apk.c` | 479 | ZIP-Verzeichnis, Pfade in der APK → `assets/...` entpacken + CRC |
| `source/na_apkcache.c` | 336 | Block-Cache für `base.apk` (64-KB-Blöcke, 5 MB) + **Vorauslesen** (4 Blöcke am Stück, Thread liest 8 voraus) |
| `source/na_filecache.c` | 383 | Datei-Cache (aus Ninja Arashi) |
| `source/jni_objects.c`, `java.c` | 998 | Java-Objektmodell auf FalsoJNI |
| `source/na_java.c` | 1000 | Java-Methoden: Context, Build, Display, File, StatFs, SharedPreferences, Intent-Extra „unity“ (memorysetup), FMOD-Klasse … unbekannte Methoden werden geloggt und neutral beantwortet |
| `source/na_unity.c` | 185 | Startsequenz: `JNI_OnLoad` → `initJni` → `nativeRecreateGfxState` → `nativeResume` → `nativeFocusChanged` → `nativeRender`-Schleife (Signaturen werden geprüft) |
| `source/na_android.c` | 441 | ALooper, ANativeWindow, ASensor (echte Neigung über `sceMotion`, Callback aus der Hauptschleife), AChoreographer |
| `source/na_looper.c` | 468 | Looper/Handler/HandlerThread/Choreographer |
| `source/na_egl.c` | 361 | EGL auf vitaGL, Swap mit **30-fps-Pacing im Run** (31 ms), Profiler-Hook |
| `source/na_gles3.c` | 3476 | GL-Schicht: Funktionssuche, ES3-Ergänzungen, **RT-Skalierung 3/4**, Viewport/Scissor logisch, Textur-Cache-Pack, Shader-Ersetzungen, Draw-Checks, Frame-Trace, GPU-Profiler, Mündungsfeuer-Log |
| `source/na_shaders.c` | 285 | GLSL ES 3.00 → 1.00 (in ITD weniger wichtig, Unity 2020.3 liefert GLSL 1.00) |
| `source/na_fmod.c` | 133 | **`org.fmod.FMODAudioDevice`** → `sceAudioOut` (das ist der Spielton) |
| `source/na_sles.c`, `na_aaudio.c` | | OpenSL ES/AAudio (aus Ninja Arashi; in ITD nicht der aktive Weg) |
| `source/na_input.c` | 504 | Touch → MotionEvent (Android-Pointer-Slots), Tasten → KeyEvent, Diagnose-Kombis, Input-Probe |
| `source/na_pad.c` | 343 | **Controller-Hook**: ersetzt `script_controllerInputManager.Update` (Menüs, Lenken, Schießen, Pause, Neigung) |
| `source/na_hud.c` | 210 | Quality-Settings per IL2CPP-icall (`masterTextureLimit=1`, AA/Aniso/Schatten/Soft-Particles aus, skinWeights ≤ 2, `backgroundLoadingPriority=High`, `targetFrameRate 60`) |
| `source/na_cores.c` | 75 | 4. CPU-Kern erkennen (Testthread nur auf Kern 3) |
| `source/na_threads.c`, `na_trace.c` | | Thread-Report für Hänger, Aufzeichnung der Loader-Aufrufe des Hauptthreads |
| `source/na_stats.h` | | Zähler pro Frame (Draws, Texturen, Links, Swap …) |
| `extras/patches/` | | 9 vitaGL-Patches (Abschnitt 6) |
| `extras/livearea/` | | selbst gezeichnete LiveArea (aus `tools/livearea.py`) |
| `extras/cpuinfo`, `cpu_present`, `meminfo` … | | Dateien, auf die `/proc` und `/sys` umgeleitet werden |
| `tools/check_imports.py` | | jeder Import von `docs/imports/*.txt` hat einen Tabelleneintrag |
| `tools/shader_test.c`, `extract_shaders.py` | | Shader-Übersetzer am PC testen |
| `tools/livearea.py` | | LiveArea-Bilder selbst zeichnen (Pillow, numpy) |
| `tools/livearea_official.py` | | **offizielle LiveArea aus der eigenen APK** in eine fertige VPK setzen (UnityPy) |

---

## 5. Technik im Detail

### 5.1 Speicher (`reimpl/mem.c`, `main.c`)

- Die App hat im erweiterten Modus ~365 MB. Bibliotheken ~58 MB, newlib-Heap 52 MB.
- **Pool 240 MB**, vor vitaGL genommen: 192 MB Hauptspeicher in 16-MB-Blöcken, 2 CDRAM-Blöcke
  (32 MB) und ein phycont-Block (16 MB). CDRAM-Seiten werden über kubridge normal gecacht
  gemappt und vorher mit einer Testseite geprüft.
- Unity reserviert mit `mmap(PROT_NONE)`. Ab 1 MB ist das nur Adressraum
  (`kuKernelMemReserve`). Speicher kommt bei `mprotect`/`MAP_FIXED` bzw. beim ersten Zugriff
  (`kuKernelMemCommit` mit Pool-Block). RW-Mappings ≥ 4 MB sind ebenfalls Reservierungen. Für
  16 KB bis 4 MB gibt es eine 96-MB-Arena. Freigegebene Reservierungen werden wiederverwendet,
  der Port gibt nie Speicher an das System zurück.
- Texturen in halber Größe (`masterTextureLimit = 1`), sonst sind VRAM und Pool beim Run-Start
  voll.
- Die `[MEM]`-Logzeile zeigt Pool frei, Heap, VRAM, vitaGL-RAM, phycont und verwalteten Heap.
  Mit „Hohe Details“ war VRAM bei ~0,5 MB → Absturz.

### 5.2 Garbage Collector ohne Unix-Signale (`na_dynlib.c`, „Signals between threads“)

- Boehm-GC von IL2CPP hält Threads mit `pthread_kill(SIGPWR)` an, der Handler wartet in
  `sigsuspend` auf SIGXCPU. Die Vita kann Threads nicht unterbrechen.
- Lösung: Pending-Bit pro Thread. Zugestellt wird an **Zustellpunkten**: Futex, Mutex, Condvar,
  Semaphor, `usleep`/`nanosleep`/`sched_yield` (alle in kurzen Scheiben) sowie für den
  Hauptthread zwischen den Frames (`na_sig_poll()`). Der Thread führt den Handler selbst aus,
  davor `__builtin_unwind_init()`.
- Log: `GC thread stops: N signals sent, N delivered`. Vorher lief er mit `GC_DONT_GC=1`, dann
  war der Speicher nach 1–2 Runs voll.
- SIGSEGV/SIGBUS: `kuKernelRegisterAbortHandler`. Der fehlerhafte Thread springt in den Handler
  (gebraucht von `GC_find_limit`, das per `longjmp` zurückspringt). Nur Handler in libil2cpp
  bekommen Faults, sonst gibt es einen normalen Absturz mit Core-Dump.
- Beim Beenden (`na_exiting`) parkt der Abort-Handler die Threads.

### 5.3 Module

- Feste Ladeadressen, damit Log-Adressen über Builds hinweg vergleichbar bleiben. Notation im
  Log: `U+offset` (libunity), `I+offset` (libil2cpp), `L+offset` (Loader).
- libmain.so wird nicht geladen. `dlopen("libil2cpp.so")` liefert das geladene Modul und führt
  beim ersten Mal die Konstruktoren aus.
- `dl_unwind_find_exidx` muss echt sein, sonst endet jede C#-Exception (= C++-Exception) mit
  `abort`.

### 5.4 Java und Unity-Start

- Unbekannte Java-Methoden werden **einmal geloggt** (`[JAVA] default answer for …`) und neutral
  beantwortet (0, `""` oder ein neues Objekt der Rückgabeklasse). Werbung und Analytics laufen
  ins Leere.
- Das Intent-Extra „unity“ ist Unitys Kommandozeile mit kleineren `-memorysetup-*`-Blöcken.
- Natives werden beim `RegisterNatives` mit Signatur geloggt (`[natives] …`).

### 5.5 APK lesen und Ladezeit

- Pfade `<APK>/assets/bin/Data/...` → entpacken nach `ux0:data/intothedead/assets/...`, mit
  CRC32-Prüfung. `.split*`-Dateien liest Unity selbst.
- `base.apk` per `fopen` läuft über `funopen` → **Block-Cache** (`na_apkcache.c`). newlib warf
  sonst bei jedem `fseek` den Puffer weg: Das Menü brauchte 100 s, später 56 s.
- **Neu in 7b6bd5d, noch nicht auf der Vita getestet:** Vorauslesen. Die Karte liefert in
  64-KB-Stücken nur ~7,5 MB/s. Beim Start bis zum Menü fielen ~8,5 s Kartenzeit an, beim großen
  Ladeschritt ~6,4 s. Die `[apkcache]`-Zeilen zeigen jetzt `read ahead (waits)`.
- Messwerte vor dem Vorauslesen: Start bis Menü ~30 s (davon Libs laden ~4 s, mit voller
  Kartengeschwindigkeit, nicht weiter zu verkürzen), erster Run-Start ~27 s, weitere Runs ~12 s.
  Der Rest ist Unitys CPU-Arbeit.

### 5.6 Grafik (`na_gles3.c`, vitaGL)

- Unity holt alle GL-Funktionen per `eglGetProcAddress`. Suchreihenfolge: eigene Tabelle →
  vitaGL → NULL (mit Logzeile `[GL] … MISSING`).
- **RT-Skalierung**: Render-Targets in Bildschirmgröße werden mit `RT_SCALE_NUM/DEN` gerendert,
  aktuell **3/4** (720×408). Unity glaubt weiter an 960×544. Viewport/Scissor werden logisch
  gespeichert und beim FBO-Wechsel neu gesetzt.
- Verlauf der Auflösung:
  - 3/4 mit Tiefenpuffer-Store: 67 ms pro Frame.
  - 5/8: ~32 ms.
  - Seit dem Tiefenpuffer-Patch wieder 3/4: Draws nur ~2,5 ms pro Frame, GPU nicht mehr der
    Engpass.
- Tiefe/Stencil bleiben auf dem Chip (Patch `depth-store-switch`; Notfall:
  `depth_store.txt`).
- Shader-Ersetzungen: Die Post-Processing-Kopie mit emuliertem NaN-Check (`op_or`) wird durch eine
  einfache Kopie ersetzt (−13 ms). Schatten-Caster-Programme werden übersprungen.
- `glCullFace(GL_FRONT)` → Windung umdrehen. `glColorMask(0,0,0,0)` → Blend (ZERO, ONE).
- **Uniform-Arrays**: `glGetActiveUniform` hängt `[0]` an (außer bei `hlslcc_mtx*`), und
  `glGetUniformLocation` entfernt es wieder. Vorher lehnte Unity die Lichtliste ab
  (`unsupported array parameter 'unity_LightColor'`).
- Textur-Cache: umgewandelte Texturen in `texcache/pack.bin` + `pack.idx` (Einträge: name[56],
  off, size). Alte Einzeldateien werden beim ersten Lesen übernommen.
- **Pacing:** Im Run (`na_pad_mode == 2`) wird frühestens 31 ms nach dem letzten Swap getauscht.
  Das gibt mit Vsync gleichmäßige 30 fps. Menüs laufen mit 60.

### 5.7 Ton (`na_fmod.c`)

- FMOD von Unity 2020.3 nutzt die Java-Klasse `org.fmod.FMODAudioDevice`. Ein Thread ruft
  `fmodProcess` (füllt einen direkten ByteBuffer) und schreibt auf einen `sceAudioOut`-BGM-Port
  (24 kHz, 512 Frames). `fmodGetInfo`: 0 Rate, 1 Pufferlänge, 2 Pufferanzahl, 3 Mixer läuft,
  4 Kanäle. Ohne diese Klasse war das Spiel stumm.

### 5.8 Eingabe (`na_input.c`, `na_pad.c`)

- Touch: Android-Pointer-IDs (kleinster freier Slot). Vita-IDs bis 127 wurden ignoriert, weil ID 0
  fehlte. Cursor und Key-Events nur, wenn `na_pad` nicht aktiv ist.
- **Controller-Hook** auf `script_controllerInputManager.Update` (RVA `0xA73740`; erste Worte
  werden geprüft: `0xe92d4c10`, `0xe5c0102d`). Das Generic-Gamepad wird als verbunden markiert
  (Feld `0x44+0x10`).
  - Menüs: Steuerkreuz/Stick mit Wiederholung, ✕ bestätigen, ○ zurück, L/R Tabs.
  - Run (`MGR_INPUT_MODE`=2): Lenkung in `TC_STEERING 0x30` mit `TC_USED_STICK 0x48`. Neigung
    über `na_motion_gravity_x`. ✕/□/R schießen (`TouchControls2.SetShoot` `0x6982AC`). START
    pausiert, SELECT-Tipp schaltet die Neigung um.
  - Weitere RVAs stehen oben in `na_pad.c` (alle für libil2cpp 2.7.1).

### 5.9 4. CPU-Kern (`na_cores.c`)

- Ein Testthread nur auf Kern 3. Läuft er innerhalb von 200 ms, meldet der Loader Unity 4 Kerne
  (sysconf, `/sys/.../present`, Affinität), und Spiel-Threads bekommen die Maske 0xF0000.
  Logzeile: `Fourth CPU core: unlocked …` oder `locked …`.

---

## 6. vitaGL-Patches (`extras/patches/`)

| Patch | Zweck |
|---|---|
| `failed-shaders` | Übersetzungsfehler loggen statt abstürzen |
| `scene-errors` | Fehler von `sceGxmBeginScene` merken |
| `shader-pack` + `shader-pack2-failcache` | Shader-Cache als eine Pack-Datei; fehlgeschlagene Shader merken |
| `zz-program-check` | Draws mit kaputtem Programm überspringen |
| `zzz-buffers-in-use` | Puffer, aus denen im Frame schon gezeichnet wurde, beim Überschreiben kopieren |
| `zzzz-attrib-offsets` | ein Stream pro Attribut |
| `zzzzz-upload-scope` | komprimierte Uploads ohne Überlauf des Circular-Pools |
| `zzzzzz-depth-store-switch` | Laufzeitschalter `vgl_store_depth_stencil` (Standard: aus) |

So erstellst du einen neuen Patch: Datei in `lib/vitagl/source` ändern (das Submodul enthält die
schon angewendeten Patches), mit `diff -u --label a/source/x.c --label b/source/x.c` gegen eine
Kopie vergleichen und unter einem Namen ablegen, der alphabetisch hinter den bisherigen liegt.

---

## 7. Diagnose und Werkzeuge

- **`log.txt`-Zeilentypen:**
  - `[HITCH]`: Frames über 40 ms (max. 400 Zeilen; Ladeframes über 1 s immer), mit Phasen und
    Zählern.
  - `[RUN]`: alle 300 Run-Frames: fps, Arbeitszeit, Swap-Wartezeit, Frames über 40 ms; dazu
    Aufteilung Unity / Draw-Calls / Texturen / GPU-Aufrufe.
  - `[MEM]`, `[apkcache]`, `[apk]`, `[GL]`, `[JAVA]`, `[natives]`, `[pad]`, `[HUD]`.
  - `[FLASH]`: Mündungsfeuer-Messung.
  - `[PROF]`: Shader-Quelltexte und Profiler-Ergebnisse.
- **Tastenkombinationen:**
  - **L+R+↓**: Frame-Trace und Screenshot (`glitch_<frame>.txt`: Spalten Frame, Draw, Programm,
    Textur, Indizes, o2w-Skalierung/Verschiebung).
  - **L+R+↑**: GPU-Profiler. Erst 120 Frames CPU/GPU-Aufteilung mit `sceGxmFinish`, dann wird
    jedes Programm in 10-Frame-Blöcken weggelassen.
  - **START+SELECT 1 s**: sauberes Beenden.
  - **L+R+SELECT 3 s**: Core-Dump.
- **Watchdog**: Nach 10 s ohne Fortschritt kommt ein Thread-Report (Zustand, CPU-Zeit, Futex,
  Stack-Adressen), nach 30 s ein absichtlicher Crash mit Core-Dump.
- **Core-Dumps**: Mit einem eigenen kleinen Python-Skript auswerten (pyelftools: gzip-ELF,
  Notes `MODULE_INFO` und Threads, Register, Stack → Modul+Offset). Danach
  `llvm-objdump -d --triple=armv7a|thumbv7` auf die Original-`.so` aus der APK, PLT-Slots über
  `llvm-objdump -R` den Imports zuordnen. `vita-parse-core` direkt auszuführen wurde einmal vom
  Berechtigungssystem abgelehnt; das nicht umgehen.
- **UnityPy** auf die eigene APK, um Texturen, Materialien, Shader, GameObjects und
  AnimationClips zu analysieren. Die APK liegt nicht im Repo und nicht in einem neuen Container;
  wenn du sie brauchst, bitte den Nutzer, sie hochzuladen.

---

## 8. Gelöste Fehler (wichtig, nicht wieder einbauen)

1. **errno als gemeinsamer Zeiger in die Übersetzungstabelle.** Das Spiel schrieb errno und
   zerstörte damit die Tabelle. Danach kam bei `sem_timedwait` ein falsches errno an, und IL2CPP
   brach ab (`Abort called from` I+3ffeb0). Das passierte zufällig, oft beim ersten Start. Jetzt
   gibt es Slots pro Thread (`reimpl/errno.c`).
2. **OOM beim Run-Start:** Reservierungen kosteten echten Speicher → Pool und Reservierungen,
   halbe Texturen, mehr Pool aus CDRAM/phycont.
3. **Schwarzer Bildschirm:** Ein 8-MB-Memblock für den APK-Cache nahm dem Kernel den Platz für
   Thread-Stacks (`pthread_create` = 11) → Cache aus dem mmap-Pool.
4. 9-MB-mmap scheiterte (kam aus dem Heap) → große RW-Mappings als Reservierungen.
5. Bild zu klein mit skalierten RTs → Viewport/Scissor logisch.
6. Kein Touch → Pointer-Slots. Neigung tot → Sensor-Callback aus der Hauptschleife.
7. Stumm → `FMODAudioDevice`.
8. Ein automatischer Frame-Trace bei Frame 600 ließ Runs ~10 s einfrieren → abgeschaltet.
9. 3/4-Auflösung mit Tiefenpuffer-Store → 15 fps. Patch `depth-store-switch`, danach ist 3/4
   tragbar.
10. Absturz mit „Hohe Details“: Speicher voll (VRAM 0,5 MB frei). Einstellung aus lassen.
11. Lichtliste abgelehnt → `[0]`-Namen bei Uniform-Arrays.

---

## 9. LiveArea

- Repo/CI: `extras/livearea/*.png` stammen von `tools/livearea.py` (selbst gezeichnet: Himmel,
  Fichten, Mast, Rauch, Zombie-Silhouetten, abgenutzter Titel).
- **Offizielle LiveArea, nur lokal und nur an den Nutzer:**
  `python3 -I tools/livearea_official.py <APK> <ci.vpk> <out.vpk>`. Das Skript nimmt App-Icon,
  den roten Zombie-Hintergrund des adaptiven Icons und `logo_intothedead_ugui` aus den
  Unity-Daten (braucht Pillow, numpy, UnityPy). Der Nutzer wollte seit Build 71eb97f **immer die
  Version mit offizieller LiveArea**. Dafür braucht der neue Chat die APK (vom Nutzer hochladen
  lassen). Ohne APK die CI-VPK schicken und das dazusagen.
- Nach einem LiveArea-Wechsel muss der Nutzer eventuell neu installieren (die Daten in `ux0:data`
  bleiben erhalten).

---

## 10. Offene Punkte (nach Priorität)

1. **Ladezeit** (aktueller Wunsch des Nutzers): Build `7b6bd5d` mit Vorauslesen testen lassen. Im
   Log die `[apkcache]`-Zeilen (Kartenzeit, read ahead, waits) und die großen `[HITCH]`-Frames mit
   den Werten oben vergleichen. Danach mögliche nächste Schritte:
   - `RUN`/`AHEAD` größer machen.
   - Einen eigenen Cache bzw. Vorauslesen für die entpackten Dateien unter `assets/`.
   - Eine Vorab-Liste der beim Start gelesenen Blöcke (Prefetch beim Start).
   - Textur-Cache-Lesen/-Entpacken (~1,4 s im Menü-Ladeschritt) beschleunigen.
2. **Mündungsfeuer der Pistole fehlt.** Aus den Spieldaten bekannt: Mesh `muzzle_flash`
   (SkinnedMeshRenderer/MeshRenderer), Material `muzzleFlashFront_M`, Shader
   **`Custom/Particles/Additive`** (Fragment mit `_TintColor`, `_EmissionGain`, Blend SrcAlpha/One),
   Textur `muzzle_flash`, hängt an `muzzle_flash_joint`. Die Legacy-Animation `fire` skaliert
   diesen Joint kurz hoch. Build `2fcab8a` (auch in `7b6bd5d`) loggt `[FLASH]`, wenn ein
   `_TintColor`-Shader im Run sichtbare Fläche zeichnet. Auswertung:
   - Keine Zeile beim Schuss → Joint-Skalierung/Skinning/Animation prüfen. Die CPU-Skinning-
     Ausgabe ist ein dynamischer VBO, eventuell gehen dort Updates verloren.
   - Zeilen da → Farbe/Blend/Tiefe prüfen.

   Bisher ausgeschlossen: der Licht-Array-Fix (half nicht), die Qualitätsstufe (Level 0,
   0 Pixel-Lights) und „Hohe Details“.
3. **Leistung spät im Run:** 25–27 fps statt 30, weil Unitys CPU-Arbeit ~37 ms pro Frame braucht
   (Draws nur ~2,7 ms). Ursache vermutlich die vielen Zombies (Animator, CPU-Skinning).
   `skinWeights` war schon ≤ 2.
4. **Exit-Freeze** beim Verlassen über die LiveArea (START+SELECT funktioniert). Mögliche Ursache
   sind die HAS_BASE-Mirrors der Pool-Blöcke; noch offen.
5. Seltener Unity-Absturz bei `U+386d1c` (nicht reproduziert; eventuell war das der errno-Fehler).
6. Ein Absturz mit „Hohe Details“ zeigte im Core-Dump libunity+0x3694ee bei vollem Speicher. Das
   ist erledigt, solange die Einstellung aus bleibt.

---

## 11. Erste Schritte im neuen Chat

```sh
git clone https://github.com/RONIN0095/Into-The-Dead-PS-Vita.git into-the-dead-ps-vita
cd into-the-dead-ps-vita && git checkout claude/new-session-ng36ru
git submodule update --init --recursive   # vitaGL usw., nur falls lokal gebraucht
git fetch origin builds && git log -1 --format=%s FETCH_HEAD
```

Danach den Nutzer nach dem Log vom aktuellen Build fragen (erste Zeile prüfen!), auswerten,
ändern, pushen, auf „Build of <sha>“ warten und die VPK schicken (mit offizieller LiveArea, wenn
die APK vorliegt).
