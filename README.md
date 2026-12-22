![Hemant Nagar, Computer Science at IIT Jammu. A turning globe made of characters, with Redis commands in orbit around it.](hero.svg)

I'm a Computer Science student at IIT Jammu (2024–2028), interested in backend and systems engineering.
**I'm looking for a 6-month software engineering internship.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-message_me-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/hemant-nagar-305822327)
[![Redis code](https://img.shields.io/badge/Redis-see_the_code-DC382D?style=for-the-badge)](https://github.com/hemantnagar123/Redis_in_golang)
[![Atlas code](https://img.shields.io/badge/Atlas-see_the_code-00ADD8?style=for-the-badge)](https://github.com/hemantnagar123/atlas)

![71 Redis commands. 16,657 damaged files and 0 crashes. 25 forced kills and 0 writes lost. 336 automated tests.](numbers.svg)

## A Redis-compatible database that can go back in time

[![A key is deleted by mistake, the timeline is moved back, and the key is restored.](rewind.svg)](https://github.com/hemantnagar123/Redis_in_golang)

Written in Go with only the standard library. It works with the normal `redis-cli`.

- Replication, transactions, and a job queue that survives worker crashes
- No confirmed write was lost when I force-killed it 25 times while it was rewriting its log

**[See the code](https://github.com/hemantnagar123/Redis_in_golang)**

## Atlas, a search engine that works offline

[![An Atlas search for the word loops: four pages from the Python documentation, ordered by score.](atlas.svg)](https://github.com/hemantnagar123/atlas)

It has its own crawler, index and ranking, also in Go with only the standard library. The results above are real.

- About 0.2 ms per search on 513 documentation pages, about 3x faster than SQLite's text search in the same test
- Opened 16,657 damaged index files without a crash

**[See the code](https://github.com/hemantnagar123/atlas)**

## Skills

![Go, C++, C, Python, PostgreSQL, Redis, SQLite, Docker, Git, GitHub](https://skillicons.dev/icons?i=go,cpp,c,py,postgres,redis,sqlite,docker,git,github)

500+ data structures and algorithms problems solved in C++.

---

The globe at the top is drawn by the same code that draws it on the Atlas home screen.
