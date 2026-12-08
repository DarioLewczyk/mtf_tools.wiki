Welcome to MTF Tools, the software package built for running the Mini Tube Furnace (MTF) built by Dario C. Lewczyk. Though this package was built for control of the MTF, it is modular and contains modules which are generally applicable to anyone who owns a Lakeshore 336 and either has their own IOC or uses the [LS336 IOC](https://github.com/DarioLewczyk/ls336_ioc.git) that I have written. If you would like to use a different IOC, you simply need to add the EPICS keys for the IOC of your choice in the file pvs.py.

## Prerequisites

* **Python:** 3.9 or higher *(adjust to your version)*
* **Git:** Required to clone the repository

## Installation

### 1. Set up a virtual environment (Recommended)
Create and activate an isolated environment so dependencies don't conflict with other projects:

```bash
python -m venv venv
# On macOS/Linux:
source venv/bin/activate
# On Windows:
venv\Scripts\activate
```

## Option A: Direct install using pip (best for users)
```bash
pip install git+https://github.com/DarioLewczyk/mtf_tools.git
```

## Option B: Clone and install locally (best if you want to customize the package yourself)
```bash
git clone [https://github.com/DarioLewczyk/mtf_tools.git](https://github.com/DarioLewczyk/mtf_tools.git)
cd mtf_tools
pip install .
```

