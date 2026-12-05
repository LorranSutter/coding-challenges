# 🏆 Coding Challenges Dashboard

Welcome to my central hub for tracking coding challenges! This repository consolidates my progress across various programming platforms and events.

Rather than pinning multiple individual repositories, this dashboard dynamically aggregates and displays up-to-date stats from my active challenge repositories.

## 🔗 Repositories Included

- **[Advent of Code](https://github.com/LorranSutter/advent-of-code)**: Annual December coding puzzles (Python).
- **[Codyssi](https://github.com/LorranSutter/codyssi)**: Multi-part seasonal coding challenge series (Python).
- **[Everybody Codes](https://github.com/LorranSutter/everybody-codes)**: Annual November story-based coding challenges (Python).
- **[Flip Flop Codes](https://github.com/LorranSutter/flip-flop-codes)**: Coding puzzle series with three-part increasing difficulty (Python).
- **[LeetCode](https://github.com/LorranSutter/leet-code)**: Algorithm and problem-solving practice (Go).
- **[URI Online Judge](https://github.com/LorranSutter/URI-Online-Judge)**: Archive of online judge problems (Python).
- **[Project Euler](https://github.com/LorranSutter/project-euler)**: Mathematical/computer programming problems (Python).

---

<!-- SUMMARY:START -->
## 📊 Consolidated Progress

> ### 🏆 **Grand Total: 978 coding challenges completed!**
>
> - **Advent of Code**: 122/224 parts (54.5%)
> - **Codyssi**: 55/66 parts (83.3%)
> - **Everybody Codes**: 116/198 parts (58.6%)
> - **Flip Flop Codes**: 45/57 parts (78.9%)
> - **LeetCode**: 256 problems solved
> - **URI Online Judge**: 356 problems solved
> - **Project Euler**: 28 problems solved

### [🎄 Advent of Code](https://github.com/LorranSutter/advent-of-code)

> **Overall: 122/224 parts solved (54%)**

### [2022](https://github.com/LorranSutter/advent-of-code/tree/main/2022/)

`████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` **16/50** parts solved (32%)

### [2023](https://github.com/LorranSutter/advent-of-code/tree/main/2023/)

`██████████████████████████████████░░░░░░░░░░░░░░░░` **34/50** parts solved (68%)

### [2024](https://github.com/LorranSutter/advent-of-code/tree/main/2024/)

`█████████████████████████████████████████████░░░░░` **45/50** parts solved (90%)

### [2025](https://github.com/LorranSutter/advent-of-code/tree/main/2025/)

`█████████████████████░░░` **21/24** parts solved (88%)

### [2026](https://github.com/LorranSutter/advent-of-code/tree/main/2026/)

`██████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` **6/50** parts solved (12%)

---

### [🧭 Codyssi](https://github.com/LorranSutter/codyssi)

> **Overall: 55/66 parts solved (83%)**

### [2024 — Summer at the Lab](https://github.com/LorranSutter/codyssi/tree/main/2024/)

`████████████` **12/12** parts solved (100%)

### [2025 — Journey to Atlantis](https://github.com/LorranSutter/codyssi/tree/main/2025/)

`███████████████████████████████████████████░░░░░░░░░░░` **43/54** parts solved (80%)

---

### [🦆 Everybody Codes](https://github.com/LorranSutter/everybody-codes)

> **Overall: 116/198 parts solved (59%)**

### [2024 — The Kingdom of Algorithmia](https://github.com/LorranSutter/everybody-codes/tree/main/2024/event/)

`████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` **20/60** parts solved (33%)

### [2024 — Story: Echoes of Enigmatus](https://github.com/LorranSutter/everybody-codes/tree/main/2024/story01/)

`█████████` **9/9** parts solved (100%)

### [2024 — Story: The Digital Atelier](https://github.com/LorranSutter/everybody-codes/tree/main/2024/story04/)

`████████░` **8/9** parts solved (89%)

### [2025 — Event: The Song of Ducks and Dragons](https://github.com/LorranSutter/everybody-codes/tree/main/2025/event/)

`███████████████████████████████████████████████████░░░░░░░░░` **51/60** parts solved (85%)

### [2026 — Event: Lord of the Wings](https://github.com/LorranSutter/everybody-codes/tree/main/2026/event/)

`████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░` **28/60** parts solved (47%)

---

### [🔀 Flip Flop Codes](https://github.com/LorranSutter/flip-flop-codes)

> **Overall: 45/57 parts solved (79%)**

### [2025](https://github.com/LorranSutter/flip-flop-codes/tree/main/2025/)

`████████████████░░░░░` **16/21** parts solved (76%)

### [2026](https://github.com/LorranSutter/flip-flop-codes/tree/main/2026/)

`█████████████████████████████░░░░░░░` **29/36** parts solved (81%)

---

### [💡 LeetCode](https://github.com/LorranSutter/leet-code)

[![Solved Challenges](https://img.shields.io/badge/Solved%20Challenges-256-brightgreen?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/)

---

### [🌐 URI Online Judge](https://github.com/LorranSutter/URI-Online-Judge)

[![Solved Challenges](https://img.shields.io/badge/Solved%20Challenges-356-brightgreen?style=for-the-badge&logo=python&logoColor=white)](https://www.beecrowd.com.br/)

---

### [🧮 Project Euler](https://github.com/LorranSutter/project-euler)

[![Solved Challenges](https://img.shields.io/badge/Solved%20Challenges-28-brightgreen?style=for-the-badge&logo=python&logoColor=white)](https://projecteuler.net/)
<!-- SUMMARY:END -->

---

## 🛠️ How It Works

This repository is fully automated:
1. A **GitHub Actions Workflow** (`update-dashboard.yml`) runs daily.
2. It dynamically clones the latest `main` branches of the seven source repositories.
3. It executes `generate_dashboard.py` to scan each repository's `README.md` progress markers, rewrite relative links to absolute ones, calculate the grand totals, and update this file.
4. If and only if changes are detected, it commits and pushes the updated README.
