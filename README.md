<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=520&lines=CSE+(AI+%26+DS)+Student+%40+DSU+Bangalore;Python+%7C+C%2B%2B+%7C+SQL+%7C+Web+Dev;Exploring+AI+%26+Prompt+Engineering" alt="Typing SVG" />
</p>

## 🧑‍💻 About Me

```python
sachin = {
    "role": "CSE (AI & DS) Undergraduate",
    "university": "Dayanand Sagar University, Bangalore",
    "code": ["Python", "C", "C++", "JavaScript", "SQL"],
    "exploring": ["Machine Learning", "Data Science", "Prompt Engineering"],
    "goals_2026": ["Build end-to-end AI projects", "Master DSA", "Contribute to Open Source"],
}
```

<details>
<summary><b>🧰 Dev Tools & Coding Profiles (Click to expand)</b></summary>
<br>

**Tools & Environments**
<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

**Coding Profiles** *(replace links with yours)*
- 🟡 [LeetCode](https://leetcode.com/YOUR_LEETCODE_USERNAME)
- 📊 [Kaggle](https://www.kaggle.com/YOUR_KAGGLE_USERNAME)
- 🟢 [HackerRank](https://www.hackerrank.com/YOUR_HACKERRANK_USERNAME)

</details>

## 🎯 Current Focus

- [x] Core Programming (`C`, `C++`, `Python`) & `SQL`
- [x] Web Foundations (`HTML5`, `CSS3`, `JavaScript`)
- [ ] Data Structures & Algorithms in `C++` / `Python`
- [ ] AI & Data Science (`NumPy`, `Pandas`, `Scikit-learn`, `LLMs`)
- [ ] Shipping 3+ documented projects on GitHub
- [ ] 

## 📈 Activity Graph

<p align="center">
  <a href="https://github.com/sachin07-a">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=sachin07-a&theme=tokyo-night&hide_border=true" alt="Activity Graph" />
  </a>
</p>

name: Generate Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Generate Snake Animation
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Push generated files to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
