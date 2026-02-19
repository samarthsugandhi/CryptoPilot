# Crypto Price Alert Assistant

A lightweight application that monitors selected cryptocurrencies and sends WhatsApp alerts when prices cross your defined thresholds.

## Features

- **Real-time Price Monitoring**: Track cryptocurrency prices using the CoinGecko API
- **Custom Price Alerts**: Set upper and lower price thresholds for each cryptocurrency
- **WhatsApp Notifications**: Receive instant alerts on your WhatsApp when prices cross thresholds
- **Web Interface**: Easy-to-use web interface for managing your cryptocurrency alerts
- **Automatic Monitoring**: Application runs in the background and checks prices at regular intervals

## Setup Instructions

### Prerequisites

- Python 3.7 or higher
- A Twilio account for WhatsApp notifications

### Installation

1. Clone or download this repository to your local machine

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root directory with the following variables:
   ```
   TWILIO_ACCOUNT_SID=your_twilio_account_sid
   TWILIO_AUTH_TOKEN=your_twilio_auth_token
   TWILIO_FROM_NUMBER=your_twilio_whatsapp_number
   USER_WHATSAPP_NUMBER=your_personal_whatsapp_number
   ```

   Note: The WhatsApp numbers should be in the format `+1234567890` (with country code).

### Twilio WhatsApp Setup

1. Sign up for a Twilio account at [twilio.com](https://www.twilio.com)
2. Activate the WhatsApp Sandbox in your Twilio console
3. Follow Twilio's instructions to connect your WhatsApp number to the sandbox
4. Copy your Account SID and Auth Token to the `.env` file

### Running the Application

1. Start the application:
   ```
   python app.py
   ```

2. Open your web browser and navigate to:
   ```
   http://localhost:5000
   ```

3. Use the web interface to add cryptocurrencies and set price thresholds

## Usage

### Adding a Cryptocurrency Alert

1. Click the "Add New Cryptocurrency Alert" button on the home page
2. Select a cryptocurrency from the dropdown list
3. Set your desired upper and/or lower price thresholds
4. Click "Save" to start monitoring

### Receiving Alerts

When a cryptocurrency's price crosses one of your thresholds, you'll receive a WhatsApp message with:
- The cryptocurrency name
- The current price
- Which threshold was crossed

## Configuration

The application stores your cryptocurrency alert settings in a `config.json` file. This file is created automatically when you add your first cryptocurrency.

## Troubleshooting

- **No WhatsApp messages received**: Verify your Twilio credentials and ensure your WhatsApp number is properly connected to the Twilio sandbox
- **Price data not updating**: Check your internet connection or if the CoinGecko API is experiencing issues
- **Application crashes**: Check the console output for error messages

## License

This project is open source and available under the MIT License.

## Acknowledgements

- Cryptocurrency data provided by [CoinGecko API](https://www.coingecko.com/en/api)
- WhatsApp messaging powered by [Twilio](https://www.twilio.com)# CryptoPilot
