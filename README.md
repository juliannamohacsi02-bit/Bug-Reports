# Bug-Reports
Hungarian

**VALÓS HIBAJEGY:**

**Bug ID:** MEDIAMARKT-001<br>
**Title:** „A következő 12 termék megjelenítése” gomb nem működik a www.mediamarkt.hu oldalon<br>
**Environment:**<br>
- Application: Website<br>
- Browser: Google Chrome (v159.0)<br>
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
 <br>
 <img width="772" height="920" alt="image" src="https://github.com/user-attachments/assets/e0b43cee-d2e2-411d-8965-a62c92dec5cc" />
 <br>
 <br>

**HIPOTETIKUS HIBAJEGYEK:**

**1.Hibajegy:**

Bug ID: BUG-022  
Title: Kétszeri kattintás két külön rendelést hoz létre  
Environment:  
  • Application: Website  
  • Browser: Google Chrome (v154.0)   
  • OS: Windows 11  
  • Environment: Staging  
Precondition: Elérhető legalább egy készleten lévő termék  
Steps to reproduce:  
  1. Legalább egy terméket helyezzen a kosárba.
  2. Indítsa el a rendelési folyamatot és töltse ki a rendeléshez szükséges mezőket helyesen. (Név, e-mail cím, lakcím, fizetési adatok)
  3. Kattintson kétszer gyorsan egymás után a „Rendelés leadása” gombra.
  4. Ellenőrizze a rendeléseket az adatbázisban.  

Expected result: Egy rendelést a rendszer csak egyszer rögzít többszöri kattintás esetén is.  
Actual result: A rendszer ugyanazt a rendelést kétszer rögzítette.  
Severity: High  
Priority: High


**2.Hibajegy:**

Bug ID: BUG-001  
Title: A video Mentés gombra kattintva a videó nem kerül lejátszási listába.  
Environment:   
• Application: Website  
• Browser: Google Chrome (v154.0)  
• OS: Windows 11  
• Environment: Staging  
Precondition: Létezik legalább egy létrehozott lejátszási lista a fiókon.  
Steps to reproduce:  
1. Jelentkezzen be egy érvényes felhasználói fiókkal.
2. Nyisson meg egy tetszőleges videót.
3. Kattintson a videó alatt található Mentés gombra és mentse egy tetszőleges lejátszási listába a videót.
4. Ellenőrizze a lista tartalmát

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
1.	Válassza ki két különböző munkamenetű felhasználóval ugyanazt a szolgáltatást.  
2.	Mindkettővel jelölje ki ugyanazt a szabad időpontot.  
3.	Adja meg az adatokat mindkettővel (legyenek különböző adatok). 
4.	Nyomjon rá a foglalás gombra egyszerre.  
5.	Ellenőrizze az oldal visszajelzését és a visszaigazoló e-mailt.   
6.	Figyelje meg az adminisztrációs felületen mindkét foglalás státuszát.  

Expected result: Csak az egyik felhasználó foglalását fogadja el a rendszer, a másik felhasználó hibaüzenetet kap arról, hogy az időpont már foglalt.  
Actual result: A rendszer mindkét foglalást visszaigazoltnak mutatja.  
Severity: High  
Priority: High
