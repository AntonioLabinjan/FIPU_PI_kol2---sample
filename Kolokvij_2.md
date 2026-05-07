# Programsko inženjerstvo

## Primjer kolokvija #2 - dodatni primjer

Kolokvij nosi ukupno **60 bodova** i piše se **120 minuta**.

> Potrebno je preuzeti početni projekt s Merlina.

---

## Zadatak #1 - MovieVerse (30 bodova)

### 1. Napravite **router** i definirajte sljedeće **rute**:

- `/` redirect na `/movies`
- `/movies` – lista svih filmova
- `/movies/:movie` – detalji filma i lista glumaca
- `/movies/:movie/:actor` – detalji glumca

---

### 2. Napravite **Pinia** spremnik (*store*) i definirajte sljedeće:

- `getMovies()` funkciju koja vraća **sve filmove** iz datoteke `moviesData.js`
- `getMovie(movieTitle)` funkciju koja vraća **film** po danom *nazivu*
- `getActor(movieTitle, actorName)` funkciju koja vraća **glumca** po danom *nazivu filma* i *imenu glumca*

---

### 3. Izradite sljedeće **komponente** (*views*):

### **`MoviesView` - početna stranica**

- Prikaz svih filmova:
  - slika filma
  - naziv filma
  - godina izlaska
- Kad se klikne na **naziv filma**, treba navigirati na rutu:

```txt
/movies/:movie
```

Primjer prikaza:

```txt
[Slika filma]
Inception
2010
```

---

### **`MovieView` - prikaz filma i njegovih glumaca**

- Link za ići **nazad** na prethodnu stranicu
- Prikaz:
  - naziva filma
  - godine izlaska
  - opisa filma
  - slike filma

Ako film **ima glumce**:

- prikazati sve glumce:
  - slika glumca
  - ime glumca
  - uloga u filmu
- Kad se klikne na **ime glumca**, treba navigirati na rutu:

```txt
/movies/:movie/:actor
```

Ako film **nema glumce**, prikazati tekst:

```txt
No actors...
```

---

### **`ActorView` - prikaz glumca**

- Link za ići **nazad** na prethodnu stranicu
- Prikaz:
  - imena glumca
  - slike glumca
  - opisa glumca
  - uloge u filmu

---

<div class="page"></div>

---

## Zadatak #2 - FitnessTracker (30 bodova)

### 1. Napravite **router** i definirajte sljedeće **rute**:

- `/workouts` – pregled treninga
- `/favorites` – omiljeni treninzi
- `/admin` – lista svih treninga
- `/admin/add` – forma za dodavanje novog treninga

---

### 2. Napravite **Pinia** spremnik (*store*) i definirajte sljedeće:

- `workouts` - reaktivna **lista treninga**
  - treninge učitajte iz datoteke `workoutsData.js`

- `favorites` - reaktivna **lista omiljenih treninga**

- `addToFavorites(workout)` - dodaje trening u `favorites`

- `removeFromFavorites(index)` - uklanja trening iz `favorites`

- `addWorkout(workout)` - dodaje novi trening u `workouts`

- `removeWorkout(index)` - uklanja trening iz `workouts`

---

### 3. Izradite sljedeće **komponente** (*views* i *components*):

---

### **`WorkoutsView` - pregled treninga**

- Prikaz svih treninga:
  - naziv treninga
  - trajanje
  - težina
  - slika
- Gumb **"Dodaj u omiljene"** za svaki trening

Primjer prikaza:

```txt
[Slika]
Push Day
Trajanje: 60 min
Težina: Intermediate

[DODAJ U OMILJENE]
```

---

### **`FavoritesView` - prikaz omiljenih treninga**

- Prikaz svih treninga koje je korisnik dodao u omiljene
- Za svaki trening prikazati:
  - naziv
  - trajanje
  - težinu
- Gumb **"Ukloni"** za svaki trening
- Na dnu stranice prikazati ukupan broj omiljenih treninga

Ako nema omiljenih treninga, prikazati tekst:

```txt
No favorite workouts...
```

---

### **`AdminView` - prikaz svih treninga**

- Prikaz svih treninga
- Gumb **"Obriši"** za svaki trening
- Link za otići na:

```txt
/admin/add
```

Primjer prikaza:

```txt
Push Day - 60 min - Intermediate
[OBRIŠI]
```

---

### **`AddWorkoutView` - forma za dodavanje treninga**

- Link za ići **nazad** na prethodnu stranicu
- Polja za unos:
  - naziv treninga
  - trajanje
  - težina
  - slika URL
- Gumb **"Dodaj trening"**

Testni podaci:

```txt
Naziv: Leg Day
Trajanje: 75
Težina: Advanced
Slika: https://images.unsplash.com/photo-1434608519344-49d77a699e1d
```

Nakon dodavanja treninga, novi trening mora biti vidljiv na stranici:

```txt
/workouts
```

---

### 4. Dodajte **zaglavlje** koje sadrži:

Linkove:

- `Treninzi`
- `Admin`
- `Omiljeni`

Aktivni link treba biti **zelene boje**.

U zaglavlju također treba prikazati:

- broj omiljenih treninga

Primjer:

```txt
Treninzi | Admin | Omiljeni (3)
```

---

## Predajete sljedeću datoteku:

- **ZIP datoteka** cijelog projekta bez `node_modules` mape
