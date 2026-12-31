# The Magnificent

Website van The Magnificent 7 en The Magnificent 6.9: uitslagen, spelers, opstellingen, kalender en nieuws.

- Iedereen kan de website bekijken, zonder account.
- Beheerders loggen in met hun e-mailadres en wachtwoord om aan te passen.

## Opbouw

- `index.html`: de volledige app
- `config.js`: de Project URL en de anon public key van Supabase
- `database.sql`: tabellen, toegangsregels en de startgegevens. Eenmalig uitvoeren in de SQL Editor van Supabase.
- `logo-7.png`, `logo-69.png`: de logo's van de ploegen
- `fotos/`: spelersfoto's uit de eerste versie. Nieuwe foto's komen in Supabase Storage.

## Beheerder toevoegen

1. In Supabase: Authentication → Users → Add user. Vul het e-mailadres en een wachtwoord in en vink "Auto confirm" aan.
2. In de SQL Editor: `insert into admins(email) values (lower('naam@voorbeeld.be'));`


