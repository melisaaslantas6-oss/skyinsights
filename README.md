# SkyInsights ✈️

**SkyInsights** is a high-performance, AI-driven airline intelligence dashboard designed to transform raw traveler feedback into actionable route analytics. Covering 20 global hubs and over 380 unique route combinations, it provides a deep dive into carrier performance using real-time sentiment analysis.

## 🚀 Key Features

- **Global Route Intelligence**: Comparative analytics across 380+ worldwide routes.
- **Sentiment Deep-Dive**: Real-time breakdown of Positive, Neutral, and Negative feedback.
- **Carrier Scoring**: Verified ratings for major airlines including Turkish Airlines, Emirates, Qatar Airways, and more.
- **Premium UI**: A sleek, dark-mode inspired dashboard built with Next.js and Tailwind CSS.
- **Automated Data Scraper**: Python-based intelligence engine that processes thousands of data points for route optimization.

## 🛠️ Technology Stack

- **Frontend**: Next.js 14, React, Tailwind CSS, Lucide Icons.
- **Intelligence Engine**: Python (Scraper & Sentiment Processor).
- **Data Source**: Simulated TripAdvisor Intelligence Feed.
- **Design**: Modern, high-density dashboard architecture.

## 📂 Project Structure

- `/src/app`: Application routing and pages.
- `/src/components`: UI components including the `InsightPanel` and `FlightMap`.
- `/src/data`: Static destination data and generated intelligence JSON.
- `/scripts`: Python scripts for data scraping and analysis.

## ⚡ Quick Start

### 1. Update Intelligence Data
Run the Python engine to refresh the current route analytics:
```bash
python scripts/route_scraper.py
```

### 2. Launch Dashboard
Start the development server:
```bash
npm run dev
```

## 🌐 Global Vision

SkyInsights aims to bridge the gap between subjective reviews and structured data, empowering travelers to make informed decisions based on the actual shared experiences of thousands of passengers across the globe.

---
*Created with focus on high-density data and premium aesthetics.*
