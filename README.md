# Crypto Price ELT Pipeline with MongoDB

A simple yet effective ELT (Extract, Load, Transform) pipeline that fetches real-time cryptocurrency price data from the Binance API, stores it in MongoDB, and performs basic data transformations for analysis.

## Project Overview

This project demonstrates a straightforward ELT process for cryptocurrency data:
- **Extract**: Pulls real-time Ethereum price data from Binance's public API
- **Load**: Stores the raw data directly into a MongoDB collection
- **Transform**: Converts data types and prepares the dataset for analysis

## Features

- **Real-time Data Collection**: Fetches live ETH/USDT price from Binance API
- **NoSQL Storage**: Utilizes MongoDB for flexible document-based storage
- **Simple Transformation**: Converts string prices to numeric format for analysis
- **Minimal Dependencies**: Lightweight implementation with only essential packages

## Technical Stack

- **Python 3.12.7**
- **PyMongo** - MongoDB driver for Python
- **Requests** - HTTP library for API calls
- **Pandas** - Data manipulation and analysis
- **MongoDB Atlas** - Cloud-based database service

## Project Structure

```
crypto-elt/
├── mongo_db.ipynb # Main ELT pipeline notebook
├── requirements.txt # Python dependencies
└── README.md # Project documentation
```


## ELT Process

### 1. Extract
- Fetches data from Binance API endpoint: `https://api.binance.com/api/v3/ticker/price?symbol=ETHUSDT`
- Retrieves JSON data containing current Ethereum price in USDT
- Sample response: `{'symbol': 'ETHUSDT', 'price': '4607.20000000'}`

### 2. Load
- Connects to MongoDB Atlas using connection string
- Stores raw API response directly into `crypto_prices` collection
- Maintains data in its original format for flexibility

### 3. Transform
- Retrieves data from MongoDB collection
- Converts `price` field from string to float for numerical operations
- Creates pandas DataFrame for easy analysis and visualization

## Data Schema

The `crypto_prices` collection documents have the following structure:

```json
{
  "_id": ObjectId("68aedaa4354d6ffb1c0c87f5"),
  "symbol": "ETHUSDT",
  "price": "4607.20000000"
}
```

### Transformed DataFrame:

`_id`: MongoDB ObjectId (string representation)

`symbol`: Trading pair symbol (string)

`price`: Ethereum price in USDT (float)

## Usage
Prerequisites
- Python 3.8+
- MongoDB Atlas account or local MongoDB instance
- Required packages: pymongo, requests, pandas

### Installation
1. Clone the repository
2. Install dependencies:

```python
pip install pymongo requests pandas
```

### Running the Pipeline
Execute the Jupyter notebook mongo_db.ipynb cells sequentially to:

1. Install required packages
2. Extract data from Binance API
3. Load data into MongoDB
4. Transform and analyze the data

## Potential Enhancements
This simple pipeline can be extended with:

- Scheduled data collection (using cron jobs or Airflow)
- Multiple cryptocurrency pairs
- Historical data analysis
- Real-time dashboard (with Streamlit or Dash)
- Automated alerts for price thresholds

## Configuration
### MongoDB Connection
Update the connection string to point to your MongoDB instance:

- For MongoDB Atlas: Use the connection string from your Atlas dashboard
- For local MongoDB: mongodb://localhost:27017/

### API Endpoint
Modify the API URL to fetch different cryptocurrency pairs:

```python
# For Bitcoin price
api = 'https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT'

# For multiple symbols
api = 'https://api.binance.com/api/v3/ticker/price'
params = {'symbols': '["BTCUSDT","ETHUSDT","ADAUSDT"]'}
response = requests.get(api, params=params)
```

## Notes
- The Binance API is public and requires no authentication for basic price data
- MongoDB Atlas offers a free tier suitable for small projects
- This is a demonstration project - consider error handling and rate limiting for production use
- The ELT approach (vs ETL) maintains raw data for maximum flexibility

## Contributing
Feel free to submit issues and enhancement requests! Potential areas for contribution:

Adding error handling for API failures

Implementing data validation

Creating visualization components

Adding unit tests

## License
This project is intended for educational purposes. Please check Binance's API terms of service for commercial use.
