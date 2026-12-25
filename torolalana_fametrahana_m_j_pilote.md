# Torolalana Fametrahana sy Fizarana **M$J pilote** (Maimaim-poana 100%)

Mba hahafahanao sy ny vadinao mampiasa ny **M$J pilote** eo amin'ny finday Android, ary ahafahana mizara azy amin'ny **Xender**, misy **dingana 3 tsotra** tsy andoavam-bola (gratuit tanteraka).

---

## Dingana 1 : Apetraka amin'ny Internet ny kaody (Hosting Maimaim-poana)

Satria ny **M$J pilote** dia fampiharana *React*, ilaina ny manome azy **rohy (lien)** azo idirana eo amin'ny finday.

1. **Tehirizo eo amin'ny solosaina (PC) ny kaody:**
   * Tsindrio ny bokotra **Download** (na *Copy*) amin'ny rakitra `App.jsx` ao amin'ny pejy fiasantsika.

2. **Mamorona tetikasa kely amin'ny [StackBlitz](https://stackblitz.com) na [GitHub](https://github.com) + [Vercel](https://vercel.com):**
   * *Fomba haingana indrindra:*

     1. Sokafy ny **[vercel.com](https://vercel.com)** dia midira (*Sign up / Login*) amin'ny kaonty **Google (Gmail)**-nao.

     2. Sokafy ny tetikasa React vaovao (na ampiasao ny *Vite React template*) ao amin'ny **GitHub**, soloina amin'ny kaodin'ny `M$J pilote` ny `src/App.jsx`.

     3. Ao amin'ny **Vercel**, tsindrio **Add New → Project**, fidio ilay tetikasa tao amin'ny GitHub, dia tsindrio **Deploy**.
   * **Vokany:** Rehefa vita ao anatin'ny 1 minitra dia mahazo rohy maimaim-poana ianao, ohatra: `https://mj-pilote.vercel.app`.

---

## Dingana 2 : Fametrahana eo amin'ny Android (PWA)

Io rohy `https://mj-pilote.vercel.app` io dia efa azo apetraka mivantana eo amin'ny Android **toy ny appli tena izy** (tsy misy navigateur):

1. Sokafy ilay rohy ao amin'ny **Google Chrome** eo amin'ny finday Android.
2. Tsindrio ny teboka telo (**⋮**) eo an-tampony havanana.
3. Fidio ny **"Installer l'application"** (na *"Ajouter à l'écran d'accueil"*).
4. Miseho eo amin'ny efijerin'ny findainao ny sary famantarana **M$J pilote**.

---

## Dingana 3 : Mamorona rakitra `.apk` azo zaraina amin'ny **Xender**

Raha te hizara ilay fampiharana amin'ny **Xender** ianao (tsy mila internet intsony ny mpandray rehefa mametraka azy), dia mila mamadika ilay rohy ho **`.apk`** isika amin'ny alalan'ny **PWABuilder** (fitaovana maimaim-poana avy amin'i Microsoft):

1. Mandehana ao amin'ny **[pwabuilder.com](https://www.pwabuilder.com)** amin'ny solosaina (PC).
2. Apetaho eo amin'ilay boaty ilay rohy **Vercel** (`https://mj-pilote.vercel.app`) dia tsindrio **Start**.
3. Rehefa vita ny fanamarinana, tsindrio ny bokotra **Package for stores**.
4. Fidio ny **Android → Generate Package**.
5. Alaivo (Download) ilay rakitra `.zip`. Ao anatin'io no misy ny rakitra **`M$J pilote.apk`** (na `app-release-unsigned.apk` / `signed.apk`).
6. **Alefaso eo amin'ny findainao** ilay rakitra `.apk`, tsindrio dia **Install** (*Ekeo ny "Sources inconnues" raha manontany ny Android*).
7. **Fizarana amin'ny Xender:** Sokafy ny **Xender** → *App* → fidio ny **M$J pilote** → *Send*!

---

## Fanamarihana lehibe : Fifampizarana "En temps réel" (Ianao sy ny vadinao)

Amin'izao fotoana izao, ny angon-drakitra ao amin'ny `M$J pilote` dia mbola voatahiry eo amin'ny finday tsirairay (*localStorage*). Mba hahafahanareo mivady **mahita mivantana ny fandaniana soratan'ny andaniny amin'ny fotoana tena izy (en temps réel)** sy **miditra amin'ny kaonty Google**, dia mila mampifandray azy amin'ny **Firebase** (maimaim-poana 100% avy amin'i Google) isika.

Raha vonona ianao amin'ny dingana manaraka, dia lazao fotsiny dia **omeko ny kaody Firebase** ary ampiko mivantana ao amin'ny `App.jsx`!
