# Softversko riješenje za Evaluation Managera

| 2. | Općeniti opis | |
| -| -| -
| 2.1. | Perspektiva proizvoda | Evaluation Manager je računalni alat koji će zamijeniti postojeći sustav za evidentiranje rezultata. U ovom softverskom rješenju bit će uključena aplikacija koju će koristiti nastavnici za unos i pregledavanje podataka. Svi podaci bit će pohranjeni na jednom mjestu kako bi nastavnici mogli dijeliti podatke. Evaluation Manager neće izravno komunicirati s drugim sustavima koji nisu dio njega, no bit će potrebno uvesti podatke o studentima iz ISVU sustava. Za korištenje Evaluation Managera neće biti potrebna posebna hardverska ili komunikacijska tehnologija jer će svi resursi biti obrađivani od strane operativnog sustava ili "runtime" okruženja. |

## 2.2. Funkcija proizvoda
* Registracija profesora u sustavu
* Preuzimanje liste studenata iz Studomata
* Unos evidencije
* Modificiranje sustava praćenja
* Pregledavanje informacija o studentima
* Upisivanje bodova
* Izrada preporuke ocjene na temelju ostvarenih bodova
* Upisivanje konačne ocjene
# Funkcionalni zahtjevi
| Identifikator | 1 |
| -| -
| Zahtjev | Definiranje uvjeta za kontinuirano praćenje |
| Obrazloženje | Softversko riješenje namjenjeno je samo za studente koji prate nastavu putem modela kontinuiranog praćenja. |
| Način provjere | Unos JMBAG-ova studenata koji prate kontinuirani model praćenja |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 2 |
| -| -
| Zahtjev | Prijava profesora u sustav |
| Obrazloženje | Omogućavanje prijave u sustav isključivo profesora radi upisa bodova i ocijena te održavanja privatnosti podataka o studentima. |
| Način provjere | Prijava u sustav |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 3 |
| -| -
| Zahtjev | Definiranje bodovne skale za ostvarivanje ocijene putem kontinuiranog praćenja |
| Obrazloženje | Bodovni prag za svaku pojedinu ocijenu temeljem kojeg studenti ostvaruju ocijenu na kraju izvođenja kolegija te korigiranje bodovnog praga po potrebi. |
| Način provjere | Upis ocijene u sustav za testnog studenta |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 4 |
| -| -
| Zahtjev | Evidentiranje prisutstva |
| Obrazloženje | Evidentiranje prisutstva studenata na predavanjima, seminarima i vježbama kao jednog od uvjeta prolaska putem kontinuiranog praćenja. |
| Način provjere | Provjera evidencije za testnog studenta |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 5 |
| -| -
| Zahtjev | Pregled bodovnog stanja i prisutstva |
| Obrazloženje | Nastavnicima će biti omogućen pregled bodovnog stanja i prisutstva kako bi nastavnici mogli korigirati model praćenja po potrebi te radi upisa konačne ocijene. |
| Način provjere | Pregled podataka na primjeru testnog studenta |
| Prioriteti [1-5] | 4 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 6 |
| -| -
| Zahtjev | Prijedlog konačne ocijene |
| Obrazloženje | Nastavnicima će biti omogučeno predložiti svakom pojedinom studentu konačnu ocijenu koju studenti mogu prihvatiti ili odbiti te izaći na radovni ispitni rok. |
| Način provjere | Prijedlog finalne ocijene za dva testna studenta od kojih će jedan prihvatiti a drugi odbiti ocijenu |
| Prioriteti [1-5] | 4 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 7 |
| -| -
| Zahtjev | Upis redovnih ispitnih rokova |
| Obrazloženje | Nastavnicima će biti omogučen odabir termina za izvođenje ispitnih rokova. Također nastavnici će moći odabrati točan datum, vrijeme te učionicu gdje će se pojedini ispit izvoditi. |
| Način provjere | Upis testnog ispitnog roka za specifičan datum u određeno vrijeme koji se izvodi u određenoj učionici |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 8 |
| -| -
| Zahtjev | Grupni upis bodova za skupinu studenata |
| Obrazloženje | Sustav će omogučiti nastavnicima grupni unos bodova za studente koji ostvarili isti broj bodova na kolokviju te vježbama. Nastavnici će moći odabrati studente koji imaju jednak broj bodova te na kraju navesti točan broj bodova koji su ostvarili. |
| Način provjere | Upis bodova za grupu testnih studenata. |
| Prioriteti [1-5] | 5 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 9 |
| -| -
| Zahtjev | Pravo na upis ocijene putem kontinuiranog pračenja |
| Obrazloženje | Sustav će nastavnicima omogučiti prijedlog te upis ocijene studentima koji su stekli pravo upisa ocijene putem kontinuiranog praćenja. |
| Način provjere | Provjera uvjeta kontinuiranog praćenja te upis ocijene za testnog studenta |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |

| Identifikator | 10 |
| -| -
| Zahtjev | Gubitak potpisa |
| Obrazloženje | Sustav će omogučiti nastavnicima oduzimanje prva na potpis studentima koji nisu zadovoljili bodovni prag ili broj dolazaka na predavanja i seminare. |
| Način provjere | Pregled broja ostvarenih bodova za pojedinog studenta te broja dolazaka na predavanja i seminare, konačna usporedba stanja sa uvijetima kontinurianog modela praćenja. |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Specifikacija zahjeva (Korisnički zahtjevi) |
