DEVANSHI MAHARANI — ROYAL DARBAR (Final Package)
================================================

GitHub Pages par live karne ke liye:
1. GitHub par naya repository banayein (e.g. "devanshi-maharani").
2. Is zip ko extract karein. ZIP ke andar wale folder
   "DEVANSHI_MAHARANI_FINAL_PACKAGE" ke ANDAR ki saari files
   (index.html, assets/ folder, audio/ folder) repository ke
   root mein upload karein — bahar wale folder ko upload NA karein.
3. Repository Settings > Pages > Build and deployment:
   Source = "Deploy from a branch", Branch = main, Folder = /(root) > Save.
4. 1-2 minute mein site live:
   https://<aapka-username>.github.io/<repo-name>/

UPDATE (pehle se live hai to): repo mein purani files ko in nayi
files se replace karke commit kar dein, phir browser mein ek baar
Ctrl+Shift+R (hard refresh) karein.

Is build ke fixes:
- Freeze fix (continuous aarti camera choreography)
- Gallery jali plane rotation fix; safed light pool hataya
- GitHub Pages subpath ke liye relative paths (assets + audio)
- Aarti button: synchronous play + audio graph pehle click par prime
- SHARPNESS: Depth-of-Field blur HATAYA (poora scene dhundla karta tha),
  DPR cap 3.0 tak (browser zoom par bhi high-res render), MSAA 4x,
  marble texture 1024px + denser repeats, film grain kam

Is build ke naye sharpness fixes (purana DOF wala package replace karein):
- Post-processing composer ab browser zoom/DPR badalne par khud resync hota hai
  (pehle zoom par buffer purana chhota rehta tha -> upscaled blur). Ab 100%,
  125%, 150% har zoom par canvas hamesha full-resolution par render hota hai.
- Saare procedural textures 2x bade (damask/carpet 1024px, brocade/face/jali
  512px) aur anisotropy 16x — floor/walls par door se bhi pattern saaf.
- PerfMonitor ab sirf tab quality giraega jab fps 8 se neeche lagataar aaye
  (pehle 12/20 par gir jaata tha -> DPR cap -> dhundlapan).
- Throne dais par spotlight core ka safed blow-out kam kiya (glow balance).

Is build ke naye laptop-sharpness fixes:
- Laptop (high mode) ka floor reflection pehle sirf 256px par render hota tha
  aur heavily blur hota tha — poora floor doodhiya smear lagta tha (mobile
  low-mode plain floor isliye crisp tha). Ab reflection 1024px par hai,
  blur/mix kam, aur floor par alag marble-slab texture (tile grout + gehr veins).
- Damask wall pattern denser ([10,5]) aur zyada contrast wala.
- Film grain aadha (0.03 -> 0.015), bloom radius kam — zoom par kam softness.
- Composer watchdog: har frame check hota hai ki render-targets canvas
  buffer se match karein; browser zoom / display-scaling change par
  automatic resync (kisi timing path se chook nahi hogi).
- Environment reflections 128 -> 256 (one-time cost).

Is build mein LAPTOP ko MOBILE wale rendering path se match kiya gaya hai
(mobile par sab badhiya dikhta tha, laptop par nahi — farak yahan tha):
- Floor reflection (MeshReflectorMaterial) POORA HATAYA — ab har device par
  wahi plain polished-marble floor hai jo mobile par crisp dikhta tha.
  (Pehle laptop high-mode ka 256px/1024px reflection hi dhund ka asal kaaran tha.)
- High-mode ke extra platform lights aur zyada particle counts (dust/petals/
  haze) mobile ke barabar kar diye — extra wash khatm.
- LAPTOP SUPERSAMPLING: desktop par ab scene 1.5x native resolution par
  render hokar downscale hota hai (mobile screenshots jaisi crisp edges).
  Browser zoom / display scaling badalne par DPR auto-track hota hai.
  Agar laptop slow pade to PerfMonitor pehle ki tarah native-resolution
  plain mode par gira dega (phir bhi sharp floor hi rahega).

Is build mein WHATSAPP LEAD-FORM joda gaya hai:
- Visitor "राजकीय स्वीकृति भेजें" dabakar apna mobile number daale to
  uske WhatsApp mein Maharani ke number (9523525203) par addressed
  message taiyar khulta hai jisme uska number likha hota hai.
- Visitor bas "Send" dabata hai — message usi ke WhatsApp number se
  jata hai, isliye aapko saaf dikhega kisne bheja.
- Static site (GitHub Pages) par server nahi hota, isliye bina visitor
  ke Send dabaye automatic send possible nahi hai. Fully automatic
  chahiye to backend/API (WhatsApp Business API) setup hoga.
- Consent text bhi update hai — visitor ko pehle se saaf pata chalega
  ki number kahan jayega; "छोड़ें" se bina diye bhi aage badh sakta hai.

Is build ka fix: "फरमान की पुनः प्रार्थना करें" (Consider panel) button ab
aarti ko SHURU SE phir chalata hai — audio 0:00 par seek + play, camera
Phase-A se restart, purana decision reset. Pehle ye button sirf decision
panel par wapas bhejta tha, isliye aarti restart nahi hoti thi.
Real click se test kiya: click ke baad scene=aarti, phase=A, audio 0 se
aage badhta hua, zero errors.

