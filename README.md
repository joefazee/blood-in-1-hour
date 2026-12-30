# Learn Blood in 1 hour

This is the code for a YouTube video that teaches the core of the Blood language, with one small file for each lesson.

Install Blood: https://blood-lang.org

The project stays on version 0.0.28, because Blood changes almost every day.
If you have another version, Blood asks if it may download this one.

Run the first program, one lesson, and the tests:

```bash
blood run
blood run hour.flow.main
blood test
```

| Chapter | Files |
|---|---|
| A function to talk with | `main` |
| Values | `values` |
| Decisions and loops | `flow` |
| Lists and maps | `lists`, `texts` |
| Who owns it | `letters` |
| Views | `names` |
| Our own types | `books` |
| One of several things | `payments`, `doors` |
| When things go wrong | `ages`, `diary` |
| Break my code | `lines`, `lines_tests` |
| What a function may touch | `price`, `late`, `late_tests`, `mail` |
| Rules in the type | `rules`, `average` |
| Write it once | `filters`, `stack`, `shapes` |
| At the same time | `shops`, `primes`, `likes` |
| Our bookshelf | `shelf` |

`values` and `average` stop with an error, and that's on purpose.

The bookshelf:

```bash
blood run hour.shelf.main -- lend Dune Grace
blood run hour.shelf.main
blood run hour.shelf.main -- back Dune
```
