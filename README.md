# 🔢 Mean-Variance-Standard Deviation Calculator

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![NumPy](https://img.shields.io/badge/NumPy-numerical%20computing-013243) ![License](https://img.shields.io/badge/License-MIT-green)

A small **NumPy** program that takes a list of 9 numbers, arranges them in a **3×3 matrix**, and calculates six statistics along each column, each row and the whole matrix.

Built as part of the [freeCodeCamp Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) certification.

## How it works

`calculate()` reshapes the list into a matrix and returns a dictionary of **mean, variance, standard deviation, max, min and sum**. Each value holds three results in this order: `[per column, per row, whole matrix]`.

### Example

```python
from mean_var_std import calculate

calculate([0, 1, 2, 3, 4, 5, 6, 7, 8])
```

The input becomes this matrix:

```
[[0 1 2]
 [3 4 5]
 [6 7 8]]
```

and the output is:

```python
{
  'mean':               [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
  'variance':           [[6.0, 6.0, 6.0], [0.667, 0.667, 0.667], 6.667],
  'standard deviation': [[2.449, 2.449, 2.449], [0.816, 0.816, 0.816], 2.582],
  'max':                [[6, 7, 8], [2, 5, 8], 8],
  'min':                [[0, 1, 2], [0, 3, 6], 0],
  'sum':                [[9, 12, 15], [3, 12, 21], 36]
}
```

(Values are rounded here for readability.)

### Error handling

If the list does not contain exactly 9 numbers, a `ValueError` is raised:

```python
calculate([1, 2, 3])
# ValueError: List must contain nine numbers.
```

## Tech stack

- **Python**
- **NumPy**: `reshape`, and `mean`, `var`, `std`, `max`, `min`, `sum` with the `axis` argument

## Project structure

```
Mean-variance-sd-calculator/
├── mean_var_std.py     # calculate()
├── main.py             # runs an example, then the tests
├── test_module.py      # unit tests
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/sanjaym2607-source/Mean-variance-sd-calculator.git
cd Mean-variance-sd-calculator

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python main.py                  # prints an example and runs the tests
```

## Running the tests

```bash
python -m unittest test_module
```

## Acknowledgements

Project brief and tests by [freeCodeCamp](https://www.freecodecamp.org/).

## License

The code I wrote for this project (my solution) is released under the [MIT License](LICENSE).

The project template, `main.py`, `test_module.py` come from freeCodeCamp or the original data sources. They are not covered by my license and remain the property of their respective owners.
