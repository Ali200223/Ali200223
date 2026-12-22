**Ali Muhammad · Backend Engineering & Applied AI**  
*Artificial Intelligence student · Open to internships and junior engineering roles*

```text
$ whoami
                               Ali200223@github
   █████╗ ██╗     ██╗          ────────────────────────────────
  ██╔══██╗██║     ██║          Focus    Backend systems & ML
  ███████║██║     ██║          Code     Java · Python · JavaScript
  ██╔══██║██║     ██║          Data     MySQL · MongoDB
  ██║  ██║███████╗██║          Tools    Git · VS Code · macOS
  ╚═╝  ╚═╝╚══════╝╚═╝          Offline  Reading & writing poetry
```

I like questions I can turn into tests. Can two withdrawals spend the same balance? Can a chess engine search fewer positions and still choose the same move? Those questions shaped two of my favourite projects.

## Featured projects

### [CryptoWeb](https://github.com/Ali200223/blockchain) · Trading simulation & blockchain

I designed the core backend, authentication, wallet accounting and audit ledgers for our three-person university project. I built the handshake between our two Node.js services so the market service could request wallet operations while the core API handled authorization and balance changes.

In one concurrency test, two withdrawals of 80 USDT hit a simulated wallet holding 100 USDT. **Only one succeeded. The final balance was 20 USDT.**

I integrated a graph-based Ridge model to explore whether relationships between cryptocurrencies improve forecasts. In our evaluation, the graph feature showed no reliable advantage over a simpler model.

Pranav Varaganti built the market and analytics service. Zaid Muhammad developed the React frontend.

![Node.js](https://img.shields.io/badge/Node.js-287747) ![Express](https://img.shields.io/badge/Express-39465A) ![Python](https://img.shields.io/badge/Python-346B99) ![FastAPI](https://img.shields.io/badge/FastAPI-007D71) ![MySQL](https://img.shields.io/badge/MySQL-1E6291) ![MongoDB](https://img.shields.io/badge/MongoDB-247344)

### [Java Chess](https://github.com/Ali200223/Project_Chess) · Search algorithms

I wrote a terminal chess game to learn object-oriented design. Later, I went back to see how much faster the computer could search if it considered promising moves first.

On the Kiwipete test position at depth 3, alpha-beta pruning with move ordering cut the search from **99,950 to 2,475 nodes** while choosing the same move, `e2a6`, with the same score. [See the benchmark](https://github.com/Ali200223/Project_Chess/blob/main/benchmarks/RESULTS.md).

![Java](https://img.shields.io/badge/Java_21-B84820) ![Maven](https://img.shields.io/badge/Maven-9D294D) ![Negamax](https://img.shields.io/badge/Negamax-5F49A2) ![Alpha-beta pruning](https://img.shields.io/badge/Alpha--beta_pruning-216495)

## What I’m looking for

I’d love to join a team building backend services or putting machine learning into applications. I’m particularly interested in database reliability, distributed systems and how to test the decisions a system makes.
