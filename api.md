# Specyfikacja ogólnodostępnego API Latarni KSeF

## Pobranie aktualnego statusu działania KSeF (status)

Usługa umożliwia sprawdzenie aktualnego statusu działania systemu KSeF wynikającego z zaplanowanych przerw serwisowych i/lub zgłoszonych awarii. Zwraca pojedynczy status w formie kodu (flagi) oraz listę opublikowanych komunikatów, z których ten status wynika.

### Metoda

| Rodzaj metody | Ścieżka (PATH) | Path parameters | Autoryzacja |
|---------------|----------------|-----------------|-------------|
| GET | `/status` | brak | brak |

### Response

| Kod odpowiedzi | Opis | Payload |
|----------------|------|---------|
| 200 | Zwrócenie danych aktualnego statusu wraz z bieżącymi komunikatami | JSON |

### Struktura odpowiedzi (JSON)

| Nazwa pola | Format | Wymagalność | Maksymalna długość | Opis |
|------------|--------|-------------|-------------------|------|
| `status` | string | TAK | 12 | Aktualny status systemu KSeF. Możliwe wartości:<br>• `AVAILABLE` - pełna dostępność<br>• `MAINTENANCE` - trwająca planowana niedostępność<br>• `FAILURE` - trwająca awaria<br>• `TOTAL_FAILURE` - trwająca awaria całkowita |
| `messages` | array | NIE | - | Tablica z komunikatami z których wynika zwracany status KSeF. Nie występuje w przypadku pełnej dostępności. |

### Struktura elementu tablicy messages[]

| Nazwa pola | Typ | Maksymalna długość | Wymagalność | Opis |
|------------|-----|-------------------|-------------|------|
| `id` | string | 24 | TAK | Identyfikator zewnętrzny komunikatu |
| `category` | string | 12 | TAK | Kategoria trwającego zdarzenia. Możliwe wartości:<br>• `FAILURE` - awaria<br>• `TOTAL_FAILURE` - całkowita awaria<br>• `MAINTENANCE` - planowana niedostępność |
| `type` | string | 24 | TAK | Typ komunikatu. Możliwe wartości:<br>• `FAILURE_START` - rozpoczęcie awarii<br>• `FAILURE_END` - zakończenie awarii<br>• `MAINTENANCE_ANNOUNCEMENT` - planowana niedostępność |
| `title` | string | 80 | TAK | Tytuł komunikatu |
| `text` | string | 3000 | TAK | Treść komunikatu |
| `start` | DateTime | ISOString ze strefą czasową | TAK | Data i godzina rozpoczęcia zdarzenia |
| `end` | DateTime | ISOString ze strefą czasową | NIE | Data i godzina zakończenia zdarzenia. Pole nie występuje dla trwających awarii. |
| `published` | DateTime | ISOString ze strefą czasową | TAK | Data i godzina udostępnienia komunikatu w serwisach Latarni. |
| `eventId` | int | - | TAK | Identyfikator zdarzenia (grupy komunikatów), pozwalający powiązać komunikaty (np. start i koniec tej samej awarii). |
| `version` | int | - | TAK | Wersja komunikatu |

### Przykłady Response

#### Pełna dostępność KSeF (status: AVAILABLE)

```json
{
  "status": "AVAILABLE"
}
```

#### Aktualnie trwająca planowana niedostępność (status: MAINTENANCE)

```json
{
  "status": "MAINTENANCE",
  "messages": [
    {
      "id": "K/2026/NI/01",
      "category": "MAINTENANCE",
      "type": "MAINTENANCE_ANNOUNCEMENT",
      "title": "Niedostępność w dniach...",
      "text": "W dniach... nastąpi niedostępność KSeF związana z planowanymi pracami serwisowymi (od godz 12:00)",
      "start": "2025-07-31T10:00:00+00:00",
      "end": "2025-07-31T22:00:00+00:00",
      "published": "2025-07-25T08:00:00+00:00",
      "eventId": 1000,
      "version": 1
    }
  ]
}
```

