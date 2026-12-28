# Tattoo Decoder: business logic and information

## 1. Goal

Decode a hidden 8-letter message written as binary code. Find the pair **key + plaintext** that produces it, show how confident the result is, and keep a record of the search.

## 2. The input

An 8 × 8 grid of bits:

```
01110001
01110100
01100110
01111000
01101010
01101001
01110111
01101101
```

## 3. What is known and unknown

**Treated as certain**
- The output is 8 characters long.
- A Vigenère-type cipher is used, with a key of 8 characters.
- Of the key and the plaintext, one is a single 8-letter word and the other is two words joined without a space. It is not known which is which.

**Unknown**
- The language. Polish and English are the most likely.
- Whether the key and the plaintext share a language. Every word must be tried against both languages combined.
- Whether the words are ordinary words, names or proper names.
- The direction in which the grid is read.
- Whether the key is added or subtracted.

## 4. Step 1: turn the grid into cipher text

Each line of 8 bits is one character code (standard ASCII). A reading is valid only if all 8 results are lowercase letters a–z.

Possible readings:
- by rows or by columns;
- the first bit (left or top) is either the highest or the lowest value;
- the rows or columns are taken in normal or reverse order.

For this grid only two of the eight readings are valid:

| Reading | Cipher text |
|---|---|
| Rows, top to bottom, leftmost bit highest (primary) | `qtfxjiwm` |
| Rows, bottom to top, leftmost bit highest | `mwijxftq` |

## 5. Step 2: apply the cipher

Letters are numbered a = 0 to z = 25. All arithmetic wraps around at 26. C is the cipher text, K the key and P the plaintext, combined letter by letter.

| Operation | Plaintext from key | Key from plaintext |
|---|---|---|
| Standard decryption | P = C − K | K = C − P |
| Reverse (key added) | P = C + K | K = P − C |
| Beaufort | P = K − C | K = C + P |

Each dictionary word is tried in two roles:
1. **The word is the key.** Calculate the plaintext.
2. **The word is the plaintext.** Calculate the key.

The calculated result is then judged by the rules in section 7.

Some combinations repeat each other. For each cipher text there are only three different calculations on a word W: C − W, W − C and C + W.

## 6. Dictionary

### Word preparation
- Lowercase everything.
- Remove accents: ą→a, ć→c, ę→e, ł→l, ń→n, ó→o, ś→s, ź→z, ż→z.
- Reject any word that still contains something other than a–z (digit, hyphen, apostrophe and so on).
- Keep words of 8 letters or fewer.
- In frequency lists, use only the word and ignore the count.
- In spelling dictionaries, ignore the grammar markers after `/`.
- Remove duplicates.

8-letter words are the ones tried as key or plaintext. Shorter words are used only to recognise two-word combinations.

### Sources

| Language | Content | Address |
|---|---|---|
| EN | General word list | https://raw.githubusercontent.com/dwyl/english-words/master/words_alpha.txt |
| EN | US spelling dictionary | https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_US.dic |
| EN | British spelling dictionary | https://raw.githubusercontent.com/LibreOffice/dictionaries/master/en/en_GB.dic |
| EN | 50,000 most frequent words | https://raw.githubusercontent.com/hermitdave/FrequencyWords/master/content/2018/en/en_50k.txt |
| EN | Full frequency list | https://raw.githubusercontent.com/hermitdave/FrequencyWords/master/content/2018/en/en_full.txt |
| PL | Spelling dictionary | https://raw.githubusercontent.com/LibreOffice/dictionaries/master/pl_PL/pl_PL.dic |
| PL | 50,000 most frequent words | https://raw.githubusercontent.com/hermitdave/FrequencyWords/master/content/2018/pl/pl_50k.txt |
| PL | Full frequency list | https://raw.githubusercontent.com/hermitdave/FrequencyWords/master/content/2018/pl/pl_full.txt |

- The user chooses the active languages (default EN and PL). Only their sources are used.
- A source is downloaded once. Its words are kept for later runs.
- A source that cannot be downloaded is skipped and the search continues.

