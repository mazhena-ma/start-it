# Instrukcja odtworzenia projektu

## Wymagania

- Komputer z zainstalowanym Git.
- Terminal.
- Dostęp do Internetu.

## Klonowanie repozytorium

git clone https://github.com/mazhena-ma/start-it.git

cd start-it

## Sprawdzenie zawartości

ls

cat README.md

cat wydarzenia.md

cat lokalne-demo.txt

## Sprawdzenie historii zmian

git log --oneline

## Sprawdzenie stanu repozytorium

git status

## Pobranie aktualnych zmian

git pull origin main

## Sprawdzenie działania .gitignore

echo "Dane testowe" > prywatne.txt

git check-ignore -v prywatne.txt

Plik prywatne.txt powinien być ignorowany przez Git.

## Rezultat

Można odtworzyć lokalną kopię projektu, sprawdzić jego historię, dokumentację oraz działanie reguły ignorowania plików.