#### Aktualnie trwająca awaria (status: FAILURE)

```json
{
  "status": "FAILURE",
  "messages": [
    {
      "id": "K/2027/AWR/01",
      "category": "FAILURE",
      "type": "FAILURE_START",
      "title": "Wystąpiła awaria",
      "text": "Od godziny 12:00 31 sierpnia trwa awaria...",
      "start": "2025-07-31T10:00:00+00:00",
      "published": "2025-07-31T10:00:00+00:00",
      "eventId": 1001,
      "version": 1
    }
  ]
}
```

#### Aktualnie trwająca całkowita awaria (status: TOTAL_FAILURE)

```json
{
  "status": "TOTAL_FAILURE",
  "messages": [
    {
      "id": "K/2027/AWZ/01",
      "category": "TOTAL_FAILURE",
      "type": "FAILURE_START",
      "title": "Wystąpiła całkowita awaria",
      "text": "Od godziny 13:27 31 sierpnia trwa całkowita awaria...",
      "start": "2025-07-31T11:27:00+00:00",
      "published": "2025-07-31T11:35:00+00:00",
      "eventId": 1003,
      "version": 1
    },
    {
      "id": "K/2027/AWR/01",
      "category": "FAILURE",
      "type": "FAILURE_START",
      "title": "Wystąpiła awaria",
      "text": "Od godziny 12:13 31 sierpnia trwa awaria...",
      "start": "2025-07-31T10:13:00+00:00",
      "published": "2025-07-31T10:13:00+00:00",
      "eventId": 1002,
      "version": 1
    }
  ]
}
```

---

## Pobranie bieżących komunikatów systemu KSeF (messages)

Usługa umożliwia pobranie bieżących komunikatów, które dotyczą okresu czasowego istotnego dla funkcjonowania podatników. Komunikaty o awariach oraz przerwach serwisowych będą udostępniane poprzez tę usługę 30 dni po ich zakończeniu. Wyniki są domyślnie sortowane malejąco po dacie publikacji.

### Metoda

| Rodzaj metody | Ścieżka (PATH) | Path parameters | Autoryzacja |
|---------------|----------------|-----------------|-------------|
| GET | `/messages` | brak | brak |

### Response

| Kod odpowiedzi | Opis | Payload |
|----------------|------|---------|
| 200 | Zwrócenie tablicy bieżących komunikatów (JSON Array) | JSON Array |

### Struktura odpowiedzi (JSON Array)

Struktura elementów tablicy jest identyczna jak w usłudze status `messages[]`.

### Przykładowy Response (JSON Array)

```json
[
  {
    "id": "K/2026/NI/01",
    "category": "MAINTENANCE",
    "type": "MAINTENANCE_ANNOUNCEMENT",
    "title": "Niedostępność w dniach...",
    "text": "W dniu 2025-07-31 od godz. 12:00 do 00:00 nastąpi niedostępność KSeF związana z planowanymi pracami serwisowymi",
    "start": "2025-07-31T10:00:00+00:00",
    "end": "2025-07-31T22:00:00+00:00",
    "published": "2025-07-25T08:00:00+00:00",
    "eventId": 1000,
    "version": 1
  },
  {
    "id": "K/2027/AWR/01",
    "category": "FAILURE",
    "type": "FAILURE_START",
    "title": "Wystąpiła awaria",
    "text": "Od godziny 12:00 31 sierpnia trwa awaria ...",
    "start": "2025-07-31T10:00:00+00:00",
    "published": "2025-07-31T10:00:00+00:00",
    "eventId": 1001,
    "version": 1
  },
  {
    "id": "K/2027/AWR/02",
    "category": "FAILURE",
    "type": "FAILURE_END",
    "title": "Zakończenie awarii",
    "text": "Awaria trwająca od godziny 12:00 31 sierpnia została zakończona...",
    "start": "2025-07-31T10:00:00+00:00",
    "end": "2025-07-31T12:30:00+00:00",
    "published": "2025-07-31T12:35:00+00:00",
    "eventId": 1001,
    "version": 1
  }
]
```
