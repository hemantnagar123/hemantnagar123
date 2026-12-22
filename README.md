![Hemant Nagar, Computer Science at IIT Jammu. A turning globe made of characters, with Redis commands in orbit around it.](hero.svg)

## About Me

I am a Computer Science and Engineering undergraduate at IIT Jammu with interests in backend engineering, systems programming, machine learning and AI applications.

My focus is on understanding how the tools we use every day work inside. I build them from scratch, test them until they break, and measure how well they perform. So far that has led to a database that can go back in time, a search engine, a shell, and AI projects for speech and images.

- Pursuing B.Tech in Computer Science & Engineering at IIT Jammu (2024–2028)
- Interested in Backend Engineering, AI Applications and System Design
- Enjoy working on databases, terminals, speech and computer vision
- Passionate about building software that keeps working when things go wrong

[![LinkedIn](https://img.shields.io/badge/LinkedIn-message_me-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/hemant-nagar-305822327)

![71 Redis commands. 16,657 damaged files and 0 crashes. 25 forced kills and 0 writes lost. 336 automated tests.](numbers.svg)

## Systems

### A Redis-compatible database that can go back in time

[![A key is deleted by mistake, the timeline is moved back, and the key is restored.](rewind.svg)](https://github.com/hemantnagar123/Redis_in_golang)

Written in Go with only the standard library. It works with the normal `redis-cli`.

- Replication, transactions, and a job queue that survives worker crashes
- No confirmed write was lost when I force-killed it 25 times while it was rewriting its log

**[See the code](https://github.com/hemantnagar123/Redis_in_golang)**

### Atlas, a search engine that works offline

[![An Atlas search for the word loops: four pages from the Python documentation, ordered by score.](atlas.svg)](https://github.com/hemantnagar123/atlas)

It has its own crawler, index and ranking, also in Go with only the standard library. The results above are real.

- About 0.2 ms per search on 513 documentation pages, about 3x faster than SQLite's text search in the same test
- Opened 16,657 damaged index files without a crash

**[See the code](https://github.com/hemantnagar123/atlas)**

### A shell with its own line editor

[![A pipe, a background job and Tab completion in the shell, next to the bytes that each key sends.](shell.svg)](https://github.com/hemantnagar123/go-systems-shell)

Written in Go without `readline`. It reads every key itself, one byte at a time.

- Pipes, output redirection, background jobs and quoting
- Tab completion, and command history with the up arrow

**[See the code](https://github.com/hemantnagar123/go-systems-shell)**

## AI and Machine Learning

### Live Hindi-to-English speech translation

![The English words start while the Hindi sentence is still being spoken.](speech.svg)

A 3B-parameter speech model that speaks the English translation while the person is still talking.
Built with a team of 8 for the Sarvam AI problem at Inter IIT Tech Meet 15.0, where we ranked **6th of 23 teams**.

- Fine-tuned with LoRA and reinforcement learning (GRPO) on data built from 130 hours of Hindi speech
- Raised the BLEU score from 30.8 to 47.3 and cut the delay from 3.9 s to 3.0 s on 415 test clips

**Also:** [Neural style transfer](https://github.com/hemantnagar123/Neural-style-transfer-pytorch), a PyTorch app that repaints photos in an art style using pretrained models.

## Skills

![Go, C++, C, Python, PyTorch, PostgreSQL, Redis, SQLite, Docker, Git, GitHub](https://skillicons.dev/icons?i=go,cpp,c,py,pytorch,postgres,redis,sqlite,docker,git,github)
