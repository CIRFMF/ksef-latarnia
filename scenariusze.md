# Przyk³adowe scenariusze dla Systemu Latarnia KSeF

Poni¿szy dokument opisuje trzy przyk³adowe scenariusze dzia³ania systemu Latarnia:

---

## Scenariusz 1: Planowana niedostêpnoœæ (Przerwa serwisowa)

**Kontekst:** Ministerstwo Finansów planuje prace serwisowe. Zgodnie z art. 106nh ustawy o VAT, komunikat musi zostaæ og³oszony z wyprzedzeniem.

### Przebieg zdarzeñ

#### 1. Publikacja komunikatu (2026-03-10, Wtorek)
* **Akcja MF:** Publikuje w Latarni komunikat typu `MAINTENANCE_ANNOUNCEMENT`.
* **System Latarnia:**
    * Ustawia `start` (obowi¹zuje od) na **2026-03-15 01:00**.
    * Ustawia `end` (obowi¹zuje do) na **2026-03-15 06:00**.
* **API Latarni:**
    * Endpoint `/messages`: Zwraca komunikat w tablicy (komunikat ju¿ zosta³ opublikowany).
    * Endpoint `/status`: Zwraca `AVAILABLE` (poniewa¿ data bie¿¹ca < data startu).

#### 2. Rozpoczêcie prac (2026-03-15, Niedziela, 01:00)
* **System Latarnia:** Data bie¿¹ca wchodzi w zakres `start` - `end`.
* **API Latarni:** Endpoint `/status` zmienia wartoœæ na `MAINTENANCE`. W tabeli komunikatów pojawia siê komunikat informuj¹cy o przerwie serwisowej.
* **Podatnik:** Systemy integratorskie odczytuj¹ status niedostêpnoœci. Faktury wystawiane s¹ w trybie **offline** (tryb niedostêpnoœci systemu).

#### 3. Zakoñczenie prac (2026-03-15, Niedziela, 06:00)
* **System Latarnia:** Mija czas okreœlony w polu `end`.
* **API Latarni:** 
	* Endpoint `/status` automatycznie wraca do wartoœci `AVAILABLE`.
	* Endpoint `/messages`: Nadal zwraca komunikat w tablicy (komunikat bêdzie zwracany jeszcze 30 dni po zakoñczeniu przerwy serwisowej).
* **Skutek prawny:** Podatnicy maj¹ czas na przes³anie faktur do nastêpnego dnia roboczego po zakoñczeniu niedostêpnoœci (do koñca dnia 2026-03-16).

---

## Scenariusz 2: Awaria zwyk³a (Dynamiczny czas trwania)

**Kontekst:** Wyst¹pi³a niespodziewana awaria techniczna KSeF. Data zakoñczenia nie jest znana w momencie wyst¹pienia. Uruchamia siê tryb awaryjny (art. 106nf ustawy o VAT).

### Przebieg zdarzeñ

#### 1. Wykrycie awarii (2026-05-12, Wtorek, 10:00)
* **Akcja MF:** Publikuje komunikat `FAILURE_START`.
* **System Latarnia:** Generuje komunikat, gdzie `start` = 2026-05-12 10:00, a pole `end` jest wartoœci¹ `null` (nieznane).
* **API Latarni:**
    * Endpoint `/status`: Zwraca kod `FAILURE` oraz komunikat informuj¹cy o awarii.
    * Endpoint `/messages`: Zawiera komunikat z `type: "FAILURE_START"`.

#### 2. Trwanie awarii (2026-05-12, Wtorek, 14:00)
* **Podatnik:** Napotyka b³¹d po³¹czenia z KSeF. Weryfikuje status w Latarni (`FAILURE`). Wystawia fakturê w trybie **awaryjnym**.

#### 3. Usuniêcie awarii (2026-05-12, Wtorek, 16:30)
* **Akcja MF:** Publikuje komunikat `FAILURE_END` powi¹zany z ID zdarzenia rozpoczêcia.
* **System Latarnia:**
    * Aktualizuje pierwotny komunikat, ustawiaj¹c `end` na 16:30.
    * Publikuje nowy komunikat o zakoñczeniu.
* **API Latarni:** 
	* Endpoint `/status` zmienia siê na `AVAILABLE` (brak aktywnych zdarzeñ w bie¿¹cym czasie).
	* Endpoint `/messages`: Zawiera zarówno komunikat o rozpoczêciu jak i zakoñczeniu awarii (`type: "FAILURE_START","FAILURE_END"`). Komunikaty te bêd¹ zwracane jeszcze 30 dni po zakoñczeniu awarii.
* **Skutek prawny:** Termin 7 dni roboczych na dos³anie faktur liczony jest od momentu zakoñczenia awarii.

---

## Scenariusz 3: Eskalacja (Awaria ca³kowita podczas przerwy serwisowej)

**Kontekst:** Podczas planowanej przerwy dochodzi do b³êdu krytycznego. Zostaje og³oszona awaria ca³kowita. Scenariusz demonstruje priorytetyzacjê statusów wg regu³y systemowej.

### Przebieg zdarzeñ

#### 1. Trwa przerwa serwisowa (2026-09-01, Poniedzia³ek, 08:00)
* **Stan:** Aktywny komunikat `MAINTENANCE_ANNOUNCEMENT`.
* **API Latarni:** `/status` zwraca `MAINTENANCE`.

#### 2. Wyst¹pienie b³êdu krytycznego (2026-09-01, Poniedzia³ek, 09:30)
* **Akcja MF:**:
	* Og³asza awariê ca³kowit¹ KSeF (œrodki spo³ecznego przekazu: TV, radio, prasa, Internet). 
	* Publikuje komunikat `FAILURE_START` z kategori¹ `TOTAL_FAILURE`.
* **Stan Systemu:** Aktywne s¹ dwa komunikaty:
    1.  O planowanej niedostêpnoœci (nadal trwa wg dat).
    2.  O awarii ca³kowitej (w³aœnie dodany).

#### 3. Udostêpnienie statusu w API (2026-09-01, Poniedzia³ek, 09:31)
* **Logika API:** Algorytm priorytetyzuje statusy:
    * Ca³kowita awaria ma wy¿szy priorytet ni¿ awaria zwyk³a, a ta wy¿szy ni¿ niedostênoœæ.
* **Wynik:**:
	* Endpoint `/status` zmienia siê na `TOTAL_FAILURE`. Udostêpniany jest zarówno komunikat o rozpoczêciu awarii ca³kowitej jak i niedostêpnoœci
	* Endpoint `/messages` zawiera oba komunikaty: o awarii ca³kowitej oraz o niedostêpnoœci. Bêd¹ one publikowane jeszcze 30 dni po ich zakoñczeniu.

#### 4. Skutek prawny
* Obowi¹zuj¹ zasady dla awarii ca³kowitej (art. 106ng ustawy o VAT).
* **Zniesienie obowi¹zku:** Nie ma obowi¹zku przesy³ania faktur wystawionych w tym czasie do KSeF po ustaniu awarii.


#### 5. Przywrócenie dzia³ania KSeF
Publikacja informacji o zakoñczeniu awarii odbywa siê w sposób analogiczny jak awarii zwyk³ej (Scenariusz 2).