# PunyaKios Node.js SDK

Official Node.js SDK for [PunyaKios](https://punyakios.web.id) Merchant API.

## Installation

```bash
npm install punyakios-sdk
```

## Usage

```javascript
const PunyaKios = require('punyakios-sdk');

const sdk = new PunyaKios('YOUR_API_KEY');

// Create a Payment Request (QRIS)
async function createPayment() {
    try {
        const response = await sdk.createPaymentRequest({
            external_id: 'ORD-12345',
            amount: 10000,
            description: 'Pembayaran Kopi Susu',
            callback_url: 'https://yourwebsite.com/callback'
        });
        console.log(response.data);
    } catch (error) {
        console.error(error);
    }
}

// Get Profile
sdk.getProfile().then(res => console.log(res.data));
```

## Requirements

- Node.js v18.0.0 or higher (uses native `fetch`)

## License

MIT
