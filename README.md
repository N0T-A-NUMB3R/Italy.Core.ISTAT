# Italy.Core.ISTAT

[![NuGet](https://img.shields.io/nuget/v/Italy.Core.ISTAT)](https://www.nuget.org/packages/Italy.Core.ISTAT)
[![.NET](https://img.shields.io/badge/.NET-8.0%20%7C%20Framework%204.8-blueviolet)](https://dotnet.microsoft.com)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

> Spinoff di [Italy.Core](https://github.com/N0T-A-NUMB3R/Italy.Core) — statistiche ufficiali ISTAT in tempo reale.

> ⚠️ Pacchetto non ancora pubblicato su NuGet.
> Clona il repo e aggiungi il riferimento direttamente al progetto.

---

## Cos'è

**Italy.Core.ISTAT** è un pacchetto autonomo che aggiunge l'accesso live ai dati dell'Istituto Nazionale di Statistica tramite l'**API SDMX pubblica**.

> **Nessuna API key richiesta.** L'API ISTAT è completamente pubblica e gratuita.
> Fonte: `sdmx.istat.it/SDMXWS/rest/` — standard SDMX 2.1, formato JSON.

La differenza rispetto a Italy.Core:

| | Italy.Core | Italy.Core.ISTAT |
|---|---|---|
| **Dati** | Embedded SQLite | Live via HTTP |
| **Aggiornamento** | Con ogni release NuGet | Ogni chiamata API |
| **Offline** | Sempre disponibile | Richiede connessione |
| **Latenza** | Zero (in-process) | ~200–500ms per chiamata |
| **Dipendenze** | Solo `Microsoft.Data.Sqlite` | `Microsoft.Extensions.Http` |

---

## Installazione

```bash
dotnet add package Italy.Core.ISTAT
```

Richiede `Italy.Core` come dipendenza (installata automaticamente da NuGet).

---

## Avvio rapido

```csharp
var atlante = new Atlante();
var istat   = new ServiziISTAT(atlante.Comuni);

// Popolazione di Milano
var pop = await istat.GetPopolazioneAsync("015146");
Console.WriteLine(pop.Totale);  // 1.352.000
Console.WriteLine(pop.Anno);    // 2023

// Da codice Belfiore (Italy.Core risolve automaticamente)
var pop2 = await istat.GetPopolazioneDaBelfioreAsync("F205");
```

### Con ASP.NET Core e IHttpClientFactory

```csharp
// Program.cs
builder.Services.AddItalyCore();
builder.Services.AddHttpClient<ServiziISTAT>();
builder.Services.AddScoped(sp =>
    new ServiziISTAT(
        sp.GetRequiredService<Atlante>().Comuni,
        sp.GetRequiredService<IHttpClientFactory>().CreateClient(nameof(ServiziISTAT))));
```

---

## Dataset disponibili

### Popolazione per comune

```csharp
var pop = await istat.GetPopolazioneAsync("015146");  // Milano
pop.CodiceISTAT;  // "015146"
pop.Anno;         // 2023
pop.Totale;       // 1.352.000
pop.Maschi;       // 641.000
pop.Femmine;      // 711.000

// Da codice Belfiore
var pop2 = await istat.GetPopolazioneDaBelfioreAsync("F205");
```

Dataset ISTAT: `DCIS_POPRES1` — Popolazione residente al 1° gennaio.

---

### Natalità e mortalità per regione

```csharp
var nm = await istat.GetNatalitaMortalitaAsync("03");  // Lombardia
nm.Anno;            // 2023
nm.TassoNatalita;   // 6.8  (nati vivi per 1.000 abitanti)
nm.TassoMortalita;  // 11.2 (morti per 1.000 abitanti)
```

Dataset ISTAT: `DCIS_NATALMORTA`.

| Codice | Regione | Codice | Regione |
|---|---|---|---|
| `01` | Piemonte | `12` | Lazio |
| `02` | Valle d'Aosta | `13` | Abruzzo |
| `03` | Lombardia | `14` | Molise |
| `04` | Trentino-Alto Adige | `15` | Campania |
| `05` | Veneto | `16` | Puglia |
| `06` | Friuli-Venezia Giulia | `17` | Basilicata |
| `07` | Liguria | `18` | Calabria |
| `08` | Emilia-Romagna | `19` | Sicilia |
| `09` | Toscana | `20` | Sardegna |
| `10` | Umbria | | |
| `11` | Marche | | |

---

### Inflazione (NIC / FOI / IPCA)

```csharp
var inf = await istat.GetInflazioneAsync();
inf.Periodo;     // "2026-02"
inf.IndiceNIC;   // 1.2   (variazione % annua — intera collettività)
inf.IndiceFOI;   // 1.1   (famiglie operai e impiegati — base scala mobile)
inf.IndiceIPCA;  // 1.3   (armonizzato EU — comparabile tra paesi)
```

Dataset ISTAT: `DCSP_PREZZI` — aggiornato mensilmente.

| Indice | Uso tipico |
|---|---|
| **NIC** | Inflazione generale per tutti i consumatori |
| **FOI** | Base per scala mobile affitti e contratti |
| **IPCA** | Standard europeo Eurostat |

---

### PIL regionale

```csharp
var pil = await istat.GetPILRegioneAsync("03");  // Lombardia
pil.Anno;          // 2022  (dati PIL: ~2 anni di ritardo)
pil.PILProCapite;  // 38.400  (euro)
pil.PILTotale;     // 412.000 (milioni di euro)
```

Dataset ISTAT: `DCSC_PILPROCAP`.

---

### Mercato del lavoro per provincia

```csharp
var lav = await istat.GetMercatoLavoroAsync("MI");
lav.Anno;                // 2023
lav.TassoOccupazione;    // 68.4  (% occupati su pop. 15-64)
lav.TassoDisoccupazione; // 4.2   (% disoccupati su forze lavoro)
lav.TassoAttivita;       // 71.4  (% forze lavoro su pop. 15-64)
```

Dataset ISTAT: `DCIS_OCUPATDIS`.

---

### Famiglie per comune

```csharp
var fam = await istat.GetFamiglieAsync("015146");
fam.NumeroFamiglie;   // 698.000
fam.ComponentoMedio;  // 1.94
```

Dataset ISTAT: `DCIS_FAMIGLIE`.

---

## Gestione errori

```csharp
try
{
    var pop = await istat.GetPopolazioneAsync("015146");
}
catch (ISTATException ex)
{
    // Server ISTAT irraggiungibile, timeout (30s) o risposta non valida
    Console.WriteLine(ex.Message);
}
```

---

## Struttura

```
Italy.Core.ISTAT/
├── ServiziISTAT.cs        # Client SDMX: 6 dataset, parsing JSON, gestione errori
├── Domain.cs              # Modelli: PopolazioneComune, IndiciInflazione, PILRegione...
├── Italy.Core.ISTAT.csproj
└── README.md
```

---

## Compatibilità

| Framework | Linguaggio |
|---|---|
| `.NET 8.0` | C# 12 |
| `.NET Framework 4.8` | C# 7.3 |

---

## Dipendenze

| Pacchetto | net8 | net48 |
|---|---|---|
| `Italy.Core` | ≥1.0.0 | ≥1.0.0 |
| `Microsoft.Extensions.Http` | 8.0.0 | 6.0.0 |
| `System.Text.Json` | 8.0.5 | 6.0.10 |
| `PolySharp` | — | 1.14.1 |

---

## Famiglia Italy.Core

| Pacchetto | Repository | Descrizione |
|---|---|---|
| `Italy.Core` | [GitHub](https://github.com/N0T-A-NUMB3R/Italy.Core) | Libreria base — comuni, CF, IBAN, ATECO, banche, farmacie, rifiuti |
| **`Italy.Core.ISTAT`** | **questo repo** | **Statistiche live ISTAT — popolazione, inflazione, PIL, lavoro** |
| `Italy.Core.PA` | [GitHub](https://github.com/N0T-A-NUMB3R/Italy.Core.PA) | Catalogo PA live — IndicePA, SdI B2G, PEC ufficiali |

---

## Licenza

MIT — vedi [LICENSE](LICENSE).

*Dati ISTAT distribuiti con licenza Creative Commons Attribution (CC BY).*
