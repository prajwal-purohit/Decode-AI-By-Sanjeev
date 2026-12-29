# Decode AI by Sanjeev — Python & AI Study Portfolio

Personal study notes and Jupyter notebooks from my learning journey with Decode AI by Sanjeev. This repository separates my own practice notebooks from course-provided reference materials so readers can navigate both without confusing the two.

[My Python notebooks](1.%20Python) · [Course introduction](0.%20Introduction%20to%20Course) · [Reference materials](Materials-by-Sanjeev/) · [Professional portfolio](https://prajwalpurohit.vercel.app/)

## My study notebooks

| Section | Contents |
| --- | --- |
| [Course introduction](0.%20Introduction%20to%20Course) | Learning resources and introduction |
| [Python](1.%20Python) | Anaconda, Jupyter, data types, execution model, control flow, collections, functions, exception handling, scope, files, database programming, generics, modules and multithreading |

### Selected notebooks

- [Python introduction](1.%20Python/1.2%20Introduction%20to%20Python%20and%20DataTypes/1.2.1%20Introduction%20to%20Python.ipynb)
- [Control flow](1.%20Python/1.4%20Control%20Flow/1.4.2%20Loops%20and%20Loop%20Controls.ipynb)
- [Functions](1.%20Python/1.8%20Functions/1.8.1%20Introduction%20to%20Functions.ipynb)
- [Exception handling](1.%20Python/1.10%20Exception%20Handling/1.10.1%20Exception%20Handling.ipynb)
- [Database programming](1.%20Python/1.13%20Database%20Programming/1.13.1%20Database%20Programming.ipynb)
- [Multithreading](1.%20Python/1.16%20Multithreading/1.16.1%20Multithreading.ipynb)

## Course reference materials

The separate `Materials-by-Sanjeev/` directory contains reference material supplied through the course. Its presence does not mean I have completed every module.

- [0. Getting Started](Materials-by-Sanjeev/0.%20Getting%20Started)
- [01. Core Python - Basic to Advanced](Materials-by-Sanjeev/01.%20Core%20Python%20-%20Basic%20to%20Advanced)
- [02. DSA with Python - Basic to Advanced](Materials-by-Sanjeev/02.%20DSA%20with%20Python%20-%20Basic%20to%20Advanced)
- [03. DSA Coding Practice - Basic to Advanced](Materials-by-Sanjeev/03.%20DSA%20Coding%20Practice%20-%20Basic%20to%20Advanced)
- [04. Complete NumPy - Basic to Advanced](Materials-by-Sanjeev/04.%20Complete%20NumPy%20-%20Basic%20to%20Advanced)
- [05. Complete Pandas - Basic to Advanced](Materials-by-Sanjeev/05.%20Complete%20Pandas%20-%20Basic%20to%20Advanced)
- [06. EDA & Feature Engineering - Basic to Advanced](Materials-by-Sanjeev/06.%20EDA%20%26%20Feature%20Engineering%20-%20Basic%20to%20Advanced)
- [07. ML Coding Practice - Basic to Advanced](Materials-by-Sanjeev/07.%20ML%20Coding%20Practice%20-%20Basic%20to%20Advanced)

## Repository layout

```text
Decode-AI-By-Sanjeev/
├── 0. Introduction to Course/   # My introductory learning notes
├── 1. Python/                   # My Python notebooks
├── Materials-by-Sanjeev/        # Course reference materials
├── .gitattributes
└── README.md
```

## Run notebooks locally

```bash
git clone https://github.com/prajwal-purohit/Decode-AI-By-Sanjeev.git
cd Decode-AI-By-Sanjeev
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` on Windows PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy openpyxl duckdb
jupyter lab
```

This is a starter set, not an independently tested or pinned dependency manifest. Check individual notebook imports, and open each notebook from its original folder for relative file paths.

## Scope and attribution

- This is an evolving learning archive, not a production application or evidence of course completion.
- References, illustrations, datasets and course materials remain subject to their original ownership and reuse terms.
- The repository is an independent learning record, not an official course repository or endorsement.
- Notebooks may have saved outputs and local dependencies. Reproducibility has not been independently verified for every exercise.

## Author

**Prajwal Purohit** · [GitHub](https://github.com/prajwal-purohit) · [Portfolio](https://prajwalpurohit.vercel.app/)
