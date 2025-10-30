Welcome to the Currency-Converter wiki!

# Currency Converter Wiki

## Overview

The Simple Currency Converter is a responsive web application that provides real-time currency conversion with historical trend visualization. Built with modern web technologies, it offers a seamless user experience across all devices.

## Table of Contents

- [Features](#features)
- [Supported Currencies](#supported-currencies)
- [User Guide](#user-guide)
- [Technical Architecture](#technical-architecture)
- [API Integration](#api-integration)
- [Error Handling](#error-handling)
- [Browser Compatibility](#browser-compatibility)
- [License Information](#license-information)
- [Troubleshooting](#troubleshooting)

## Features

### Core Functionality
- **Real-time Conversion**: Instant currency conversion using live exchange rates
- **20+ Major Currencies**: Support for all major world currencies
- **Auto-refresh**: Automatic conversion as you type or change currencies
- **Quick Swap**: One-click currency swapping between source and target

### User Interface
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Modern Styling**: Clean, professional interface using Tailwind CSS
- **Visual Feedback**: Loading states, error messages, and success indicators
- **Accessible**: Proper form labels and keyboard navigation support

### Advanced Features
- **Historical Trends**: 7-day exchange rate visualization using Chart.js
- **Rate Information**: Detailed current exchange rate with last updated timestamp
- **Error Handling**: Comprehensive error messages for various scenarios
- **Performance Optimized**: Efficient API calls with loading states

## Supported Currencies

| Currency Code | Currency Name | Symbol |
|---------------|---------------|---------|
| USD | US Dollar | $ |
| EUR | Euro | € |
| GBP | British Pound | £ |
| JPY | Japanese Yen | ¥ |
| CAD | Canadian Dollar | C$ |
| AUD | Australian Dollar | A$ |
| CHF | Swiss Franc | Fr |
| CNY | Chinese Yuan | ¥ |
| SEK | Swedish Krona | kr |
| NZD | New Zealand Dollar | NZ$ |
| MXN | Mexican Peso | $ |
| SGD | Singapore Dollar | S$ |
| HKD | Hong Kong Dollar | HK$ |
| NOK | Norwegian Krone | kr |
| KRW | South Korean Won | ₩ |
| TRY | Turkish Lira | ₺ |
| INR | Indian Rupee | ₹ |
| BRL | Brazilian Real | R$ |
| ZAR | South African Rand | R |
| PHP | Philippine Peso | ₱ |

## User Guide

### Basic Conversion
1. **Select Source Currency**: Choose from the "From" dropdown
2. **Select Target Currency**: Choose from the "To" dropdown  
3. **Enter Amount**: Type the amount in the "Amount" field
4. **View Result**: The converted amount appears automatically

### Advanced Features
- **Swap Currencies**: Click the "Swap Currencies" button to reverse conversion
- **Historical Trends**: View the 7-day trend chart for selected currency pair
- **Rate Details**: Check the current exchange rate below the conversion form

### Tips
- The conversion happens automatically as you type
- Use decimal points for fractional amounts (e.g., 100.50)
- The trend chart updates automatically when currencies change

## Technical Architecture

### Frontend Stack
HTML5 → Structure
Tailwind CSS → Styling & Responsive Design
Vanilla JavaScript → Application Logic
Chart.js → Data Visualization
Font Awesome → Icons

text

### File Structure
index.html
├── Head Section
│ ├── Meta Tags (Responsive, charset)
│ ├── Tailwind CSS CDN
│ ├── Font Awesome CDN
│ ├── Chart.js CDN
│ └── Custom Styling
├── Body Section
│ ├── Header (Title & Description)
│ ├── Main Content Grid
│ │ ├── Conversion Card (2/3 width)
│ │ └── Trend Chart Card (1/3 width)
│ └── Footer (Attribution & Copyright)
└── Script Section
├── Currency Data Configuration
├── DOM Element References
├── Core Functions
└── Event Listeners

### Key Components

#### Conversion Form
- Dual currency selectors with custom styling
- Numeric input with validation
- Read-only result field with loading indicator
- Swap and Convert buttons

#### Trend Chart
- Line chart showing 7-day historical data
- Responsive canvas element
- Interactive tooltips and hover effects
- Automatic updates on currency changes

#### Error Handling System
- Dynamic error message display
- Network error detection
- API rate limit monitoring
- User-friendly error messages

## API Integration

### ExchangeRate-API
**Endpoint**: `https://open.er-api.com/v6/latest/{sourceCurrency}`

#### Response Structure
```json
{
  "result": "success",
  "time_last_update_unix": 1700000000,
  "rates": {
    "USD": 1.0,
    "EUR": 0.85,
    "GBP": 0.73,
    // ... other currencies
  }
}