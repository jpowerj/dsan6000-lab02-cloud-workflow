# Lab: Introduction to data analytics on the Cloud

## About This Lab

This repository contains a comprehensive data science assignment that combines cloud computing with Python data analysis. We will work with a real-world baby names dataset, learning to:

- **Set up AWS infrastructure**: Create S3 buckets and manage cloud storage
- **Perform data analysis**: Use pandas for data manipulation, grouping, and aggregation  
- **Create visualizations**: Build professional charts with matplotlib
- **Analyze trends**: Discover patterns in naming popularity across decades
- **Write insights**: Interpret data to understand cultural and demographic shifts

**Assignment Structure**: 5 tasks worth 100 points total, progressing from basic data loading to advanced trend analysis and cultural interpretation.

**Tech Stack**: Python, pandas, matplotlib, AWS S3, EC2, VS Code, Jupyter notebooks

---

In this lab, you will set up your [Amazon Web Services (AWS)](https://aws.amazon.com/) cloud account. You will be using these going forward.

We will go step-by-step and slowly to make sure everyone completes the steps they need.

Note: Remember you need to be on the **Saxanet** wifi if you are on campus

## Prerequisites - Python Environment Setup

Since we're working on an Amazon EC2 instance, you'll need to set up your Python environment:

### Install UV Package Manager

UV is a fast Python package manager. Install it using one of these methods:

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Set Up the Python Environment

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd intro-to-cloud
   ```

2. Install dependencies using UV:
   ```bash
   uv sync
   ```

3. Activate the virtual environment:
   ```bash
   source .venv/bin/activate  # On macOS/Linux
   # or
   .venv\Scripts\activate  # On Windows
   ```

4. Install the kernel for Jupyter:
   ```bash
   uv run python -m ipykernel install --user --name intro-to-cloud --display-name "Python (intro-to-cloud)"
   ```

5. When opening `analytics.ipynb` in VS Code or JupyterLab, select the kernel named "Python (intro-to-cloud)" from the kernel selector.

## Activity 1: Setup your cloud accounts

1. Complete the AWS setup instructions as described in the lab.

## Activity 2 - Setting up VS Code on EC2

1. Clone this repository on your EC2 instance.

2. Open the [`analytics.ipynb`](./analytics.ipynb) notebook in VS Code.

3. All instructions are in the notebook. Read carefully for what files to submit.

## Submitting the Activity
Make sure you commit and push your repository to GitHub!

Please make sure the final commit is exactly ***final-submission*** .


**Don't forget to stop your virtual machines on AWS.**
