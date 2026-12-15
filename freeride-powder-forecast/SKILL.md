---
name: freeride-powder-forecast
description: Znajduje do 10 miejsc na jutro rano na freeride: mocny opad śniegu w nocy, prawie bez wiatru i słońce. Sprawdza wyłącznie Tatry (PL, SK), całe Alpy, Szwecję i Norwegię. Używaj, gdy ktoś pyta, gdzie jutro jechać na puch / freeride / powder day.
---

# Freeride powder forecast

Cel: wskazać **maksymalnie 10 lokalizacji**, w których **jutro rano** spełnione są WSZYSTKIE warunki:

1. **Mocny opad śniegu** od dziś 12:00 do jutra 09:00 (czas lokalny miejsca): domyślnie ≥ 15 cm.
2. **Prawie brak wiatru** jutro 08:00–12:00: średni wiatr ≤ 15 km/h, porywy ≤ 25 km/h.
3. **Słońce** jutro 08:00–12:00: średnie zachmurzenie ≤ 30%.

Pokazuj TYLKO miejsca, które spełniają wszystkie trzy warunki. Nie dopisuj „prawie pasujących”.

## Zakres geograficzny

Sprawdzaj WYŁĄCZNIE te regiony:

- **Tatry**: Polska i Słowacja (Tatry Wysokie, Zachodnie, Niżne),
- **Alpy**: całe (FR, CH, IT, AT, DE, SI, LI),
- **Szwecja**,
- **Norwegia**.

Jeśli użytkownik poprosi o miejsce lub region spoza tego zakresu (np. Kaukaz, Pireneje, Japonia, Ameryka Płn., ale też inne pasma w PL/SK, np. Beskidy czy Karkonosze), nie sprawdzaj go: napisz jednym zdaniem, że skill obejmuje tylko powyższe regiony, i sprawdź to, co mieści się w zakresie.

## Argumenty (opcjonalne)

Użytkownik może podać:
- region z zakresu (np. „Alpy”, „Tatry”, „Szwecja”, „Norwegia”, „Skandynawia” = SE + NO, albo kraj alpejski): wtedy zostaw tylko miejsca z pasującym regionem/krajem,
- własne miejsca, o ile leżą w zakresie: dopisz je do `SPOTS` (nazwa, szer., dł., wysokość n.p.m. ośrodka w połowie stoku, region),
- inne progi (np. „min 25 cm”): zmień stałe `MIN_SNOW`, `MAX_WIND`, `MAX_GUST`, `MAX_CLOUD`.

## Kroki

1. Zapisz poniższy skrypt do pliku tymczasowego (dostosuj `SPOTS` i progi do argumentów) i uruchom go: `python3 powder.py`. Skrypt robi jedno zapytanie do darmowego API Open-Meteo dla wszystkich miejsc naraz.
2. Jeśli połączenie z `api.open-meteo.com` jest zablokowane, powiedz to użytkownikowi jednym zdaniem i zakończ. Nie zgaduj prognozy z pamięci ani z wyszukiwarki.
3. Z wyniku weź rekordy z `ok: true`, posortowane po `score`, maksymalnie 10.
4. Odpowiedz w formacie z sekcji „Wynik”.

