# FlashCards

## Main idea

A personal web app for learning Japanese vocabulary and kanji with flashcards.
It uses spaced repetition: cards I struggle with come back sooner, and cards I know well come back less often.

## Main functionality

- Sign up and log in with a username and password. Each user sees only their own decks, progress and reviews.
Settings: timezone, the hour the day rolls over, and the default number of new words per day for new decks.

- Create, rename and delete decks. Add words and kanji to a deck by searching the dictionary or by adding a package, and remove them again.
If a word isn't in the dictionary, I can add my own. I can also write my own meaning and notes on any word.
Removing a word from a deck keeps my progress on it. A deleted deck stays in the trash for 2 weeks before it's gone for good.

- See the front with the kanji, then reveal the answer that is shown on the back, rate it: Again / Hard / Good / Easy.
The FSRS scheduler turns the rating into the card's next due date. Cards rated Again come back later in the same session.

- A word I've never reviewed in any deck is "new". Each deck has its own limit for how many new words join the review per day, in deck order.

- Each rating stores the word, the rating, the time, how long the answer took, which deck I was in, and the schedule before and after.
These rows are never changed, and are only deleted when I reset everything or delete the account, so they can be used for statistics later.

- The day starts at a set hour in my own timezone, so reviewing at 1 AM still counts as the previous day.
"Today" decides which cards are due and how many new words have been shown.

## Optional

- Statistics: review heatmap, retention rate, forecast of upcoming reviews
- Paste a Japanese sentence and turn its unknown words into cards
- A visual view of the whole deck where each card looks healthier or more faded depending on how likely I am to still remember it, so I can see what needs reviewing
- Short stories or texts that unlock once I know most of their words, so reviewing leads to actually reading Japanese

## How it works

### Knowing words, not owning cards

The app keeps track of what I know of Japanese, not of cards sitting in decks. It works a bit like a music app: songs exist once in a catalog, playlists just point at them, and your play count belongs to you and the song, not to a playlist.

Here, every word and kanji exists once in a shared dictionary. My progress on a word belongs to me and that word. Decks are just collections I pick to study, so if 食べる is in two of my decks, studying it in one counts for both. Most of the optional features need this anyway: unlocking stories, finding unknown words in a sentence and the memory map all ask "do I know this word?", no matter which deck it came from.

### The dictionary

Words come from JMdict and kanji from KANJIDIC2. Both are free to use as long as they're credited, so the app needs a small credits page. They get imported into the database once, and the import can be run again later to pick up dictionary updates. That takes a few hundred MB at most, which is cheap.

Instead of typing in a word and its meaning, I search the dictionary (by kana, kanji or English) and pick the word I want. That way there are no typos and no duplicates. If a word really isn't in the dictionary, I can still add my own, and only I can see it. I can also write my own meaning or notes on any word without changing it for anyone else.

### Packages and decks

Packages are ready-made bundles of words, like "100 most common words", "1000 most common words" or "Animals". The "most common" ones can be built from the frequency info JMdict already has; themed ones I'd put together by hand. Adding a package creates a deck with its words. I can add as many as I want, and words they share also share their progress.

I can edit a deck and add or remove words. I study one deck at a time: each day I finish that deck's quota, and the next day whatever is due shows up again. Every deck has its own limit for new words per day, and the setting on my account is just the default for new decks.

### Kanji

Kanji are things to learn on their own too, since 食 by itself (eat, food, read ショク or た) is different from knowing 食べる or 食事. A deck can have words, kanji or both. A kanji card shows the kanji on the front, and the meanings, readings and a few words I already know that use it on the back.

Words and kanji are scheduled separately. Getting 食べ物 right doesn't mean I know 食 on its own, so it doesn't change 食's schedule.

When I reveal the answer for a word, it also shows the kanji it's made of, for example 食 (eat) + 物 (thing), along with how well I know each one. That part is in the core app. These are optional for later:
- When a new word is made of kanji I already know, I first guess its meaning from them before seeing the answer. Words with irregular readings, like 今日 (kyō), skip this.
- Learning a kanji suggests words I can now read with it.
- Packages can put a kanji right before the words that use it.
- A map of all the kanji I've met, linked to their words, where well-remembered ones look bright and fading ones look dim.

