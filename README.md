<a id="readme-top"></a>

[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

<br />
<div align="center">
  <h3 align="center">Spotify Real-World Data Wrangling & Reporting</h3>

  <p align="center">
    An end-to-end data wrangling, cleaning, and exploratory analysis project on historical Spotify datasets (1921–2020) using Python, Pandas, and Jupyter Notebook.
    <br />
    <a href="https://github.com/khgngx/Spotify-Reporting--JupiterNotebook"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#wrangling-pipeline">Wrangling Pipeline</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#collaborators">Collaborators</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

**Spotify Real-World Data Wrangling & Reporting** (by **Nguyen Van Khang – 23IT121** & **Le Xuan Hoai Nam – 23IT175**) explores how music trends and audio attributes have evolved across a century of recorded music (1921–2020).

### Wrangling Pipeline

1. **Gather:** Combine multiple Spotify datasets (*Data by years* — 100 rows × 14 cols; *Music Attributes* — 170,653 rows × 12 cols; *Music Structure & Popularity* — 170,653 rows × 9 cols).
2. **Assess:** Visually and programmatically inspect completeness, duplicates, outliers, and structural tidiness.
3. **Clean:** Round floating-point metrics to 3 decimal places, convert `duration_ms` to minutes, standardize artist formatting and column names, convert `year` to datetime, and merge datasets.
4. **Analyze & Report:** Answer research questions on how `acousticness`, `tempo`, `loudness`, `energy`, and song duration correlate with `popularity_score` over time.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

### Built With

* [![Python][Python-shield]][Python-url]
* [![Pandas][Pandas-shield]][Pandas-url]
* [![Matplotlib][Matplotlib-shield]][Matplotlib-url]
* [![Jupyter][Jupyter-shield]][Jupyter-url]

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Getting Started

### Prerequisites

* Python 3.9+
* `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`

### Installation

1. Clone the repository
   ```sh
   git clone https://github.com/khgngx/Spotify-Reporting--JupiterNotebook.git
   cd Spotify-Reporting--JupiterNotebook
   ```
2. Install required Python libraries
   ```sh
   pip install pandas numpy matplotlib seaborn jupyter
   ```

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Usage

Open the notebook or view the exported HTML report in `finale/`:

```sh
jupyter notebook finale/finale-en.ipynb
```

Or open `finale/finale-en.html` directly in any web browser.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Roadmap

- [x] Multi-dataset gathering & programmatic quality/tidiness assessment
- [x] Data cleaning, normalization, and dataset merging
- [x] Correlation & temporal trend visualizations + HTML report export

See the [open issues](https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/issues) for a full list of proposed features and known issues.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Contributing

Contributions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## License

No explicit license file is currently included in this repository. Contact the authors for usage permissions.

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Contact

Nguyen Van Khang - [@khgngx](https://github.com/khgngx)

Project Link: [https://github.com/khgngx/Spotify-Reporting--JupiterNotebook](https://github.com/khgngx/Spotify-Reporting--JupiterNotebook)

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Collaborators

<p>
  <a href="https://github.com/khgngx"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/khgngx-dark.png"><img src=".github/assets/khgngx-light.png" width="140" alt="Khang (@khgngx)"></picture></a>&nbsp;&nbsp;&nbsp;<a href="https://antigravity.google/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/anti-dark.png"><img src=".github/assets/anti-light.png" width="140" alt="Anti (Antigravity)"></picture></a>&nbsp;&nbsp;&nbsp;<a href="https://claude.ai/"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/claude-dark.png"><img src=".github/assets/claude-light.png" width="140" alt="Claude (Claude Code)"></picture></a>
</p>

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

## Acknowledgments

* [Pandas](https://pandas.pydata.org/)
* [Seaborn](https://seaborn.pydata.org/)
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right"><a href="#readme-top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/top-dark.svg"><img src=".github/assets/top-light.svg" width="26" height="26" alt="Back to top"></picture></a></p>

[forks-shield]: https://img.shields.io/github/forks/khgngx/Spotify-Reporting--JupiterNotebook.svg?style=for-the-badge
[forks-url]: https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/network/members
[stars-shield]: https://img.shields.io/github/stars/khgngx/Spotify-Reporting--JupiterNotebook.svg?style=for-the-badge
[stars-url]: https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/stargazers
[issues-shield]: https://img.shields.io/github/issues/khgngx/Spotify-Reporting--JupiterNotebook.svg?style=for-the-badge
[issues-url]: https://github.com/khgngx/Spotify-Reporting--JupiterNotebook/issues
[Python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
[Pandas-shield]: https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white
[Pandas-url]: https://pandas.pydata.org/
[Matplotlib-shield]: https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white
[Matplotlib-url]: https://matplotlib.org/
[Jupyter-shield]: https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white
[Jupyter-url]: https://jupyter.org/