Is build ka WhatsApp fix: pehle submit par site turant "दर्ज हो चुकी है"
dikha deti thi, isliye popup block ho ya visitor WhatsApp mein Send
dabana bhoole — number kabhi pahunchta hi nahi tha aur pata bhi nahi
chalta tha. Ab submit ke baad screen par bada "WhatsApp पर अपना नंबर
भेजें" button aata hai (popup block ho tab bhi yahi kaam karega) aur
saaf note hai ki WhatsApp mein Send dabana zaroori hai. Test se verify:
window.open sahi link (wa.me/919523525203 + number) kholta hai aur
fallback button screen par dikhta hai, zero errors.
Dhyaan dein: GitHub Pages static site hai — message visitor ke WhatsApp
se jata hai, isliye WhatsApp mein Send dabana hoga. Bina Send dabaye
koi bhi static-site tareeka number nahi bhej sakta.

Is build ka change: WhatsApp message mein ab SIRF number jata hai —
koi pre-written line ("मैंने साझा किया है...") nahi. Number khud
Devanshi apne WhatsApp se share karti hai, isliye extra text ki
zaroorat nahi. Test se verify: message text = "+91 98765 43210" only.

Note: Aarti audio "Aarti Prarambh" button ke click se shuru hoti hai
(browser autoplay policy) — pehle "Pravesh Karein" button dabana zaroori hai.

==================================================================
IS BUILD KA FIX: LAPTOP/PC PAR "KAHI KAHI BLUR"
==================================================================
Asal kaaran (isko headless browser me measure karke pakda gaya):
1. Laptop "high" mode me chalta hai, mobile "low" mode me.
2. PerfMonitor bahut jaldi quality gira deta tha: 4 windows (10 second)
   me fps 8 se neeche gire to quality "low" ho jaati thi. Purane laptop /
   integrated graphics / video call ya doosre tabs khule hone par ye
   aasani se ho jaata hai.
3. LOW mode ka nuksan laptop par:
   - DPR = min(devicePixelRatio, 2). Laptop ka devicePixelRatio 1 hota hai
     -> canvas sirf 1x par render hota hai (retina phone par 2x, isliye
     mobile par koi farak nahi padta).
   - MSAA poora BAND (multisampling 0) -> edges aur patli cheezein
     (jaali bars, pillars, railings, text) stair-step blur dikhte the
     -> "kahi kahi blur".
4. Iske upar procedural textures (marble floor, stone, damask, carpet,
   brocade) sirf 256/512 px thin, aur mesh par 3-10 repeat ke saath lagi
   thi -> ek texture pixel screen par 2-7 render pixel. Ye laptop par
   floor/pillars/walls ka dhundhlapan tha (mobile par DPR 3 hone se har
   texture pixel crisp rehta hai).

Ab kya badla:
- Desktop par quality girne se koi farak nahi padta: DPR kabhi 1x se
  neeche nahi jaata aur MSAA 4x hamesha on rehta hai.
  * high mode : DPR x 1.75  (laptop 1440x900 -> 2520x1575 = 4.0 MP)
  * low mode  : DPR x 1.5   (pehle 1.0x tha)
  * Cap: DPR 3.25 aur ~12 megapixel (retina laptop 1440x900@2x -> 3.04x,
    tablet/bade desktop bhi theek).
- Mobile ka behaviour bilkul pehle jaisa: low mode, DPR cap 2, MSAA off.
  (mobile 390x844@3x -> 780x1688, exactly jaise pehle tha)
- PerfMonitor ab sirf 5 windows lagataar 6 fps se neeche jaane par
  quality girata hai (pehle 4 windows @ 8 fps) -> normal laptop par
  quality "high" hi rehti hai.
- Procedural textures desktop par 2x resolution par bante hain
  (stone 256->512, brocade/face/jali 512->1024, marble floor 1024->2048).
  Mobile par purani hi sizes (fast + waisi hi crisp).
- Throne spotlight shadow map 1024 -> 2048, reflection/env bake 256 -> 512.

AGAR PROBLEM PHIR BHI DIKHE — ye ek baar karein:
Site ke URL ke aakhir me  ?diag=1  lagakar kholein, jaise:
   https://<username>.github.io/<repo>/?diag=1
Screen ke nichle baaye kone me chhota panel aayega jisme ye dikhega:
   quality: high ya low
   dpr: 1.00 / 1.25 / 1.50 (browser zoom)
   canvas buffer: 2520x1575
   render scale: 1.75x
   fps: 60
Us panel ka screenshot bhej dein. Isse turant pata chal jayega:
- agar "quality: low" likha ho -> quality giri hui hai (ab bhi image
  sharp rahegi, par agar aisa hai to PerfMonitor aur kam karna hoga)
- agar "render scale" 1.00x ke aas-paas ho -> DPR path me kuch aur wajah
  hai (browser zoom / display scaling)
- agar "fps" 20-30 se neeche ho -> CPU/GPU hi slow hai, tab scene ka
  bloom/vignette halka karna hoga.
Aur haan:  ?q=high  ya  ?q=low  URL me lagane se quality force bhi ki ja
sakti hai (test karne ke liye).

Deploy: pehle jaisa hi — repo ki purani index.html + assets/ ko in nayi
files se replace karke commit karein, phir browser me Ctrl+Shift+R
(hard refresh) karein, taaki purani cached JS file na chale.
