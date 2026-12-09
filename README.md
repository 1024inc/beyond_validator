# Beyond API Validator

Welcome to the **Beyond API Validator**! This tool helps you ensure that your API endpoints are compatible with Beyond and returning data in the expected format.

## 🚀 Getting Started

Follow these simple steps to validate your API:

### 1. Set Up Your Environment

Navigate to the Beyond Validator directory:
```bash
$ cd beyond_validator
```

Install the necessary dependencies:
```bash
$ pip3 install -r requirements.txt
```

### 2. Configure Your Validator

Open the validator file and configure it by adding your specific variables:

- `BASE_URL`: This is the base URL for all your API endpoints.
- `API_KEY`: Your unique API key.
- `CHECK_LOS_PRICES`: Set it to `True` to also check that the calendar endpoint accepts the optional `losPrices` field. The default is `False`.

### 3. Run the Validator

Execute the validator script to see the results of your API checks:
```bash
$ python3 validator.py
```

The script will return the results of the validation process. Any errors or issues will be displayed in the output for your review.