## 7. Judging a result

Apply these in order to the calculated 8-letter result.

**A. Dictionary word.** It is an 8-letter dictionary word: score 1.0, counted as a solution.

**B. Two joined words.** It splits into two dictionary words of at least 3 letters each (3+5, 4+4 or 5+3): score 1.0, counted as a solution.

**C. Near match.** Considered only if the result has at least 2 vowels (a, e, i, o, u). It is compared with every 8-letter dictionary word:
- Skip a word that has no letter in the same position *and* fewer than 3 different letters in common.
- Skip a word whose Jaro-Winkler similarity is below 0.70.
- Score = 65% Jaro-Winkler similarity + 25% share of positions with the same letter + 10% letter overlap (different letters in common ÷ different letters used by either).
- Take the best-scoring word.
- Subtract 0.05 for each occurrence of one letter beyond the third (4 times = −0.05, 5 times = −0.10).
- Keep the result if the score is at least **0.75** and the Jaro-Winkler similarity with that word is at least **0.80**.

Keep the best 120 results, with no duplicate key and plaintext pair.

## 8. AI assistance

Used after a full pass through the dictionary without a reason to stop. The search then repeats with the enlarged dictionary.

**Asking for words.** Tell the AI:
- this is a Vigenère cipher, and give the primary cipher text;
- the key and plaintext are 8 letters each, a–z only;
- one is a single word and the other may be two shorter words joined;
- the active languages and the current number of 8-letter words.

Ask for up to 30 meaningful 8-letter words or two-word combinations (names and proper names allowed), and optionally 1–3 addresses of downloadable word lists with their language. Accept suggestions of 3–8 letters. Add newly suggested lists as sources and download them.

**Asking for an opinion.** If the best result so far is only a near match, ask whether the key or plaintext is a real word, name or phrase in the active languages, and what it means. The answer is shown to the user and does not change the score.

## 9. When to stop

Checked after each full pass, in this order:

| Order | Condition | Outcome |
|---|---|---|
| 1 | At least one solution found (rule A or B) | Solved |
| 2 | Best score at least 0.875 | High confidence |
| 3 | AI cost in this run reached 2.00 USD | Budget exhausted |
| 4 | AI keeps suggesting the same word lists (3 repeats), after at least 3 AI calls | No new ideas |

The user can also stop at any moment.

## 10. What the user sees

**While running**
- current stage, pass number and elapsed time;
- number of 8-letter words and number of combinations checked;
- progress of each search direction;
- number of results found and the best one so far;
- AI calls, usage and cost against the budget;
- recent events: results found, sources downloaded, AI answers.

**At the end:** outcome, runtime, passes, checks, dictionary size, best result and AI usage.

## 11. What is remembered

- **Progress, to resume later:** passes completed, sources already downloaded, the 20 best results, total AI usage and cost.
- **Solution:** key, plaintext, score, whether it counts as a solution, how the grid was read, which cipher operation and word role were used, the word split if any, and when it was found.
- **Run history:** for every run its times, outcome, checks, best result, dictionary size and AI cost.
- **AI conversations:** every question and answer, including failures.

## 12. Results so far: the puzzle is not solved

The program reported **solved** with key `darkbane` and plaintext `ntoniiji` (split as `ntoni` + `iji`). This is a false positive: the plaintext is not meaningful. That run used about 347,000 8-letter words and 4.2 million checks. The other top results are equally meaningless.

Why, and what to decide before building again:

| Weakness | Decision needed |
|---|---|
| Very large lists contain obscure fragments, so random letters often split into two "words". | Which words count as real? For example, only common ones. |
| Every dictionary hit scores 1.0, so real and nonsense results rank the same. | How to rank by word frequency or meaning. |
| The search ends after the first pass that contains any dictionary hit. | Should it collect all hits and let a person or AI choose? |
| Either side may be a single word, and the other a single word or a pair. Section 3 says exactly one is a pair. | Keep the looser rule, or require it? |
| If the AI has suggested no word lists, condition 4 is met automatically after 3 calls. | Require at least one suggested list before it applies. |
