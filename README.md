# Retail Merchandising Services

A Clarity smart contract for managing retail product assortments, pricing strategies, and promotional campaigns. This project implements comprehensive merchandising tools for retail consultants and platform providers.

## What This Does

The contract handles core merchandising functions including product catalog management, dynamic pricing optimization, and time-based promotion campaigns. Built with Clarity maps for efficient data storage and leverages principal validation for secure operations.

## Key Features

- **Product Management**: Add products with categories, base pricing, and stock tracking
- **Dynamic Pricing**: Update product prices with proper authorization controls
- **Promotion Engine**: Create time-based discount campaigns with percentage-based pricing
- **Stock Tracking**: Monitor inventory levels across product catalog
- **Price Calculation**: Automatic promotional price computation based on active campaigns

## Technical Implementation

The contract uses three main data maps (Products, Promotions, ProductPromotions) to maintain relationships between products and their promotional pricing. Each promotion is block-height based, providing transparent and verifiable campaign timing on the blockchain.

Chose this architecture because it separates concerns cleanly - products maintain their core data while promotions can be applied and removed without affecting the base product information.
