# Oefening: De Fitness Tracker
### Structs, Arrays en Enums in C#
*Niveau: Essential | Onderwerp: Structs*

---

Welkom bij de Fitness Tracker! In deze oefening bouw je stap voor stap een programma dat workouts bijhoudt voor leden van een sportclub. Je leert hoe structs helpen om samenhangende gegevens overzichtelijk te organiseren.

---

## Deel 1: De chaos van losse variabelen

Stel je voor: je wil de gegevens van één workout bijhouden. Met losse variabelen ziet dat er al snel onoverzichtelijk uit.

**Stap 1 – Maak een nieuw Console Application project aan.**

Voeg in `Main` de volgende losse variabelen toe:

```csharp
string memberName = "Lien";
string exerciseName = "Burpees";
int reps = 20;
int sets = 4;
double weightKg = 0.0; // lichaamsgewicht, geen extra gewicht
```

**Stap 2 – Schrijf een methode `PrintWorkout`**

De methode aanvaardt al deze losse variabelen als parameters en print het resultaat netjes op het scherm.

```csharp
static void PrintWorkout(string member, string exercise, int reps, int sets, double weight)
{
    Console.WriteLine($"{member} deed {sets}x{reps} {exercise} ({weight} kg)");
}
```

> 💡 **Reflectie**
> - Wat als je een 6e variabele wilt toevoegen, bv. de datum van de workout? Hoeveel plekken in je code moet je dan aanpassen?
> - Wat als je per ongeluk `PrintWorkout(memberName, exerciseName, sets, reps, weightKg)` aanroept (sets en reps omgewisseld)? Merkt de compiler dat op?

---

## Deel 2: Structureren met een Enum en een Struct

### 2.1 – Een Enum voor het type workout

Niet elke workout is hetzelfde. We onderscheiden drie types: Kracht, Cardio en Mobiliteit. Een enum is de perfecte manier om dit bij te houden.

Voeg een nieuw bestand `WorkoutType.cs` toe aan je project en definieer de enum:

```csharp
public enum WorkoutType
{
    Kracht,
    Cardio,
    Mobiliteit
}
```

### 2.2 – De `WorkoutEntry` struct

Nu groeperen we alle gegevens van één workout in één struct. Voeg een nieuw bestand `WorkoutEntry.cs` toe:

```csharp
public struct WorkoutEntry
{
    public string MemberName;
    public string ExerciseName;
    public WorkoutType Type;
    public int Reps;
    public int Sets;
    public double WeightKg;
}
```

> 💡 **Wat is een struct?**
> - Een struct is een manier om variabelen die bij elkaar horen samen te bundelen in één nieuw type.
> - De struct-definitie (in je `.cs` bestand) is het ontwerp — de blauwdruk.
> - Een variabele van dat type (bv. `WorkoutEntry myWorkout`) is het echte object dat je op basis van die blauwdruk aanmaakt.
> - Vanaf nu kent C# niet alleen `int`, `string` en `bool`, maar ook jouw eigen type `WorkoutEntry`!

### 2.3 – Gebruik de struct in Main

Vervang nu in `Main` de losse variabelen door één variabele van het type `WorkoutEntry`:

```csharp
WorkoutEntry myWorkout;
myWorkout.MemberName = "Lien";
myWorkout.ExerciseName = "Burpees";
myWorkout.Type = WorkoutType.Cardio;
myWorkout.Reps = 20;
myWorkout.Sets = 4;
myWorkout.WeightKg = 0.0;
```

### 2.4 – Herschrijf `PrintWorkout`

Pas de methode `PrintWorkout` aan zodat ze één `WorkoutEntry` ontvangt in plaats van losse parameters. Gebruik een switch-case om het type netjes te tonen:

```csharp
static void PrintWorkout(WorkoutEntry entry)
{
    string typeLabel;
    switch (entry.Type)
    {
        case WorkoutType.Kracht:
            typeLabel = "Krachttraining";
            break;
        case WorkoutType.Cardio:
            typeLabel = "Cardio";
            break;
        default:
            typeLabel = "Mobiliteit";
            break;
    }
    Console.WriteLine($"[{typeLabel}] {entry.MemberName}: {entry.Sets}x{entry.Reps} {entry.ExerciseName} ({entry.WeightKg} kg)");
}
```

---

## Deel 3: Een array van structs — de trainingslog

Eén workout bijhouden is handig, maar een sportclub heeft natuurlijk veel meer data. We gaan nu een array van `WorkoutEntry`-structs gebruiken als trainingslog.

