## Célok:
A célom az volt, hogy egy olyan szoftvert készítsek, amely képes különböző környezeti helyzetekben detektálni és felismerni a meghatározott KRESZ táblákat. 

A többi feladat hoz képest (pl.:pénz felismerés) utólag eléggé nagy falatnak bizonyult. Persze ez attól is függ hol húzzuk meg rendszerünk határait. Ezekről is írni fogok mivel érdekes határokat tapasztaltam az interneten és nem tudom hogy mennyire felel meg az én projektem az elvártaknak.
   
## Ötleteim és problémák: 

1.TSR Feature Matching:
Megoldja a detektálás és felismerés problémáját, mert egy template-en lévő formák pontjait hasonlítja össze. Ez a gondolat 
https://www.udemy.com/course/python-for-computer-vision-object-detection/ kurzusnak a leírásából ered. Sajnos az open cv már nem támogatja SIFT és SURF-t, az ORB-ot még igen. Az ORB-al próbáltam a detektálást, és nem volt eléggé hatékony. 

2.TSR tensorflow:
Képek detektálása thresholding-gal. Majd a roi-t a már korábban betanított CNN-nel felismerjük. 
A problémám az, hogy CUDA kellene hozzá, és nekem nincsen elég erős GPU-m. Gondolom ezért nincsen a támogatott hardverek között. Ezért nem tudtam saját h5-ös fájlt készíteni.

3.TSR YOLO:
Nagy mértékben csökkenti a kód méretét. Itt főleg a címkézés folyamata tartott volna sokáig, de detektálás és felismerés itt is egyszerre történne. A probléma azonban ugyanaz volt mint fent. Megoldás lehetett volna a Google colab, de sajnos pár hónapos kódok is csak errorokat dobálnak. Kész yolo formájú weight fájlokat pedig nem találtam az interneten. 

Jelenleg a 2. megoldásra van működő kódom. Változtatni szeretnék még rajta. Vannak jobb megoldásaim néhány helyen.
Nézzük a határokat kicsit. Nem detektál és osztályoz nagyon jól a kódom, de a interneten lévő kódok vagy szerintem meghaladják a tárgy kereteit, vagy csak osztályozás van kis képekkel, vagy van detektálás amit egy képen vezetnek végig és más képen már egyáltalán nem működik. Az ennél komplexebb oktató anyagok pedig fizetősek. 

Lehet az lett volna jobb, ha bonyolultabb githubos kódokat vizsgálom, vagy a cikkekben lévő matematikai képleteket próbálom lekódolni.

Szeretném ha kicsit korábban tesztelné a jelenlegi kódomat. Mivel én nem tudom teljesen, a CUDA miatt.(errorokat ír, de lefut. Viszont pontatlan.) A másik probléma az volt, hogy átneveztem a fájlt ahol a python van és ennek köszönhetően nem fut le cmd-ben.(ha nem fut le commentekben van beolvasás) Újra raktam a pythont, átírtam a pathot, stac owerflown néztem ötleteket, de nem volt jó.


## Használat:
Felhasznált elemek:
python-3.8.2

Nem szükséges könyvtárak:
* import tkinter as tk
* from tkinter import filedialog
* from tkinter import *
* from PIL import ImageTk, Image

Ez kétszer szerepel:
* from keras.models import load_model

 



    