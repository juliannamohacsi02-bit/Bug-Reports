# Bug-Reports
Hungarian

**VALÓS HIBAJEGY:**

**Bug ID:** MEDIAMARKT-001<br>
**Title:** „A következő 12 termék megjelenítése” gomb nem működik a www.mediamarkt.hu oldalon<br>
**Environment:**<br>
- Application: Website<br>
- Browser: Google Chrome<br>
- OS: Windows 11<br>
- Environment: Production<br>

**Precondition:** A vizsgált termékkategóriában vagy keresési találatban legyen több mint 24 elem.<br>
**Steps to reproduce:**
  1. Lépjen a mediamarkt.hu weboldalra.<br>
  2. Keressen rá bármilyen általános termékkategóriára (pl. billentyűzet, egér).<br>
  3. Görgessen lejjebb a találati listán, hogy elérje a lista alját.<br>
  4. Nyomja meg „A következő 12 termék megjelenítése” gombot.<br>
  5. Ellenőrizze a megjelenített termékek számát.<br>
  6. Frissítse az oldalt, majd kattintson újra a gombra.<br>

**Expected result:** „A következő 12 termék megjelenítése” gomb megnyomását követően az oldal megjeleníti a további elérhető termékeket.<br>
**Actual result:** „A következő 12 termék megjelenítése” gomb megnyomását követően a megjelenített termékek száma nem változik. Ha az oldalt frissítjük, megjeleníti a 12 terméket, de az ismételt gombnyomásra megint nem változik semmi, csak további frissítéskor.<br>
**Severity:** Medium<br>
**Priority:** Medium<br>
**Notes:**<br>
Valószínűleg a háttérben az oldal úgy érzékeli, hogy alapértelmezés szerint 12 terméket kellene megjelenítenie, de valójában csak 3 látható (kivéve az oldal frissítése után, amikor helyesen betölti a következő adagot).<br>



**HIPOTETIKUS HIBAJEGYEK:**

**1.Hibajegy:**

Bug ID: BUG-022  
Title: Kétszeri kattintás két külön rendelést hoz létre  
Environment:  
  • Application: Website  
  • Browser: Google Chrome  
  • OS: Windows 11  
  • Environment: Staging  
Precondition: Legalább egy termék a kosárban van és a rendeléshez minden adat ki van helyesen töltve.  
Steps to reproduce:  
  1. Legalább egy terméket helyezzen a kosárba.
  2. Indítsa el a rendellési folyamatot és töltse ki a rendeléshez szükséges mezőket helyesen. (Név, email cím, lakcím, fizetési adatok)
  3. Kattintson kétszer egymás után a „Rendelés leadása” gombra.
  4. Nézze meg az adatbázisban, hogy a rendszer ugyan azt a rendelést kétszer rögzítette.  

Expected result: Egy rendelést a rendszer csak egyszer rögzít töbszöri kattintás esetén is.  
Actual result: A rendszer ugyan azt a rendelést kétszer rögzítette.  
Severity: High  
Priority: Medium


**2.Hibajegy:**

Bug ID: BUG-001  
Title: A video mentés gombra kattintva a videó nem kerül lejátszási listába.  
Environment:   
• Application: Website  
• Browser: Google Chrome (v154.0)  
• OS: Windows 11  
• Environment: Staging  
Precondition: A felhasználó be van jelentkezve, meg van nyitva egy videó  
Steps to reproduce:  
1. Jelentkezzen be egy érvényes felhasználói fiókkal.
2. Nyisson meg egy tetszőleges videót.
3. Próbálja meg a videó alatt található mentés gombbal egy lejátszási listába menteni a videót.
4. Figyelje meg hogy bármilyen lejátszási lista választása után a videó nem kerül bele a lejátszási listába.

Expected result: A mentés gombra nyomva a videó egy lejátszási listába kerül mentésre.  
Actual result: A mentés gombra nyomva a videó nem kerül bele semmilyen lejátszási listába. Nincs hibaüzenet.  
Severity: Medium  
Priority: Low


**3.Hibajegy:**

Bug ID: BUG-0041  
Title: Két különböző felhasználó ugyanarra az időpontra tud foglalást létrehozni.  
Environment:   
• Application: Website  
• Browser: Google Chrome (v154.0)  
• OS: Windows 11  
• Environment: Staging  
Precondition:   
Van egy szolgáltatás, amihez van egy szabad időpont.   
Van két különböző felhasználó.   
Steps to reproduce:  
1.	Válaszd ki két különböző munkamenetű felhasználóval ugyanazt a szolgáltatást.  
2.	Mindkettővel jelöld ugyan azt a szabad időpontot.  
3.	Add meg adatokat mindkettővel. (legyenek különböző adatok 
4.	Nyomj rá a foglalás gombra egyszerre.  
5.	Ellenőrizd az oldal visszajelzését és a visszaigazoló emailt.   
6.	Figyeld meg az adminisztrációs felületen mindkettő foglalás státuszát.  

Expected result: Csak az egyik felhasználó foglalását fogadja el a rendszer.  
Actual result: A rendszer mindkét foglalást visszaigazoltnak mutatja.  
Severity: High  
Priority: High
