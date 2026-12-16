# Semi-Free-Start Collision Pair for 40-Round SHA-256

Two distinct 512-bit message blocks produce the same 256-bit output after 40 steps of the SHA-256 compression function when both start from the same chosen chaining value.

## 3. Attack Structure

The top row shows the expanded message word used at step *i*. The next eight rows show the internal state words **after** that step. Read each group from left to right, one symbol per step.

| Word | 0–3 | 4–16 | 17–24 | **25** | 26–39 | 40 (extra) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| W<sub>i</sub> | `....` | `WWWWWWWWWWWWW` | `........` | `W` | `..............` | `W` |
| A<sub>i</sub> | `....` | `XXXXXXX...X..` | `X.......` | `.` | `..............` | `X` |
| A<sub>i−1</sub> | `....` | `.XXXXXXX...X.` | `.X......` | `.` | `..............` | `.` |
| A<sub>i−2</sub> | `....` | `..XXXXXXX...X` | `..X.....` | `.` | `..............` | `.` |
| A<sub>i−3</sub> | `....` | `...XXXXXXX...` | `X..X....` | `.` | `..............` | `.` |
| E<sub>i</sub> | `....` | `XXXXXXX...X..` | `....X...` | `.` | `..............` | `X` |
| E<sub>i−1</sub> | `....` | `.XXXXXXX...X.` | `.....X..` | `.` | `..............` | `.` |
| E<sub>i−2</sub> | `....` | `..XXXXXXX...X` | `......X.` | `.` | `..............` | `.` |
| E<sub>i−3</sub> | `....` | `...XXXXXXX...` | `X......X` | `.` | `..............` | `.` |

**Figure 1. Word-level differences.** `.` means the words agree, `W` marks a differing message word, and `X` marks a differing state word.

At step **25**, the message words differ, but all eight state words agree after the update. They remain equal through step 39. The extra column shows how the states diverge again if the computation continues for one more step.

## 4. Practical 40-Step SFS Collision for SHA-256

The blocks $M_1$ and $M_2$ share a 256-bit chaining value $CV$ and yield the same compression output $H_{\mathrm{out}}$.

$$
\mathrm{CF}_{40}(CV, M_1) = \mathrm{CF}_{40}(CV, M_2) = H_{\mathrm{out}}, \qquad M_1 \ne M_2.
$$

**Table 2. Collision pair and common output.** All values are hexadecimal, grouped into 32-bit big-endian words.

**Shared initial value (IV, denoted CV in the paper)**

```text
be92d4fd fda38ba6 6f7de8a6 d140a9da
b953322e 52937fd3 215bd349 e99ec1fa
```

**M₁**

```text
01d3b3f9 a6aca43f f66f7e27 78c385dd
9ea6e274 93248122 4680a0b9 50ce7c9e
020f119d 6ecc4c25 55df1c72 4ec7edd3
4c9cd628 930e723b b46ae5dc 1f5ef330
```

**M₂**

```text
01d3b3f9 a6aca43f f66f7e27 78c385dd
d239c3ab 8ee934df e6bf109b 672537d9
9a2296ef f0af3835 45d79462 4c87acc3
5207cccf f28ef7ab 1bdd1178 34e3954a
```

**Common output H<sub>out</sub>**

```text
ab064208 7d3a2118 c46b8421 9c859b05
e0b0cfa6 730fb7c0 80fa95ed f975931b
```

The matching phase took **440 seconds**, excluding precomputation, on a server with two Intel Xeon Platinum 8558P CPUs and four NVIDIA L20 GPUs.

---

Adapted from Sections 3 and 4 of *The First Practical Semi-Free-Start Collision on 40-Step SHA-256* (preliminary version) by Hui Wang, Kai Hu, Zhuolong Zhang, and Meiqin Wang.

[Read the full report (in Chinese)](https://sduciphermind.github.io/CiphermindCryptanalysis/report.html?id=sha256-40r-sfs&lang=zh)