### Studying a deck

The app keeps asking for the next card in the deck and sends back my rating. The next card is picked in this order:
1. cards I'm still learning or relearning that are due right now
2. reviews due today
3. new words, in deck order, until the deck's daily limit is used up

A card counts as new if I've never reviewed it, in any deck. Cards I rate Again come back the same day because FSRS gives them a due time a few minutes away.

When I rate a card, FSRS updates my progress on it and a review row gets saved, both at once. The review stores the rating, the time, how long I took, which deck I was in, and the schedule before and after.

### What counts as "today"

My day starts at a set hour in my own timezone, so with a start hour of 4, reviewing at 1 AM still counts as the day before. Each review remembers which study day it belonged to. That keeps the "new words today" count simple, and old stats stay correct even if I change my timezone later.

### Deleting things

- Removing a word from a deck only takes it out of that deck. My progress on it stays, and it comes back if I add the word to a deck again. Since I always study one deck at a time, a word that's in no deck just never comes up.
- There's a "reset progress" button for when I really want to start a word over. The old reviews stay.
- A deleted deck goes to a trash for 2 weeks and is then deleted for real. My progress and reviews stay, because they never belonged to the deck.
- Reviews are never changed and are only deleted when I reset everything or delete the account. That way the heatmap never loses a day, even if the only word I reviewed that day gets removed later.
- Resetting everything wipes my account clean: decks, progress, reviews, custom words, unlocks and milestones are all gone, and only my login and settings stay. It's tucked away somewhere I won't click by accident, and asks me to confirm first.
- Deleting an account deletes everything, including custom words.

### Mastery and health

Getting a word right once doesn't mean I know it. Each card has a mastery level based on FSRS stability, which is roughly how many days the memory lasts:

| Level | Stability |
|---|---|
| New | never reviewed |
| Learning | under 1 day |
| Familiar | 1-7 days |
| Known | 7-30 days |
| Mastered | over 30 days |

The numbers are a first guess and can be tuned. Mastery goes down again if I forget a word, so it can't be farmed.

Health is something different: how likely I am to remember a word right now. It slowly fades until the next review. A word can be Mastered and still a bit faded today. The memory map shows health.

Both are calculated from the FSRS data, so they don't need to be stored.

### Making it a game

- Learning kanji unlocks words made of them: once 食 and 物 are Known, 食べ物 unlocks. This is a bonus, not a gate. Kana-only words like ありがとう and words with rare kanji can still be added from packages or search. Once something unlocks, it stays unlocked.
- Stories unlock when most of their words (around 90%) are Known or better.
- Milestones, like "100 kanji Known" or "first story unlocked".
- A small level-up moment when a word reaches Known or Mastered.

### Tables

Shared by everyone:
- `items`: words and kanji (type, text, reading, meanings, kanji readings, frequency, irregular reading flag, dictionary id, and the owner for custom words)
- `item_kanji`: which kanji a word is written with
- `packages` and `package_items`

Per user:
- `users`: login, timezone, day start hour, default new words per day
- `user_items`: my progress on an item (FSRS fields), plus my own meaning and notes. One per user and item.
- `decks` (name, new words per day, deleted at) and `deck_items`
- `reviews`: one row per rating

Later: `user_unlocks` and `user_achievements`.

### Thinking about scale

It will only ever have a few users, but I want to build it like a real app:
- indexes that match the queries, especially "next due card in this deck"
- long lists come in pages, so a deck with 6000 words isn't sent all at once
- watch out for Hibernate running one query per row (the N+1 problem)
- limits per user on decks, words and import size
- old data actually gets deleted

For a sense of size: 10,000 active users would be around 15 GB of progress and 70 GB of reviews a year. That's still fine for one normal PostgreSQL server. If the reviews table ever got huge, it could be split by month.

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
