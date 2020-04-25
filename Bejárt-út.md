## Detektálás:

* Képek konvertálása a színterek között. 
* Képek binarizálása 
* Maszk értékek tesztelése az egyes képeken (maskTest.py)
* Éldetektálás: Canny, LoG  Traffic sign recognition application based on image processing techniques cikkben leírt   gondolatok megvalósításáról is szeretnék konzultálni.
* Szennyeződések figyelembevétele
* Különböző fényviszonyok, rongálódások tesztelése (nem mindent tudtam megvalósítani)
* Binarizált képek kontúrok detektálása
* Túl kicsi területek átugrása
* Kontúrok alapján forma meghatározása -> amikor a szegmentálás nem a legjobb akkor nem pontos
* Formák közepének meghatározása
* Doboz(ok) megrajzolása
* Képek kivágása és tömbökbe gyűjtése 
 
## Felismerés:
   
* Matching Contour by shapes cv2.matchShape
* A szöveg írása közben (péntek 21:30) keresgéltem és ezeket találtam gyors tesztelésbe kezdetem, de majd holnap folytatom
  * https://circuitdigest.com/tutorial/image-segmentation-using-opencv
  * https://circuitdigest.com/microcontroller-projects/license-plate-recognition-using-raspberry-pi-and-opencv
* A Template matching-ről lenne majd kérdésem. Illetve más felismerő eljárásokról. Jó templatek elkészítéséről. 

## Egyéb:
* python,c++ kódok olvasása, elemzése és tesztelése
* Jelenleg volt olyan kód amit töröltem, tehát nem lesz nyoma.

## Célok:
* Finomhangolás. Elsősorban a jobb detektálás, felismerés, mint a gyorsaság.
* Jupyter: Egyes részfolyamatokról szeretnék jupyterben készített fájlokat is feltölteni. Főleg azért, hogy jobban értsem 
  a kódot. Továbbá azért, mert a kódom nagy részében beépített funkciókkal dolgozom, de ezekben főleg a képletek kódolásos  
  megoldására fókuszálnék. Valószínűleg ezeket fogom felhasználni a dokumentációban is. 
* A pythonnal még nem programoztam sokat (inkább c++ és java amiben otthon vagyok), ezért a jelenlegi kódom eléggé siralmas. Tervezem a szép átlátható kód elkészítését a működő kód után. 
