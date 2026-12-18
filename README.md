# Dr0go-OS v1.9 ANARCHO — Custom Firmware for M-VAVE FM-1

Firmware custom basato su **Felucca 1.8.5** trasformato in una macchina da live **anarcho-techno / industrial / acid** con **7 motori di sintesi**, **106 preset factory**, **Scramble & Evolve universali**, **Insert FX estremi** e **Performance DJ stile analogico**.

* **Web App / Emulatore Live:** `skriptico.github.io/dr0go-os/`
* **Pacchetto Android (`RemoteFM1`):** `felucca-1.9-DR0GO.rfm1`
* **Firmware Hardware (`M-VAVE FM-1`):** `build/felucca.fwsc`

---

## 1. I 7 Motori di Sintesi (106 Preset Factory)

Sfogliabili in **`PRESETS`** (Manopola 1 `ENG`, Manopola 2 `No.`):

1. **`BIAS`** *(16 preset)* — Sintesi percussiva e melodica a 6 oscillatori con morphing armonico (`HARM`, `MRPH`, `SPRD`, `FOLD`, `DECY`, `LIQD`, `GATE`, `TUNE`).
2. **`RUNGLER`** *(16 preset)* — Benjolin caotico a doppio oscillatore + shift-register loop + filtro SVF 12dB e bit-crusher (`RATE`, `LOOP`, `XMOD`, `FILT`, `DECY`, `RESO`, `BITS`, `TUNE`).
3. **`PUNCH`** *(16 preset)* — Sintesi percussiva e sub ad altissimo impatto con pitch-drop esponenziale e click FM (`BODY`, `SNAP`, `PENV`, `DRIV`, `DECY`, `CLCK`, `GATE`, `TUNE`).
4. **`FERAL`** *(16 preset)* — Oscillatore selvaggio a cross-feedback non lineare con wavefolder e filtro risonante (`WILD`, `FOLD`, `SYNC`, `FILT`, `DECY`, `RESO`, `GRIT`, `TUNE`).
5. **`ELDER`** *(16 preset)* — Sintesi additiva spettrale a 5 parziali + sub-ottava per pad oscuri, campane spettrali e droni (`SPEC`, `DETN`, `SUB`, `DARK`, `DECY`, `ATCK`, `GATE`, `TUNE`).
6. **`TINY`** *(16 preset)* — Micro-wavetable PWM / 8-bit chiptune / lo-fi aliaser con micro-arpeggio interno (`WAVE`, `CLCK`, `SUB`, `BITE`, `DECY`, `ARP`, `GATE`, `TUNE`).
7. **`DRUM`** *(10 kit)* — Batteria wavefolded a 8 corsie con saturazione finale (`KIT`, `TUNE`, `TONE`, `DECY`, `SNAP`, `KICK`, `COMP`, `DRV`).

---

## 2. Controlli Rapidi Live ("One-Click Chaos & DJ")

* **`ARP` (1 click singolo):** **SOUND SCRAMBLE Universale** su tutti e 7 i motori! Rimescola al volo kit/timbro, filtro, drive e inviluppo del motore attivo e ruota la trama geometrica sullo sfondo del display OLED.
* **`ENV` (1 click singolo):** **PATTERN CREATE & EVOLVE Universale** su tutti e 7 i motori!
  * Su **traccia vuota**: genera da zero un pattern nuovo di 16 step (groove industriale a 8 corsie su `DRUM`; linea acida/ipnotica in scala con accenti e slide sui synth).
  * Su **traccia con sequenza attiva**: fa evolvere il pattern mutando 4 step casuali ad ogni pressione!
  * *(Per aprire la pagina manuale dell'inviluppo: **`GLO` + `ENV`**).*
* **`OCT-` / `OCT+` (Vinyl Pitch & Nudge):**
  * **Tap rapido (`≤ 180 ms`):** `−1 BPM` o `+1 BPM` permanente (come il pitch fader di un giradischi).
  * **Pressione lunga (`> 180 ms`):** nudge temporaneo `−4 BPM` o `+4 BPM` finché tieni premuto; al rilascio torna al BPM originale al millesimo!
  * *(Per cambiare ottava della tastiera: **`GLO` + `OCT-` / `OCT+`**).*

---

## 3. Insert FX Custom (`FX > INSERT`)

Oltre agli effetti classici (`SOFT`, `HARD`, `FOLD`, `FUZZ`, `CRUSH`, `PHASR`, `FLANG`, `CHOR`), Dr0go-OS include 4 Insert FX su misura:

* **`COMB`:** Risonatore Karplus-Strong / Flanger metallico (`TUNE`, `FDBK`, `DAMP`).
* **`COMP`:** Compressore / Limiter pumping con attack lampo e makeup drive (`THRS`, `REL`, `GAIN`).
* **`RING`:** Ring Modulator metallico con FM della portante (`FREQ`, `FM`, `TONE`).
* **`DEST`:** Wave-Destroyer con doppio wavefolder, rectifier octave-fuzz e bit-mangler (`FOLD`, `RECT`, `BITS`).

---

## 4. Performance FX Live (`FX` Layer)

* **Filtri `LPF` e `HPF` ("stile Fatboy Slim"):** chiusura/apertura rapida mentre tieni premuto il tasto e risalita/discesa analogica fluida di **~900 ms** al rilascio.
* **`TAPE STOP`:** frenata vinile profonda su **4 beat interi (~2 secondi)**.

---

## 5. Installazione

* **Web App (PC / Smartphone):** apri `skriptico.github.io/dr0go-os/` e tocca `⛶ FULL` (o *Aggiungi a schermata Home*).
* **Android (`RemoteFM1`):** importa il file `felucca-1.9-DR0GO.rfm1`.
* **Hardware `M-VAVE FM-1`:** collega via USB, entra in modalità update (`OCT-` + `OCT+` all'accensione), flasha `felucca.fwsc` e attiva **`MENU > SYSTEM > CPU2 > ON`**.
