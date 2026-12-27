# Bug-Reports
Hungarian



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