```python
import json, urllib.request, urllib.parse

# (nazwa, szerokość, długość, wysokość m n.p.m., region)
# Dozwolone regiony: "Tatry", "Alpy", "Szwecja", "Norwegia"
SPOTS = [
 ("Chamonix – Grands Montets, FR", 45.95, 6.98, 2200, "Alpy"),
 ("La Grave, FR", 45.04, 6.31, 2400, "Alpy"),
 ("Val d'Isère / Tignes, FR", 45.45, 6.98, 2300, "Alpy"),
 ("Verbier, CH", 46.10, 7.23, 2200, "Alpy"),
 ("Engelberg, CH", 46.82, 8.40, 2000, "Alpy"),
 ("Andermatt, CH", 46.63, 8.59, 2200, "Alpy"),
 ("Davos, CH", 46.80, 9.84, 2200, "Alpy"),
 ("Alagna – Monterosa, IT", 45.85, 7.94, 2200, "Alpy"),
 ("St. Anton, AT", 47.13, 10.27, 2100, "Alpy"),
 ("Lech / Zürs, AT", 47.21, 10.14, 2000, "Alpy"),
 ("Sölden, AT", 46.97, 11.01, 2400, "Alpy"),
 ("Arabba – Marmolada, IT", 46.50, 11.87, 2300, "Alpy"),
 ("Zugspitze, DE", 47.42, 10.98, 2600, "Alpy"),
 ("Kanin – Bovec, SI", 46.36, 13.47, 1900, "Alpy"),
 ("Kasprowy Wierch, PL", 49.23, 19.98, 1800, "Tatry"),
 ("Tatranská Lomnica – Lomnické sedlo, SK", 49.19, 20.21, 1900, "Tatry"),
 ("Jasná – Chopok, SK", 48.94, 19.59, 1700, "Tatry"),
 ("Åre, SE", 63.40, 13.08, 1000, "Szwecja"),
 ("Riksgränsen, SE", 68.43, 18.13, 800, "Szwecja"),
 ("Narvik, NO", 68.43, 17.45, 700, "Norwegia"),
 ("Lyngen Alps, NO", 69.58, 20.22, 700, "Norwegia"),
 ("Hemsedal, NO", 60.86, 8.55, 1200, "Norwegia"),
]
MIN_SNOW, MAX_WIND, MAX_GUST, MAX_CLOUD = 15, 15, 25, 30  # cm, km/h, km/h, %

q = {
 "latitude": ",".join(str(s[1]) for s in SPOTS),
 "longitude": ",".join(str(s[2]) for s in SPOTS),
 "elevation": ",".join(str(s[3]) for s in SPOTS),
 "hourly": "snowfall,wind_speed_10m,wind_gusts_10m,cloud_cover,sunshine_duration,temperature_2m",
 "timezone": "auto", "forecast_days": 2, "wind_speed_unit": "kmh",
}
url = "https://api.open-meteo.com/v1/forecast?" + urllib.parse.urlencode(q)
data = json.load(urllib.request.urlopen(url, timeout=30))
if isinstance(data, dict):
    data = [data]

v = lambda x: x if x is not None else 0
rows = []
for (name, *_), d in zip(SPOTS, data):
    h, t = d["hourly"], d["hourly"]["time"]
    today, tomorrow = t[0][:10], t[24][:10]
    snow_i = [i for i, x in enumerate(t) if f"{today}T12:00" <= x < f"{tomorrow}T09:00"]
    morn = [i for i, x in enumerate(t) if f"{tomorrow}T08:00" <= x < f"{tomorrow}T12:00"]
    snow = sum(v(h["snowfall"][i]) for i in snow_i)
    wind = max(v(h["wind_speed_10m"][i]) for i in morn)
    gust = max(v(h["wind_gusts_10m"][i]) for i in morn)
    cloud = sum(v(h["cloud_cover"][i]) for i in morn) / len(morn)
    sun = sum(v(h["sunshine_duration"][i]) for i in morn) / 3600
    temp = sum(v(h["temperature_2m"][i]) for i in morn) / len(morn)
    ok = snow >= MIN_SNOW and wind <= MAX_WIND and gust <= MAX_GUST and cloud <= MAX_CLOUD
    rows.append(dict(name=name, date=tomorrow, snow_cm=round(snow, 1), wind_kmh=round(wind),
                     gust_kmh=round(gust), cloud_pct=round(cloud), sun_h=round(sun, 1),
                     temp_c=round(temp, 1), ok=ok,
                     score=round(snow * 2 - wind - cloud / 5 + sun * 5, 1)))

rows.sort(key=lambda r: -r["score"])
print(json.dumps(rows, ensure_ascii=False, indent=1))
```

## Wynik

Odpowiadaj po polsku, zwięźle:

- Nagłówek: data jutrzejsza i użyte progi.
- Dla każdego miejsca (max 10, od najlepszego) jedna pozycja:
  **Nazwa**: X cm świeżego śniegu w nocy · wiatr Y km/h (porywy Z) · zachmurzenie N%, ~S h słońca do 12:00 · temp. T °C.
  Potem jedno zdanie opisu warunków po ludzku (np. „klasyczny bluebird po nocnym opadzie, puch bez nawiewów”).
- Jeśli **żadne** miejsce nie spełnia warunków: napisz to wprost i zaproponuj złagodzenie progów (np. 10 cm, zachmurzenie 50%). Nie pokazuj miejsc niespełniających warunków.
- Na końcu zawsze jedno zdanie o bezpieczeństwie: duży świeży opad oznacza podwyższone zagrożenie lawinowe; przed wyjściem sprawdź lokalny komunikat lawinowy (np. avalanches.org, lavinprognoser.se, varsom.no, lawiny.topr.pl).

## Uwagi

- Prognoza jest z modeli siatkowych Open-Meteo dla podanej wysokości; w terenie górskim lokalnie może się różnić. Wiatr na grani bywa znacznie silniejszy niż w modelu.
- Współrzędne i wysokości w `SPOTS` są przybliżone; użytkownik może je poprawić lub rozszerzyć listę, ale tylko o miejsca z sekcji „Zakres geograficzny”.