### 3.1 – Maak de trainingslog aan

Maak in `Main` een array aan die ruimte biedt voor 5 workouts en vul ze in. Je mag zelf namen en oefeningen verzinnen!

```csharp
WorkoutEntry[] log = new WorkoutEntry[5];

log[0].MemberName = "Lien";
log[0].ExerciseName = "Burpees";
log[0].Type = WorkoutType.Cardio;
log[0].Reps = 20;
log[0].Sets = 4;
log[0].WeightKg = 0.0;

log[1].MemberName = "Pieter";
log[1].ExerciseName = "Deadlift";
log[1].Type = WorkoutType.Kracht;
log[1].Reps = 5;
log[1].Sets = 5;
log[1].WeightKg = 100.0;

// ... Vul log[2] t.e.m. log[4] zelf in ...
```

### 3.2 – Toon de volledige log

Maak een methode `ShowLog` die de array als parameter krijgt en elke workout toont met de bestaande `PrintWorkout`-methode. Gebruik een `foreach`-loop:

```csharp
static void ShowLog(WorkoutEntry[] entries)
{
    Console.WriteLine("=== Trainingslog ===");
    foreach (WorkoutEntry entry in entries)
    {
        PrintWorkout(entry);
    }
}
```

Roep `ShowLog` aan in `Main` en controleer de output.

---

## Deel 4: De Log Analyser

Nu de log gevuld is, willen we er nuttige informatie uit halen. Voeg de volgende methoden toe en roep ze aan in `Main`.

### 4.1 – Totaal aantal reps berekenen

Maak een methode `int CountTotalReps(WorkoutEntry[] entries)` die het totale aantal reps berekent (reps × sets) over alle workouts in de log. Gebruik een `for`-loop.

```csharp
static int CountTotalReps(WorkoutEntry[] entries)
{
    // Implementeer hier de berekening
    // Tip: tel voor elke entry entry.Reps * entry.Sets op
}
```

### 4.2 – Zwaarste lift opzoeken

Maak een methode `WorkoutEntry FindHeaviestLift(WorkoutEntry[] entries)` die de workout met het hoogste gewicht (`WeightKg`) teruggeeft.

```csharp
static WorkoutEntry FindHeaviestLift(WorkoutEntry[] entries)
{
    // Tip: begin met entries[0] als "zwaarste tot nu toe"
    // en loop daarna door de rest met een for-loop
}
```

Print in `Main` de naam van de oefening en het gewicht van de zwaarste lift.

### 4.3 – Workouts filteren op type

Maak een methode `void ShowByType(WorkoutEntry[] entries, WorkoutType filter)` die enkel de workouts toont waarvan het `Type` overeenkomt met de filter. Gebruik een `foreach`-loop en een `if`-statement.

```csharp
static void ShowByType(WorkoutEntry[] entries, WorkoutType filter)
{
    Console.WriteLine($"--- Workouts van type {filter} ---");
    foreach (WorkoutEntry entry in entries)
    {
        // Toon enkel entries waarvan entry.Type == filter
    }
}
```

Test dit in `Main` door bijvoorbeeld alle Cardio-workouts te tonen.

---

## Uitbreiding (Essential+)

Klaar met de basis? Probeer dan een of meerdere van deze uitbreidingen:

- **Gemiddeld gewicht:** Maak een methode `double AverageWeight(WorkoutEntry[] entries, WorkoutType type)` die het gemiddeld gewicht berekent van alle workouts van een bepaald type. Pas op: wat als er geen workouts zijn van dat type?
- **Meest actief lid:** Maak een methode die de naam teruggeeft van het lid dat het meeste totale reps (reps × sets) heeft gedaan.
- **Interactieve input:** Laat de gebruiker zelf een workout invoeren via `Console.ReadLine()`. Gebruik een `do-while` loop om te controleren of het ingegeven type geldig is. Voeg deze workout toe aan de array.

---

> 💡 **Reflectie**
> - Vergelijk je code uit Deel 1 met die uit Deel 3. Hoeveel eenvoudiger is het nu om een extra veld (bv. een datum) toe te voegen?
> - Wat gebeurt er als je `FindHeaviestLift` aanroept op een lege array? Hoe zou je dit kunnen opvangen?
> - Een struct groepeert data, maar bevat nog geen methoden. Wat zou het voordeel zijn als `PrintWorkout` deel zou uitmaken van de struct zelf? *(Hint: dat is wat een class doet!)*
