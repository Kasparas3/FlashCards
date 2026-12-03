# FlashCards

## Main idea

A personal web app for learning Japanese vocabulary and kanji with flashcards.
It uses spaced repetition: cards I struggle with come back sooner, and cards I know well come back less often.

## Main functionality

- Sign up and log in with a username and password. Each user sees only their own decks, cards and reviews.
Settings: timezone, the hour the day rolls over, and how many new cards per day.

- Create, rename and delete decks, and add, edit and delete cards in them.
A card has a front (word or kanji), a back (meaning), and an optional reading in kana and notes. 
Deleting a card hides it, so its review history stays valid.

- See the front with the kanji, then reveal the answer that is shown on the back, rate it: Again / Hard / Good / Easy.
The FSRS scheduler turns the rating into the card's next due date. Cards rated Again come back later in the same session.

- A card never reviewed is "new". Each day at most how many new cards a user has set join the review, in the order they were added.

- Each rating stores the card, the rating, the time, how long the answer took, and the card's schedule before and after.
These rows are never changed or deleted, so they can be used for statistics later.

- The day starts at a set hour in my own timezone, so reviewing at 1 AM still counts as the previous day.
"Today" decides which cards are due and how many new cards have been shown.

## Optional

- Statistics: review heatmap, retention rate, forecast of upcoming reviews
- Paste a Japanese sentence and turn its unknown words into cards
- A visual view of the whole deck where each card looks healthier or more faded depending on how likely I am to still remember it, so I can see what needs reviewing
- Short stories or texts that unlock once I know most of their words, so reviewing leads to actually reading Japanese
- When a new word is made of kanji I already know, I first guess its meaning from those kanji before the answer is shown

## Tech stack

- Java 25 + Spring Boot 4.2 (Spring Security for login, Spring Data JPA for the database)
- PostgreSQL 18, run locally with Docker Compose
- Flyway for database migrations
- React + TypeScript frontend (built with Vite), talking to Spring Boot through a REST API
- FSRS scheduling algorithm (java-fsrs library)
- Maven (through the Maven wrapper, `mvnw`)

## Running

Requires JDK 25 and Docker.

```sh
docker compose up -d
cd backend
./mvnw spring-boot:run
```
